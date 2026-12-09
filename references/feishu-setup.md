# 飞书接入核对清单

面向：个人手机号注册、无企业认证、无公网 IP、只用长连接。

## A. 开发者后台（电脑浏览器）

1. 打开 `https://open.feishu.cn/app`
   **验证站点**：页面标题/文案应为"飞书开放平台"。若显示"Lark 开放平台"，你在国际版，应用会与手机上的飞书登录体系对不上。
2. 手机号登录 → 若无组织，先创建一个团队（免费、免认证，自己即管理员）
3. 「创建企业自建应用」（不是商店应用）→ 填名称（如"我的助手"）
4. 「添加应用能力」→ **机器人** → 添加
5. 「权限管理」→ 开通以下三项（缺一不可）：

   | 权限 | 用途 |
   |---|---|
   | `im:message` | 获取与发送单聊、群组消息 |
   | `im:message.p2p_msg:readonly` | 读取用户发给机器人的单聊消息 |
   | `im:message:send_as_bot` | 以应用身份发消息 |

6. 「事件与回调」→「事件配置」：
   - 订阅方式选 **「使用长连接接收事件」**（不要选"发送至开发者服务器"）
   - 「添加事件」→ 搜索 `接收消息` / `im.message.receive_v1`
7. 「版本管理与发布」→ 创建版本（`1.0.0`）→ **可用范围包含自己** → 申请发布 → 管理员审批（自己通过）→ 状态变「已发布」
   **这一步不做，前面 5/6 都不生效**，症状是机器人收不到任何消息。
8. 「凭证与基础信息」→ 复制 **App ID**（`cli_` 开头）与 **App Secret**（默认隐藏，点显示/复制）

## B. 凭证落盘（不要贴进聊天记录）

```powershell
# 交互式读取，secret 不回显；写 UTF-8 无 BOM（Node 读 JSON 时 BOM 会报错）
$appId  = Read-Host 'App ID'
$secStr = Read-Host 'App Secret（输入不显示）' -AsSecureString
$sec = [System.Net.NetworkCredential]::new('', $secStr).Password
$json = [ordered]@{ appId = $appId.Trim(); appSecret = $sec.Trim(); botName = '我的助手' } | ConvertTo-Json
[System.IO.File]::WriteAllText('D:\path\app-credentials.json', $json, (New-Object System.Text.UTF8Encoding($false)))
```

## C. 连接验证（先于写 connector 代码）

```js
// 1) 凭证 + 网络：code=0 才算通
POST https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal
     { app_id, app_secret }   → { code: 0, msg: 'ok', tenant_access_token }

// 2) 长连接接入点：确认站点选对了
POST {domain}/callback/ws/endpoint  { AppID, AppSecret } → { code: 0, data: { URL, ClientConfig } }

// 3) SDK 直接试连（注意 domain 必须同时传给 WSClient）
new (require('@larksuiteoapi/node-sdk').WSClient)({ appId, appSecret, domain }).start({ eventDispatcher })
// 成功日志：'get connect config success, ws url: wss://msg-frontier-...'
```

`data.URL` 的域名可以反映节点位置（如 `msg-frontier-sg` 是新加坡，国际版）。

## D. 首次真机联调

1. 插件装好，`GET /health` → `connection: connected`
2. 手机给机器人发一条消息 → 期望**被白名单拒绝**，但日志出现 `open_id=ou_xxx`（这是安全设计，不是 bug）
3. 把该 `open_id` 写进 `allowedOpenIds` → 重装插件
4. 再发 → 收到回复
5. 发一个需要提权的操作（如往工作区外写文件）→ 手机收到审批提示 → 回 `1` 放行 / `2` 拒绝 / 90 秒不回过期自动拒绝
6. 发 `/full` → 新会话可操作整台电脑；`/normal` 退回沙箱

## E. 常见故障对照

| 现象 | 检查 |
|---|---|
| 收不到任何事件 | 订阅方式是否"长连接"、事件是否已添加、**版本是否已发布** |
| `connection: failed` | 上表三项 + `domain` 配置（见 pitfalls 2/3） |
| 收到"未在白名单" | 把 `/health` 里的 `lastSeenOpenId` 加进白名单后重装 |
| 回复要等很久 | 正常：一次回复 = 一次完整的模型回合（10–60s），不是即时消息 |
| 一条长回复拆成多条 | 正常：单条上限 4000 字，按段落切分 |
