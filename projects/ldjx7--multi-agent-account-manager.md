# `ldjx7/multi-agent-account-manager`（叠号）深度拆解报告（自包含快照）

- **定位**：跨平台（macOS / Windows / Android / iOS）AI 助手多账号隔离、原生协议直连与多智能体群聊编排工作台
- **技术栈**：Tauri 2（Rust 后端 `src-tauri/src/`）+ React/TS/Vite 前端 + 内置 `sing-box`（桌面 sidecar / 移动端嵌入）+ 可选 Cloudflare Worker 同步服务（`sync-server-cf/`、`relay-worker/`）
- **许可协议**：Apache-2.0
- **自包含说明**：完整保留其模块拆分、协议通道选型、OS 级容器隔离方案与代理链设计，脱离原仓库也可复用。

---

## 1. 仓库目录与 Rust 核心模块（`src-tauri/src/`）

| 模块 | 职责 |
| :--- | :--- |
| `protocol_muse.rs` | **Muse（Meta）**：GraphQL 网关 + `Noise_XX_25519_AESGCM_SHA256` 加密 WebSocket + Protobuf 原生通道，受限时回退 WebView |
| `protocol_hark.rs` | **Hark**：`/api/conversations/main`、`/api/sync/poll`、`/api/messages/send` + 系统浏览器 PKCE Loopback OAuth |
| `protocol_cue.rs` | **Cue（Manus）**：`UserService`/`SessionService` RPC + Socket.IO 流式通道 + 多角色独立会话 |
| `protocol_xiaodou.rs` | **小豆（豆包）**：原生协议流式通道（手机号验证码 / 扫码 / Cookie） |
| `protocol_dot.rs` | **ChatGPT Dot**：OpenAI OAuth PKCE（`localhost:1455` 自动回调）+ 原生 `aeon` 协议 + `/backend-api/wham/usage` 限额同步 |
| `protocol_gemini.rs` / `protocol_client.rs` | 通用协议客户端抽象与统一事件输出 |
| `session_manager/` / `site_adapters.rs` | OS 原生 WebView 多账号容器隔离与自定义站点适配器 |
| `singbox_sidecar.rs` / `singbox_mobile.rs` / `proxy_bridge.rs` | 桌面端 `sing-box` sidecar 与移动端内置引擎，支持订阅解析与双层链式代理 |
| `group_orchestrator.rs` / `group_transport.rs` | 多账号群聊协作（并行讨论 / 评审流 / A2A 接力 / 指挥官派活 1–3 轮） |
| `mcp_bridge.rs` / `desktop_tools.rs` / `browser_bridge.rs` | 对外暴露 Local MCP Server（`127.0.0.1` `/mcp` Bearer 鉴权）、对内接外部 MCP Client、10 项电脑操控工具与浏览器伴侣扩展桥接 |
| `im_channel.rs` / `self_hosted_sync.rs` / `sync_bundle.rs` | 微信 iLink / QQ 机器人接入与端到端加密多端同步 |
| `storage.rs` / `observability.rs` / `updater.rs` | 本地持久化、可观测性与 `SHA-256` 校验覆盖更新 |

根目录配套组件：`browser-extension/`（Chromium 伴侣扩展）、`sync-server/` & `sync-server-cf/`（自建同步服务端，支持 Cloudflare 部署）、`relay-worker/`（中继 Worker）。

---

## 2. 最值得抄的 4 个工程设计

1. **「原生轻量协议 + 异常平滑回退 WebView」**：
   - 把高频收发和额度查询放在原生协议通道里跑（几乎不占内存），遇到登录/验证码/风控页再拉起对应账号的隔离 WebView，彻底打破“多开 10 个浏览器吃光 16GB 内存”的死结。
2. **OS 原生级多账号容器隔离**：
   - macOS / iOS（17+）：独立 UUID `WKWebsiteDataStore`。
   - Windows：独立 WebView2 `UserDataFolder`。
   - Android：独立 WebView `MULTI_PROFILE`。
3. **内置 `sing-box` + 二级前置中转 + 粘性占位符**：
   - 宿主机不必开系统代理即可走 `前置线路 → 落地 IP` 双层链式代理，并支持 `{account}` / `{session}` / `{rand}` 三种粘性/轮换模板。
4. **「同代理仅保活当前账号」防连坐策略**：
   - 共用同一出口代理的同平台账号在切号时自动释放旧活跃窗口，仅已配动态轮换代理的账号允许后台并发保活，降低同 IP 并发风控。
