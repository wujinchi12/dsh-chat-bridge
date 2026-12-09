---
name: dsh-chat-bridge
description: 把手机聊天软件（飞书 / 企业微信 / 微信 / QQ）接到本机 DeepSeek Harness 上，实现"手机发指令、电脑执行"。覆盖通道选型、飞书长连接（无需公网 IP）、外部消息驱动 DSH 会话、工具审批转发到手机、无 UI 通道禁令、插件安装与编码陷阱，并附一键安装方式（DSH / Claude Code / Cursor / 任意 AI）。当出现以下需求时使用：远程指挥 DSH、用聊天工具当 DSH 入口、手机控制电脑、飞书/微信机器人接入、NAT 后面的本地服务对外收消息。Triggers: 手机控制电脑, 飞书机器人, 微信接入, 长连接, WebSocket, 审批转发, chat bridge, remote control DSH, NAT, 内网穿透.
---

# 把聊天软件接到 DSH 上

## 写在前面

这份东西来自一次真实的折腾。目标是"躺在床上用手机指挥电脑干活"，结果一晚上踩的坑比写的代码多：飞书国际版和国内版是两个站点、SDK 的两个客户端各有一套默认域、聊天窗口里根本显示不了选项框而那个工具没有超时……最后接上了，也把这堆经验留了下来。

如果你只是想"赶紧接上"，跳到第三节照做；如果你想少走弯路，**第五节和 `references/pitfalls.md` 才是这份技能最值钱的部分**。

---

## 一、先做通道选型（决定后面 80% 的工作量）

| 通道 | 能否双向 | 免公网 | 封号风险 | 门槛 |
|---|---|---|---|---|
| 飞书 自建应用 + 长连接 | ✅ | ✅ 官方 WebSocket，只使出站 | 无 | 个人手机号可注册，免费，自助 |
| 企业微信 智能机器人(API 模式) | ✅ | ✅ 有长连接（仅"智能机器人"，非自建应用） | 无 | 需"企业团队"，个人团队无入口 |
| 企微/公众号 自建应用回调 | ✅ | ❌ 必须公网回调 | 无 | 要域名/穿透；个人订阅号还有 5 秒被动回复限制 |
| 个人微信 hook（WeChatFerry 等） | ✅ | ✅ 本地注入 | **有，且会连坐** | 微信必须降级到指定旧版；仓库多已归档 |
| QQ 开放平台机器人 | ✅ | ✅ WebSocket | 无 | 个人需实名认证，审核约 3 天；单聊限 20 个体验用户 |

**怎么选**：要稳定、要长期用、不想承担封号 → **飞书长连接**。非"必须显示在微信里"不可 → 只能 hook，先想清楚代价。

## 二、架构（三段，缺一不可）

```
手机 App ──官方长连接(WebSocket，出站)──> 适配器插件(connector)
                                              │ 本机 HTTP + Bearer token
                                              ▼
                                     桥插件(bridge) ──> sessionController ──> DSH 会话
                                                                              │
手机 App <───────────── 回复、审批提示 ──────────────┘
```

两层插件而不是一个，是因为桥与通道无关：换通道只改 connector。

- **bridge**：暴露 `POST /prompt {sessionKey,text}` → 注入一条用户消息 → 等本轮结束 → 返回助手文本。这是整个方案的**技术核心**，先把它做出来并单独验证。
- **connector**：长连接收事件 → 白名单校验 → 调 bridge → 把回复发回。再挂审批转发。

关键的 DSH 注入链路（与 Web GUI 同源，不是私有后门）：

```
ctx.sessionController.create({cwd, agentPreset})
  → rename({sessionId,title})
  → state({sessionId})            // 记录 prompt 前的 cursor
  → prompt({requestId,sessionId,mode:'queue',content:[{type:'text',text}]})
  → wait({sessionId,afterSeq,timeoutMs,maxMessages})  // 取最新 assistant/message 的 text
```

细节与错误码见 `references/architecture.md`。

## 三、飞书接入的最短路径

1. `open.feishu.cn/app`（**注意域名，不要 larksuite.com**）→ 手机号登录 → 创建**企业自建应用**
2. 添加能力：机器人
3. 权限管理：`im:message`、`im:message.p2p_msg:readonly`、`im:message:send_as_bot` → 开通
4. 事件与回调 → 事件配置 → 订阅方式选**「使用长连接接收事件」** → 添加 `im.message.receive_v1`
5. 版本管理与发布 → 创建版本 → 申请发布 → 管理员审批（自己）→ **必须发布，否则前四步都不生效**
6. 凭证与基础信息 → App ID / App Secret

App Secret 不要贴进聊天记录：写一个本地脚本用 `Read-Host -AsSecureString` 读入并写文件。

完整核对清单见 `references/feishu-setup.md`。

## 四、必须遵守的硬约束（违反会出事）

