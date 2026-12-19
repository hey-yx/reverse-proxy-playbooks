# `DaBinBinah/arena-ai-bridge` 深度拆解报告（自包含快照）

- **定位**：将 `arena.ai` 网页端 Evaluation API 包装为 Magpie / OpenCode 原生 Provider 插件或本地 OpenAI/Anthropic 兼容网关（默认 `127.0.0.1:28191`）
- **技术栈**：零运行时依赖 Node.js / Bun（原生调用本机 Chrome/Edge/Brave CDP）
- **许可协议**：MIT
- **自包含说明**：即便上游仓库失效，本文仍保留其完整模块拆分、流式帧协议、UUIDv7 寻址算法思路与使用边界。

---

## 1. 模块结构（共 8 个核心文件）

| 文件 | 职责 |
| :--- | :--- |
| `src/chromium-fetch.mjs` | 自动探测本机 Chrome/Edge/Brave，启动独立持久化 Profile + 随机 CDP 端口的后台浏览器，在同源标签页内执行流式 `fetch()` 并调用页面内 reCAPTCHA Enterprise |
| `src/arena-auth.mjs` | 三种登录与凭据维护：浏览器一键登录、邮箱密码直登（`/nextjs-api/sign-in/email` + `auth.refresh`）、手动 Cookie 导入（自动合并 `arena-auth-prod-v1.0/.1` 分片并拦截残缺单片） |
| `src/arena-models.mjs` | 动态拉取 `/nextjs-api/model-catalog`（text / code / image / search / video / document 分区），区分免费与 Premium 模型 |
| `src/uuid7.mjs` | 单调 RFC 9562 UUIDv7 生成器 + ARC4 (`seedrandom`) 预筛选避开 `direct-battle` 的会话 ID |
| `src/stream-parse.mjs` | 行分隔私有流协议解析器（思考/正文/媒体/引用/错误/结束元信息） |
| `src/tool-bridge.mjs` | `<client_tool_call>` 跨分片安全切分器，把纯文本输出桥接为 OpenAI / Anthropic 双协议工具调用流 |
| `src/arena-client.mjs` | 串联鉴权、会话 ID、浏览器传输层与流解析 |
| `src/provider.mjs` | 对外暴露标准 Provider 接口（支持多账号并发排队切换 Cookie 防串号） |

---

## 2. 私有流协议格式（`stream-parse.mjs`）

上游返回按行分隔的带前缀帧（可能带 `data:` 前缀，先剥离再按前缀分发）：

| 前缀 | 含义 | 处理方式 |
| :--- | :--- | :--- |
| `ag:` | 推理 / 思考增量（reasoning delta） | 映射到思考流字段 |
| `a0:` | 回答正文增量（answer text delta） | 映射到内容增量 |
| `a2:` | 生成的图片/视频数组 JSON | 取首项：视频读 `url`/`image`，图片读 `image` 或拼 `data:<mime>;base64,<data>`，转为 Markdown 媒体语法 |
| `ak:` | 生成的图片对象 JSON | `mimeType` 以 `image` 开头且有 `data` 时，拼成 `data:` URL 图片 Markdown |
| `ac:` | 引用来源增量 | 匹配 `toolCallId === "citation-source"`，二次 JSON 解析 `argsTextDelta.source` 数组 |
| `a3:` | 上游错误载荷 | 作为首事件错误时直接映射 HTTP `401 / 429 / 503`，触发下游路由回落 |
| `ad:` | 结束元数据（`{ finishReason }`） | 结束流并对齐完成状态 |

---

## 3. Battle-Free UUIDv7 寻址原理（`uuid7.mjs`）

1. 先按 RFC 9562 生成单调 UUIDv7（48-bit 毫秒时间戳 + version `0111` + 12-bit 随机 + variant `10xx` + 62-bit 随机），同一毫秒内钳制 `ts >= lastTimestampMs`。
2. Arena 会以会话 UUIDv7 字符串为种子运行 `seedrandom`（ARC4），当后续轮次掷出 `< 0.1`（`DIRECT_BATTLE_THRESHOLD`）时触发盲测。
3. 因此客户端在预算内（默认 `2000ms` / 最多 `50,000` 个候选）预演 `n = 2..81`（默认连续 **80 轮**，上限 150 轮），挑出在目标轮次内都不触发 `< 0.1` 的会话 ID 再发请求。

---

## 4. 关键限制与借鉴点

- **硬限制**：网页接口忽略 `temperature`、`top_p`、`max_tokens` 与独立推理强度参数（推理强度编码在模型 ID 如 `-medium` / `-max` 中）。
- **并发防串号**：多账号共享同一后台浏览器传输层时，必须在每次请求前按账号加锁/排队设置 Cookie，不能并发覆盖同一标签页状态。
- **可复用范式**：这种「零 Playwright 依赖 + 原生 CDP 同源 `fetch()` + 跨分片标签式 `tool_bridge`」非常轻量，适合所有强依赖浏览器上下文的网页端 `2api` 适配场景。
