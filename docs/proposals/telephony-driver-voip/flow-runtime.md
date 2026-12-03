# 硬件如何与微信（小程序 VoIP）语音通话

| 项 | 内容 |
| --- | --- |
| 文档性质 | **流程导读 / 运行时主路径说明**（驱动模式） |
| 依据 / 权威 | **《硬件-Linx-OS-三方驱动-微信语音通话技术方案》**（下称「技术方案」） |
| 前提 | **硬件 ↔ linx 已通**；重点写 **linx → 三方驱动 → 微信/小程序** |
| 配图 | `diagrams/export/04-时序-硬件主叫.png`、`05-时序-微信主叫.png`、`14-流程-active后媒体建连.png` |
| 版本 | **v1.2.0**（`op=accept`→`op=join`；权威链钉技术方案 v1.2.2；图 04/05/12 对齐） |
| 日期 | 2026-12-03（修订） |

---

## 文档关系与权威链（P0）

| 优先级 | 文档 | 用途 |
| --- | --- | --- |
| **1（最高）** | **技术方案** **v1.2.2**（§6～§10、§7.3/§7.4、§9.3、§0） | 契约、状态机、开放问题、方向文字流程 |
| **2** | **本文** | 主路径时序 + 步骤 + 联调最小接口卡 |
| **2b** | **驱动音频说明** | Media Bridge / PCM / MediaHub 帧与 HAL；**不**另立信令 |
| **3** | **UserStory 提案** | 场景、分工、Go 主路径故事；**非**字段级 ABI |
| **4** | `diagrams/export/*.png` | 示意；与技术方案文字冲突时以技术方案为准 |

**冲突处理：** 方法名、进房/退房、硬约束、字段级 ABI 以技术方案为准；本文是投影，**不另立架构**。对外 JSON 字段 **camelCase**（`sessionId`、`mediaToken`、`opsUrl`、`calls:dial`）。音频文若出现 `session_id` 等 snake_case，视为与上表**同义**，实现以本文/技术方案 camelCase 为准。

**关房执行方（P0 口径，全文适用）：** 方向 B 的微信房间由**小程序**（`callDevice` 发起方）结束；linx **只**返回错误和/或通知/回调，**不**直调微信关房 API；驱动 `release` **只**释放本机 Linux SDK，**不**替小程序关微信房。

**维护约定（P1）：** 改 A/B 顺序、门闩、关房、错误码 → **先改本文与/或技术方案**；**UserStory** 只保留场景与伪代码例；**驱动音频** 只保留 PCM/Bridge。禁止在三篇同时维护第二份完整信令故事。

### 推荐阅读路径

| 你想… | 读 |
| --- | --- |
| 跑通硬件呼叫微信 | §0 → **§2** → §4 → §9 |
| 跑通小程序呼叫硬件 | §0 → **§3** → §4 → §9 |
| 写/联调三方驱动 | §7.0 边界 → §7.2/§7.3 → **§8** 检查单 → 技术方案 §6/§10 |
| 对接小程序/后台通话 API | §7.0.1 鉴权 → **§7.1**（#10 版式）→ §3/§2 |
| 驱动 PCM / MediaHub 帧 | **§4** 门控 → **驱动音频说明** |
| 场景与分工故事 | **UserStory** |


### 本文用语（先统一）