1. **白名单是安全红线**：空白名单 = 拒绝所有人，并把发送者 id 记日志。任何能给机器人发消息的人，都能在这台电脑上执行命令。
2. **无 UI 通道禁止交互式工具**：聊天通道里**绝不能**让模型调用 `ask_user_question`、`exit_plan_mode`、plan 审批——这些要 GUI 作答，而审批/提问都没有内建超时，回合会**永久挂死**。做法：给该通道的会话注册专用 preset，首发轮次再附一段纯文本通道说明。
3. **审批必须有自建超时**：`approval/request` 是 Cordis waterfall，没有超时；answerer 不回复 = 工具和整轮都挂住。必须以秒级 resolve（超时/异常一律 `rejected`/`unavailable`）。
4. **只接管自己的会话**：`ctx.on('approval/request', handler, true)` prepend 之后，只处理本通道创建的 sessionId，其余 `await next()`，否则会抢走 Web GUI 的审批。
5. **默认沙箱，显式提权**：外部触发的会话用 `workspace-write`；需要全盘操作时按会话切 `permissionPreset: 'danger-full-access'`（首轮生效），并提供 `/normal` 退回。

## 五、踩坑清单（按症状查）

详见 `references/pitfalls.md`。最高频的四条：

| 症状 | 原因 | 修 |
|---|---|---|
| `1000040351 Incorrect domain name` | 应用建在 Lark 国际版，SDK 却在连飞书 | 配置 `domain: lark/feishu` 与应用归属一致 |
| 长连接永远连不上，但 token 有效 | SDK 的 `WSClient` 没传 `domain`（`Client` 传了不等于 `WSClient` 传了） | `new lark.WSClient({appId,appSecret,domain})` |
| 回合卡"等待人工确认" | 模型调了 `ask_user_question`（聊天通道没有那个 UI） | 专用 preset 移除该工具 + 首轮文字通道说明 |
| 装插件报 `ERR_PNPM_META_FETCH_FAIL` / 供应链校验失败 | profile 的 npm 私有源（本地技能市场）停了，与插件无关 | 先启动私有源再安装 |

## 六、验收标准（别用"应该能跑"结项）

- `GET /health` 两侧都 ok；适配器 `connection=connected`、`whitelist≥1`
- 新会话首轮带通道说明、**第二轮不带**
- 让它调用 `ask_user_question` → 回复"没有该工具"
- 触发一次真实审批：`pending=1` → 90 秒不回 → `settled(rejected, timeout)`，**轮次正常结束、文件确实没被创建**
- `/full` 会话查 `GET /session` 得 `permissionPreset=danger-full-access`，`/normal` 回 `workspace-write`
- 越界写入在沙箱模式下被拒、在全权模式下成功且可清理

## 七、安装 / 移植到别的 AI

**DSH（一行 PowerShell，放进当前项目的技能目录）**

```powershell
$d="$PWD\.agents\skills\dsh-chat-bridge"
New-Item -ItemType Directory -Force $d | Out-Null
Invoke-WebRequest "https://codeload.github.com/wujinchi12/dsh-chat-bridge/zip/main" -OutFile "$env:TEMP\cb.zip"
Expand-Archive "$env:TEMP\cb.zip" "$env:TEMP\cb" -Force
Copy-Item "$env:TEMP\cb\dsh-chat-bridge-main\*" $d -Recurse -Force
Remove-Item "$env:TEMP\cb","$env:TEMP\cb.zip" -Recurse -Force
```

**其他工具**：这个文件就是带 YAML 头的 Markdown，支持 skill 约定的放对应目录，不支持的当普通文档读。

| 工具 | 放哪里 |
|---|---|
| Claude Code | `%USERPROFILE%\.claude\skills\dsh-chat-bridge\SKILL.md`（或项目内 `.claude\skills\`） |
| Cursor / Windsurf | `.cursor\rules\` / `.windsurf\rules\` 下建 `.mdc`，头部写 `description` + `alwaysApply: false` |
| Copilot / Codex / Gemini CLI | 项目根 `copilot-instructions.md` / `AGENTS.md` / `GEMINI.md` 里加一段指向本文件 |
| 网页版（通义/豆包/Kimi/DeepSeek） | 新对话把本文件全文贴进第一条消息 |

**只要文件不装**：
```powershell
Invoke-WebRequest "https://raw.githubusercontent.com/wujinchi12/dsh-chat-bridge/main/SKILL.md" -OutFile "SKILL.md"
```

## 八、发布前的清理

- 删除 App Secret 文件、临时脚本、诊断产物
- 卸载实验插件（`remove_bundle`），确认 profile 的 `package.json` 无 `@local/*` 残留
- 端口释放（`/health` 不再响应）
- 本地不要留 `.git`：用 `gh api` 上传文件可以做到全程无仓库残留
