# 开源项目深度拆解索引（`projects/`）

> 与 `topics/`（通用方法论）互补：按**单个真实开源仓库**做**自包含快照拆解**（保留真实目录边界、协议格式、算法原理、坑点与取舍），确保即便上游仓库删除或失效，仍可直接供 AI 与开发者参考。

## 已完成拆解（10 篇 · 首批清单已全部清零）

| 仓库 | 技术栈 | 核心看点 | 报告 |
| :--- | :--- | :--- | :--- |
| `zyycn/codex-proxy-rs` | Rust + PG/Redis/S3 + Vue | 四层硬依赖边界、独立插件 SDK、UTC/时区分离、三态插件发布 | [zyycn--codex-proxy-rs.md](./zyycn--codex-proxy-rs.md) |
| `cpamp-hq/cpamp` | TS Monorepo + SQLite | Full Mode / Panel Lite 双形态、脱敏观测、控制/推理随机前缀、`models.dev` 计价 | [cpamp-hq--cpamp.md](./cpamp-hq--cpamp.md) |
| `Soju06/codex-lb` | Python/FastAPI + Rust crates | 模块化 FastAPI 控制面、Rust 出口下沉、多维 Key 限流、简洁度预算门禁 | [Soju06--codex-lb.md](./Soju06--codex-lb.md) |
| `DaBinBinah/arena-ai-bridge` | Node.js / Bun（原生 CDP） | 零 Playwright 依赖同源流式 `fetch()`、完整帧协议、ARC4 Battle-Free UUIDv7 | [DaBinBinah--arena-ai-bridge.md](./DaBinBinah--arena-ai-bridge.md) |
| `NextAgentX/qoder-trae-workbuddy-switch` | Rust (`crates/`) + Tauri + React | 3×2 共 6 作用域隔离、原子写失败回滚、待办驱动概览、桌面/Docker 双入口 | [NextAgentX--qoder-trae-workbuddy-switch.md](./NextAgentX--qoder-trae-workbuddy-switch.md) |
| `qixing-jk/all-api-hub` | TS + WXT 浏览器扩展 | 浏览器扩展复用会话聚合中转站余额/签到/比价、`knip` + 双端 E2E 门禁 | [qixing-jk--all-api-hub.md](./qixing-jk--all-api-hub.md) |
| `RobbsLuo/Coding2API` | Python/uv + SQLite + Vue | 14 渠道统一网关、多因子选号排序、过载不罚号、503 成因拆解、错误信封分路 | [RobbsLuo--Coding2API.md](./RobbsLuo--Coding2API.md) |
| `ldjx7/multi-agent-account-manager` | Tauri 2（Rust）+ React + `sing-box` | 原生协议直连 + WebView 回退、OS 容器隔离、二级中转链、多 Agent 群聊 | [ldjx7--multi-agent-account-manager.md](./ldjx7--multi-agent-account-manager.md) |
| `dreamhunter2333/cloudflare_temp_email` | CF Workers + D1 + `postal-mime` | 完整 D1 分片表结构、`receiveEmail`/`storeRawMail` 链路、JWT 对接规范 | [dreamhunter2333--cloudflare_temp_email.md](./dreamhunter2333--cloudflare_temp_email.md) |
| `waw666waw666/RegisterHub` | Python 标准库 + Playwright + SQLite | `tool_dag.py` 只读并发引擎、三级选型铁律、永久小时账本、双池与流式熔断 | [waw666waw666--RegisterHub.md](./waw666waw666--RegisterHub.md) |
