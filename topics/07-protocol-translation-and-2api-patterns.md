# 07 · 协议转换、`2api` 网关与桌面端逆向模式

> 核心参考：`QuantumNous/new-api`、`router-for-me/CLIProxyAPI`、`workbuddy2api-hub`、`raccoon2api`、`trae2api`、`Trae-Proxy`、`Xerxes-2/clewdr`。

---

## 1. 双向代理架构：`2api` vs `Client-Proxy`

围绕桌面端与 IDE 助手的逆向反代，开源生态主要演化出两种互补模式：

| 模式 | 数据流向 | 典型用途 | 代表做法 |
| :--- | :--- | :--- | :--- |
| **`2api`（转出适配）** | 标准客户端 → 反代网关 → 目标私有协议 | 将锁在桌面/Web 端或 CLI 工具里的模型与额度，包装成标准 OpenAI / Anthropic / Responses API | `CLIProxyAPI`、`workbuddy2api-hub`、`raccoon2api`、`trae2api`、`clewdr` |
| **`Client-Proxy`（劫持重定向）** | 官方 IDE/桌面端 → 本地代理 → 自定义后端 | 绕过官方客户端对 Base URL 的限制，将 IDE 内部流量无缝路由到 `new-api` / 私有模型 | `Trae-Proxy`、`mitmproxy` Addon |

---

## 2. 桌面端凭证提取与热重载机制

直接复用官方桌面端登录态时，硬编码静态 Token 很快会因后台自动续期而失效。成熟项目普遍采用：

1. **本地凭证监听与热重载**
   * 自动定位官方客户端本地存储的认证文件（如 `auth.json`、`iCubeAuthInfo` 等加密/明文配置）。
   * 通过文件监听（`fsnotify` / `watchdog`）或按需读取实现 **Token 热重载**：桌面端在后台刷新登录态后，反代网关无需重启即可无缝生效。
2. **主动续期（`ExchangeToken`）与负缓存**
   * 若已知上游刷新接口，由网关按 `expires_at - buffer` 定时轮换刷新 `access_token`（注意与入口调度并发加锁，防止同账号并发刷新引发旧 Token 提前失效）。
   * 对已返回 `401` 或超额的凭证建立**短时负缓存**（Negative Cache），避免无效凭证在高频请求下被重复打向上游。

---

## 3. 多协议互转与 SSE 流式兜底

不同上游（OpenAI ChatCompletions、Anthropic Messages、Responses API、Google `parts` 结构或私有 RPC）在消息结构与流式事件上差异极大，网关转换层需重点处理 4 个细节：

1. **请求体结构映射**
   * 统一抽象内部 `CanonicalMessage`（`role`、`content`、`tool_calls`、`tool_call_id`），再按目标上游适配器转换为特定格式（如将纯文本 `content` 拆分为多模态 `parts` 数组）。
2. **Tool Calls 透传与状态对齐**
   * 适配 AI 编程助手（Cursor / Claude Code / Cline）时，必须完整保留流式 `tool_calls` 的 `index`、`id`、`function.name` 与增量 `arguments` 分片，不可只转发纯文本 `delta.content`。
3. **SSE 结束帧鲁棒兜底**
   * 部分上游非标 SSE 流在异常截断或正常结束时，可能漏发 `finish_reason: "stop"` 或末尾 `data: [DONE]`，导致下游 SDK 无限挂起。
   * **工程基线**：在网关流式转发器中维护 `sent_done` 与 `has_finish_reason` 状态位；当上游 EOF 关闭连接但未收到结束标记时，由网关主动补发一个收尾 chunk 与 `data: [DONE]\n\n`。
4. **双区 / 多环境协议抽象**
   * 针对存在国内版（CN）与国际版（INTL）差异的目标服务，将上游域名、鉴权头（如 `x-ide-token` vs `Authorization`）与模型 ID 映射表抽离为独立 `ProviderProfile`，禁止在业务逻辑中散落 `if/else`。

---

## 4. 精细化冷却与一账号一出口槽位

借鉴 `workbuddy2api-hub` 与 `new-api` 的调度实践：

* **解析 `Retry-After`**：上游返回 `429` 时优先读取响应头 `Retry-After`（秒数或 HTTP-date）写入该凭证的 `cooldown_until`，未提供时再回退到指数退避 + 随机抖动。
* **一账号一代理槽位 + 设备隔离**：为号池中的每个凭证持久化绑定专属的 `(proxy_url, device_id, user_agent_profile)` 三元组，切忌多个高频账号共用同一动态出口与同一设备指纹。

---

## 5. 原生协议直连、WebView 容器隔离与轻量双模（参考 `ldjx7/multi-agent-account-manager`）

相比只靠无头浏览器多开（内存极高）或单纯 HTTP 逆向（遇复杂风控容易断），多账号桌面/移动端工作台（如「叠号」）演化出了一套更均衡的工程模式：

1. **三层加密/实时协议直连 + 异常回退 WebView**
   * 对支持长连接或私有信封的上游，直接实现原生协议轻量会话（如 GraphQL + `Noise_XX_25519_AESGCM_SHA256` 加密 WebSocket + Protobuf、RPC + Socket.IO、`aeon` 等），仅在登录授权、验证码或风控受限时平滑回退至内置 WebView，显著降低内存占用。
2. **OS 原生多账号容器隔离**
   * macOS / iOS（17+）：为每个账号分配独立 UUID 的 `WKWebsiteDataStore`。
   * Windows：独立 WebView2 `UserDataFolder`。
   * Android：独立 WebView `MULTI_PROFILE`。
3. **系统浏览器 PKCE + Loopback OAuth 免粘贴登录**
   * 拉起系统默认浏览器完成授权，通过本地回环回调（如 `localhost:1455`）自动接住 `code` 并写入隔离容器 Cookie，避免让用户手动抓包复制 Token。
4. **双层链式代理与粘性会话模板**
   * 支持 `前置线路 → 落地 IP` 二级中转（无需全局开系统代理即可经前置节点访问落地代理）。
   * 支持动态代理占位符模板：按账号固定 `{account}`、按会话粘性 `{session}`、每次请求换 IP `{rand}`，并配合「同代理仅保活当前活跃账号」减少同 IP 并发风控。
