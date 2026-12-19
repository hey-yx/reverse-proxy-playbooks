# `cpamp-hq/cpamp` 深度拆解报告

- **仓库**：https://github.com/cpamp-hq/cpamp
- **定位**：CPA / `CLIProxyAPI` 的自托管控制面与可观测性看板（模型执行与上游鉴权始终留在 `CLIProxyAPI` 内）
- **技术栈**：Node/TS Monorepo（`apps/ingress`、`apps/manager-server`、`apps/runtime-supervisor`、`apps/web`）+ SQLite + Docker
- **许可协议**：MIT
- **核心版本**：`1.x Stable` 与 `v2 Preview`（面向 CPA `v8` Native）

---

## 1. 仓库目录与运行时组件

| 目录 | 职责边界 |
| :--- | :--- |
| `apps/ingress` | 统一入口层（`:18317`）：通过**随机隔离的控制前缀与推理前缀**把管理面流量和模型转发流量拆开 |
| `apps/manager-server` | 管理控制面 API：多渠道 OAuth 纳管、加密 Client Key 分发、Sub2API 多账号导入、JSONL 导入导出 |
| `apps/runtime-supervisor` | 运行时监督器：支持 **New Managed**（托管拉起 CPA `v8`）、**Adopt**（接管已有实例）、**External**（外接远端 CPA）三种拓扑 |
| `apps/web` | 可观测看板前端：实时/历史请求检索、延迟与缓存命中分析、脱敏失败诊断与成本图表 |
| `docker/`、`docker-compose*.yml` | 多架构 Docker 编排（含 bind/manager 分离示例） |

---

## 2. 值得直接抄的核心设计

1. **双交付形态（极佳的产品取舍）**：
   - **Full Mode（v2 Control Plane）**：完整控制面 + SQLite 持久化追踪 + 运行时监督，适合服务器自托管与多账号排障。
   - **Panel Lite（零开销单文件）**：只提供一个 `management.html`，直接挂在 CPA `:8317/management.html`（`panel-github-repository: https://github.com/cpamp-hq/cpamp`），零额外进程、零数据库。
2. **「不碰 Prompt 正文」的脱敏观测原则**：
   - CPAMP 从不读取或持久化用户的请求/响应 Prompt 正文；SQLite 只记录账号、Key、trace、延迟、缓存命中、Token 分布与**脱敏后的失败证据**，大幅降低自托管网关的数据泄露风险。
3. **控制面与推理面随机前缀隔离**：
   - Ingress 层面用隔离的随机前缀区分控制接口与推理端点，避免管理 API 与 `/v1/chat/completions` 混暴露在同一根路径下。
4. **`models.dev` 优先的分层计价体系**：
   - 成本归因拆解为 input / output / reasoning / cache / service-tier / long-context，定价来源按 **`models.dev` → LiteLLM → OpenRouter → 本地覆盖** 顺序回退，不再手写死一张容易过期的模型价格表。

---

## 3. 什么时候该借鉴它？

- **适合抄**：你的网关已经跑通转发，但**缺可观测性、失败归因、Token 成本核算与 Key 隔离**，尤其是基于 `CLIProxyAPI` 做二次运维封装时。
- **不适合照搬**：它本身不负责上游协议逆向或请求转换，上游适配和指纹对抗仍需参考 `CLIProxyAPI` / [codex-proxy-rs](./zyycn--codex-proxy-rs.md)。
