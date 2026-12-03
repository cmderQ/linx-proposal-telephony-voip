# Proposal: 硬件与微信（小程序 VoIP）语音通话

**提案版本** 1.2.0（`op=join` 取代驱动 op=accept） · **状态** 草案 · **更新日期** 2026-12-03

**配套导读**：**《硬件与微信语音通话-流程说明》** **v1.2.0**（主路径 / 接口卡 / 硬规则）  
**音频专题**：**《驱动音频说明》** **v1.0.10**（Media Bridge / PCM）  
**契约权威**：**《硬件-Linx-OS-三方驱动-微信语音通话技术方案》** **v1.2.2**

**本文定位（P1）：** 场景、分工与 Go 主路径故事。**不包含**字段级 ABI / 错误码表 / 完整联调卡（一律见流程说明）。伪代码中的 `linx.*` / `deviceLink.Push` / `NotifyCaller` 为说明用名，不表示额外 HTTP 路由。

**关房口径（与流程说明一致）：** 微信房由**小程序**结束；linx 返回错误或通知/回调；驱动 `release` 只释放本机 SDK。

---

## 1. 使用场景与首版目标

孩子对玩具说「给妈妈打电话」。妈妈是已在厂商小程序里完成绑定与通话授权的微信用户。妈妈手机收到微信侧来电并接听后，孩子与妈妈可以直接说话。

反过来，妈妈在小程序里点「呼叫玩具」。玩具响铃，孩子接听后，双方同样可以直接说话。

**平台目标是：硬件只与 linx-os 对话；三方驱动在进程内跑微信 Linux VoIP SDK；小程序负责授权绑定与建房投递。** linx 负责关系校验（grant）、会话、占麦、调度驱动 ops，并在接通许可后打开 MediaHub 桥接 PCM。厂商不必让硬件或小程序 WebView 直连微信 SDK 或驱动 ops。

首版支持**同一授权关系下，一台已 binding 的硬件与一个微信用户之间的一对一语音**。硬件主叫走方向 A；微信主叫走方向 B（先 `callDevice`）。`sessionId` 由 linx 分配；`roomId` **仅由微信创建**，linx 只存传，二者不得混用。

---

## 2. 方案与分工

### 2.1 方案简介

```text
硬件 ──设备协议──► linx-os ──ops / report + MediaHub──► 三方驱动 ──Linux VoIP SDK──► 微信
                     │
                     └─ 小程序后端：授权写回；方向 B 先 callDevice 得 roomId，再一次 calls:incoming
```

- **方向 A（硬件 → 手机）：** 硬件拨号 → linx `calls:dial` → 驱动 `op=dial` → SDK **`call(openid)`** → `report(active)` → MediaHub 出声。
- **方向 B（手机 → 硬件）：** 小程序 **`callDevice` 得 `roomId`** → 一次 **`calls:incoming`**（鉴权 + prepare + 振铃）→ 硬件接听 → `calls:accept` → **`op=join`** → SDK **`join(roomId)`** → `report(active)` → MediaHub 出声。prepare **可缓存 roomId，禁止在 prepare 时 join**；Linux SDK **非常驻**，失败/结束 **`release`**。

**出声门闩（两条方向相同）：** `calls:dial` / `calls:incoming` / `op=prepare` / `join` 成功 **不等于** 已出声；须 **`report(state=active)` + MediaHub 建连** 后才传 PCM。

### 2.2 User Story

> **伪代码读法（方法归属）**  
> - `linx.Calls*` / `linx.Ops` / `linx.OpenMediaHub`：linx 系统侧，或 linx 调驱动（对应流程说明 `calls:*`、`op=*`、MediaHub）。  
> - `deviceLink.Push(device, event, sessionID)`：**linx → 硬件的设备协议下行**（`incoming_ring` / `call_active` / `call_ended`）。不是 HTTP，**不是**驱动接口。  
> - `linx.NotifyCaller(...)`：对小程序的**错误返回和/或回调/Webhook** 的统称，**不是**单独公开方法名；关微信房仍由小程序执行。  
> - 驱动只实现 `op=*` 与 `report`；硬件固件按设备协议收上述事件、上送 `dial` / `accept` / `reject` / `hangup`。  
> - 对外 JSON：**camelCase**（`sessionId`、`mediaToken`、`opsUrl`），与流程说明一致。


#### Story 1 · 硬件呼叫微信（方向 A）

