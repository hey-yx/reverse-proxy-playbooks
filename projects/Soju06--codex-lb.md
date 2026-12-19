# `Soju06/codex-lb` 深度拆解报告

- **仓库**：https://github.com/Soju06/codex-lb
- **定位**：Codex / ChatGPT 多账号负载均衡代理网关（含用量追踪、Web 看板与多维 API Key 限流）
- **技术栈**：**Python（FastAPI + SQLAlchemy）+ Rust 混合工作区（`crates/`）** + 前端 + SQLite/DB
- **部署形态**：Docker（`ghcr.io/soju06/codex-lb:latest`，`:2455` 主服务 + `:1455` OAuth 回环回调）、`uvx codex-lb` 或 `nix run`
- **AI 协作痕迹**：根目录同时包含 `AGENTS.md`、`CLAUDE.md`、`.agents/`、`.claude/`、`PRINCIPLES.md` 与 `openspec/`，是极典型的 AI 规范驱动工程仓。

---

## 1. 仓库目录与混合架构

### Python 控制面与业务模块（`app/modules/`）
| 模块 | 职责 |
| :--- | :--- |
| `accounts` / `oauth` / `auth_providers` | 多账号纳管、OAuth 登录与回环回调（`:1455`） |
| `proxy` / `sticky_sessions` / `limit_warmup` | 代理转发、会话粘性与限流预热 |
| `api_keys` / `firewall` / `dashboard_roles` / `dashboard_users` | 多维 Key 限流（token / cost / credits / window / model）、防火墙与 Dashboard 权限（密码 + 可选 TOTP） |
| `quota_planner` / `rate_limit_reset_credits` / `cache_isolation_probe` | 配额规划、重置额度计算与**缓存隔离探测** |
| `usage` / `request_logs` / `telemetry` / `audit` / `reports` | 28 天趋势、成本与审计日志 |
| `model_sources` / `read_snapshots` / `automations` | 上游可用模型自动同步、读快照与自动化任务 |

### Rust 高性能数据面（`crates/`）
- `codex-lb-egress` / `codex-lb-egress-worker`：独立出口请求执行与隔离 worker
- `codex-lb-protocol` / `codex-lb-responses`：Responses 协议解析与编解码

---

## 2. 关键实战细节与坑点（Gotchas）

1. **Codex CLI 客户端配置坑**：
   - 在 `~/.codex/config.toml` 对接时，`name` 必须写小写 `"openai"`（2026-05-23 后旧的大写 `"OpenAI"` 会导致部分模型解析失败与远程 `/responses/compact` 异常）。
2. **远程首次访问保护**：
   - 远端首次打开面板需要一次性 bootstrap token，避免刚部署完裸奔在公网被直接接管。
3. **Python 业务 + Rust 出口混合形态**：
   - 用 Python 快速迭代复杂的管理面、配额规划、报表与审计，把高并发敏感的出口与协议处理下沉到 4 个轻量 Rust crate，兼顾开发效率与转发稳定性。
4. **专设 `cache_isolation_probe` 模块**：
   - 在多账号共享池里主动探测缓存隔离边界，避免不同 Key / 会话之间的提示词缓存意外串扰。
5. **可机检的简洁度预算（`PRINCIPLES.md` + `.github/simplicity-budgets.toml`）**：
   - 规定 README 顶级章节数、`.env.example` 配置项和 Dashboard 导航栏都有硬上限，新功能必须默认关闭或零配置可用，防止项目越改越臃肿（配合 AI 编程时尤其管用）。

---

## 3. 什么时候该借鉴它？

- **适合抄**：你的项目是 Python（FastAPI）技术栈，想参考**清晰的 `app/modules/` 模块拆分**、**按 token/cost/window/model 多维 Key 限流**、**`uvx` 一行分发**，或者想逐步把 Python 网关的出口层抽成 Rust crate。
