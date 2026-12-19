# `RobbsLuo/Coding2API` 深度拆解报告（自包含快照）

- **定位**：14 渠道统一多协议 AI 网关（WorkBuddy Code 国内/国际、TRAE SOLO、Qoder、CodeArts、GitHub Copilot、小浣熊、灵犀、OfficeAce、Qwen Code、MiniMax Code、OpenCode Zen/Go、Kilo 等）
- **技术栈**：Python 3.12+（`uv`）+ SQLite + Vue/Node 24+（`pnpm`）+ Docker（支持 `amd64/arm64`）
- **部署注意**：Docker 必须使用 named volume（`coding2api-data`），**禁止**在 macOS 上 bind mount `./data:/app/data`（virtiofs 上 SQLite 易损库）；本地必须用 `python -m src.main` 启动以持有 `data/.instance.lock` 单实例锁。
- **自包含说明**：完整沉淀其模块划分、核心协议层抽象、调度排序与可靠性设计，不依赖原仓库存活。

---

## 1. 模块结构（`src/`）

| 路径 | 职责边界 |
| :--- | :--- |
| `src/main.py` / `instance_lock.py` / `config.py` / `runtime_settings.py` | 进程入口、单实例锁、`.env` 与 110 项 DB 覆盖热配置（DB 优先级高于 `.env`） |
| `src/provider/base.py` | **中立事件层**与 Provider 统一契约接口 |
| `src/provider/<name>/` | 各渠道独立适配（`codebuddy`、`trae`、`qoder`、`codearts`、`copilot`、`raccoon`、`lingxi`、`officeace`、`qwen_code`、`minimax_code`、`opencode_go`、`zen`、`kilo`、`gemini_cli`、`generic`） |
| `src/provider/auth_state.py` / `token_expiry.py` / `probe_failure.py` / `proxy.py` | 鉴权状态、到期预刷新、探测失败归因与单凭证代理绑定 |
| `src/engine/` / `sorting.py` / `model_alias.py` / `model_match.py` | 调度引擎、健康度排序、模型别名映射（支持 `模型@渠道` 强制路由） |
| `src/api/` / `compat/` | 多协议出口：`/v1/chat/completions`、`/v1/completions`、`/v1/responses`、`/v1/messages`、`/v1beta/models/{m}:{generateContent,streamGenerateContent}`、`/v1/tools/search` |
| `src/key_quota.py` / `security/` / `audit/` / `stats/` / `pricing.py` | API Key 配额、限流/CSRF/Host 白名单、审计日志、脱敏统计（明细 45 天 / 小时汇总永久）与刊例价估算 |
| `src/tasks/` / `upstream_status.py` | 定时签到、成长任务与上游故障聚合（**只解释原因，不直接干预调度**） |

---

## 2. 最值得抄的 5 个工程设计

1. **多因子固定优先级选号排序**：
   `免费渠道 → 在途请求最少 → 最快到期额度 → 健康度 / 冷却状态 → 剩余积分 → 同分按 id`；自定义权重（`-1000..1000`）**只在同一健康档内重排**，不会把病号顶到前面。
2. **错误分类与三态健康度**：
   - 将上游异常精确映射到「冷却时长 + 作用域」（账号级 vs 模型级 vs 渠道级）。
   - 特定过载码（如 `11134`）按排队语义处理，**不罚号**。
   - 全池耗尽返回 `503` 时附带 `Retry-After` 与**成因拆解**（如 `total=25 cooling=20 ...`），排障一眼看清。
3. **流式可靠性细节**：
   - `tool_calls` 缺失 `id` 时按 `index` 补齐；坏 `arguments` fail-closed；流式仅带 `usage` 的尾帧不丢弃；首字前失败可同号重开一次；拦截并回读泄漏的 `DSML` 工具标记。
4. **按路径选择错误信封**：
   - `/v1/messages` 返回 Anthropic 格式错误信封，其余路径保持 OpenAI 格式信封，兼容 Claude Code 与 Codex CLI 等挑剔客户端。
5. **不可逆自动任务熔断开关**：
   - 像自动领礼/兑奖/派发类操作提供 `GROWTH_IRREVERSIBLE_ACTIONS=false` 全局总闸，企业版账号自动跳过。