| 用语 | 本文约定 |
| --- | --- |
| **对外 JSON 字段** | 系统 API / 联调示例用 **camelCase**（对齐 [linx#10](https://github.com/goplus/linx/issues/10)）：`deviceId`、`sessionId`、`roomId`、`opsUrl`、`mediaToken`、`driverRef` 等 |
| **驱动注册字段** | 文中统一写 **`opsUrl`**（历史文档或表结构若仍写 `opsUrl`，视为同义） |
| **系统 API 名** | 写作 **`calls:dial`** / **`calls:incoming`** …（`:` = HTTP `:action`）；不要写成 `calls.dial` |
| **驱动命令** | 仍写 **`op=dial`** / **`op=prepare`** …（Ops 信封内字段） |
| **设备协议事件** | 暂保持既有名：`incoming_ring` / `call_active` / `call_ended` 等（L8 冻结前可加字段） |
| **`sessionId`** | linx 侧通话会话 ID（编排用） |
| **`roomId`** | **仅微信创建**的通话房间 ID；linx 只存传，**绝不**用 `sessionId` 冒充 |

### 范围外与未闭合假设（摘要）

| 类型 | 要点 | 见 |
| --- | --- | --- |
| 范围外 | 完整 ABI/DDL、部署容量、合规寄样、SLA/TCO | 技术方案 §6/§3.3/§0/§12/§14 |
| **L1** | 云上 Linux SDK 是否被微信认可 → 未书面确认不得按可商用宣传 | 技术方案 §0 |
| **L4** | 口对口时延 SLO 未定稿 | 技术方案 §0 |
| **L8** | 设备 UX 事件未正式冻结 | 技术方案 §0 |

---

## 0. 先建立总模型

```text
硬件 ──(已有)设备协议──► linx-os ──ops/report + MediaHub──► 三方驱动 ──微信 Linux VoIP SDK──► 微信
                              │                                    │
                              │                                    └─ 小程序后端（先 callDevice 得 roomId；一次 incoming 交 linx）
                              └─ 不直连微信、不直连小程序进程
```

| 角色 | 职责 |
| --- | --- |
| **硬件** | 采播、拨号/接听/挂断；**只跟 linx 说话** |
| **linx-os** | ACL、会话、占麦、调驱动、开关 MediaHub |
| **三方驱动** | 实现 `op=*`；内部跑微信硬件 VoIP Linux SDK |
| **微信/小程序** | 授权、强提醒、插件页；**创建房间并分配 roomId** |

**硬约束（宪法 · 细节见 §9）：** 进房/退房经 linx；小程序不打驱动 `opsUrl`；禁止绕过 linx 灌 PCM；SDK 在驱动侧；**roomId 只由微信创建**；`sessionId` ≠ `roomId`。

### 进微信通话的两种方式

| 方向 | 进微信通话 | roomId |
| --- | --- | --- |
| **A 硬件→手机** | `calls:dial` → `op=dial` → SDK **`call(openid)`** | 主路径不必须 |
| **B 手机→硬件** | `callDevice` → 一次 `calls:incoming` → `op=prepare` → 先硬件 → `join` / `release` | **必须**，仅微信创建 |

接通后音频见 **§4**。平台侧就绪条件（binding / grant 等，非每次先 probe）见 **§8**。

---

## 2. 方向 A：硬件呼叫 → 手机微信

> 用户对着硬件说「打给妈妈」或按键拨号 → 手机微信响 → 接听后双方说话。

### 2.1 时序图

![时序图：硬件呼叫微信](./diagrams/04-时序-硬件主叫.png)

> 图源：`diagrams/_gen/04-时序-硬件主叫.mmd`（`op=dial` / `report(active)` / MediaHub；方向 A 无 `release`）。

<p align="center"><sub>图 04 · 硬件呼叫微信（时序图）</sub></p>

### 2.2 每一步调用的方法

| 步 | 调用方 → 接收方 | 方法 / 动作 | 说明 |
| --- | --- | --- | --- |
| ① | 硬件 → linx | 设备协议 **拨号**（如 dial 联系人） | 已有能力，可经 LLM 转成系统调用 |
| ② | linx 内部 | **`calls:dial`**（`POST /v1/devices/{deviceId}/calls:dial`） | 查 grant、建通话会话（`sessionId`）、占麦 |
| ③ | linx → 驱动 | **`POST {opsUrl}`，`op=dial`** | 带 `sessionId`、contact/`driverRef`；JWT |
| ③′ | 驱动 → linx | 同步 **accepted** | **≠ 已接通**，只是受理 |
| ④ | 驱动内部 | 微信 SDK **`call(openid)`** | openid 来自 grant 的 `driverRef` |
| ⑤⑥ | 微信 ↔ 手机 | 来电 / 用户接听 | 小程序插件页体验 |
| ⑦⑧ | 驱动 → linx | **`POST report`，`state=active`** | **接通信号** |
| ⑨ | linx 内部 | session=ACTIVE，**MediaHub.open** | 下发 `mediaToken`；通知硬件 `call_active` |
| ⑩ | 双向 | **MediaHub PCM** | 硬件⇄linx⇄驱动⇄微信⇄手机 |
| ⑪⑫⑬ | 挂断链 | **`calls:hangup`** → **`op=hangup`** → SDK hangup | 关媒体、放麦、`call_ended` |

### 2.3 状态（摘要）

```text
IDLE → RINGING_OUT → ACTIVE → ENDING → ENDED
              ↘ FAILED
```

完整迁移与迟到 `report`：**技术方案 §9.3**。接通后媒体建连见 **§4**。

**标识：** `sessionId`（linx）≠ `roomId`（微信）；A 主路径不经小程序 `callDevice`。


---

## 3. 方向 B：微信小程序呼叫 → 硬件（先 callDevice）

> **方向 B · 先 callDevice：** 小程序 **先** `callDevice` 向微信拿 **roomId**（不依赖 Linux SDK 已启动）→ **一次**请求 linx（携带 **roomId** + 设备等）→ linx **鉴权/关系校验** → **`op=prepare`** 按需启 SDK（**可缓存 roomId，不 join**）→ **先呼硬件** → 不通则 **`release`** 并**通知小程序**（由**小程序**结束微信房）；接通则 **`join(roomId)`** → **`report(active)` → MediaHub**。  
> **去掉**「prepare 必须在 callDevice 之前」；**主路径小程序↔linx 一次业务呼叫**（不再强制 precheck + incoming 两次）。  
> roomId **仅微信创建**；启 SDK ≠ join；硬件不直调驱动；linx 不建房。

### 3.0 设计前提（B · 先 callDevice）

| 前提 | 说明 |
| --- | --- |
| **roomId 先于 SDK** | `callDevice` 时微信后台建房并返回 roomId；设备已注册且参数/能力有效即可，**不要求** Linux SDK 已运行 |
| **真通话** | 仅当设备端 SDK 已启动且 **`join(roomId)`**（如 `wx_voip_listener_join`）后，房间才成为完整通话 |
| **一次 linx 请求** | 小程序（后端）在已有 roomId 后调用 **`calls:incoming`**（§7.1.2；或等价入站 API）：内含鉴权 + 存 roomId + prepare + 振铃 |
| **Linux SDK 非常驻** | 本次呼叫在 linx 校验通过后 **`op=prepare`** 拉起；失败/结束 **`op=release`** |
| **prepare 可带 roomId** | 仅 **缓存本通上下文**，**禁止**在 prepare 时 join |
| **先硬件、后 join** | 未接通不 join，并 release；接通后 `op=join` |
| **可选 precheck** | 仅做轻量鉴权、**不 prepare、不替代** 带 roomId 的 incoming；**非**主路径必做 |

### 3.1 时序图

![时序图：微信小程序呼叫硬件（先 callDevice）](./diagrams/05-时序-微信主叫.png)

> 图源：`diagrams/_gen/05-时序-微信主叫.mmd`（先 callDevice → `op=prepare` → `op=join` → `report(active)`；失败/结束 `op=release`）。

<p align="center"><sub>图 05 · 微信小程序呼叫硬件（先 callDevice）</sub></p>

> 可编辑源文件：[`diagrams/05-时序-微信主叫.drawio`](./diagrams/05-时序-微信主叫.drawio)

### 3.2 每一步调用的方法

| 步 | 调用方 → 接收方 | 方法 / 动作 | 说明 |
| --- | --- | --- | --- |
| **①** | 小程序 → 微信 | **`callDevice(SN, modelId, …)`** | **微信建房**；不依赖 Linux SDK 已启动 |
| **②** | 微信 → 小程序 | 返回 **roomId** | 创建方=微信；业务不得伪造 |
| **③** | 小程序后端 → linx | **`calls:incoming`**（`POST /v1/devices/{deviceId}/calls:incoming`，一次主路径） | 必带 **roomId**、`deviceId`、签名/`ttlSec`；可选 `nonce` 防重 |
| **④** | linx 内部 | 鉴权、grant、`can_call_in`、防重；存 opaque；建/更新 session | 失败 → **不** prepare；**通知小程序**，由**小程序**结束微信通话（linx/驱动不直调微信关房） |
| **⑤** | linx → 驱动 | **`op=prepare`**（可带 roomId **缓存**） | **按需**启 Linux SDK；**不 join**；失败 → release 语义上无实例 + 通知小程序 |
| **⑥⑦** | linx → 硬件 | **`incoming_ring`** | **先呼硬件**；roomId 默认可不下发固件 |
| **⑧a** | 硬件 → linx | **`accept(sessionId)`** → linx **`calls:accept`** | 只报 linx |
| **⑨** | linx → 驱动 | **`op=join`**（`roomId` + device 等） | SDK **join(roomId)** 入口 |
| **⑩** | 驱动内部 | SDK **`join(roomId)`** | 真进房，与小程序同房间 |
| **⑪** | 驱动 → linx | **`report(state=active)`** | 接通信号 |
| **⑫** | linx | MediaHub.open + **`call_active`** | 硬件↔驱动 PCM（与方向 A 相同门闩） |
| **⑧b** | 拒接/超时/离线 | — | **不 join** |
| **⑬** | linx → 驱动/小程序 | **`op=release`** + 失败通知 | 关 SDK（release）；**通知小程序**；由**小程序**结束仍占用的微信侧房间 |
| 正常结束 | 任一侧 | **`calls:hangup`** → 关 MediaHub → `op=hangup` + `release` | 释放 SDK |

> **`calls:precheck`：** 可选、轻量、**不**启动 SDK；不能代替 ③。幂等键建议 **`roomId + deviceId`（+ nonce）**，避免连点重复 prepare。

### 3.3 状态（摘要）

```text
IDLE → RINGING_IN → ACTIVE → ENDING → ENDED
              ↘（拒接/超时/鉴权失败）FAILED，并 release
```

B 专属硬约束见 **§9**；状态机细则见 **技术方案 §9.3**；媒体建连见 **§4**。


---

## 4. 媒体开闸：`report(active)` 之后（P0）

> **active = 信令接通许可，不是音频自动出现。**  
> 此后**不再** dial / call / join；只做 **开闸 + MediaHub 建连 + PCM 桥**。  
> **PCM 帧格式、WSS、HAL、缓冲、铃声分离** 的实现细节以 **《驱动音频说明》** 为准；契约见技术方案 §6.3；ACTIVE 条件见技术方案 §9.3。

**总路径（A/B 接通后相同）：**

```text
硬件 PCM ⇄ linx ⇄ MediaHub(WSS) ⇄ 驱动 Media Bridge ⇄ 微信 SDK ⇄ 手机
```

![active 后媒体建连流程](./diagrams/14-流程-active后媒体建连.png)

<p align="center"><sub>图 14 · report(active) 之后媒体建连主路径</sub></p>

| 步 | 谁 | 动作 |
| --- | --- | --- |
| **①** | 驱动 → linx | `report(state=active)` |
| **②** | linx | session→ACTIVE；**MediaHub.open**；下发 MediaEndpoint；硬件 **`call_active`**（**开门唯一入口**） |
| **③** | 驱动 | **主动**连 MediaHub（WSS + `mediaToken`，默认 ≤3s） |
| **④** | 硬件 ⇄ linx | 设备音频口开流（与 ③ 可并行）；硬件不直连驱动 |
| **⑤** | 驱动 | MediaHub PCM ⇄ 微信 SDK HAL（**不再** call/join） |
| **⑥** | 端到端 | 双向 PCM；默认 `pcm_s16le` / 16k / mono / 20ms / 640B（细节见驱动音频说明） |

**挂断：** MediaHub.close（作废 token）→ `op=hangup`（B 另 `release`）→ 放锁 → `call_ended`。

**不是：** 再走通话信令；用 `roomId` 建音频；ops JSON 传 PCM；未 active 提前拉流。

联调字段摘要仍见 **§7.4**；完整 Bridge 实现清单见驱动音频说明 §4。

## 5. 异常与降级矩阵（P0）

> 主路径见 §2 / §3。下表为 **总机必须收口** 的常见失败。  
> **「§7 业务码」列为联调草案**（与 §7.1 错误表对齐）；HTTP 形态以平台统一决议为准；驱动内部/数值码细节见技术方案 §6.4。

| # | 场景 | 谁先发现 | linx / 驱动动作 | §7 业务码（草案） | 用户侧 UX（原则） |
| --- | --- | --- | --- | --- | --- |
| E1 | 设备离线 / 设备协议超时 | linx | 不 `calls:dial`；来电 `calls:incoming` 可拒或短振后失败；**不**占死麦 | `504 DEVICE_OFFLINE` | 提示不可用/稍后再试 |
| E2 | binding 不可用 / **`op=prepare` 失败**（B） | linx | 拒绝 `calls:dial`；B：`calls:incoming` 失败路径 **release/不振铃**，**通知小程序**，由**小程序**结束微信房 | `503 BINDING_NOT_READY` / `503 PREPARE_FAILED` | 提示通话能力初始化中/稍后重试 |
| E3 | grant 无 `can_call_out` / `can_call_in` | linx | 直接失败，**不**发 `op=dial` / 不振铃 | `403 GRANT_DENIED` | 提示无权限或去小程序授权 |
| E4 | `op=dial` 后迟迟无 `report(active)`（超时） | linx 定时器 | **`op=hangup`**（best-effort）；session=FAILED；**放麦** | （多为异步超时，同步接口已 200；对上可映射呼叫失败 UX，无单独同步码） | 提示无人接听/呼叫失败 |
| E5 | 用户拒接或振铃超时/硬件不通（方向 B） | 硬件→linx 或 linx 定时器 | **不 join**；**`op=release`**；**通知小程序**；由**小程序**结束微信侧通话（若仍占用） | 拒接走 `calls:reject` 成功态；超时类可对上提示失败（非必有同步错误码） | 呼叫侧结束；设备停铃；**释放 SDK 内存** |
| E6 | `join` 失败或 `report(failed)` | 驱动→linx | session 失败；关媒体（若已开）；**放麦** | `502 JOIN_FAILED` | 提示接通失败 |
| E7 | `report(active)` 丢失但微信可能已通 | linx 定时器 **T_active**（默认 60s） | **保守收口**：`op=hangup` → FAILED → 放锁；**禁止**无 active 开 MediaHub；可选 `op=get_state` 补一次 | （定时器收口，无同步业务码；见技术方案 §9.3） | 避免幽灵占麦 |
| E8 | 通话中设备掉线 | linx | 未结束 session → **`op=hangup`** → MediaHub.close → ENDED | `504 DEVICE_OFFLINE`（若对上仍有进行中操作） | 对端挂断/提示中断 |
| E9 | 重复 `calls:hangup` / 重复 `calls:incoming` | linx | **幂等**：同 session 重复 hangup 成功；incoming 靠 TTL/`nonce`/intent 防重 | hangup：可 `404 SESSION_NOT_FOUND` 视为已结束；incoming：`409 DUPLICATE_INCOMING` | 无二次振铃风暴 |
| E10 | `roomId`/签名/TTL/设备不一致或重复提交（B） | linx 于 **`calls:incoming`** | incoming 失败；不 prepare 或不 join；已 prepare 则 **release**；**通知小程序**，由**小程序**结束微信房 | `422 ROOM_INVALID` / `409 DUPLICATE_INCOMING` / `400 INVALID_ARGUMENT` | 小程序重新 `callDevice` 或按幂等收敛 |

**不变量：** 任何失败路径结束时，须保证 **AudioLock 释放**、**MediaHub 关闭**、**session 非 ACTIVE**；需要时 **驱动 `op=hangup`** 避免微信侧占线。

状态机与迟到事件完整表见 **技术方案 §9.3**；E7 定稿为保守收口（无 active 不开 MediaHub）。

---


---

## 6. 两条路径对照

> 逐步说明见 §2 / §3；本表仅对照差异。硬规则编号见 §9。

| | **A 硬件呼叫** | **B 小程序呼叫** |
| --- | --- | --- |
| 触发 | 设备拨号 / `calls:dial` | 小程序 **先** `callDevice` → **一次** `calls:incoming` |
| **进通话方式（官方双路径）** | SDK **`call(openid)`** | SDK **`join(roomId)`** |
| 微信侧关键动作 | 驱动 call（微信侧建立通话） | 驱动 join（加入**微信已建**房间） |
| linx 关键 API | `calls:dial` | `calls:incoming` → `calls:accept` / `calls:reject` |
| linx→驱动 | `op=dial` | **`op=prepare` / `release`** + `op=join` / `op=hangup` |
| **roomId 谁创建** | **微信**（SDK call 流程中若产生；非 linx） | **微信**（`callDevice` 返回；非 linx） |
| roomId 如何到设备侧链路 | 一般不必经小程序；需要时驱动 report opaque 存证 | **必须** 一次 `calls:incoming`；prepare 可缓存；**先硬件后 join** |
| 接通标志 | 都是 **`report(active)` + MediaHub** | 同左 |
| 小程序角色 | 历史绑定/授权 + 手机插件 UI | **先建房**；**一次**把 roomId 交 linx；收失败/结束；SDK 按需启停 |

---


---

## 7. 接口最小集（联调卡）

> **文档版式**对齐 [goplus/linx#10](https://github.com/goplus/linx/issues/10)（路径 + 参数表 + HTTP 示例 + 错误码表）。  
> **对上系统 API**（§7.1）按 #10 风格草案书写（`camelCase`、REST/`:action`）；**驱动 Ops**（§7.2）仍为命令信封，保持驱动模式。  
> **路径与错误码为联调草案**，字段级/定稿以 **技术方案 §6、§10** 及后续 ABI 冻结为准；若与 xrobotd 存量（`HTTP 200 + {code,msg,data}` + snake_case）冲突，以平台统一决议为准（见 #10 评论）。

### 7.0 驱动模式边界

| 角色 | 职责 |
| --- | --- |
| **linx-os** | **定义契约**、会话/ACL/状态机；按上下文调用 `op`；提供 report / MediaHub 入口 |
| **三方驱动** | **先注册** `opsUrl` 与鉴权；**实现** Ops；跑微信 SDK；按规范 `report` 并拉媒体 |
| **硬件 / 小程序** | **不**直连驱动 `opsUrl` |

**主契约单向：** `linx → 驱动`（Ops）。`report` / MediaHub 是完成面与数据面，**编排权仍在 linx**。

```text
① 主契约：  linx ──POST opsUrl──► 驱动（op=*）
② 完成面：  驱动 ──POST report / token──► linx
③ 数据面：  驱动 ──WSS+mediaToken──► linx MediaHub ──► 硬件
```

`calls:incoming` 等由**小程序后端**调 linx 系统 API，属业务面，不是驱动 Ops。

### 7.0.1 鉴权（系统 API）

| 谁调用、调用什么 | 必填鉴权头 | 说明 |
| --- | --- | --- |
| 技能 / 设备意图转系统调用（如 dial、hangup） | `Authorization: Bearer <deviceOrSkillToken>` | 代表当前设备会话；具体签发见技术方案 |
| 小程序后端（incoming 等） | `Authorization: Bearer <serviceToken>` | 服务账号；scope 需含来电投递（如 `calls:incoming`） |
| 驱动调 report / 换票 | `Authorization: Bearer <driverToken>` | client_credentials 换票；scope 如 `telephony.report` |

JSON 请求体：`Content-Type: application/json`。下文系统 API 字段用 **camelCase**（与 #10 一致）。

### 7.0.2 接口总览

| 模块 | 用途 | 方法与路径（草案） |
| --- | --- | --- |
| 通话 | [硬件侧外呼](#711-外呼-callsdial方向-a) | `POST /v1/devices/{deviceId}/calls:dial` |
| 通话 | [投递微信来电](#712-投递来电-callsincoming方向-b) | `POST /v1/devices/{deviceId}/calls:incoming` |
| 通话 | [接听](#713-接听-callsaccept) | `POST /v1/devices/{deviceId}/calls/{sessionId}:accept` |
| 通话 | [拒接](#714-拒接-callsreject) | `POST /v1/devices/{deviceId}/calls/{sessionId}:reject` |
| 通话 | [挂断](#715-挂断-callshangup) | `POST /v1/devices/{deviceId}/calls/{sessionId}:hangup` |
| 驱动 | [Ops 命令](#72-驱动-ops）linx-调用--驱动实现) | `POST {opsUrl}`（`op=dial\|prepare\|…`） |
| 驱动 | [状态上报](#73-report驱动--linx) | `POST /v1/drivers/telephony/report` |

可选（不展开）：`calls:precheck`、联系人列表、status、关系写回 —— 见技术方案 §6.1 / §10.2；账号/设备/通讯录对外 API 见 [#10](https://github.com/goplus/linx/issues/10)。

---

### 7.1 系统 API（linx 提供 · 主路径）

请求失败时：**HTTP 状态码**表示错误类别，JSON 中的 **`code`** 为稳定业务错误码（草案字符串，定稿可再对齐）。成功时正文为业务对象（#10 风格）；若平台最终统一为 `{code,msg,data}` 信封，仅包装层变化，字段语义不变。 场景级收口与业务码对照见 **§5**。

---

#### 7.1.1 外呼 `calls:dial`（方向 A）

`POST /v1/devices/{deviceId}/calls:dial`

用户对着硬件说「打给妈妈」或按键拨号时，设备意图转入本接口。linx 查 grant、建 session、占麦，并向下调用驱动 `op=dial`。**同步成功只表示已受理，不等于对方已接听。**

**请求参数**

| 参数 | 位置 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- | --- |
| `deviceId` | Path | string | 是 | 当前硬件设备 ID |
| `contactId` | Body | string | 条件 | 与 `displayName` 二选一 |
| `displayName` | Body | string | 条件 | 如「妈妈」；与 `contactId` 二选一 |
| `confirm` | Body | boolean | 否 | 防误拨；产品可选 |
| `Idempotency-Key` | Header | string | 建议 | 防重复拨号 |

**请求示例**

```http
POST /v1/devices/dev_1001/calls:dial
Authorization: Bearer <device-or-skill-token>
Idempotency-Key: dial-20260326-001
Content-Type: application/json

{
  "contactId": "ct_mom",
  "displayName": "妈妈"
}
```

**成功响应（HTTP 200）**

```json
{
  "sessionId": "sess_a1b2",
  "state": "ringing_out"
}
```

接通以驱动 `report(state=active)` 为准，之后才开 MediaHub（§4）。

**常见错误码**

| HTTP | 业务错误码 | 触发条件 | 调用方如何处理 |
| --- | --- | --- | --- |
| `400` | `INVALID_ARGUMENT` | 缺少联系人，或 `contactId`/`displayName` 都不合法 | 补全联系人参数后重试 |
| `401` | `INVALID_CREDENTIAL` | 令牌缺失或无效 | 检查 `Authorization` |
| `403` | `GRANT_DENIED` | 无 `can_call_out` | 引导小程序授权/写回 grant |
| `409` | `SESSION_CONFLICT` | 设备已有进行中通话 | 先 hangup 或等待结束 |
| `503` | `BINDING_NOT_READY` | binding/`opsUrl` 不可用 | 稍后重试；检查驱动入驻 |
| `504` | `DEVICE_OFFLINE` | 设备协议不可达 | 提示设备离线 |

---

#### 7.1.2 投递来电 `calls:incoming`（方向 B）

`POST /v1/devices/{deviceId}/calls:incoming`

小程序已 `callDevice` 拿到微信 **`roomId`** 后，**一次**调用本接口。linx 验签与 grant → `op=prepare`（可缓存 roomId，**不 join**）→ 振铃硬件。**同步成功 ≠ 已进房、≠ 硬件已接。**

**请求参数**

| 参数 | 位置 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- | --- |
| `deviceId` | Path | string | 是 | 被叫硬件 |
| `contactId` | Body | string | 是 | 呼叫方联系人 |
| `opaque` | Body | object | 是 | 必含微信返回的 `roomId`；linx 不生成 |
| `opaque.roomId` | Body | string | 是 | 微信房间 ID |
| `opaque.exp` | Body | number | 否 | 过期 Unix 秒 |
| `opaque.nonce` | Body | string | 否 | 防重放（也可放顶层 `nonce`） |
| `signature` | Body | string | 是 | 防篡改签名 |
| `ttlSec` | Body | number | 是 | opaque 有效期（秒） |
| `intentId` | Body | string | 否 | 可选前置 precheck 票；主路径可不依赖 |
| `nonce` | Body | string | 否 | 防重放 |
| `Idempotency-Key` | Header | string | 建议 | 建议 `roomId + deviceId` |

**请求示例**

```http
POST /v1/devices/dev_1001/calls:incoming
Authorization: Bearer <service-token>
Idempotency-Key: room_wx_9f3c+dev_1001
Content-Type: application/json

{
  "contactId": "ct_user_an",
  "opaque": {
    "roomId": "room_wx_9f3c",
    "exp": 1774500000,
    "nonce": "n_1"
  },
  "signature": "<sig>",
  "ttlSec": 120,
  "nonce": "n_1"
}
```

**成功响应（HTTP 200）**

```json
{
  "sessionId": "sess_c3d4",
  "state": "ringing_in"
}
```

**常见错误码**

| HTTP | 业务错误码 | 触发条件 | 调用方如何处理 |
| --- | --- | --- | --- |
| `400` | `INVALID_ARGUMENT` | 缺 `roomId`/签名/TTL 等 | 检查 body；必要时重新 `callDevice` |
| `401` | `INVALID_CREDENTIAL` | 服务令牌无效 | 检查服务账号与 scope |
| `403` | `GRANT_DENIED` | 无 `can_call_in` | 走授权绑定后再来 |
| `409` | `DUPLICATE_INCOMING` | 同 room/device 重复投递 | 按幂等收敛；勿重复 prepare |
| `422` | `ROOM_INVALID` | 签名/TTL/设备不一致或 opaque 过期 | 重新 `callDevice` 取新 roomId |
| `503` | `PREPARE_FAILED` | `op=prepare` 失败 | 提示稍后重试；**通知小程序**结束微信侧房间（小程序执行关房） |

鉴权失败时：**不要**认为可 join；linx 返回错误并**通知小程序**，由**小程序**结束已创建的微信房。

---

#### 7.1.3 接听 `calls:accept`

`POST /v1/devices/{deviceId}/calls/{sessionId}:accept`

硬件用户接听后，经设备协议上送，由 linx 转入本接口（也可受控调试入口直调）。linx 下发驱动 **`op=join`** → SDK **`join(roomId)`**。

**请求参数**

| 参数 | 位置 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- | --- |
| `deviceId` | Path | string | 是 | 设备 ID |
| `sessionId` | Path | string | 是 | 振铃中的会话 |

**请求示例**

```http
POST /v1/devices/dev_1001/calls/sess_c3d4:accept
Authorization: Bearer <device-or-skill-token>
```

**成功响应（HTTP 200）**

```json
{
  "sessionId": "sess_c3d4",
  "state": "ringing_in"
}
```

说明：同步态可能仍为 `ringing_in`；进入可传声以 `report(active)` + MediaHub 为准。

**常见错误码**

| HTTP | 业务错误码 | 触发条件 | 调用方如何处理 |
| --- | --- | --- | --- |
| `404` | `SESSION_NOT_FOUND` | session 不存在或已结束 | 刷新状态，停止接听 UI |
| `409` | `SESSION_STATE_INVALID` | 非 `ringing_in` | 忽略或走 hangup |
| `502` | `JOIN_FAILED` | 驱动 join/report failed | 提示接通失败并收口 |

---

#### 7.1.4 拒接 `calls:reject`

`POST /v1/devices/{deviceId}/calls/{sessionId}:reject`

**请求参数**

| 参数 | 位置 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- | --- |
| `deviceId` | Path | string | 是 | 设备 ID |
| `sessionId` | Path | string | 是 | 会话 ID |
| `reason` | Body | string | 否 | 拒接原因 |

**请求示例**

```http
POST /v1/devices/dev_1001/calls/sess_c3d4:reject
Authorization: Bearer <device-or-skill-token>
Content-Type: application/json

{
  "reason": "user_reject"
}
```

**成功响应（HTTP 200）**

```json
{
  "sessionId": "sess_c3d4",
  "state": "ended"
}
```

linx：**不 join**；`op=reject` / `release`；**通知小程序**，由**小程序**结束微信房。

**常见错误码**

| HTTP | 业务错误码 | 触发条件 | 调用方如何处理 |
| --- | --- | --- | --- |
| `404` | `SESSION_NOT_FOUND` | 会话不存在 | 视为已结束 |
| `409` | `SESSION_STATE_INVALID` | 已非振铃 | 改走 hangup 或忽略 |

---

#### 7.1.5 挂断 `calls:hangup`

`POST /v1/devices/{deviceId}/calls/{sessionId}:hangup`

任意方向结束通话；**幂等**。

**请求参数**

| 参数 | 位置 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- | --- |
| `deviceId` | Path | string | 是 | 设备 ID |
| `sessionId` | Path | string | 是 | 会话 ID |
| `reason` | Body | string | 否 | 挂断原因 |
| `Idempotency-Key` | Header | string | 建议 | 防重复收口抖动 |

**请求示例**

```http
POST /v1/devices/dev_1001/calls/sess_a1b2:hangup
Authorization: Bearer <device-or-skill-token>
Idempotency-Key: hangup-sess_a1b2
Content-Type: application/json

{
  "reason": "user_hangup"
}
```

**成功响应（HTTP 200）**

```json
{
  "sessionId": "sess_a1b2",
  "state": "ending"
}
```

linx：`op=hangup`（B 另 `release`）→ 关 MediaHub → 放麦 → `call_ended`。重复 hangup 仍应成功。

**常见错误码**

| HTTP | 业务错误码 | 触发条件 | 调用方如何处理 |
| --- | --- | --- | --- |
| `401` | `INVALID_CREDENTIAL` | 令牌无效 | 刷新令牌后按幂等键重试 |
| `404` | `SESSION_NOT_FOUND` | 已无此会话 | 视为已挂断成功 |

---

### 7.2 驱动 Ops（linx 调用 · 驱动实现）

linx 向驱动发起命令时使用 **统一 Ops 信封**（驱动模式主契约），**不是** #10 的 `/me` 资源 API。请求失败时：HTTP 状态码表示错误类别；若响应 JSON 带稳定业务码，语义与 §5 / 技术方案对齐。同步 `accepted` **不等于** 已接通或已出声（出声见 `report(active)` + §4）。

**公共端点**

`POST {opsUrl}`

| 参数 | 位置 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- | --- |
| `Authorization` | Header | string | 是 | `Bearer <LINX_TO_DRIVER_JWT>` |
| `Idempotency-Key` | Header | string | 建议 | 按 session + op 防重 |
| `X-Linx-Api-Version` | Header | string | 是 | 如 `linx.driver.telephony/v1` |
| `apiVersion` | Body | string | 是 | 与版本头一致 |
| `requestId` | Body | string | 是 | 请求 ID |
| `op` | Body | string | 是 | 见下列各节 |
| `device.handle` | Body | string | 是 | 加密设备句柄 |
| `device.bindingId` | Body | string | 是 | 绑定 ID |
| `session.sessionId` | Body | string | 条件 | 通话类 op 必填；`probe` 等可无 |
| `session.direction` | Body | string | 否 | `out` / `in` 等 |
| `params` | Body | object | 条件 | 随 op 变化，见各节 |
| `callback.reportUrl` | Body | string | 建议 | 驱动 `report` 回调地址 |

JSON 字段用 **camelCase**（与对上风格一致）；若定稿要求 snake_case，仅序列化风格变化。其余信封细节见技术方案 §6.2 / §10。

**op 一览**

| op | 主路径 | 同步成功含义 | 驱动内部 |
| --- | --- | --- | --- |
| `dial` | A | `accepted` ≠ 接通 | SDK `call(openid)` |
| `prepare` | B | SDK 已拉起，**未 join** | 可缓存 `roomId` |
| `join` | B | 已受理进房 | SDK `join(roomId)` |
| `reject` | B | 已拒 | **不** join |
| `hangup` | A/B | 幂等成功 | SDK hangup |
| `release` | B | 释放 SDK 实例 | 失败/结束必做 |
| `probe` 等 | 可选运维 | 见 7.2.7 | **非**每通必调 |

---

#### 7.2.1 外呼 `op=dial`（方向 A）

`POST {opsUrl}`，Body.`op` = `dial`

对应系统侧 `calls:dial` 受理后，linx 通知驱动对微信侧发起呼叫。驱动内 SDK **`call(openid)`**（或等价）。**同步成功只表示已受理呼叫，不等于对方已接听、不等于已开 MediaHub。**

**请求参数（在公共信封之上）**

| 参数 | 位置 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- | --- |
| `op` | Body | string | 是 | 固定 `dial` |
| `session.sessionId` | Body | string | 是 | linx 会话 ID |
| `session.direction` | Body | string | 建议 | `out` |
| `params.contactId` | Body | string | 否 | 联系人 ID |
| `params.driverRef` | Body | string | 是 | 驱动侧目标，如 openid |
| `params.timeoutSec` | Body | number | 否 | 呼叫超时建议值 |
| `callback.reportUrl` | Body | string | 建议 | 后续 `report` 地址 |

**请求示例**

```http
POST https://driver.example.com/v1/telephony/ops
Authorization: Bearer <linx-to-driver-jwt>
Idempotency-Key: op-dial-sess_a1b2
X-Linx-Api-Version: linx.driver.telephony/v1
Content-Type: application/json

{
  "apiVersion": "linx.driver.telephony/v1",
  "requestId": "req_100",
  "op": "dial",
  "device": {
    "handle": "<encrypted-handle>",
    "bindingId": "bind_01"
  },
  "session": {
    "sessionId": "sess_a1b2",
    "direction": "out"
  },
  "params": {
    "contactId": "ct_mom",
    "driverRef": "openid_xxx",
    "timeoutSec": 60
  },
  "callback": {
    "reportUrl": "https://linx.example.com/v1/drivers/telephony/report"
  }
}
```

**成功响应（HTTP 200）**

```json
{
  "accepted": true,
  "driverState": "ringing_out"
}
```

接通以驱动后续 `report(state=active)` 为准（§4 / §7.3）。`ringing_out` 仅为进度态，**不**开 MediaHub。

**常见错误码**

| HTTP | 业务错误码 | 触发条件 | 调用方（linx）如何处理 |
| --- | --- | --- | --- |
| `400` | `INVALID_ARGUMENT` | 缺 `driverRef` / session 等 | 不重试无参请求；修参后由新 requestId 下发 |
| `401` | `INVALID_CREDENTIAL` | JWT 无效 | 检查 linx→驱动 凭证 |
| `409` | `SESSION_CONFLICT` | 驱动侧该设备已有通话 | 先 hangup/收口再拨 |
| `503` | `BINDING_NOT_READY` | 句柄/运行时不可用 | 映射对上 `BINDING_NOT_READY`；可稍后重试 |
| `504` | `DRIVER_TIMEOUT` | 驱动处理超时 | 按会话失败收口；best-effort hangup |

---

#### 7.2.2 预热 `op=prepare`（方向 B）

`POST {opsUrl}`，Body.`op` = `prepare`

对应 `calls:incoming` 鉴权通过后，linx **按需**拉起 Linux VoIP SDK。`params` 可带微信 **`roomId`（仅缓存）**。**禁止在 prepare 时 `join`；禁止因此打开 MediaHub。** 同步成功 = SDK 已就绪（或可就绪），**≠** 硬件已接、**≠** 已进房。

**请求参数（在公共信封之上）**

| 参数 | 位置 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- | --- |
| `op` | Body | string | 是 | 固定 `prepare` |
| `session.sessionId` | Body | string | 是 | linx 会话 ID |
| `session.direction` | Body | string | 建议 | `in` |
| `params.opaque.roomId` | Body | string | 建议 | 微信房间 ID，**只缓存** |
| `params.opaque` 其它 | Body | object | 否 | 短 TTL 上下文，勿当媒体键 |

**请求示例**

```http
POST https://driver.example.com/v1/telephony/ops
Authorization: Bearer <linx-to-driver-jwt>
Idempotency-Key: op-prepare-sess_c3d4
X-Linx-Api-Version: linx.driver.telephony/v1
Content-Type: application/json

{
  "apiVersion": "linx.driver.telephony/v1",
  "requestId": "req_200",
  "op": "prepare",
  "device": {
    "handle": "<encrypted-handle>",
    "bindingId": "bind_01"
  },
  "session": {
    "sessionId": "sess_c3d4",
    "direction": "in"
  },
  "params": {
    "opaque": {
      "roomId": "room_wx_9f3c"
    }
  },
  "callback": {
    "reportUrl": "https://linx.example.com/v1/drivers/telephony/report"
  }
}
```

**成功响应（HTTP 200）**

```json
{
  "accepted": true,
  "driverState": "ready"
}
```

**常见错误码**

| HTTP | 业务错误码 | 触发条件 | 调用方（linx）如何处理 |
| --- | --- | --- | --- |
| `400` | `INVALID_ARGUMENT` | 信封/session 非法 | 失败 `calls:incoming`；**通知小程序**关房 |
| `503` | `PREPARE_FAILED` | SDK 拉起失败 | release 语义；对上 `PREPARE_FAILED`；**通知小程序**关房 |
| `503` | `BINDING_NOT_READY` | binding 不可用 | 同上，不振铃 |

失败时 linx **不**对硬件振铃（或短振后失败）；已部分拉起则继以 **`op=release`**。

---

#### 7.2.3 进房 `op=join`（方向 B）

`POST {opsUrl}`，Body.`op` = `join`

硬件已通过设备协议向 linx **accept**，并完成系统侧 **`calls:accept`** 之后，linx 调用本 op。驱动使用缓存或 params 中的 **`roomId`** 执行 SDK **`join(roomId)`**。  
**注意：** 本 op 名是 **`join`**，不要再叫 `accept`（`accept` 留给设备协议 / `calls:accept`）。**同步成功 = 已受理进房，≠ 已 `report(active)`，≠ 已出声。**

**请求参数（在公共信封之上）**

| 参数 | 位置 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- | --- |
| `op` | Body | string | 是 | 固定 `join` |
| `session.sessionId` | Body | string | 是 | 与 prepare 同一会话 |
| `params.opaque.roomId` | Body | string | 是 | 微信已有房间；无 roomId 不得假装进房 |

**请求示例**

```http
POST https://driver.example.com/v1/telephony/ops
Authorization: Bearer <linx-to-driver-jwt>
Idempotency-Key: op-join-sess_c3d4
X-Linx-Api-Version: linx.driver.telephony/v1
Content-Type: application/json

{
  "apiVersion": "linx.driver.telephony/v1",
  "requestId": "req_210",
  "op": "join",
  "device": {
    "handle": "<encrypted-handle>",
    "bindingId": "bind_01"
  },
  "session": {
    "sessionId": "sess_c3d4",
    "direction": "in"
  },
  "params": {
    "opaque": {
      "roomId": "room_wx_9f3c"
    }
  }
}
```

**成功响应（HTTP 200）**

```json
{
  "accepted": true,
  "driverState": "joining"
}
```

随后驱动在可通话时 `report(state=active)`（§7.3）。

**常见错误码**

| HTTP | 业务错误码 | 触发条件 | 调用方（linx）如何处理 |
| --- | --- | --- | --- |
| `400` | `INVALID_ARGUMENT` | 无 `roomId` / session 不匹配 | 会话失败；release；通知小程序 |
| `409` | `SESSION_STATE_INVALID` | 未 prepare 或已结束 | 忽略或走收口 |
| `502` | `JOIN_FAILED` | SDK join 失败 | 对上/会话失败；release；放麦 |

---

#### 7.2.4 拒接 `op=reject`（方向 B）

`POST {opsUrl}`，Body.`op` = `reject`

硬件拒接或 linx 判定拒接时，通知驱动 **不要 join**。通常与 **`op=release`** 配合释放 prepare 实例。

**请求参数（在公共信封之上）**

| 参数 | 位置 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- | --- |
| `op` | Body | string | 是 | 固定 `reject` |
| `session.sessionId` | Body | string | 是 | 振铃中会话 |
| `params.reason` | Body | string | 否 | 拒接原因，供日志 |

**请求示例**

```http
POST https://driver.example.com/v1/telephony/ops
Authorization: Bearer <linx-to-driver-jwt>
Idempotency-Key: op-reject-sess_c3d4
X-Linx-Api-Version: linx.driver.telephony/v1
Content-Type: application/json

{
  "apiVersion": "linx.driver.telephony/v1",
  "requestId": "req_220",
  "op": "reject",
  "device": {
    "handle": "<encrypted-handle>",
    "bindingId": "bind_01"
  },
  "session": {
    "sessionId": "sess_c3d4",
    "direction": "in"
  },
  "params": {
    "reason": "user_reject"
  }
}
```

**成功响应（HTTP 200）**

```json
{
  "accepted": true,
  "driverState": "idle"
}
```

**常见错误码**

| HTTP | 业务错误码 | 触发条件 | 调用方（linx）如何处理 |
| --- | --- | --- | --- |
| `409` | `SESSION_STATE_INVALID` | 已非振铃 | 改走 hangup/release 或忽略（幂等） |

linx 仍须 **通知小程序**，由**小程序**结束微信房（关房口径见文首）。

---

#### 7.2.5 挂断 `op=hangup`（方向 A/B）

`POST {opsUrl}`，Body.`op` = `hangup`

结束**本通**通话信令/SDK 通话。对应系统侧 `calls:hangup`。**幂等**：会话已结束可仍返回成功。  
与 `release` **不同**：hangup = 挂断通话；release = 方向 B 释放 prepare 拉起的非常驻实例（可在 hangup 之后再调）。

**请求参数（在公共信封之上）**

| 参数 | 位置 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- | --- |
| `op` | Body | string | 是 | 固定 `hangup` |
| `session.sessionId` | Body | string | 是 | 目标会话 |
| `params.reason` | Body | string | 否 | 挂断原因 |

**请求示例**

```http
POST https://driver.example.com/v1/telephony/ops
Authorization: Bearer <linx-to-driver-jwt>
Idempotency-Key: op-hangup-sess_a1b2
X-Linx-Api-Version: linx.driver.telephony/v1
Content-Type: application/json

{
  "apiVersion": "linx.driver.telephony/v1",
  "requestId": "req_300",
  "op": "hangup",
  "device": {
    "handle": "<encrypted-handle>",
    "bindingId": "bind_01"
  },
  "session": {
    "sessionId": "sess_a1b2"
  },
  "params": {
    "reason": "local_hangup"
  }
}
```

**成功响应（HTTP 200）**

```json
{
  "accepted": true,
  "driverState": "ending"
}
```

**常见错误码**

| HTTP | 业务错误码 | 触发条件 | 调用方（linx）如何处理 |
| --- | --- | --- | --- |
| `404` | `SESSION_NOT_FOUND` | 驱动侧无此会话 | 可视为已结束（幂等） |

---

#### 7.2.6 释放 SDK 实例 `op=release`（方向 B）

`POST {opsUrl}`，Body.`op` = `release`

> 历史文档或实现中的 `teardown` 与本 op **同义**；新接口与正文统一用 **`release`**。

方向 B **失败或结束**时释放 prepare 拉起的 Linux SDK 与 `roomId` 缓存。**不**替小程序调用微信关房 API。实现上若仍在通话中，可先内置 hangup 再拆实例（须幂等）。

**请求参数（在公共信封之上）**

| 参数 | 位置 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- | --- |
| `op` | Body | string | 是 | 固定 `release` |
| `session.sessionId` | Body | string | 是 | 目标会话 |

**请求示例**

```http
POST https://driver.example.com/v1/telephony/ops
Authorization: Bearer <linx-to-driver-jwt>
Idempotency-Key: op-release-sess_c3d4
X-Linx-Api-Version: linx.driver.telephony/v1
Content-Type: application/json

{
  "apiVersion": "linx.driver.telephony/v1",
  "requestId": "req_310",
  "op": "release",
  "device": {
    "handle": "<encrypted-handle>",
    "bindingId": "bind_01"
  },
  "session": {
    "sessionId": "sess_c3d4"
  }
}
```

**成功响应（HTTP 200）**

```json
{
  "accepted": true,
  "driverState": "idle"
}
```

**常见错误码**

| HTTP | 业务错误码 | 触发条件 | 调用方（linx）如何处理 |
| --- | --- | --- | --- |
| `404` | `SESSION_NOT_FOUND` | 已释放 | 视为成功（幂等） |

---

#### 7.2.7 可选 `op=probe`（运维/入驻）

`POST {opsUrl}`，Body.`op` = `probe`（及 `health` / `remove` 等，见技术方案）

用于入驻或运维探活、可选上报音频能力。**不是**每次 `calls:dial` / `calls:incoming` 前的必调步骤；主路径失败直接看业务错误即可。

**请求参数（在公共信封之上）**

| 参数 | 位置 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- | --- |
| `op` | Body | string | 是 | `probe` 等 |
| `device.*` | Body | object | 条件 | 按入驻契约 |

**成功响应（HTTP 200）示例**

```json
{
  "accepted": true,
  "driverState": "ready",
  "capabilities": {
    "codec": "pcm_s16le",
    "rate": 16000,
    "channels": 1
  }
}
```

字段以技术方案 / 驱动音频说明为准；无能力块时至少返回 ready/不可用原因。

---

### 7.3 `report`（驱动 → linx）

`POST /v1/drivers/telephony/report`

驱动在状态变化时调用；**`active` 是开 MediaHub 的信号源**。

**请求参数**

| 参数 | 位置 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- | --- |
| `apiVersion` | Body | string | 是 | `linx.driver.telephony/v1` |
| `requestId` | Body | string | 是 | 请求 ID |
| `bindingId` | Body | string | 是 | 绑定 ID |
| `deviceHandle` | Body | string | 是 | 设备句柄 |
| `sessionId` | Body | string | 是 | linx 会话 ID |
| `event` | Body | string | 是 | `state` 或 `error` |
| `state` | Body | string | 是 | `ready` / `ringing_out` / `ringing_in` / `active` / `ending` / `failed` / `idle` |
| `reasonCode` | Body | number | 否 | 对齐技术方案错误码 |
| `reasonMessage` | Body | string | 否 | 可日志，勿含 secret |

**请求示例**

```http
POST /v1/drivers/telephony/report
Authorization: Bearer <driver-token>
Content-Type: application/json

{
  "apiVersion": "linx.driver.telephony/v1",
  "requestId": "req_200",
  "bindingId": "bind_01",
  "deviceHandle": "<encrypted-handle>",
  "sessionId": "sess_a1b2",
  "event": "state",
  "state": "active"
}
```

**成功响应（HTTP 200）**

```json
{
  "ok": true,
  "media": {
    "transport": "websocket_binary",
    "url": "wss://media.example.com/v1/media/sessions/sess_a1b2",
    "token": "<media-token>",
    "format": {
      "codec": "pcm_s16le",
      "rate": 16000,
      "channels": 1,
      "ptimeMs": 20
    }
  }
}
```

`media` 仅在进入可传声时出现（也可随后回调下发）。

| `state` | linx |
| --- | --- |
| `active` | 开 MediaHub，可下发 `media` |
| `ending` / `failed` / `idle` | 关媒体并收口 |

---

### 7.4 MediaHub（摘要）

| 项 | 约定 |
| --- | --- |
| 建连 | 驱动在 ACTIVE 后 **≤3s** **主动**连 `media.url` |
| 鉴权 | `Authorization: Bearer <mediaToken>` |
| 帧 | 裸 PCM **640 字节** = 20ms × 16kHz × mono × s16le |
| 方向 | 同一条 WSS 全双工 |

心跳、重连、HAL、缓冲等：****驱动音频说明****；契约：技术方案 §6.3。门控步骤：本文 **§4**。

---

### 7.5 设备协议事件（硬件 ↔ linx）

| 方向 | 名称 | 含义 |
| --- | --- | --- |
| 硬件→linx | `dial` / `accept` / `reject` / `hangup` | 转入对应系统 API |
| linx→硬件 | `incoming_ring` / `call_active` / `call_ended` | 振铃 / 接通 / 结束 |

正式枚举冻结前以技术方案暂定集为准（开放问题 L8）。

---

## 8. 平台就绪与联调前提

本节是 **binding / grant / 网络等平台侧条件**，不是「每次建立通话前必须先调一次 `op=probe`」。  
主路径：**直接** `calls:dial` / `calls:incoming`（及对应 `op=dial` / `op=prepare`…）；**失败则按错误码/原因提示**，不必先包一层预检 RPC。  
完整入驻流程见技术方案 §7.1 / §7.2；`probe`/`health` 仅作**可选**运维探活。

| 项 | 要求 |
| --- | --- |
| 驱动入驻与 binding | 设备已 binding；**`opsUrl` 在需要时可达**；鉴权注册完成；**不要求** Linux VoIP SDK 常驻 |
| 方向 A 运行时 | 直接 `op=dial`；SDK 由 dial 路径拉起或短时复用；失败看错误 |
| 方向 B 运行时 | **非常驻**：`incoming` 鉴权通过后 `op=prepare`；失败/结束 `op=release` |
| 关系授权 | 小程序绑定后写回 grant（`can_call_out` / `can_call_in`） |
| 硬件链路 | 能上送 dial/accept/reject/hangup，能收 incoming_ring/call_active/call_ended |
| 网络与媒体 | linx↔ops、驱动↔report/微信、MediaHub WSS 可达；PCM 约定一致 |
| 安全 | AppSecret 仅驱动侧；roomId/opaque 短 TTL |

### 最小联调检查单

- [ ] 写 grant、完成 binding 后，直接 A：`calls:dial` → `op=dial` → `report(active)` → MediaHub（失败按错误提示，**不**先强制 `op=probe`）  
- [ ] client_credentials 换票后能 `report`（若联调 report）  
- [ ] B：`callDevice` → `calls:incoming` → 振铃 → `calls:accept` / `op=join` → SDK join → `report(active)`  
- [ ] `hangup` 幂等；B 失败路径 `release`；失败必放麦  
- [ ] （可选）运维需要时再对 `opsUrl` 做 health/`op=probe`，**不**纳入每次通话必经步骤  


---

## 9. 硬规则汇总

> 编号清单；解释性展开见 §0～§5。改语义只改本节与技术方案，勿在 UserStory/音频文另维护副本。

**共通**

1. **进房/退房都经 linx**；硬件、小程序都不直调驱动 ops。  
2. **`calls:dial` / `calls:incoming` / `op=prepare` / `join` 成功 ≠ 已出声**；出声看 **`report(active)` + MediaHub**。  
3. **Linux VoIP SDK 在三方驱动进程**，不是再启一套 linx-os。  
4. **roomId 只由微信创建**；linx 只存传；`sessionId` ≠ `roomId`。  
5. 媒体路径：**硬件 ⇄ linx.MediaHub ⇄ 驱动 ⇄ 微信 ⇄ 手机**（A/B 在 active 后相同）。  
6. **失败必收口：** 放麦、关 MediaHub；B 对驱动 release；鉴权/入站失败时 **通知小程序**，由**小程序**结束已创建的微信房（linx 不直调微信关房）。  
7. **音频仅 ACTIVE 后**按 §4。

**方向 A**

8. 进通话 = SDK **`call(openid)`**；禁止改成先 callDevice 再 join。

**方向 B（先 callDevice）**

9. 先 **`callDevice` 得 roomId**，再 **一次 `calls:incoming`**（鉴权 + prepare + 振铃）；**不**强制 prepare 在 callDevice 前。  
10. Linux SDK **非常驻**：prepare 拉起；失败/结束 **release**。  
11. **prepare 可缓存 roomId，禁止 prepare 时 join**；**先硬件后 join**。  
12. 小程序负责 **建房 + 一次投递 roomId + 授权绑定**；传声不走 WebView 直连硬件。

---

*本文为流程导读（**v1.2.0**）。完整字段级契约与状态机以技术方案为准。方向 B **先 callDevice**：先 callDevice → 一次 `calls:incoming`（鉴权+prepare，缓存 roomId 不 join）→ 先硬件后 join；失败 release。Linux SDK 非常驻。*
