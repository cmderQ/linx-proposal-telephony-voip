# 硬件 · Linx-os · 三方驱动 链接微信语音通话技术方案

| 项 | 内容 |
| --- | --- |
| 文档性质 | 技术架构方案（驱动模式）· **精简图示版** |
| 适用场景 | 灵矽硬件 ↔ 微信用户 1v1 实时语音（可扩展视频） |
| 核心模式 | **Telephony 驱动模式**（linx 不提供微信 SDK） |
| 配图目录 | [./diagrams/](./diagrams/)（**正文已嵌 PNG，图示以 PNG 为准**）；`.drawio` 仅供编辑，**01/04/05 等若与 PNG 不一致以 PNG 为准** |
| 完整备份 | `硬件-Linx-OS-三方驱动-微信语音通话技术方案.full-backup.md`（精简前全文） |
| 参照 | [linx-box#20](https://github.com/qbox/linx-box/issues/20)、微信硬件 VoIP 官方文档 |
| 版本 | v1.1.1（P0：开放问题置顶 · 结构修复 · ADR 默认假设 · 伪代码单一权威） |
| 日期 | 2026-03-26 |

**阅读建议**

| 角色 | 建议阅读 |
| --- | --- [硬件-Linx-OS-三方驱动-微信语音通话技术方案.full-backup.md](%E7%A1%AC%E4%BB%B6-Linx-OS-%E4%B8%89%E6%96%B9%E9%A9%B1%E5%8A%A8-%E5%BE%AE%E4%BF%A1%E8%AF%AD%E9%9F%B3%E9%80%9A%E8%AF%9D%E6%8A%80%E6%9C%AF%E6%96%B9%E6%A1%88.full-backup.md)|
| 架构评审 | **§0 开放问题**、§1～§5、§15 ADR、图 01/02/03/13 |
| 实现 linx | §6～§10、图 08～12 |
| 实现三方驱动 | §6、§7、§10、图 04/05 |
| 运维/合规 | §11～§14 |

---


## 0. 开放问题（P0 跟踪）

> 下列三项**未闭合前**，不建议按「可商用」排期；架构开发可并行，但选型与验收需以结论为准。

| ID | 问题 | 影响 | 当前态度（可修订） | 跟踪 |
| --- | --- | --- | --- | --- |
| **L1** | 云上 Linux 跑微信设备 VoIP SDK、音频经 linx/驱动代理，**微信是否认可** | 驱动实现形态、寄样/过审、是否改云对云 | **暂定**：P2 先按「三方 Linux 运行时 + 官方 Linux/云侧 SDK 能力」联调；**并行**书面确认微信；不通过则 **Plan B = 官方云对云 Server SDK**（只换驱动内部） | 三方主导；结论写入 ADR |
| **L4** | 端到端口对口时延 **SLO 未标定** | 部署同区、是否边缘 MediaHub、体验是否可接受 | **暂定红线（待测修订）**：控制面 dial 受理 < 2s 可感知；接听后双侧有声力争 < 1.5s（不含用户反应）；口对口分段计量后定稿 | linx + 三方联测 |
| **L8** | **设备协议通话 UX 事件**未成枚举合同 | 固件与 linx 无法并行实现 | **暂定**：先实现文中示例事件（`incoming_ring` / `call_active` / `call_ended` + accept/reject/hangup/dial）；正式枚举另文，冻结前允许小版本加字段 | linx + 硬件 |
| **附件** | `Linux-VoIP运行时部署` / 字段级 ABI / DDL 仍待补 | 双团队联调与容量规划 | 正文只保留架构摘要；**附件见附录 C**，P1 补齐 | 见附录 C |

**默认实现假设（可撤销，见 §15）：** 三方驱动进程内集成微信 VoIP 能力（默认按 Linux 运行时部署，细节见待补专篇）；linx **不**内置微信 SDK；媒体 **经** linx MediaHub。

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

- 用户/LLM 只调 **`calls.*`**，不调微信 API。  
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
| 小程序 | 绑定授权、callDevice → 经后端 **incoming** | 直推 PCM 到设备 |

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
| 职责 | 采播、按键、振铃指示 | grant、session、占麦、ops 调度、MediaHub、calls/relations | 实现 ABI、微信 SDK、小程序、写回关系 | 授权、强提醒、插件、媒体、审核计费 |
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
> **`calls.dial` 调度伪代码仅在 §10.4 维护一份**，本章不重复；图 12 服务于 §10.4。

**版本：** `linx.driver.telephony/v1`

```text
calls.* → Session+Grant+AudioLock → binding.ops_url → op=…
       → report 回收状态 → ACTIVE 后 Media ABI
```

![接口六层：对上 API · 内部策略 · OpsClient · 驱动回调 · MediaHub · 管理面](./diagrams/10-接口分层.png)

<p align="center"><sub>接口六层：对上 API · 内部策略 · OpsClient · 驱动回调 · MediaHub · 管理面</sub></p>

> 可编辑源文件：[`diagrams/10-接口分层.drawio`](./diagrams/10-接口分层.drawio)

### 6.1 系统 API（linx 对上）

| Method | 作用 |
| --- | --- |
| `calls.list_contacts` | 列可呼联系人 |
| `calls.dial` | 主叫（同步=已受理，≠已接通） |
| `calls.accept` / `reject` | 来电处理 |
| `calls.hangup` | 挂断 |
| `calls.status` | 当前会话 |
| `calls.incoming` | **仅**服务账号/驱动后端投递呼入 |

### 6.2 驱动 Ops（linx → 三方 `ops_url`）

`POST ops_url` + JWT + `Idempotency-Key`；信封含 `op`、`device.handle`、`binding_id`、`session`、`params`、`callback`。

| op | 何时 | 三方 |
| --- | --- | --- |
| `probe` / `remove` | 上线/解绑 | 初始化或销毁通道 |
| `dial` | 主叫受理后 | 微信 call；**异步**至 active/failed |
| `offer` | 可选 | 缓存 opaque |
| `accept` | 用户接听 | join |
| `reject` / `hangup` | 拒接/挂断/掉线 | 结束微信通话（hangup 幂等） |
| `sync_relation` | grant 变更 | 刷新缓存 |
| `get_state` / `health` | 对账/探活 | 状态 |

**report 状态（必须映射）：** `ringing_out` · `ringing_in` · `active` · `ending` · `failed` · `idle`（及 binding 级 `ready`）

### 6.3 Media ABI

- 建议：`pcm_s16le` / 16 kHz / mono / 20 ms  
- 传输：WSS/QUIC；**session 级 media_token**  
- **禁止**控制面 JSON 传音频帧  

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

三方登记 `ops_url` → linx 发凭证 → 设备 binding → 上线 `probe` → `ready`。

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


### 7.4 微信主叫

**时序图（UML：生命线 + 消息）**

![时序图：微信主叫硬件](./diagrams/05-时序-微信主叫.png)

<p align="center"><sub>图 05 · 微信主叫硬件（时序图）</sub></p>

> 源文件备档：[`diagrams/05-时序-微信主叫.drawio`](./diagrams/05-时序-微信主叫.drawio)（以 PNG 为准）

**参与者：** 用户手机/小程序 → 微信云 → 三方后端/驱动 → linx-os → 硬件  

**读图要点：**

| 阶段 | 消息含义 |
| --- | --- |
| 控制面 | ①～⑭：`callDevice`→roomId → `calls.incoming`（ACL）→ 振铃 → accept → `op=accept` → join → `report(active)` |
| 数据面 | ⑮a～d：同样经 linx MediaHub 分跳 PCM |
| 收口 | ⑯～⑳：任一侧挂断，经 linx/驱动收敛 |

- **禁止**拿到 `roomId` 后绕过 linx 向硬件灌音频。  
- `incoming` 必须先过 **grant.can_call_in**；硬件只与 linx 有设备协议/媒体边。


---

---

## 8. 寻址与鉴权

![device→binding→ops_url；三向鉴权与 scope](./diagrams/11-寻址与鉴权.png)

<p align="center"><sub>device→binding→ops_url；三向鉴权与 scope</sub></p>

> 可编辑源文件：[`diagrams/11-寻址与鉴权.drawio`](./diagrams/11-寻址与鉴权.drawio)

**寻址：**

```text
device_id → device_driver_binding → driver_type.ops_url → POST
```

**鉴权（推荐）：**

| 方向 | 机制 |
| --- | --- |
| linx → 驱动 | 短效 JWT（`aud`=provider）+ HTTPS；生产可加 mTLS |
| 驱动 → linx | client_credentials；scope 分离 |
| 媒体 | session 级 `media_token`，挂断作废 |

| scope | 用途 |
| --- | --- |
| `telephony.report` | 报状态 |
| `calls.incoming` | 投来电 |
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
| 接入 | provider、application、**type(ops_url)**、credential、public_key、linx_signing_key、**binding** | 谁提供驱动、URL、钥匙 |
| 通话 | **contact**、**grant**、**call_session** | 准打吗、打到哪了 |

### 9.2 调度最小字段

- **driver_type：** `ops_url`、`class=telephony`、`provider_id`、`api_versions`、`status`  
- **device_driver_binding：** `binding_id`、`device_id`、`driver_type`、`sn`/`model_id`、`status`；`UNIQUE(device_id, class)`  
- **contact：** `display_name`、`driver_ref`（opaque）  
- **device_contact_grant：** `can_call_out` / `can_call_in`、`voip_authorized`；`UNIQUE(device_id, contact_id)`  
- **call_session：** `session_id`、**`binding_id`（创建时钉死）**、`direction`、`state`、时间戳  

完整 DDL 可外置；读写时机见 §10.5。

### 9.3 CallSession 状态机

![IDLE · RINGING_OUT/IN · ACTIVE · ENDING · FAILED](./diagrams/08-状态机-CallSession.png)

<p align="center"><sub>IDLE · RINGING_OUT/IN · ACTIVE · ENDING · FAILED</sub></p>

> 可编辑源文件：[`diagrams/08-状态机-CallSession.drawio`](./diagrams/08-状态机-CallSession.drawio)

规则：单设备默认同类互斥；ACTIVE 占麦；offline 强制 hangup；状态冲突时保守挂断。

---

## 10. linx-os ↔ 三方驱动交互（接口 · 表 · 时序）

> **实现权威章。** ABI 语义见 §6；表字段见 §9。

### 10.1 交互总览

| 方向 | 干什么 | 通道 |
| --- | --- | --- |
| linx → 驱动 | probe/dial/accept/hangup… | `ops_url` |
| 驱动 → linx | report、incoming、写关系、换票 | linx HTTP API |
| 双向 | PCM | MediaHub |

### 10.2 linx 提供的接口清单

#### 对上（linx 实现）

`calls.*`、`relations.*`（见 §6.1）

#### linx 作为客户端

OpsClient → 三方 `ops_url`（见 §6.2）

#### linx 作为服务端（必须暴露）

| 路径示例 | 调用方 | scope | 作用 |
| --- | --- | --- | --- |
| `POST /v1/drivers/telephony/report` | 驱动 | `telephony.report` | 状态 → 更新 session、开关媒体 |
| `POST /v1/calls/incoming` | 驱动后端 | `calls.incoming` | 呼入 offer |
| `POST /v1/relations/contacts` | 驱动后端 | `relations.write` | upsert 联系人 |
| `POST /v1/relations/grants` | 驱动后端 | `relations.write` | upsert 授权 |
| `POST /v1/relations/grants/revoke` | 驱动后端 | `relations.write` | 撤销 |
| `POST /v1/oauth/token` | 驱动 | client_credentials | 换票 |
| MediaHub `wss://…/sessions/{id}` | 驱动 | media_token | PCM |
| 管理：入驻/binding | 运营 | — | 写 type/credential/binding |

校验：**token.provider ↔ binding ↔ session.binding_id** 一致。

### 10.3 接口 × 表对照

| 动作 | 接口 | 读表 | 写表 |
| --- | --- | --- | --- |
| 入驻通过 | 管理 API | — | provider, type, credential |
| 设备绑定 | 管理 API | type | binding |
| 上线 | **调** `probe` | binding, type | binding.status |
| 写「妈妈」 | **提供** relations | — | contact, grant |
| 拨号 | **提供** dial；**调** `dial` | grant, binding, type, contact | call_session |
| 报接通 | **提供** report | session, binding | session；开媒体 |
| 传声 | MediaHub | session | 不落 PCM |
| 呼入 | **提供** incoming；**调** accept | grant, binding | call_session |
| 挂断/掉线 | hangup + **调** hangup | session | session ended |

### 10.4 dial 调度（**伪代码唯一权威**）

> 勿在 §6/其它章复制本段；变更只改此处与图 12。


![calls.dial 内部成功主路径](./diagrams/12-流程-dial调度.png)

<p align="center"><sub>calls.dial 内部成功主路径</sub></p>

> 可编辑源文件：[`diagrams/12-流程-dial调度.drawio`](./diagrams/12-流程-dial调度.drawio)

```text
handle_calls_dial(device, contact_ref):
  assert binding.ready and grant.can_call_out
  assert audio_lock.try_acquire(telephony)
  session = insert(ringing_out, binding_id)
  post(ops_url, op=dial, jwt, session, contact)
  if fail: fail_session; release_lock
  return { session_id, state: ringing_out }  # 已受理 ≠ 已接通

on_report(active): open MediaHub
on_hangup/fail/offline: hangup; close media; release_lock; end session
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
| P1 | Relation/Grant、calls.*、设备通话 UX 事件 |
| P2 | 三方 wechat：probe/dial/hangup/media |
| P3 | incoming/accept、小程序写回 grant |
| P4 | 弱网、看门狗、多租户与密钥轮换 |
| P5 | 可选插件清单（不改 class ABI） |

**未闭合优先：** L1 合规形态、L4 时延 SLO、L8 设备通话协议（及 Linux 运行时专篇，见附录 C）。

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
| **图示权威** | **`diagrams/*.png`** | drawio 可能落后；**01/04/05 以 PNG 为准** |

**假设撤销条件：** 微信明确禁止当前代理形态，或实测无法满足 L4 且无法靠部署缓解 → 启动 Plan B，并更新本节结论与日期。

---

## 16. 交付物清单

**linx-os：** ABI 规范、calls/relations、Driver Framework 与表、MediaHub、loopback+conformance、入驻/JWKS、设备通话 UX 扩展  

**三方：** ops 实现、微信 SDK 与进程治理、小程序闭环、写回关系、媒体桥、资质 model_id/寄样  

**本文档配套：** `diagrams/*.drawio`、精简说明、全文备份  

---

## 17. 总结

1. **硬件**只做对讲终端，只连 linx。  
2. **linx-os** 做总机：ACL、会话、占麦、驱动寻址鉴权、控制调度与媒体交换。  
3. **三方驱动**做接线员：telephony ABI + 内部微信能力。  
4. **控制面**建会话；**数据面**在 ACTIVE 后经 linx 搬 PCM——不是硬件与小程序直连。  
5. **type/binding/credential** 解决服务在哪、如何互信；**grant/session** 解决准打吗、打到哪了。  

---

## 附录 A 名词表

| 名词 | 含义 |
| --- | --- |
| telephony class ABI | 通话类驱动对接合同 |
| DriverType / Binding | 驱动类型（含 ops_url）/ 设备绑定 |
| Grant / CallSession | 授权 ACL / 一通会话 |
| driver_ref | 对驱动可解析的联系人引用 |
| 控制面 / 数据面 | 信令调度 / 实时音频 |
| 通话 UX | User Experience：振铃、接听挂断、状态指示 |
| probe | 设备级驱动初始化 |

## 附录 B 参考链接

- 硬件 VoIP 总览：https://developers.weixin.qq.com/miniprogram/dev/framework/device/device-voip.html  
- 设备授权：https://developers.weixin.qq.com/miniprogram/dev/framework/device/voip/auth.html  
- linx-box#20：https://github.com/qbox/linx-box/issues/20  
- diagrams.net：https://app.diagrams.net/  

## 附录 C 相关文档

| 文件 | 内容 |
| --- | --- |
| [diagrams/](./diagrams/) | **已嵌入正文的 PNG** |
| [diagrams/](./diagrams/) | draw.io 源文件 |
| [文档精简建议与配图说明.md](./文档精简建议与配图说明.md) | 精简策略与图册说明 |
| `*.full-backup.md` | 精简前完整正文 |
| （待补）`telephony-abi-v1.md` | 字段级 ABI |
| （待补）`Linux-VoIP运行时部署.md` | #20 Linux SDK 进程/data_dir/容量 |
| （待补）DDL SQL | 完整建表 |

## 附录 D 配图索引

正文已直接嵌入 `diagrams/*.png`，**图示内容以 PNG 为权威**（尤其 **01 架构、04/05 时序**）。`.drawio` 供编辑；若与 PNG 冲突以 PNG 为准，编辑后请导出覆盖同名 PNG。

| 编号 | PNG（已嵌入） | draw.io 源 | 主题 |
| --- | --- | --- | --- |
| 01 | `diagrams/01-总体逻辑架构.png` | `01-总体逻辑架构.drawio` | 逻辑架构 |
| 02 | `diagrams/02-控制面与数据面.png` | `02-控制面与数据面.drawio` | 控制/媒体 |
| 03 | `diagrams/03-角色隐喻.png` | `03-角色隐喻.drawio` | 四角色 |
| 04 | `diagrams/04-时序-硬件主叫.png` | `04-时序-硬件主叫.drawio` | 主叫时序 |
| 05 | `diagrams/05-时序-微信主叫.png` | `05-时序-微信主叫.drawio` | 被叫时序 |
| 06 | `diagrams/06-流程-入驻与probe.png` | `06-流程-入驻与probe.drawio` | 入驻 probe |
| 07 | `diagrams/07-流程-关系写回.png` | `07-流程-关系写回.drawio` | 关系写回 |
| 08 | `diagrams/08-状态机-CallSession.png` | `08-状态机-CallSession.drawio` | 状态机 |
| 09 | `diagrams/09-数据模型关系.png` | `09-数据模型关系.drawio` | ER |
| 10 | `diagrams/10-接口分层.png` | `10-接口分层.drawio` | 接口分层 |
| 11 | `diagrams/11-寻址与鉴权.png` | `11-寻址与鉴权.drawio` | 寻址鉴权 |
| 12 | `diagrams/12-流程-dial调度.png` | `12-流程-dial调度.drawio` | dial 流程 |
| 13 | `diagrams/13-部署参考.png` | `13-部署参考.drawio` | 部署 |

---

*v1.1.1：在 v1.1 精简图示基础上完成 P0（§0 开放问题、空标题修复、dial 伪代码仅 §10.4、ADR 默认实现假设与 Plan B、图示以 PNG 为准）。*
