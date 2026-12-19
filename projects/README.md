# 开源项目深度拆解索引（`projects/`）

> 与 `topics/`（通用方法论）互补：这里按**单个真实开源仓库**拆解其目录边界、核心模块、数据流与踩坑点，方便 AI 在优化具体项目时直接参考真实工程实现。

## 已完成拆解（首批）

| 仓库 | 技术栈 | 核心看点 | 报告 |
| :--- | :--- | :--- | :--- |
| `zyycn/codex-proxy-rs` | Rust + PG/Redis/S3 + Vue | 四层硬依赖边界、独立插件 SDK、UTC/时区分离、三态插件发布 | [zyycn--codex-proxy-rs.md](./zyycn--codex-proxy-rs.md) |
| `cpamp-hq/cpamp` | TS Monorepo + SQLite | Full Mode / Panel Lite 双形态、脱敏观测、控制/推理随机前缀、`models.dev` 计价 | [cpamp-hq--cpamp.md](./cpamp-hq--cpamp.md) |
| `Soju06/codex-lb` | Python/FastAPI + Rust crates | 模块化 FastAPI 控制面、Rust 出口下沉、多维 Key 限流、`cache_isolation_probe` | [Soju06--codex-lb.md](./Soju06--codex-lb.md) |

## 下一批待拆解候选（来源：`topics/09-open-source-ecosystem.md`）

- [ ] `DaBinBinah/arena-ai-bridge` — CDP 同源流式 `fetch()` + Battle-Free UUIDv7 + `<client_tool_call>` 分片切分器
- [ ] `NextAgentX/qoder-trae-workbuddy-switch` — 6 作用域切号、原子写失败回滚与待办驱动概览
- [ ] `qixing-jk/all-api-hub` — 浏览器扩展侧 New-API/Sub2API 资产聚合、自动签到与比价
- [ ] `ldjx7/multi-agent-account-manager` — Tauri 2 + `Noise_XX` 加密 WS + 原生容器隔离 + 内置 `sing-box`
- [ ] `RobbsLuo/Coding2API` — 14 渠道统一网关、会话粘性与成长中心调度
- [ ] `dreamhunter2333/cloudflare_temp_email` — Cloudflare Email Routing + D1 分片存储 + `postal-mime` 解析
- [ ] `waw666waw666/RegisterHub` — 零依赖纯 Python Studio 工作台与 AI Agent 24 工具 DAG 引擎