> 我对玩具说「给妈妈打电话」，听到正在呼叫。妈妈在手机微信侧接听后，我们就能说话了。

```go
// 硬件只跟 linx 说话；进房经 linx 调驱动，不直连微信 SDK
func hardwareCallWeChat(device Device, mom OpenID) error {
	// 本 Story 的入口是「孩子已经在玩具上发起拨号」：
	// 主叫硬件此刻必然已通过设备协议连着 linx，否则 dial 事件到不了云端。
	// 这里不探测「妈妈微信是否在线」——对端可达性由微信侧 call(openid)/振铃/超时体现，
	// linx 事先拿不到、也不应假装知道小程序或手机的在线状态。
	if !grant.CanCallOut(device.ID, mom) {
		return errGrantDenied // 403，不发 op=dial
	}

	// POST /v1/devices/{deviceId}/calls:dial
	// linx：查 grant、binding、占麦、建 sessionId；再 op=dial
	// （若从管理端/其它入口代拨，才需要单独校验「指定 deviceId 当前是否协议可达」；
	//  那是 E1 设备离线，与「微信在不在线」不是一回事。）
	call, err := linx.CallsDial(ctx, DialReq{
		DeviceID: device.ID,
		Callee:   mom, // openid / driverRef 等以技术方案字段为准
	})
	if err != nil {
		return err
	}
	defer func() {
		_ = linx.CallsHangup(ctx, call.SessionID) // 幂等收口
	}()

	// linx → 三方驱动：POST {opsUrl} op=dial
	err = linx.Ops(ctx, call.Binding, OpDial{
		SessionID:    call.SessionID,
		DeviceHandle: call.DeviceHandle,
		Contact:      mom,
	})
	if err != nil {
		return err
	}

	// 驱动内：按需拉起 Linux VoIP SDK，官方双路径硬件侧 call(openid)
	// 禁止改成「先 callDevice 再 join」
	// 可选：driver report state=ringing_out（已 call、对端振铃中；linx 不因此开媒体）
	// 必报：对端接听且 SDK 可通话后 report state=active（唯一出声门闩）

	if !waitReport(call.SessionID, StateActive) {
		_ = linx.Ops(ctx, call.Binding, OpHangup{SessionID: call.SessionID})
		return errNoAnswerOrTimeout
	}

	// active = 信令接通许可；linx 开 MediaHub
	media := linx.OpenMediaHub(call.SessionID) // 向驱动下发 url + mediaToken + PCM 约定
	// 驱动 ≤3s 主动连 WSS；硬件 ⇄ linx ⇄ MediaHub ⇄ 驱动 ⇄ 微信 ⇄ 手机
	_ = media

	// linx → 硬件（设备协议下行；驱动不参与）
	deviceLink.Push(device, "call_active", call.SessionID)

	// 通话中任一方 hangup → calls:hangup → op=hangup → 关媒体、放麦、call_ended
	return nil
}
```

#### Story 2 · 微信呼叫硬件（方向 B · 先 callDevice）

> 妈妈在小程序里点「呼叫玩具」。玩具响铃，我接听后，就能和妈妈说话了。

> 关房口径见文首（小程序关房；linx 不调 `wx.*`）。下面拆两段：小程序编排；linx 处理 `calls:incoming`。

