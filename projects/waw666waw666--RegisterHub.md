# `waw666waw666/RegisterHub` 深度拆解报告（自包含快照）

- **定位**：零 Docker、零 Node.js、纯 Python 标准库驱动的可视化自动化注册工作台 + 内置流式 AI Agent 框架
- **技术栈**：Python 3.10+ 标准库 Web 工作台（默认 `http://127.0.0.1:18886`）+ Playwright / 可选 `patchright` + SQLite WAL 邮箱/代理双池
- **许可协议**：Apache-2.0
- **自包含说明**：完整沉淀其 `core/` 模块职责、工具 DAG 并发引擎、`skills/` 规范与站点适配器扩展结构，不依赖原仓库存活。

---

## 1. 仓库目录与核心模块（`core/`）

| 模块组 | 关键文件 | 职责 |
| :--- | :--- | :--- |
| **执行与适配** | `adapter.py` / `runner.py` / `stages.py` / `pilot.py` / `scaffold.py` | 站点适配器协议、阶段化状态机、单线程试跑与适配器骨架生成 |
| **内置 AI Agent** | `ai_agent.py` / `llm_client.py` / `llm_context.py` / `llm_profiles.py` / `llm_usage.py` / `tool_dag.py` | 四协议流式 LLM 客户端（OpenAI Chat / Responses / Anthropic / Gemini 原生）、永久小时账本与**单轮工具 DAG 只读并发引擎** |
| **流量探测与录制** | `har_recorder.py` / `inspector.py` / `calibrator.py` / `net_guard.py` | 标准 HAR 1.2 录制、协议探测、视觉标定与网络护栏 |
| **隐匿与容错** | `stealth.py` / `solver.py` / `ticket.py` / `failure_guard.py` / `stream_loop_guard.py` | 拟人/浏览器特征管理、滑块/票据抽象、失败护栏与流式死循环熔断 |
| **双池基础设施** | `mail_builtin.py` / `mail_client.py` / `imap_mail.py` / `proxy_builtin.py` / `ip_scorer.py` | SQLite WAL 邮箱池（Outlook OAuth2 / iCloud / IMAP + 置信度提码）与代理池（静态/粘性住宅/短效 API + IP 纯净度 S–D 打分） |
| **运维与协作** | `doctor.py` / `locks.py` / `secrets.py` / `exporter.py` / `session_handoff.py` / `run_summary.py` | 环境自检、并发锁、敏感信息脱敏、资产导出与**脱敏接力单（Handoff）** |

- `sites/`：站点适配器扩展目录（自带 `_template.py` 模板）。
- `skills/`：6 套可在线编辑的工程技能手册（`har-to-protocol.md`、`site-onboarding.md`、`builtin-pools-ops.md`、`captcha-and-form-guide.md`、`failure-diagnosis.md`、`ledger-key-audit.md`）。

---

## 2. 最值得抄的 4 个工程设计

1. **单轮工具 DAG 只读并发引擎（`tool_dag.py`）**：
   - 把 AI Agent 的工具调用明确拆成两类：安全只读白名单工具走 **4 路并发**加速，写文件/执行/跑适配器/人工审批严格**串行**，并按原始调用下标顺序回填 `messages`，既提速又绝不弄乱上下文。
2. **「三级选型铁律」工作流**：
   - `纯协议优先 → 无头浏览器优先 → 混合取票`，避免一上来就写脆弱且吃内存的浏览器 UI 脚本。
3. **永久小时账本 + 游标增量回填（`llm_usage.py`）**：
   - 用原子写的 `results/llm_usage_hourly.json` 记录每小时 Token/费用/缓存命中，配合历史日志游标回填，日志滚动或服务重启都不丢账。
4. **流式死循环熔断（`stream_loop_guard.py`）与脱敏接力单（`session_handoff.py`）**：
   - 在 Agent 长跑场景下防止工具反复空转烧 Token，并支持导出脱敏后的任务快照让另一台机器/另一个 AI 接着跑。
