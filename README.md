# 手机下指令，电脑干活

一份踩过坑的接入笔记：**把飞书 / 微信 / 企业微信接到本机 DeepSeek Harness 上**。

2026 年 11 月的一个晚上，我想躺在床上用手机指挥电脑干活。折腾到凌晨，飞书接通了，中间踩了一路坑。第二天把过程整理成技能，本地代码删干净，于是有了这个仓库。

它不只是讲"怎么做"，更想帮你**别把时间浪费在我浪费过的地方**。

---

## 三条最贵的教训（先看这个，能省你一晚上）

**1. 千万别让 AI 在聊天窗口里弹选项框。**
`ask_user_question`、plan 审批这类工具是给桌面 GUI 用的。聊天通道没有那个界面，而**它们没有超时**——回合会永远停在那儿等你回答，你只会看到一句"等待人工确认"，然后就没了下文。这个坑我踩了两次才发现。解法：给这类会话单独注册一个去掉交互工具的 preset。

**2. 免不免公网，看这个通道有没有长连接。**
飞书自建应用支持官方 WebSocket 长连接，只使出站连接——你电脑在 NAT 后面、校园网里、没有公网 IP，照样能收消息。反过来，走 HTTP 回调的通道（企微/公众号自建应用）就必须有公网可达地址。这一条决定你要不要折腾内网穿透。

**3. SDK 的 `domain` 要一个一个客户端传。**
飞书 SDK 里 `Client` 和 `WSClient` 是两个对象，各自有默认域。你给 `Client` 传了 `domain` 不等于 `WSClient` 也传了——漏一个就永远连不上，而报错信息（`1000040351 Incorrect domain name`）会一路把你带到"是不是订阅开关没开"的错误方向。

---

## 里面有什么

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 技能本体：通道选型对比 → 三段架构 → 飞书最短路径 → 5 条硬约束 → 验收标准 |
| `references/architecture.md` | 接口契约：桥的 HTTP API、`sessionController` 注入链路、审批 waterfall、无 UI 通道专用 preset |
| `references/pitfalls.md` | **13 条踩坑**：症状 → 原因 → 修法（域名不一致、WSClient 漏传 domain、交互工具挂死会话、审批无超时、install 判重、私有源停摆、Windows ACL、UTF-8 BOM、多帧 zstd 日志…） |
| `references/feishu-setup.md` | 飞书开发者后台逐项核对清单 + 凭证落盘 + 连通性三段式验证 |

---

## 怎么装

### 方式一：DSH（一行 PowerShell，推荐）

把技能直接放进当前项目的技能目录，新开会话就能用：

```powershell
$d="$PWD\.agents\skills\dsh-chat-bridge"
New-Item -ItemType Directory -Force $d | Out-Null
Invoke-WebRequest "https://codeload.github.com/wujinchi12/dsh-chat-bridge/zip/main" -OutFile "$env:TEMP\cb.zip"
Expand-Archive "$env:TEMP\cb.zip" "$env:TEMP\cb" -Force
Copy-Item "$env:TEMP\cb\dsh-chat-bridge-main\*" $d -Recurse -Force
Remove-Item "$env:TEMP\cb","$env:TEMP\cb.zip" -Recurse -Force
```

装到全局（所有项目都能用）：把 `$d` 换成 `"$env:USERPROFILE\.dsh\skills\dsh-chat-bridge"`。

### 方式二：git / gh

```bash
git clone --depth 1 https://github.com/wujinchi12/dsh-chat-bridge.git
# 或者
gh repo clone wujinchi12/dsh-chat-bridge
```

> 如果你这台机器的 git 报 `schannel: SEC_E_NO_CREDENTIALS`（Windows 上偶发），用方式一或方式三绕开。

### 方式三：只要文件，不装

```powershell
# 单个文件
Invoke-WebRequest "https://raw.githubusercontent.com/wujinchi12/dsh-chat-bridge/main/SKILL.md" -OutFile "SKILL.md"
```
```bash
# macOS / Linux
curl -L https://raw.githubusercontent.com/wujinchi12/dsh-chat-bridge/main/SKILL.md -o SKILL.md
```

### 方式四：给别的 AI 用

`SKILL.md` 就是个带 YAML 头的 Markdown。支持 skill 约定的工具放对应目录；不支持的，当普通文档喂给它就行。

| 工具 | 放哪里 | 说明 |
|---|---|---|
| **DeepSeek Harness** | `<项目>\.agents\skills\dsh-chat-bridge\SKILL.md` | 新开会话生效，按描述自动触发 |
| **Claude Code** | `%USERPROFILE%\.claude\skills\dsh-chat-bridge\SKILL.md` 或项目内 `.claude\skills\` | 重启会话 |
| **Cursor** | `.cursor\rules\dsh-chat-bridge.mdc` | 在头部加 `alwaysApply: false` + `description`，按需触发 |
| **Windsurf** | `.windsurf\rules\` | 同上 |
| **GitHub Copilot (VS Code)** | `.github\copilot-instructions.md` 里加一行指向本文件 | 或直接内联核心结论 |
| **Codex CLI / OpenAI Agents** | 仓库根 `AGENTS.md` 里写"涉及聊天接入时先读 docs/dsh-chat-bridge.md" | 也可直接把文件内容作为上下文 |
| **Gemini CLI** | 项目根 `GEMINI.md` | 同上 |
| **网页版（通义/豆包/Kimi/DeepSeek）** | 开新对话，把 `SKILL.md` 全文贴进第一条消息 | 最省事，不用配置 |

> 路径是各工具当前的约定，版本不同可能微调；核心只有一句：**让它能读到这份 SKILL.md**。

---

## 这个仓库不包含

- 任何凭证、App Secret、token（全部脱敏）
- 完整的可运行插件代码（只有接口契约和关键片段——代码要贴着你的环境和 DSH 版本长）
- 你的个人路径、账号、网络信息

## 维护提醒

- 方案依赖 DSH 的 `sessionController` / `approval/request` waterfall / `agentPresets`，DSH 升级后建议复核一遍接口签名
- 无 UI 通道的 preset 是标准 preset 的镜像拷贝，标准 preset 变了要同步
- 审批、提问这类"等待人工"的机制默认**没有超时**，任何转发实现都必须自己加超时兜底

---

自己要怎么改都行，随便用。
