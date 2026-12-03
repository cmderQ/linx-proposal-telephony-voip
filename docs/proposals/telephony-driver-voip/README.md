# 硬件 · Linx-os · 三方驱动 链接微信语音通话技术方案

| 项 | 内容 |
| --- | --- |
| 文档性质 | 技术架构方案（驱动模式）· **精简图示版** |
| 适用场景 | 灵矽硬件 ↔ 微信用户 1v1 实时语音（可扩展视频） |
| 核心模式 | **Telephony 驱动模式**（linx 不提供微信 SDK） |
| 配图目录 | [./diagrams/export/](./diagrams/export/)（**正文已嵌 PNG，图示以 PNG 为准**）；`.drawio` 仅供编辑，**01/04/05 等若与 PNG 不一致以 PNG 为准** |
| 完整备份 | `硬件-Linx-OS-三方驱动-微信语音通话技术方案.full-backup.md`（精简前全文） |
| 参照 | [linx-box#20](https://github.com/qbox/linx-box/issues/20)、微信硬件 VoIP 官方文档 |
| 版本 | **v1.2.4**（再删 §16 交付物 / §17 总结；文末止于 ADR） |
| 日期 | 2026-12-03 |

**配套文档（运行时以流程说明为准，PCM 以驱动音频为准）**

| 文档 | 版本（对齐时） | 职责 |
| --- | --- | --- |
| **流程说明** | **v1.2.0** | 主路径时序、异常、联调接口卡、硬规则 |
| **驱动音频说明** | **v1.0.11** | Media Bridge / PCM / MediaHub 帧 |
| **UserStory** | **v1.2.0** | 场景与分工故事（非字段 ABI） |
| 完整备份 | `硬件-Linx-OS-三方驱动-微信语音通话技术方案.full-backup.md` | 精简前全文 |

**阅读建议**

| 角色 | 建议阅读 |
| --- | --- |
| 架构评审 | **§0 开放问题**、§1～§5、§15 ADR、图 01/02/03/13 |
| 实现 linx | §6～§10、图 08～12；联调细节见流程说明 §7 |
| 实现三方驱动 | §6、§7.3/§7.4、§10、图 04/05/14；流程说明 **§3 / §4**；驱动音频说明 |
| 运维/合规 | §11～§15 |

**术语与口径（与流程说明一致，v1.2.2）**

| 项 | 约定 |
| --- | --- |
| 系统 API | 写作 **`calls:dial`** / **`calls:incoming`**（`:` = HTTP `:action`）；正文避免再写 `calls.dial` 点号形式 |
| 驱动命令 | **`op=dial|prepare|join|hangup|release|probe…`**；B 进房用 **`join`**（旧称 op=join，已废弃）；结束释放 SDK 用 **`release`**（旧称 teardown） |
| 对外 JSON | **camelCase**（`sessionId`、`mediaToken`、`opsUrl`、`bindingId`）；文中若出现 snake_case 视为同义 |
| 方向 B | 称 **先 callDevice**（不再用「方案甲」作主名称） |
| 进微信方式 | A：`call(openid)`；B：`join(roomId)`（可称官方两种进房方式，勿与「方向 A」混淆） |
| 关房 | 微信房由**小程序**结束；linx **通知/返回错误**；驱动 `release` **只**释放本机 SDK，不直调微信关房 |

---


## 0. 开放问题（P0 跟踪）

> 下列三项**未闭合前**，不建议按「可商用」排期；架构开发可并行，但选型与验收需以结论为准。

| ID | 问题 | 影响 | 当前态度（可修订） | 跟踪 |
| --- | --- | --- | --- | --- |
| **L1** | 云上 Linux 跑微信设备 VoIP SDK、音频经 linx/驱动代理，**微信是否认可** | 驱动实现形态、寄样/过审、是否改云对云 | **暂定**：P2 先按「三方 Linux 运行时 + 官方 Linux/云侧 SDK 能力」联调；**并行**书面确认微信；不通过则 **Plan B = 官方云对云 Server SDK**（只换驱动内部） | 三方主导；结论写入 ADR |
| **L4** | 端到端口对口时延 **SLO 未标定** | 部署同区、是否边缘 MediaHub、体验是否可接受 | **暂定红线（待测修订）**：控制面 dial 受理 < 2s 可感知；接听后双侧有声力争 < 1.5s（不含用户反应）；口对口分段计量后定稿 | linx + 三方联测 |
| **L8** | **设备协议通话 UX 事件**未成枚举合同 | 固件与 linx 无法并行实现 | **暂定**：先实现文中示例事件（`incoming_ring` / `call_active` / `call_ended` + accept/reject/hangup/dial）；正式枚举另文，冻结前允许小版本加字段 | linx + 硬件 |
| **附件** | `Linux-VoIP运行时部署` / 字段级 ABI / DDL 仍待补 | 双团队联调与容量规划 | 正文只保留架构摘要；专篇待补，P1 另文 | 见文首配套文档 / 待补专篇 |

**默认实现假设（可撤销，见 §15）：** 三方驱动进程内集成微信 VoIP 能力（Linux 运行时，细节见待补专篇）；linx **不**内置微信 SDK；媒体 **经** linx MediaHub。**方向 B：** Linux SDK **默认非常驻**，在 `calls:incoming(roomId)` 鉴权通过后 `op=prepare`，结束/失败 `op=release`（流程说明 §3 · 先 callDevice）。

**房间 / roomId 全局不变量（双向通话均适用）：**

| 概念 | 谁创建 | 谁保存/传递 | 谁使用 |
| --- | --- | --- | --- |
| **微信通话房间 / `roomId`（及微信侧等价房间标识）** | **仅微信侧**（如小程序 `callDevice` 返回，或驱动内 SDK `call` 流程中由微信分配） | linx **只原样保存于 opaque / 会话上下文并下发驱动**，**不生成、不改写** | 驱动内微信 SDK `join` 等 |
| **linx `call_session` / `sessionId`** | **linx-os** | linx | 编排、占麦、MediaHub、对账 |

- **无论方向 A（硬件主叫）还是方向 B（小程序主叫），linx-os 都不创建微信房间。**  
- linx 的 `sessionId` 与微信 `roomId` **不是同一标识**，禁止混用或把 `sessionId` 当成 `roomId` 传给微信 SDK。

### 通话模型：两种进房方式 · 已确认

> 硬件侧 SDK **`call(openid)`** 与小程序建房后设备侧 **`join(roomId)`** 两种官方进房方式并存；**不**采用「双向强制业务 roomId 主路径」。勿与「方向 A（硬件主叫）」一词混淆。

| 通话方向 | 设备侧如何进入微信通话 | roomId |
| --- | --- | --- |
| **方向 A：硬件 → 用户** | linx `calls:dial` → `op=dial` → 驱动内微信 SDK **`call(openid)`** | 主路径**不必须**；若 SDK 提供房间/通话标识，仅可由驱动在 **`report` opaque** 中**原样存证**（可选） |
| **方向 B：用户 → 硬件** | **`callDevice`→roomId → 一次 `incoming(roomId)`（鉴权+prepare 缓存 roomId）→先硬件→`join` / 失败 `release`** | **必须**；SDK **非常驻**；prepare 不在 callDevice 前强制 |

- **进通话方式分叉：** A 用 **call(openid)**；B 用 **join(roomId)**；**不要**把 A 改成先 callDevice 再 join。  
- **方向 B · 先 callDevice（信令，权威见流程说明 §3）：** 先 **`callDevice`→roomId**（不依赖 SDK 已启动）→ **一次** `calls:incoming(roomId)`（鉴权+**prepare** 可缓存 roomId、**禁止 join**）→ **先呼硬件** → 通：`accept`→`join`；不通：`release` 并**通知小程序**，由**小程序**结束微信房。  
- **接通门闩（A/B 相同）：** 仅驱动 **`report(state=active)`** 后 linx **MediaHub.open**；**prepare / join 本身不开媒体**（驱动音频说明 §1.0/§1.1）。  
- **roomId：** B **必须**经一次 `incoming` 交给 linx；A 可选 `report.opaque` 存证——**禁止 linx 生成 roomId**。媒体键 **不使用** roomId（只用 `sessionId`+`mediaToken`）。

---

## 1. 背景与目标

### 1.1 业务目标

1. **硬件 → 微信**：设备发起 VoIP，手机强提醒，进官方插件通话。  
2. **微信 → 硬件**：小程序呼叫设备，设备振铃可接听。  
3. **关系在 linx**：联系人与呼入/呼出授权以 linx-os 为权威源。  
4. **通道可替换**：微信实现仅在三方驱动内，便于直连 / 云对云等演进。

### 1.2 架构目标与非目标

| 要做 | 不做 |
| --- | --- |
| linx = 调度、ACL、会话、占麦 | linx 内置/下发微信 VoIP SDK |
| 三方 = telephony 驱动 + 微信 SDK/小程序 | 同步微信 App 原生好友列表 |
| 硬件只连 linx | 承诺「云上 Linux 设备 SDK 代理」已被微信认可（见 L1） |
| 控制面与数据面分离；媒体仍经 linx MediaHub | 多方会议 / PSTN |

### 1.3 角色隐喻

![四角色：硬件对讲机 · linx 总机 · 三方接线员 · 微信电话网](./diagrams/03-角色隐喻.png)

<p align="center"><sub>四角色：硬件对讲机 · linx 总机 · 三方接线员 · 微信电话网</sub></p>

> 可编辑源文件：[`diagrams/03-角色隐喻.drawio`](./diagrams/03-角色隐喻.drawio)

| 角色 | 隐喻 | 一句话 |
| --- | --- | --- |
| linx-os | 老板 + 总机 | 下命令、管麦、管通讯录、选接线员 |
| 三方驱动 | 外包接线员 | 真正拨微信、桥 PCM |
| 硬件 | 对讲机 | 只和总机说话 |
| 微信 | 对端电话网 | 强提醒、插件、媒体 |

---

## 2. 模式选型

| 模式 | 本方案 |
| --- | --- |
| **驱动模式** | **主选型**：telephony class ABI + 设备 binding |
| 插件模式 | 可选「安装/版本」外衣，**不另搞第二套通话协议** |
| SDK 模式 | **不对上**；微信官方 SDK **仅允许在三方驱动进程内** |

**取舍：** 平台中立、可替换、占麦归 OS；代价是接入路径更长、媒体可能多一跳。

---

## 3. 总体架构

### 3.1 逻辑架构

![逻辑架构：calls → linx 四件套 → 硬件；ops/media → 三方驱动 → 微信](./diagrams/01-总体逻辑架构.png)

<p align="center"><sub>逻辑架构：calls → linx 四件套 → 硬件；ops/media → 三方驱动 → 微信</sub></p>

> 可编辑源文件：[`diagrams/01-总体逻辑架构.drawio`](./diagrams/01-总体逻辑架构.drawio)

要点：

- 用户/LLM 只调 **`calls:*`**，不调微信 API。  
- linx 内：Relation、CallSession、AudioLock/MediaHub、Driver Framework。  
- 三方：`wechat_voip` 实现 ops + 媒体桥 +（内部）微信 SDK。  
- 测试：官方 **loopback** 驱动。  

**连线读法（避免误解）：**

| 直连（实线） | 不直连 |
| --- | --- |
| 硬件 ↔ linx 设备连接层（设备协议） | 硬件 ↔ 三方驱动 |
| linx ↔ 三方（ops/report + MediaHub PCM） | 硬件 ↔ 微信 |
| 三方 ↔ 微信（SDK/API） | 小程序直推 PCM 到硬件 |

端到端通话是 **多跳拼接**（硬件 ⇄ linx.MediaHub ⇄ 驱动 ⇄ 微信 ⇄ 手机），图中画第三方是为了交代「接线员」位置，**不是**硬件旁路连驱动。

### 3.2 信任边界

| 边界 | 允许 | 禁止 |
| --- | --- | --- |
| 硬件 ↔ linx | 音视频帧、按键、通话 UX 事件 | OpenID、ticket、roomId 语义 |
| linx ↔ 驱动 | ops、session、PCM、device_handle、driver_ref | AppSecret；硬件直连地址 |
| 驱动 ↔ 微信 | 微信 API/SDK | 伪造 grant |
| 小程序 | 绑定授权、callDevice → 经后端 **incoming**；结束事件可回小程序 | 直推 PCM 到设备；直调驱动 ops；硬件直调 join |

### 3.3 部署参考

![边缘 MediaHub · 中心控制面 · 三方 VPC · 微信 · 硬件](./diagrams/13-部署参考.png)

<p align="center"><sub>边缘 MediaHub · 中心控制面 · 三方 VPC · 微信 · 硬件</sub></p>

> 可编辑源文件：[`diagrams/13-部署参考.drawio`](./diagrams/13-部署参考.drawio)

建议：驱动 Linux 与 MediaHub **同区域**，降低口对口时延。

---

## 4. 控制面与数据面

![控制面 vs 数据面；控制面开关媒体](./diagrams/02-控制面与数据面.png)

<p align="center"><sub>控制面 vs 数据面；控制面开关媒体</sub></p>

> 可编辑源文件：[`diagrams/02-控制面与数据面.drawio`](./diagrams/02-控制面与数据面.drawio)

| | **控制面** | **数据面（媒体）** |
| --- | --- | --- |
| 内容 | 命令、状态、ACL、鉴权、会话 | 实时 PCM |
| 通道 | HTTPS + JWT，JSON ops/report | WSS/QUIC + 二进制帧 |
| 要求 | 可靠、可审计 | 低时延、可丢包 |

**协作顺序：** 受理 → `report(active)` → **开媒体** → 通话 → hangup → **关媒体 + 放麦**。

| 误解 | 正确 |
| --- | --- |
| 控制面 = 硬件与小程序拉直连 | 建立的是 **经 linx/驱动的微信 VoIP 会话** |
| 数据面 = 硬件↔小程序且不经 linx | 本方案：**硬件 ↔ linx MediaHub ↔ 驱动 ↔ 微信媒体 ↔ 手机** |
| 小程序是 PCM 对端 | 小程序主要是 UI/呼叫入口；听筒麦走微信客户端媒体 |

---

## 5. 分层职责（一表）

| | 硬件 | linx-os | 三方驱动 | 微信 |
| --- | --- | --- | --- | --- |
| 职责 | 采播、按键、振铃指示 | grant、session、占麦、ops 调度、MediaHub、calls/relations | 实现 ABI；B：`prepare`/`join`/`release`；A：`call`；小程序、写回关系；Media Bridge | 授权、强提醒、插件、媒体、审核计费 |
| 不职责 | 微信 SDK | `wx_voip_*`、默认不管 AppSecret | 当 ACL 权威源、旁路占设备 | — |

**设备协议需支持的通话 UX（UX = User Experience，用户体验）**

| 方向 | 示例 |
| --- | --- |
| linx → 设备 | `incoming_ring` / `call_active` / `call_ended` |
| 设备 → linx | `accept` / `reject` / `hangup` / `dial` |
| 模式 | 进入/退出通话模式（避免与助手抢麦抢播） |

---

## 6. Telephony Class ABI 与调度

> **ABI 语义权威章。** 实现导航（谁调谁、HTTP 清单、表读写）见 [§10](#10-linx-os--三方驱动交互接口--表--时序)。  
> **`calls:dial` 调度伪代码仅在 §10.4 维护一份**，本章不重复；图 12 服务于 §10.4。

**版本：** `linx.driver.telephony/v1`

```text
calls:* → Session+Grant+AudioLock → binding.opsUrl → op=…
       → report 回收状态 → ACTIVE 后 Media ABI
```

![接口六层：对上 API · 内部策略 · OpsClient · 驱动回调 · MediaHub · 管理面](./diagrams/10-接口分层.png)

<p align="center"><sub>接口六层：对上 API · 内部策略 · OpsClient · 驱动回调 · MediaHub · 管理面</sub></p>

> 可编辑源文件：[`diagrams/10-接口分层.drawio`](./diagrams/10-接口分层.drawio)

### 6.1 系统 API（linx 对上）

| Method | 作用 |
| --- | --- |
| `calls:list_contacts` | 列可呼联系人 |
| `calls:dial` | 主叫（同步=已受理，≠已接通） |
| `calls:accept` / `reject` | 来电处理 |
| `calls:hangup` | 挂断 |
| `calls:status` | 当前会话 |
| `calls:incoming` | **方向 B 主路径一次请求**：投递微信已创建 **roomId**；内含鉴权、存 opaque、触发 **`op=prepare`**、振铃（见 §7.4 / 流程 §3） |
| `calls:precheck` / `create_intent` | **可选**轻量预鉴权（**不** prepare、**不**替代 incoming；见流程 §3.0） |

### 6.2 驱动 Ops（linx → 三方 `opsUrl`）

`POST {opsUrl}` + JWT + `Idempotency-Key`；信封含 `op`、`device.handle`、`bindingId`、`session`、`params`、`callback`。

| op | 何时 | 三方 |
| --- | --- | --- |
| `probe` / `remove` | 上线探活/解绑 | 轻量检查或销毁绑定资源（**≠** B 默认常驻 VoIP SDK） |
| `prepare` | B：`incoming` 鉴权通过后 | **按需**拉起 Linux VoIP SDK；可**缓存 roomId**；**禁止 join**；不开 MediaHub |
| `release` | B：失败/拒接/挂断后 | **释放** SDK 进程/实例（非常驻） |
| `dial` | A：主叫受理后 | 微信 SDK **call(openid)**；**异步**至 active/failed |
| `offer` | 可选（非主路径；流程说明主路径不依赖） | 缓存 opaque |
| `join` | B：系统 `calls:accept` 之后 | SDK **join(roomId)**；成功后 **report(active)**（≠ 用户按键；接听在设备协议/`calls:accept`） |
| `reject` / `hangup` | 拒接/挂断/掉线 | SDK hangup（幂等）；方向 B 常继 **`release`**；微信房由**小程序**收口 |
| `sync_relation` | grant 变更 | 刷新缓存 |
| `get_state` / `health` | 对账/探活 | 状态 |

**report 状态（必须映射）：** `ringing_out` · `ringing_in` · `active` · `ending` · `failed` · `idle`（及 binding 级 `ready`）

### 6.3 Media ABI 与音频层分层要求

**总路径（仅 `call_session=ACTIVE` 之后）：**

```text
硬件采播 ⇄ linx 设备音频口 ⇄ linx MediaHub ⇄ 驱动 Media Bridge ⇄ 微信 VoIP SDK 媒体 ⇄ 手机
```

**公共约定（linx ↔ 驱动）：**

| 项 | 要求 |
| --- | --- |
| 格式（默认） | `pcm_s16le`，16 kHz，mono，帧长 20 ms（可 probe 协商，双方一致） |
| 传输 | 与 ops **分离**的实时通道（如 WSS binary / QUIC） |
| 鉴权 | **session 级短时 `mediaToken`**，挂断/失败立即作废 |
| 门控 | **仅 ACTIVE** 收发；ringing / prepare / 仅 join 未 active **不传**通话 PCM |
| 与信令 | **prepare / join 不开 MediaHub**；A/B 均 **`report(active)` 后**才开（流程说明 §4、驱动音频 §1.0） |
| 禁止 | 控制面 JSON/`op` 传 PCM；硬件直连驱动媒体；用 roomId 当媒体键；小程序 WebView 当 PCM 对端 |

#### 6.3.1 MediaHub 最小 ABI 草案（P0 定稿）

| 项 | 定稿 |
| --- | --- |
| 发起方 | **驱动 → linx** WSS（驱动主动连） |
| 时机 | `report(active)` 成功并进入 `ACTIVE` 后下发 `MediaEndpoint`；驱动 ≤3s 握手 |
| URL | `wss://{host}/v1/media/sessions/{sessionId}` |
| 鉴权 | `Authorization: Bearer {mediaToken}`；token 随挂断/失败作废 |
| 载荷 | **定长 640B** 裸 `pcm_s16le` / 16kHz / mono / 20ms；全双工单连接 |
| 上行 | 驱动 send = 硬件麦方向 |
| 下行 | 驱动 recv = 硬件听筒方向 |
| 静音 | 按 20ms 发全 0 帧，禁止长期停发 |
| 非 ACTIVE | 拒绝握手；ENDING 后丢帧 |
| 建连超时 | ACTIVE 后 10s 无 WSS → 可媒体失败收口 |
| 扩展帧头 | 默认 **无**；seq/ts 仅协商后启用 |
| 设备口格式不一致 | **linx 内转**，不改驱动侧 ABI |

```ts
type MediaEndpoint = {
  transport: "websocket_binary";
  url: string;
  token: string;
  expires_at?: number;
  format: { codec: "pcm_s16le"; rate: 16000; channels: 1; ptime_ms: 20 };
};
```

完整表与错误码行为见流程说明 **§8.3.2a**、驱动音频说明 **§2A**。

#### 各层分别要什么

| 层 | 要什么（能力/约束） | 不要什么 |
| --- | --- | --- |
| **① 硬件** | 稳定采集/播放；按 MediaHub/设备协议约定的采样率与帧节奏供数、取数；通话模式（与助手抢麦互斥由 linx 通知） | 不直连驱动/微信；不在本层解析 roomId；不自行 join |
| **② linx 设备音频口** | 把设备协议音频与内部 PCM 管线对接；按 session 绑定设备 | 不把音频旁路给业务 HTTP |
| **③ linx AudioLock** | ACTIVE 前占麦决策；通话期独占（或文档约定的混音策略）；失败/挂断必释放 | 不代替 MediaHub 传流 |
| **④ linx MediaHub** | 按 `sessionId` 建连；校验 mediaToken；上下行转发/有界抖动缓冲；断流与统计（可选） | 不实现微信编解码；不生成 roomId |
| **⑤ 三方驱动 Media Bridge** | 连 MediaHub；PCM ↔ 微信 Linux VoIP SDK 媒体 API；时钟/重采样若 SDK 要求与 16k 不一致则在本层做 | 不要求硬件直连；不经 ops JSON 拉流 |
| **⑥ 微信 VoIP SDK（驱动进程内）** | 按官方 SDK 完成 call/join 后的媒体收发、网络传输 | 业务伪造房间 |
| **⑦ 微信云媒体 ↔ 手机** | 官方媒体面到听筒/麦克风 | linx 不可见、不替代 |

**开关时序：** 信令进房（A=`call` / B=`join`）→ 驱动 **`report(active)`** → 下发 MediaEndpoint → 驱动连 MediaHub → 双向 PCM；`hangup`/failed/`release` → **先停 MediaHub** 再 hangup、B 再 release、放麦。

**逐步流程与配图：** 流程说明 **§4**、驱动音频 **§1.1**、图 [`diagrams/export/14-流程-active后媒体建连.png`](./diagrams/export/14-流程-active后媒体建连.png)（源 `diagrams/14-流程-active后媒体建连.drawio`）。

**与信令层关系：** roomId、call/join、accept 均在**信令层**；音频层只认 `sessionId` + token + PCM。

### 6.4 错误码子集（驱动 code / reason）

| code | 含义 |
| --- | --- |
| 0 | 成功 |
| 1000–1002 | 参数/未知会话/幂等 |
| 1100–1102 | 未 ready / SDK init / ticket |
| 1200–1203 | 未接/忙/授权失效/配额 |
| 1300 / 1400 / 1500 / 1600 | join / 媒体 / 内部 / 超时 |

---

## 7. 端到端流程

> **§7.3 / §7.4 配图为 UML 风格时序图**（参与者生命线 + 横向消息），不是「按顺序列接口的步骤清单」。  
> 步骤清单式说明仅作读图辅助要点。

### 7.1 入驻与 probe

![入驻 → 审核 → binding → probe → ready](./diagrams/06-流程-入驻与probe.png)

<p align="center"><sub>入驻 → 审核 → binding → probe → ready</sub></p>

> 可编辑源文件：[`diagrams/06-流程-入驻与probe.drawio`](./diagrams/06-流程-入驻与probe.drawio)

三方登记 `opsUrl` → linx 发凭证 → 设备 binding → 上线可做轻量探活。**方向 B 默认不在此常驻微信 Linux VoIP SDK**；通话级用 `prepare`/`release`（见 §7.4）。

### 7.2 关系写回

![小程序授权 → 三方写 linx grant → ACL 生效](./diagrams/07-流程-关系写回.png)

<p align="center"><sub>小程序授权 → 三方写 linx grant → ACL 生效</sub></p>

> 可编辑源文件：[`diagrams/07-流程-关系写回.drawio`](./diagrams/07-流程-关系写回.drawio)

绑定/授权在三方完成微信侧后，**必须** `relations` 写回 linx；产品上的「好友」= 可通话联系人（OpenID+授权），非微信原生通讯录。

### 7.3 硬件主叫

**时序图（UML：生命线 + 消息）**

![时序图：硬件主叫微信](./diagrams/04-时序-硬件主叫.png)

<p align="center"><sub>图 04 · 硬件主叫微信（时序图）</sub></p>

> 源文件备档：[`diagrams/04-时序-硬件主叫.drawio`](./diagrams/04-时序-硬件主叫.drawio)（以 PNG 为准）

**参与者：** 用户/硬件 → linx-os → 三方驱动 → 微信云 → 用户手机  

**读图要点：**

| 阶段 | 消息含义 |
| --- | --- |
| 控制面 | ①～⑪：设备意图 → linx 建 session → `op=dial` → 微信 call → 接听 → `report(active)` → 开 MediaHub |
| 数据面 | ⑫a～d：PCM 分跳（硬件⇄linx⇄驱动⇄微信⇄手机），**无硬件→驱动直连** |
| 收口 | ⑬～⑰：hangup 级联并放麦 |

- `op=dial` 的 **accepted ≠ 用户已接听**；以 **`report(active)`** 为接通与开媒体条件。  
- 同步返回只表示 OS/驱动**受理**；振铃与接通在后续异步消息中。  
- **进通话（硬件主叫 · call 路径）：** 设备侧通过 **`op=dial` → SDK `call(openid)`** 进入微信通话，**不是** `join(roomId)`。  
- **roomId：** 本方向 **不经** `callDevice`。主路径**不要求** roomId。若 SDK 在 call 流程中给出房间/通话标识，**仅微信/SDK 可产生**；需要中台存证时由驱动在 **`report` 的 opaque 原样回传 linx**（可选）。**禁止** call 成功后再用 linx 自造 id 去 join。  
- **音频：** 仅 `active` 后走 §6.3 分层路径。


### 7.4 微信主叫（小程序 → 硬件）· 先 callDevice

> **定稿（与流程说明 v1.1.9 §3 同文）：** 小程序 **先 `callDevice`** 取得微信 **roomId**（**不依赖** Linux SDK 已启动）→ **一次** `calls:incoming(roomId, …)` → linx **鉴权** → **`op=prepare`**（可**缓存 roomId**，**不 join**、**不开 MediaHub**）→ **先呼硬件** → 不通 **`release`** 并**通知小程序**（由**小程序**结束微信房）；通 **`join(roomId)`** → **`report(active)` → MediaHub**（与 A 相同音频门闩）。  
> Linux SDK **非常驻**。权威逐步与图 05：流程说明 **§3**；音频边界：驱动音频说明 **§1.0**。

![图 05 先 callDevice](./diagrams/05-时序-微信主叫.png)

#### 7.4.1 方法流

```text
1. 小程序 → 微信：callDevice → roomId
2. 小程序后端 → linx：calls:incoming(roomId, device, …)   // 一次主路径
3. linx：鉴权 / grant / 防重 / 存 opaque
4. linx → 驱动：op=prepare（可选携带 roomId 仅缓存，禁止 join）
5. linx → 硬件：incoming_ring
6a. 硬件 accept → calls:accept → op=join → SDK join(roomId) → report(active) → MediaHub
6b. 拒接/超时 → 不 join → op=release → **通知小程序**，由**小程序**结束微信房
7. hangup → 关 MediaHub → release
```

#### 7.4.2 硬约束

| 允许 | 禁止 |
| --- | --- |
| 先 callDevice 再 incoming | 强制 prepare 在 callDevice 前 |
| prepare 缓存 roomId | prepare 时 join |
| 一次 linx 业务呼叫 | 无 roomId 主路径进房 |
| 失败 release + 散微信房 | SDK 默认常驻 |

#### 7.4.3 说明

- roomId 由微信在 callDevice 时创建；SDK 未启动也能返回 roomId。  
- 真通话 = 设备侧 join 成功 + active + MediaHub。  
- 可选 precheck 仅轻量鉴权，不 prepare。


## 8. 寻址与鉴权

![device→binding→opsUrl；三向鉴权与 scope](./diagrams/11-寻址与鉴权.png)

<p align="center"><sub>device→binding→opsUrl；三向鉴权与 scope</sub></p>

> 可编辑源文件：[`diagrams/11-寻址与鉴权.drawio`](./diagrams/11-寻址与鉴权.drawio)

**寻址：**

```text
device_id → device_driver_binding → driver_type.opsUrl → POST
```

**鉴权（推荐）：**

| 方向 | 机制 |
| --- | --- |
| linx → 驱动 | 短效 JWT（`aud`=provider）+ HTTPS；生产可加 mTLS |
| 驱动 → linx | client_credentials；scope 分离 |
| 媒体 | session 级 `mediaToken`，挂断作废 |

| scope | 用途 |
| --- | --- |
| `telephony.report` | 报状态 |
| `calls:incoming` | 投来电 |
| `relations.write` | 写通讯录/授权 |

MVP 可先共享 HMAC（仅内网），上线前改为短效令牌。

---

## 9. 数据模型

![接入域（橙）与通话域（蓝）及 binding 桥接](./diagrams/09-数据模型关系.png)

<p align="center"><sub>接入域（橙）与通话域（蓝）及 binding 桥接</sub></p>

> 可编辑源文件：[`diagrams/09-数据模型关系.drawio`](./diagrams/09-数据模型关系.drawio)

### 9.1 两域

| 域 | 表 | 问题 |
| --- | --- | --- |
| 接入 | provider、application、**type(opsUrl)**、credential、public_key、linx_signing_key、**binding** | 谁提供驱动、URL、钥匙 |
| 通话 | **contact**、**grant**、**call_session** | 准打吗、打到哪了 |

### 9.2 调度最小字段

> 下列若写 `device_id` / `provider_id` 等，为**表/存储**习惯；**对上 JSON** 仍用 camelCase（`deviceId` 等），与流程说明一致。

- **driver_type：** `opsUrl`、`class=telephony`、`provider_id`、`api_versions`、`status`  
- **device_driver_binding：** `bindingId`、`device_id`、`driver_type`、`sn`/`model_id`、`status`；`UNIQUE(device_id, class)`  
- **contact：** `display_name`、`driver_ref`（opaque）  
- **device_contact_grant：** `can_call_out` / `can_call_in`、`voip_authorized`；`UNIQUE(device_id, contact_id)`  
- **call_session：** `sessionId`、**`bindingId`（创建时钉死）**、`direction`、`state`、时间戳  

完整 DDL 可外置；读写时机见 §10.5。

### 9.3 CallSession 状态机（P0 定稿）

![IDLE · RINGING_OUT/IN · ACTIVE · ENDING · FAILED](./diagrams/08-状态机-CallSession.png)

<p align="center"><sub>IDLE · RINGING_OUT/IN · ACTIVE · ENDING · FAILED</sub></p>

> 可编辑源文件：[`diagrams/08-状态机-CallSession.drawio`](./diagrams/08-状态机-CallSession.drawio)  
> **文字表优先于图**；图落后时以本小节与流程说明 §5 为准。

#### 9.3.1 状态与媒体门闩

| 状态 | 含义 | MediaHub |
| --- | --- | --- |
| `IDLE` | 无进行中通话 | 关 |
| `RINGING_OUT` / `RINGING_IN` | 主叫振铃 / 被叫振铃 | **关**（无通话 PCM） |
| `ACTIVE` | 已接通 | **开** |
| `ENDING` | 收口中（不可逆） | **关**（进入即关） |
| `FAILED` / `ENDED` | 终态 | 关 |

- **开门唯一条件：** 合法 `report(state=active)` 且 session 处于可接通态 → 迁 `ACTIVE` → `MediaHub.open` + 短时 `mediaToken` + 设备 `call_active`。**`prepare` / 仅 `join` 成功均不得开门。**  
- **关门：** 迁入 `ENDING`/`FAILED`/`ENDED` 时 **先** `MediaHub.close`（token 作废），再 best-effort `op=hangup`；**方向 B 另 `op=release`**；放 AudioLock。  
- **方向 B：** `incoming` 鉴权通过后的 prepare 阶段仍 **MediaHub=关**；失败路径 **必 release**（流程 §3 / §5）。  
- 单设备默认同 class 通话互斥；设备 offline → 强制收口。

#### 9.3.2 迟到事件 / 竞态（必须实现）

| 当前状态 | 事件 | 动作 |
| --- | --- | --- |
| `RINGING_*` | `report(active)` | → `ACTIVE`，开媒体 |
| `RINGING_IN` 且已 reject/超时 | 迟到 `report(active)` | **忽略**；不维持/不开媒体 |
| `ACTIVE` | 重复 `report(active)` | 幂等忽略 |
| `ENDING` / `FAILED` / `ENDED` | `report(active)` 或新媒体握手 | **拒绝**；禁止重开媒体 |
| 任意终态 | 重复 hangup | 幂等成功 |
| `ACTIVE` | 双挂 | 先到者进入 `ENDING`；后者幂等 |
| accept 已发、未 ACTIVE | hangup/reject | 立即收口；随后迟到 active **忽略** + hangup 驱动 |

#### 9.3.3 E7 定稿

**`report(active)` 在 T_active（默认 60s）内未到达：保守 `op=hangup` → `FAILED`，禁止无 active 占麦开媒体。**  
可选：超时前 `get_state==active` 允许一次补迁。不采用「长期等待对账」策略。

#### 9.3.4 其它

状态冲突（非法迁移）→ **保守挂断**。驱动 `ringing_*` 只更新 UX，不开 MediaHub。B 补充迁移：`incoming(roomId)`→prepare→`RINGING_IN`→calls:accept→op=join→`ACTIVE`；失败 **release**（详流程说明 §5）。

---

## 10. linx-os ↔ 三方驱动交互（接口 · 表 · 时序）

> **实现权威章。** ABI 语义见 §6；表字段见 §9。

### 10.1 交互总览

| 方向 | 干什么 | 通道 |
| --- | --- | --- |
| linx → 驱动 | probe/**prepare**/dial/**join**/hangup/**release**… | `opsUrl` |
| 驱动 → linx | report、写关系、换票 | linx HTTP API |
| 小程序后端 → linx | **incoming(roomId)**（B 主路径） | linx HTTP API |
| 双向 | PCM（仅 ACTIVE） | MediaHub |

### 10.2 linx 提供的接口清单

#### 对上（linx 实现）

`calls:*`、`relations:*`（见 §6.1）

#### linx 作为客户端

OpsClient → 三方 `opsUrl`（见 §6.2）

#### linx 作为服务端（必须暴露）

> **对上通话 API 路径形态**以流程说明 **§7.1** 为准（`POST /v1/devices/{deviceId}/calls:dial|incoming|accept|reject|hangup`）。下表为能力清单；若与 §7.1 字面冲突，**以流程说明联调卡为准**。

| 路径示例 | 调用方 | scope | 作用 |
| --- | --- | --- | --- |
| `POST /v1/drivers/telephony/report` | 驱动 | `telephony.report` | 状态 → 更新 session、开关媒体 |
| `POST /v1/devices/{deviceId}/calls:incoming` | **小程序后端**（B） | `calls:incoming` | 投递 roomId；鉴权+prepare+振铃；**路径以流程说明 §7.1 为准** |
| `POST /v1/relations/contacts` | 驱动后端 | `relations.write` | upsert 联系人 |
| `POST /v1/relations/grants` | 驱动后端 | `relations.write` | upsert 授权 |
| `POST /v1/relations/grants/revoke` | 驱动后端 | `relations.write` | 撤销 |
| `POST /v1/oauth/token` | 驱动 | client_credentials | 换票 |
| MediaHub `wss://…/sessions/{id}` | 驱动 | mediaToken | PCM |
| 管理：入驻/binding | 运营 | — | 写 type/credential/binding |

校验：**token.provider ↔ binding ↔ session.bindingId** 一致。

### 10.3 接口 × 表对照

| 动作 | 接口 | 读表 | 写表 |
| --- | --- | --- | --- |
| 入驻通过 | 管理 API | — | provider, type, credential |
| 设备绑定 | 管理 API | type | binding |
| 上线 | **调** `probe`（轻量，非 B 常驻 SDK） | binding, type | binding.status |
| 写「妈妈」 | **提供** relations | — | contact, grant |
| 拨号 | **提供** dial；**调** `dial` | grant, binding, type, contact | call_session |
| 报接通 | **提供** report | session, binding | session；开媒体 |
| 传声 | MediaHub | session | 不落 PCM |
| 呼入 | **提供** `calls:incoming`；接听后 **调** `op=join` | grant, binding | call_session |
| 挂断/掉线 | hangup + **调** hangup | session | session ended |

### 10.4 dial 调度（**伪代码唯一权威**）

> 勿在 §6/其它章复制本段；变更只改此处与图 12。  
> **对上 HTTP 字段**与流程说明 **§7.1.1** 对齐；本段是 linx **内部**调度，不替代 §7.1 联调卡。

![calls:dial 内部成功主路径](./diagrams/12-流程-dial调度.png)

<p align="center"><sub>calls:dial 内部成功主路径</sub></p>

> 可编辑源：[`diagrams/12-流程-dial调度.drawio`](./diagrams/12-流程-dial调度.drawio) · 生成源 [`diagrams/_gen/12-流程-dial调度.mmd`](./diagrams/_gen/12-流程-dial调度.mmd)

#### 10.4.1 与流程说明 §7.1.1 字段对照

| 流程说明 §7.1.1（对上） | 本调度伪代码（对内） | 说明 |
| --- | --- | --- |
| Path `deviceId` | `device` | 主叫硬件 |
| Body `contactId` / `displayName` | `contact_ref` | 二选一解析为 contact / driverRef |
| Header `Idempotency-Key` | 拨号防重 | 建议携带 |
| Header `Authorization` | 设备/技能令牌 | 流程 §7.0.1 |
| 成功 `sessionId` + `state=ringing_out` | 返回同名字段 | **已受理 ≠ 已接通** |
| 错误 `GRANT_DENIED` | `grant.can_call_out` 失败 | 403 |
| 错误 `BINDING_NOT_READY` | `binding.ready` 失败 | 503 |
| 错误 `SESSION_CONFLICT` | `AudioLock` 失败 | 409 |
| 错误 `DEVICE_OFFLINE` | 设备协议不可达 | 504（受理前） |
| 接通 | `on_report(active)` → MediaHub | 见 §4 / 流程 §4；**不是** dial 同步返回 |

#### 10.4.2 内部伪代码

```text
# 对应 POST /v1/devices/{deviceId}/calls:dial
handle_calls_dial(deviceId, contactId|displayName, idempotencyKey):
  device = load_device(deviceId)
  contact_ref = resolve_contact(deviceId, contactId, displayName)  # 对应 §7.1.1 二选一
  assert binding.ready(device)           # else BINDING_NOT_READY
  assert grant.can_call_out(device, contact_ref)  # else GRANT_DENIED
  assert audio_lock.try_acquire(device, telephony)  # else SESSION_CONFLICT
  session = insert_call_session(
    sessionId=new_id(),
    bindingId=binding.id,
    direction=out,
    state=ringing_out
  )
  # linx → 驱动：流程 §7.2.1
  resp = post(opsUrl, {
    op: dial,
    device.handle, device.bindingId,
    session.sessionId, session.direction=out,
    params.contactId, params.driverRef,  # openid 等
    callback.reportUrl
  }, jwt, Idempotency-Key)
  if fail:
    fail_session(session)
    audio_lock.release(device)
    return error                     # 映射 DRIVER_TIMEOUT 等
  return { sessionId: session.id, state: "ringing_out" }

on_report(sessionId, state=active):
  open MediaHub(sessionId)           # 下发 mediaToken；设备 call_active
on_hangup / fail / offline:
  op=hangup (best-effort)
  MediaHub.close
  audio_lock.release
  end session
# 方向 B 另见：prepare → … → op=join → report(active)；失败/结束 op=release
```

### 10.5 三方对照与 MVP

| 三方实现 | linx |
| --- | --- |
| `POST ops` | OpsClient |
| report / incoming / relations / token | §10.2 服务端 |
| 连 MediaHub | MediaHub |
| Linux + 微信 SDK + 小程序 | linx **不实现** |

**MVP 接口：** dial/hangup/status · OpsClient probe/dial/hangup · report · MediaHub → 二期 incoming/accept + relations + oauth  

**MVP 表：** `driver_type` · `device_driver_binding` · `driver_credential` · `contact` · `device_contact_grant` · `call_session`

---

## 11. 安全设计摘要

- 双向服务身份 + scope 最小化  
- incoming opaque：TTL、nonce、HMAC、单次 accept  
- 媒体票与控制票分离  
- AppSecret / sn_ticket 仅驱动侧（或驱动 KMS）  
- 审计不落 token、PCM、secret  
- LLM 误拨号：确认语/精确匹配（产品可选）  
- 默认通话不落盘；录音需独立合规  

---

## 12. 质量属性与验收建议

| 项 | 建议 |
| --- | --- |
| dial→可感知振铃 | 基线实测后写 SLO |
| 接听→双侧有声 | 分段计时（含微信段） |
| 口对口时延 | 分段预算；边缘 MediaHub |
| 掉线→微信挂断 | 秒级 |
| 无 grant 拒绝 | 可监控审计 |
| ABI 准入 | loopback + conformance |

---

## 13. 演进路线

| 阶段 | 内容 |
| --- | --- |
| P0 | ABI、Framework、Session/AudioLock/MediaHub、loopback |
| P1 | Relation/Grant、calls:*、设备通话 UX 事件 |
| P2 | 三方 wechat：probe/dial/hangup/media |
| P3 | incoming/accept、小程序写回 grant |
| P4 | 弱网、看门狗、多租户与密钥轮换 |
| P5 | 可选插件清单（不改 class ABI） |

**未闭合优先：** L1 合规形态、L4 时延 SLO、L8 设备通话协议（及 Linux 运行时专篇，见文首配套文档）。

---

## 14. 风险与遗漏清单

### 合规与产品

| ID | 项 | 建议 |
| --- | --- | --- |
| L1 | 云上 Linux 设备 SDK 是否认可 | ADR 默认路径 + Plan B 云对云 |
| L2 | AEC/回声 | 近端 AEC；少二次有损转码 |
| L3 | 驱动出网/媒体网络 | 联调白名单 |
| L4 | 端到端时延 | SLO + 同区部署 |
| L5 | 「微信好友」文案 | 与 Contact 模型对齐 |
| L6 | 铃声/寄样/无屏交互 | 硬件通话 UX 验收 |
| L7 | 授权失效 | 错误码 + 引导刷新 |

### 架构与协议

| ID | 项 | 建议 |
| --- | --- | --- |
| L8 | 设备协议通话事件 | 与固件定义枚举 |
| L9 | Media 终结位置 | 建议 linx/边缘 MediaHub |
| L10 | 多 telephony 绑定 | 同 class 仅一个 |
| L11–12 | 异步 dial、幂等 | Idempotency-Key |
| L13 | driver_ref 隐私 | opaque 或仅驱动持 openid |
| L14–15 | 助手抢麦、误拨号 | 通话优先 + 确认 |
| L16 | 视频 | media profile / ABI v2 |

### 运维与组织

| ID | 项 | 建议 |
| --- | --- | --- |
| L17–19 | SDK 密度、多区域、幽灵通话 | 池化、就近、get_state |
| L20–22 | 配额、观测、时钟 | 错误码映射、session 作 trace、NTP |
| L23–24 | 录音、grant 粒度 | 产品确认 |
| L25–27 | 合格测试、RACI、命名 | conformance；对外称通话驱动 |

---

## 15. ADR 摘要

| 决策 | 选择 | 理由 |
| --- | --- | --- |
| 主模式 | Telephony 驱动 | 设备通道 + OS 调度 + 占麦 |
| 微信库 | 仅三方驱动内 | linx 中立 |
| 关系源 | linx grant | 意图与 ACL |
| 媒体路径 | 硬件↔linx↔驱动↔微信 | 防旁路 |
| 对上 API | `calls/*` | 隐藏通道品牌 |
| 控制/数据 | 分离通道 | 实时 vs 可靠 |
| 测试 | loopback | 无微信 CI |
| **默认实现假设（可撤销）** | **三方 Linux 运行时承载微信 VoIP SDK（或官方等价能力）；一设备一逻辑实例（细节见待补 Linux 专篇）；linx 只经 ABI+MediaHub 对接** | 对齐 #20 工程现实与「linx 不发 SDK」；**L1 未书面确认前不得宣传已合规** |
| **L1 不通过时** | **Plan B：官方云对云等微信认可形态** | **仅替换驱动内部**，linx ABI/grant/session/硬件协议尽量不变 |
| **图示权威** | **`diagrams/export/*.png`** | drawio 可能落后；**01/04/05 以 PNG 为准** |
| **微信房间 / roomId 创建方** | **仅微信侧**（callDevice 或 SDK call 流程分配） | linx 只保存/传递/调度；**双向均不由 linx 建房** |
| **通话模型** | **两种进房方式**（A=`call(openid)`；B=先 callDevice → incoming+prepare+join） | B SDK 非常驻；prepare 不强制先于 callDevice |

**假设撤销条件：** 微信明确禁止当前代理形态，或实测无法满足 L4 且无法靠部署缓解 → 启动 Plan B，并更新本节结论与日期。

---