```go
// ---------- 小程序后端：建房 + 调 linx + 失败时自己结束微信房 ----------
func callToyFromMiniProgram(device Device, mom User) error {
	// ① 小程序 → 微信：callDevice；不要求 Linux SDK 已运行
	roomID, err := wx.CallDevice(CallDeviceReq{
		SN:      device.SN,
		ModelID: device.ModelID,
	})
	if err != nil {
		return err
	}

	// ② 一次主路径：POST /v1/devices/{deviceId}/calls:incoming
	// linx 内会：鉴权 / grant / 占麦 / op=prepare / 振铃（见 handleCallsIncoming）
	inc, err := linx.CallsIncoming(ctx, IncomingReq{
		DeviceID: device.ID,
		RoomID:   roomID, // 仅微信创建；linx 只存传
		// 签名 / ttlSec / 可选 nonce 防重
		Caller: mom.OpenID,
	})
	if err != nil {
		// 鉴权失败、prepare 失败、设备不可达等：linx 已在内部 release（若需要）
		// 结束微信房 = 小程序的责任（linx/驱动都不会替你调微信关房 API）
		_ = wx.EndRoom(roomID) // 或通知小程序前端/插件挂断、结束 VoIP 房间
		return err
	}

	// 同步返回成功只表示「已受理并振铃」；拒接/超时/接通由后续回调或前端状态感知
	// 若之后收到 linx 侧失败/结束回调，小程序同样负责结束仍占用的微信房
	_ = inc
	return nil
}

// ---------- linx 内部：calls:incoming（不是小程序进程，也无 wx.*） ----------
func handleCallsIncoming(req IncomingReq) (*IncomingSession, error) {
	if err := authAndGrantCanCallIn(req); err != nil {
		return nil, err // 尚无 session / 未 prepare → 无需 release
	}
	session, err := createSessionAndHoldMic(req)
	if err != nil {
		return nil, err
	}

	// linx → 驱动 op=prepare：按需启 SDK，可缓存 roomId，禁止此时 join
	err = linx.Ops(ctx, session.Binding, OpPrepare{
		SessionID: session.ID,
		RoomID:    req.RoomID,
	})
	if err != nil {
		// 驱动连接失败 / prepare 失败：只收口 linx 与驱动
		_ = linx.Ops(ctx, session.Binding, OpRelease{SessionID: session.ID})
		linx.ReleaseMic(session.ID)
		// 不在这里 wx.EndRoom——向 calls:incoming 的调用方返回错误即可
		// 可选：Webhook/回调通知小程序「入站失败」，由小程序关房
		linx.NotifyCaller(session, EventIncomingFailed, err)
		return nil, errPrepareFailed
	}

	// linx → 硬件（设备协议下行；驱动不参与）
	deviceLink.Push(session.DeviceID, "incoming_ring", session.ID)
	return session, nil
}

// ---------- linx：振铃后拒接 / 超时（仍不调微信关房 API） ----------
func onRingNoAnswerOrReject(session *IncomingSession) {
	_ = linx.CallsReject(ctx, session.ID) // 或振铃超时定时器
	_ = linx.Ops(ctx, session.Binding, OpRelease{SessionID: session.ID})
	linx.ReleaseMic(session.ID)
	deviceLink.Push(session.DeviceID, "call_ended", session.ID)
	linx.NotifyCaller(session, EventIncomingEnded, reasonNoAnswerOrReject)
	// 小程序收到失败/结束通知后：wx.EndRoom(session.RoomID)
}

// ---------- linx：硬件已接听 → accept → 驱动 join ----------
func onHardwareAccept(session *IncomingSession) error {
	_ = linx.CallsAccept(ctx, session.ID)
	err := linx.Ops(ctx, session.Binding, OpJoin{
		SessionID: session.ID,
		RoomID:    session.RoomID,
	})
	if err != nil {
		_ = linx.Ops(ctx, session.Binding, OpRelease{SessionID: session.ID})
		linx.ReleaseMic(session.ID)
		linx.NotifyCaller(session, EventIncomingFailed, err)
		return errJoinFailed
	}
	if !waitReport(session.ID, StateActive) {
		_ = linx.Ops(ctx, session.Binding, OpHangup{SessionID: session.ID})
		_ = linx.Ops(ctx, session.Binding, OpRelease{SessionID: session.ID})
		linx.ReleaseMic(session.ID)
		linx.NotifyCaller(session, EventIncomingFailed, errActiveTimeout)
		return errActiveTimeout
	}
	_ = linx.OpenMediaHub(session.ID)
	deviceLink.Push(session.DeviceID, "call_active", session.ID)
	return nil
}
```

#### Story 3 · 三方驱动最小职责

> 作为三方驱动，我实现 `op=*` 与 `report(state)`，在进程内跑微信 Linux VoIP SDK，并在 ACTIVE 后连接 MediaHub；不必解析硬件设备协议，也不对外暴露 ops 给小程序直调。

