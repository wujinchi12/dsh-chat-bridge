# 架构与接口契约

## 1. 桥插件（bridge，通道无关）

Host-only Cordis 插件，`inject: ['sessionController']`，自己起 `node:http` 监听 `127.0.0.1`。

### HTTP 契约

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/health` | `{ok:true}`（免鉴权，只暴露状态） |
| POST | `/prompt` | `{sessionKey, text, permissionPreset?}` → `{reply, sessionId}` |
| GET | `/session?sessionKey=` | `{sessionKey, sessionId\|null, permissionPreset\|null}`，**严格只读**（不建会话、不改状态） |

鉴权：`Authorization: Bearer <token>`，用 `crypto.timingSafeEqual` 定长比较。

错误码（给适配器做降级用）：
`401 unauthorized` / `400 invalid_*` / `404 not_found` / `405 method_not_allowed` /
`409 input_required`（等人工输入或审批）/ `413 text_too_large` / `429 too_many_sessions|queue_full` /
`504 turn_timeout` / `502 empty_reply|turn_failed`。

`sessionKey` 语义：一个 key = 一个持久会话。同 key 串行排队（禁止并发注入），不同 key 独立。
标题建议 `📱bridge｜<key 前 24 字>`，用 `sessionController.rename()` 设置；**显式 rename 是 user-sourced，会 pin 住标题**，后续用户消息不会覆盖。

### 注入与回收

```js
const created = await ctx.sessionController.create({ cwd, agentPreset })
entry.sessionId = created.sessionId
await ctx.sessionController.rename({ sessionId, title })
const baseline = await ctx.sessionController.state({ sessionId })
const afterSeq = baseline.cursor
await ctx.sessionController.prompt({
  requestId: `bridge-${randomUUID()}`, sessionId, mode: 'queue',
  content: [{ type: 'text', text }],
})
const waited = await ctx.sessionController.wait({ sessionId, afterSeq, timeoutMs, maxMessages: 20 })
// 回复 = waited.output.records 里最新一条 assistant/message 的 text 块拼接
```

`@Remote` 装饰器只是打标记；Host 内部直接调用安全（`principalOf(undefined)` 会用 undefined）。
`wait` 的 `reason: 'input-required'` 即"等人工输入/审批"，应映射成 409。

### 权限与审批

- 会话默认 `permissionPreset: workspace-write` + `approvalPolicy: 'never'`
  - `never` 的语义是**自动拒绝**需要审批的动作（fail-closed），不是自动允许
  - 但 workspace-write 沙箱内的文件写/命令执行**不需要审批**，所以照样能干活
- `permissionPreset: 'danger-full-access'` 为显式 opt-in，只在会话**首轮**生效 → 想换模式必须新开会话
- 审批策略 `ask`：需要审批的动作会走 `approval/request` waterfall 等 answerer；**没有内建超时**

## 2. 适配器插件（connector）

`@larksuiteoapi/node-sdk` 的 `WSClient` + `EventDispatcher`，订阅 `im.message.receive_v1`。

```js
const domain = config.domain === 'lark' ? lark.Domain.Lark : lark.Domain.Feishu
const ws = new lark.WSClient({ appId, appSecret, domain, loggerLevel, autoReconnect: true,
  onReady, onError, onReconnecting, onReconnected })
await ws.start({ eventDispatcher: dispatcher })
```

必须做到的几件事：

1. **3 秒 ack**：handler 同步返回、网络工作 detached；按 `event_id`（+`message_id`）去重，飞书会重推。
2. **白名单**：`allowedOpenIds` 为空 → 拒绝所有人并把 `open_id` 写日志（用户据此填入）。
3. **长回复切分**：单条 4000 字，按段落边界切，注意不要劈开 surrogate pair（emoji）。
4. **会话映射**：`chat_id → sessionKey`（默认就是 chat_id）+ `session_id → chat_id`（审批反查用）。首轮进行中的审批要靠 `GET /session` 反查补齐。
5. **审批 answerer**：
   ```js
   ctx.on('approval/request', handler, true)   // 第三参 true = prepend
   // handler(req, next)：req.agent.id = sessionId, req.toolName, req.displayReason, req.signal
   // 命中自己的会话 → 发提示给手机 → 等回复 → return 'allowed-once' | 'rejected'
   // 其它一律 await next()
   ```
   答案枚举：`allowed-once | rejected | cancelled | unavailable`。
   超时 → `rejected`；`req.signal` abort → `cancelled`；发送失败 → **秒级** `unavailable`。
6. **主动推送**：单独一个 `POST /notify {text}`，只允许发给白名单用户；这样电脑侧能主动通知手机（任务完成、需要决策）。

## 3. 无 UI 通道的专用 preset

聊天通道没有选项框/审批弹窗，所以给这类会话注册一个**镜像 standard 但去掉交互工具**的 preset：

- 删掉 `@deepseek-ai/dsh-tool-ask-user` 行（`ask_user_question` 彻底不存在）
- 删掉 `planning` 组（plan 审批同样是交互 UI，会挂）
- persona/system 里加规则：这是纯文字通道；需要选择时用文字列 1/2/3 让用户回数字；需要确认时用文字请求确认
- 可通过 `ctx.agentPresets.register(def)` **运行时注册**，不写盘；插件卸载时 dispose
- 注册失败要能降级：新会话首轮文本前缀（`[通道说明｜来自手机文字聊天] …`）兜底

注意两个副作用（写进 README）：preset 不落盘，禁用插件后已记录 `bridge` 的会话冷恢复会找不到 preset；preset 的插件列表是 standard 的字面拷贝，DSH 升级后需核对。

## 4. 通道命令（推荐内置）

`/help` `/new` `/full` `/normal`：命令在适配器本地拦截、不进模型。
`/full`、`/normal` 必须**换新 sessionKey** 才生效（preset 只在首轮应用）。
