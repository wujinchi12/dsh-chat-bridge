# 踩坑清单（症状 → 原因 → 修法）

按"实际消耗时间"排序。每条都是 2026-11 那次真实落地中踩到的。

## 1. 回合永久挂死，用户看到"等待人工确认"

**症状**：手机发消息后长时间无响应；再发一条会收到"上一个任务还在等待人工确认/输入"。
会话日志结尾是 `tool/call ask_user_question`，没有 `tool/end`。

**原因**：模型调用了 `ask_user_question`（或 `exit_plan_mode`、plan 审批）。这些工具靠 Web GUI 渲染选项框作答，聊天通道没有 UI，而**用户提问与审批都没有内建超时**，所以永远等下去。

**修**：给该通道注册专用 preset（删 `tool-ask-user` 行、删 `planning` 组、system 里禁止交互工具），再加首轮文字通道说明兜底。已挂死的会话不会自动恢复：重启/重载创建它的插件（agent 随之 dispose），或让该聊天 `/new` 换 key。

## 2. `1000040351 Incorrect domain name`

**原因**：应用建在 **Lark 国际版**（`open.larksuite.com`）上，而 SDK 默认连飞书（`open.feishu.cn`）。判断依据：后台页面写"Lark 开放平台"= 国际版，写"飞书开放平台"= 国内版。

**诊断**（决定性，别猜）：
```js
// POST 两端点，看哪个 code=0 且有 data.URL
[ 'https://open.feishu.cn', 'https://open.larksuite.com' ].forEach(async (base) => {
  const r = await fetch(base + '/callback/ws/endpoint', { method: 'POST',
    headers: { 'Content-Type': 'application/json', locale: 'zh' },
    body: JSON.stringify({ AppID: appId, AppSecret: appSecret }) })
  console.log(base, await r.text())
})
```

**修**：配置 `domain: 'lark' | 'feishu'` 与应用归属一致；或干脆把应用建回到你要用的那一侧（手机装的是"飞书"就用 .cn）。

## 3. 凭证有效、事件订阅也开了，长连接还是连不上

**原因**：SDK 里 `new lark.Client({domain})` 传了 domain，但 `new lark.WSClient({...})` **没传**。WSClient 自己走默认域，于是永远打到错误站点。

**修**：显式给 WSClient 也传 `domain`。这类"同一 SDK 两个客户端各有一套默认值"的地方要逐个检查。

## 4. 想用飞书交互卡片按钮做审批 —— 做不了

**原因**：SDK README 与源码都确认：**长连接模式只支持事件订阅，不支持回调订阅**；卡片按钮走的是回调（`card.action.trigger`），WS 收帧时只分发 `MessageType.event`，card 帧直接丢弃。

**修**：退化为文字审批（回 `1` 允许 / `2` 拒绝）。先查文档再动手，能省一次返工。

## 5. 审批接上了，但会话还是会挂（不是超时）

**原因**：`approval/request` 是**多 answerer 竞争的 waterfall**，且**没有内建超时**。如果 answerer 内部某条路径（发消息失败、映射查不到）没有 resolve，工具和整轮就一直挂着。

**修**：
- 只接管命中自己会话的请求，其余 `await next()` 交还 GUI
- 任何异常/发送失败都在**秒级** resolve 成 `unavailable`，不要等超时
- 自建 `approvalTimeoutMs`（如 90s）→ `rejected`
- 监听 `req.signal` abort → `cancelled`
- 加集成测试：用真实会话触发一次审批，断言 `pending=1` → 超时 → `settled(rejected)`、pending 归零

## 6. 会话映射遗漏导致审批被委托给 GUI

**症状**：适配器 `/health.pendingApprovals` 一直是 0，但会话确实卡着。

**原因**：只给"生产管线"记录 `sessionId → chatId`，而自测/旁路管线用了未跟踪的桥客户端，它创建的会话审批反查为空 → `next()` → GUI 没人点 → 挂死。

**修**：所有创建会话的路径共用同一个 tracked 客户端；首轮进行中的审批用 `GET /session?sessionKey=` 反查补齐。

## 7. `install_bundle` 报 `already-installed`，改了代码却没生效

**原因**：`install_bundle` 按**目标路径**判重，不看版本号；配置行是在安装时组合进 profile 的，文件热替换不等于配置生效。

**修**：`remove_bundle <包名>` → `install_bundle <目录>`；或每次改动把 `package.json` 版本 +1。只改 README 不用装。

## 8. 装插件报 `ERR_PNPM_META_FETCH_FAIL` / 供应链校验失败

**原因**：profile 的 `.npmrc` 把某个 scope 指向了本机私有源（本地技能市场），**私有源没启动**。报错看起来像插件 bug，实际是源不可达。任何 `install_bundle` 都会中招。

**修**：先把私有源拉起来（例如 `python market.py serve --port 4873`），确认 `http://127.0.0.1:4873/index.json` 可访问；再装。

## 9. 新建会话的 cwd 导致沙箱内 pwsh 报 `SetNamedSecurityInfoW failed (Win32 5)`

**原因**：Windows 下新建目录没有继承当前用户的显式完全控制项（缺 WRITE_DAC/WRITE_OWNER），沙箱授权失败；文件工具仍正常，只有 pwsh 挂。

**修**：跑 DSH 的 `diagnose-windows-sandbox-acl` 技能里那个官方脚本（unconfined）修该目录，`nextAction=verify_original_confined_operation` 后复测。留意：目录删了重建会复发。

## 10. PowerShell 5.1 跑中文 `.ps1` 一堆语法错

**原因**：脚本是 UTF-8 **无 BOM**，5.1 按 GBK 解码 → 中文变乱码 → 乱码字节被当成引号/括号。

**修**：写 `.ps1` 时带 UTF-8 BOM（`UTF8Encoding($true)`），或 `.cmd` 里优先用 `pwsh` 启动，或脚本内容全用 ASCII。

## 11. 会话日志读不出来 / 只读到第一行

**原因**：`~/.dsh/sessions/<workspace>/<session>/session.v4.jsonl.zstd` 是**多帧拼接的 zstd**（每次 append 一帧）。`zstdDecompressSync(整个文件)` 只解第一帧。

**修**：按 magic `28 B5 2F FD` 切帧逐帧解压再拼接：
```js
const M = Buffer.from([0x28,0xb5,0x2f,0xfd]); const offs = []
for (let i = 0; i <= buf.length - 4; i++) if (buf[i]===M[0]&&buf[i+1]===M[1]&&buf[i+2]===M[2]&&buf[i+3]===M[3]) offs.push(i)
```
（Node 22.15+/24 才有 zstd。）

## 12. 沙箱边界不是 cwd，而是"会话的工作区"

**现象**：把 cwd 指到子目录后，连工作区根目录都写不进去；用户以为"沙箱只限制了那个子目录"。

**原因**：写沙箱以会话工作目录（cwd）为根；cwd 收缩，可写范围跟着收缩。

**修**：先想清楚"手机指令要能干多少活"，再定 cwd。要动整个项目 → cwd 设为项目根；要只跑实验 → 独立子目录。

## 13. 本地服务对外收消息需要公网，而校园网/家庭网没有

**结论**：先实测网络，别假设。
```
ipconfig  → IPv4 是否 10.x/192.168.x（私有）
          → IPv6 是否 fc00::/7（ULA，也是私有）
```
私有地址 + 出站 443 通 ⇒ 只能用"长连接/轮询"型通道，不要走回调；必走回调时才考虑内网穿透（校园网还常有"禁止私搭服务"的规定）。
