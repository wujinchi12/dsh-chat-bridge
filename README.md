# dsh-chat-bridge

一个 DSH（DeepSeek Harness）技能：**把手机聊天软件接到本机 DSH 上**——手机发一句话，电脑上的 agent 执行，结果回到手机。

不是理论文档，是 2026-11 一次真实落地的完整复盘，包含 13 条用掉最多时间的坑。

## 适用场景

- 想在手机上远程指挥电脑上的 DSH（不在电脑前也能下指令）
- 自己电脑在 NAT / 校园网后面，没有公网 IP，但又想用聊天工具当入口
- 要给聊天通道加"工具审批"（手机上点同意/拒绝）
- 飞书 / 企业微信 / 微信 / QQ 机器人接入的选型与实现

## 内容

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 技能本体：通道选型对比 → 三段架构 → 飞书最短路径 → 5 条硬约束 → 验收标准 |
| `references/architecture.md` | 接口契约：桥的 HTTP API、`sessionController` 注入链路、审批 waterfall、无 UI 通道专用 preset |
| `references/pitfalls.md` | **13 条踩坑**：症状 → 原因 → 修法（域名不一致、WSClient 漏传 domain、交互工具挂死会话、审批无超时、install 判重、私有源停摆、Windows ACL、UTF-8 BOM、多帧 zstd 日志…） |
| `references/feishu-setup.md` | 飞书开发者后台逐项核对清单 + 凭证落盘 + 连接验证三段式 + 首次联调 |

## 核心结论（先看这三条）

1. **聊天通道里绝不能调用交互式工具**（`ask_user_question`、plan 审批）。它们没有内建超时，会把整个回合永久挂死——这是本次踩到的最贵的坑。
2. **能不能免公网，取决于通道有没有长连接**。飞书自建应用支持官方 WebSocket 长连接（只使出站），NAT 后面照样能用；走回调的通道才需要公网/IP 穿透。
3. **SDK 的 domain 要传给每一个客户端**。`Client` 传了不等于 `WSClient` 传了，漏一个就永远连不上，而报错会误导你去查订阅开关。

## 用作技能

放到 DSH 的技能目录（如 `<workspace>/.agents/skills/dsh-chat-bridge`），目录名与 `SKILL.md` 的 `name` 保持一致即可被检索到。

> 内容已脱敏：不含任何凭证、个人信息或本机路径。