```go
func HandleOps(env OpsEnvelope) error {
	switch env.Op {
	case "probe": // 可选探活；主路径可不经过此 op
		return StatusReady // 不要求 SDK 常驻
	case "dial": // 方向 A
		sdk := ensureVoIPSDK() // dial 路径拉起或短时复用
		if err := sdk.Call(env.Contact.OpenID); err != nil {
			return report(env, StateFailed, err)
		}
		// ringing_out：进度态（可选）。对端接听后再 report active，不要把本行当成已接通
		_ = report(env, StateRingingOut, nil)
		return nil
	case "prepare": // 方向 B：缓存 roomId，不 join
		_ = ensureVoIPSDK()
		cacheRoom(env.SessionID, env.RoomID)
		return report(env, StateReady, nil)
	case "join": // 方向 B：先硬件后 SDK join
		roomID := cachedRoom(env.SessionID)
		if err := sdk.Join(roomID); err != nil {
			return report(env, StateFailed, err)
		}
		// SDK 可通话后：
		return report(env, StateActive, nil)
	case "hangup": // 结束本次通话（SDK 挂断）；不负责拆掉 B 的非常驻实例
		_ = sdk.Hangup()
		return report(env, StateEnding, nil)
	case "release": // 仅 B：释放 prepare 拉起的 SDK 与 room 缓存；不关微信房
		// 若 hangup 尚未调用且仍在通话中，实现上可先 Hangup 再拆实例（幂等）
		clearRoom(env.SessionID)
		shutdownSDK()
		return report(env, StateIdle, nil)
	default:
		return errUnknownOp
	}
}

// report(active) 后 linx 下发 media；驱动主动建连（≤3s）
func onReportActiveAck(media MediaEndpoint) error {
	return connectMediaHub(media.URL, media.Token, PCM{
		Codec:    "pcm_s16le",
		Rate:     16000,
		Channels: 1,
		PtimeMs:  20, // 默认 640 字节/帧
	})
}
```

#### Story 4 · 小程序：授权写回（呼叫主路径见 Story 2）

> 绑定成功后写 grant。**呼叫硬件**的 `callDevice` → `calls:incoming` → 失败 `EndRoom` 已在 **Story 2** 前半段写过，此处不重复。不经 WebView 传 PCM，不直调驱动 `opsUrl`。

```go
func OnBindSuccess(user User, device Device) error {
	return linx.WriteGrant(ctx, Grant{
		DeviceID:   device.ID,
		OpenID:     user.OpenID,
		CanCallOut: true,
		CanCallIn:  true,
	})
}

// 呼叫：见 Story 2 的 callToyFromMiniProgram
// 结束：OnLinxCallEnded(roomID) { wx.EndRoom(roomID) }
```

#### Story 5 · 挂断与失败收口

> linx：放麦、关 MediaHub、收 session；B 另 `release`。微信房仍由小程序关（文首口径）。hangup ≠ release，见下方注释。

```go
// linx 处理 calls:hangup（幂等：session 已结束则直接成功）
//
// op=hangup 与 op=release 不是同一件事，也不是「写了两遍挂断」：
//   hangup   = 结束本次通话信令/微信侧通话（SDK hangup；A/B 在已进房后都可能需要）
//   release = 方向 B 专用：拆掉 prepare 拉起的非常驻 SDK 实例与 roomId 缓存
// 已接通的 B：通常 hangup 之后再 release（先挂断，再释放进程）。
// 仅振铃、从未 join：往往只 release，不必再 hangup（见 onRingNoAnswerOrReject）。
func Hangup(session Session) {
	if session.AlreadyEnded {
		return // 幂等
	}

	linx.CloseMediaHub(session.ID) // 作废 mediaToken；先停媒体再拆信令
	// 已进房/已 call 过：通知驱动结束通话（A：call 路径；B：join 路径）
	if session.MediaOrSignalingStarted() {
		_ = ops(ctx, session.Binding, OpHangup{SessionID: session.ID})
	}
	linx.ReleaseMic(session.ID)
	deviceLink.Push(session.DeviceID, "call_ended", session.ID)
	session.AlreadyEnded = true

	if session.Direction == DirectionB {
		// 与上面的 hangup 互补，不是重复：释放 B 的 prepare 实例
		if session.Prepared {
			_ = ops(ctx, session.Binding, OpRelease{SessionID: session.ID})
			session.Prepared = false
		}
		linx.NotifyCaller(session, EventCallEnded, nil) // 小程序再关微信房
	}
}

// linx：入站失败收口（prepare 失败、校验失败等）
func failIncoming(session *Session, err error) error {
	if session != nil {
		if session.Prepared {
			_ = linx.Ops(ctx, session.Binding, OpRelease{SessionID: session.ID})
		}
		linx.ReleaseMic(session.ID)
		linx.NotifyCaller(session, EventIncomingFailed, err)
	}
	// 调用方（小程序）根据 CallsIncoming 的 error 或回调执行 wx.EndRoom
	return err
}

// 小程序：与 linx 配对的关房（唯一持有「向微信结束房间」的合适位置）
func miniProgramEndVoIPRoom(roomID string) {
	_ = wx.EndRoom(roomID) // 或插件/前端挂断；细节以微信 VoIP 接入为准
}

// 失败矩阵详见流程说明 §5；原则：linx 收会话/驱动，小程序关微信房。
```

