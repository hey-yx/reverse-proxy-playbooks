# `zyycn/codex-proxy-rs` 深度拆解报告

- **仓库**：https://github.com/zyycn/codex-proxy-rs
- **定位**：单进程、单副本的多 Provider 自托管 AI 网关（OpenAI Codex / xAI Grok / Google Antigravity + API Key 上游）
- **技术栈**：Rust Workspace + PostgreSQL + Redis + S3/R2 + Vue 3 前端（独立锁文件）
- **许可协议**：Apache-2.0
- **部署形态**：Linux `amd64/arm64` Docker Compose（`deploy/install.sh`，默认 `:8080`）或 macOS/Windows 二进制
- **AI 协作痕迹**：根目录内置 `AGENTS.md` 与 `.agents/`，模块边界和依赖方向极度适合 AI 代理按层修改。

---

## 1. 仓库目录与 Workspace 边界

| 路径 | 职责边界 |
| :--- | :--- |
| `backend/apps/gateway` | **唯一组合根**：加载顶层配置、初始化 Host 与存储，注册内置 Provider 与 Worker（接线入口 `src/bootstrap/server.rs`） |
| `backend/apps/plugin-cli` | `cpr-plugin package` 打包工具：仅依赖 SDK，不参与运行时加载 |
| `gateway-protocol` | 纯协议层：Responses / Messages / CPR 互联线协议、SSE 编解码与协议转换，**不依赖其他 workspace crate** |
| `gateway-core` | 核心执行层：`operation`、`canonical event`、请求快照、路由、admission、attempt 协调、交付边界与计量 |
| `gateway-admin` | 管理领域层：Key 用量、互联共享查询、审计语义、备份与历史保留策略 |
| `gateway-api` | 传输解码层：HTTP / WS / SSE 解码与交付、静态 Web UI；**不直接访问 Store 或具体 Provider** |
| `gateway-store` | 存储适配层：PostgreSQL、Redis、S3/R2、`pg_dump`；不拥有业务策略 |
| `gateway-egress` | 出口代理层：Host 与 Provider 共用的 HTTP / WebSocket 出口选择与绕过规则 |
| `gateway-host` | 宿主运行时：配置、日志、HTTP 生命周期、Worker 监督、系统更新与外部价格源 |
| `gateway-plugin/sdk` | 公开插件清单与线协议（异步收发通过可选 `io` feature 提供） |
| `gateway-plugin/runtime` | 插件包校验、能力适配、双向 RPC 与受管子进程生命周期 |
| `providers/openai` / `xai` / `antigravity` | 各平台独立 Bundle（OAuth / API Key / 目录 / 额度 / 原生传输），互不依赖 |
| `frontend` | Vue 管理端与 Key 用量页（独立 `package.json` / 锁文件） |
| `modules/ui`、`modules/plugins` | 可选 git submodule（对应独立仓库 `codex-proxy-ui`、`codex-proxy-plugins`），不进入宿主 Cargo/pnpm workspace |

---

## 2. 核心架构原则（可直接抄进自己项目）

1. **四条硬依赖铁律**：
   - `gateway-core` 不依赖 HTTP 客户端/服务器、DB、Redis 或具体 Provider。
   - Provider 之间**禁止互依赖**，也不决定跨 Provider fallback（跨渠道回退只由 Core 决定）。
   - `gateway-api` 只调用 Core/Admin 抽象；`gateway-store` 只实现端口。
   - 所有具体实现只在组合根 `backend/apps/gateway` 相遇。
2. **「入站协议 / 认证方式 / 上游协议 / Provider 身份」四维解耦**：
   - 同一个 `ProviderKind` 下可以有 OAuth 或 API Key 多种认证，也可以在入站 Responses 与上游 Messages 之间转换——绝不拿注册名当协议标识。
3. **部署时区与业务时间分离**：
   - 持久化、排序、协议传输与 TTL **全部使用 UTC 时间点或时长**；仅在 API Presenter 层按不可变的 `DeploymentTimeZone` 做日历边界换算，前端不自行解释绝对日期。
4. **插件安装的三态分离**：
   - 制品接受（install）、实例启动准入（admission）、发布生效（publish）是三个独立步骤，由 Host 管理受管子进程与资源回收，杜绝坏插件拖死宿主。
5. **审计与变更同事务**：
   - `gateway-admin` 产出审计意图，`gateway-store` 在同一数据库事务内写入变更差异、实体标识与 `revision`，避免状态改了但审计丢了。

---

## 3. 什么时候该借鉴它？

- **适合抄**：你想重构一个已经越长越乱的多渠道网关（比如 Python/Go 单仓 `if/else` 满天飞），需要清晰的 `protocol → core → admin → api → store` 分层和独立 `egress` 出口代理层。
- **不适合照搬**：个人自用 1~2 个渠道的小工具——PG + Redis + S3/R2 + Rust 插件子进程对你来说过重，此时优先参考 [codex-lb](./Soju06--codex-lb.md) 或单二进制 Go 网关。