### 2.3 参与方分工与边界

| 参与方 | 分工与边界 |
| --- | --- |
| **硬件** | 采播、拨号/接听/拒接/挂断；只走设备协议与 linx 通信。上送 `dial` / `accept` / `reject` / `hangup`；接收 `incoming_ring` / `call_active` / `call_ended`。不直连微信、不直连驱动 ops、不直连 MediaHub。 |
| **linx-os** | ACL 与 grant、会话 `sessionId`、占麦、调用驱动 ops、接收 report、开关 MediaHub、向硬件推事件。不直连微信账号体系，不直连小程序进程；**不创建** `roomId`。 |
| **三方驱动** | 实现 `op=probe|dial|prepare|join|hangup|release|…`；进程内跑微信 Linux VoIP SDK；`report(state|error)`；ACTIVE 后主动连 MediaHub 并桥接 PCM。不承接硬件设备协议，不对外让小程序直调 ops。 |
| **微信 / 小程序** | 用户授权与强提醒、插件页体验；**创建房间并分配 `roomId`**。小程序后端：绑定后写 grant；方向 B 先 `callDevice` 再一次 `calls:incoming`。传声不走 WebView 直连硬件。 |

---

## 3. 一通电话如何建立（图示）

逐步时序、状态与接口以 **流程说明** **§2 / §3** 为准。本文不重复粘贴 mermaid 与字段表。

| 方向 | 看图 | 故事 |
| --- | --- | --- |
| **A 硬件 → 微信** | [`04-时序-硬件主叫.png`](./diagrams/export/04-时序-硬件主叫.png) | Story 1：`calls:dial` → `op=dial` → `call(openid)` → `report(active)` → MediaHub |
| **B 微信 → 硬件** | [`05-时序-微信主叫.png`](./diagrams/export/05-时序-微信主叫.png) | Story 2：`callDevice` → `calls:incoming` → `prepare`（不 join）→ `incoming_ring` → 用户接听 → `op=join` → `report(active)` |
| **出声之后** | [`14-流程-active后媒体建连.png`](./diagrams/export/14-流程-active后媒体建连.png) | 流程说明 **§4**；PCM 细节见 **驱动音频说明** |

**B 后半段通道对照**（与 Story 2 一致，仅列通道，不重复代码）：

| 步 | 谁 → 谁 | 含义 |
| --- | --- | --- |
| 1 | linx → 硬件 `incoming_ring` | 设备协议：玩具响铃；驱动此时**未** join |
| 2 | 硬件 → linx `accept` | 设备协议：用户接听 |
| 3 | linx → 驱动 `op=join` | SDK join(roomId) |
| 4 | 驱动 → 微信 `join(roomId)` | SDK 进房 |
| 5 | 驱动 → linx `report(active)` | 接通许可 → 才开 MediaHub |

---

## 4. 联调与契约（请外链，本文不展开）

| 你要… | 去读 |
| --- | --- |
| 系统 API / 驱动 ops / report / 鉴权 | 流程说明 **§7** |
| 异常码与失败矩阵 | 流程说明 **§5** |
| 硬规则编号清单 | 流程说明 **§9** |
| 平台就绪与检查单 | 流程说明 **§8** |
| MediaHub 帧、HAL、Bridge 实现 | **驱动音频说明** |
| 字段级 ABI / 状态机 | 技术方案 |

**必须记住的 4 条（细节仍以流程 §9 为准）：**

1. 进房/退房经 linx；硬件与小程序不直调驱动 ops。  
2. `dial` / `incoming` / `prepare` / `join` 成功 ≠ 已出声；出声 = `report(active)` + MediaHub。  
3. `roomId` 仅微信创建；`sessionId` ≠ `roomId`；媒体键是 session + mediaToken。  
4. 微信房由**小程序**结束；linx 通知/返回错误；驱动 `release` 只释放本机 SDK。

---

## 5. 范围外

完整 ABI/DDL、容量、合规、SLA 及开放问题 **L1 / L4 / L8** 见技术方案与流程说明文首「范围外」表。本文不重复。

---

*User Story 提案 **v1.2.0**。故事与分工以本文为准；运行时与联调以流程说明 **v1.2.0** 为准；PCM 以驱动音频说明为准；契约以技术方案为准。*
