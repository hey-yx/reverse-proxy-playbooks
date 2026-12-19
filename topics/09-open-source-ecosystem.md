# 09 · 开源参考仓库与可复现落地方案

> 仅收录**仍在活跃维护**的开源项目（已过滤停止维护或长期归档仓库），并整理各核心组件的可复现部署、配置与接口对接路径（仅供协议研究与工程架构学习）。

---

## 1. 临时邮箱与自动接码基建（可复现对接）

### 方案 A：`dreamhunter2333/cloudflare_temp_email`（Cloudflare Workers + D1）

* **仓库**：[dreamhunter2333/cloudflare_temp_email](https://github.com/dreamhunter2333/cloudflare_temp_email)（部署文档：`https://temp-mail-docs.awsl.uk/en/guide/quick-start`）
* **架构**：Cloudflare Email Routing（Catch-All 泛解析）→ Cloudflare Workers（Rust WASM 邮件解析）→ D1（SQLite 持久化）→ REST API / Telegram / SMTP / IMAP。
* **客户端 / Agent 标准对接流程**（参考仓库内置 `skills/cf-temp-mail-agent-mail/SKILL.md`）：
  1. 在本地创建受限凭据文件（`chmod 600 ~/.cf-temp-mail/credentials.json`），填入部署好的域名与地址 JWT：
     ```json
     {
       "base": "https://mail.example.com",
       "jwt": "<ADDRESS_JWT>",
       "site_password": ""
     }
     ```
  2. 请求头固定携带 `Authorization: Bearer <JWT>`（若站点开启访问密码则附加 `x-custom-auth: <SITE_PASSWORD>`；注意不要误用 `x-user-token`）。
  3. **探活校验**：`GET /api/settings` → 返回 `{ address, send_balance }` 确认凭证有效。
  4. **轮询收信**：`GET /api/parsed_mails?limit=20&offset=0` 获取已解析列表（含 `subject`、`text`、`html`、`created_at`），或 `GET /api/parsed_mail/:id` 获取单封详情；若遇 `429` 需指数退避。

### 方案 B：`beilunyang/moemail`（Next.js + Cloudflare OpenAPI）

* **仓库**：[beilunyang/moemail](https://github.com/beilunyang/moemail)
* **OpenAPI 标准对接流程**（在后台 User Profile 生成 `API Key` 后，请求头携带 `X-API-Key: <YOUR_API_KEY>`）：
  1. **读取可用域名**：`GET /api/config` → 从 `emailDomains` 字段获取当前实例绑定的域名列表。
  2. **动态生成邮箱**：
     ```http
     POST /api/emails/generate
     Content-Type: application/json

     {
       "name": "test",
       "expiryTime": 3600000,
       "domain": "moemail.app"
     }
     ```
     其中 `expiryTime` 支持 `3600000`（1h）、`86400000`（24h）、`604800000`（7d）或 `0`（永久），返回 `{ "id": "...", "email": "test@moemail.app" }`。
  3. **拉取邮箱与邮件**：`GET /api/emails?cursor=xxx` 获取列表，再按邮箱 `id` 查询收件内容并正则提取 OTP。

### 其他轻量替代
* [akazwz/smail](https://github.com/akazwz/smail) — Cloudflare Workers 实时临时邮箱。
* [MoonWeSif/DuckMail](https://github.com/MoonWeSif/DuckMail) — 支持 API 调用、私有域名与托管 Microsoft 邮箱。
* [Lur1N77777/CloudMail](https://github.com/Lur1N77777/CloudMail) — 面向 `cloudflare_temp_email` 的 Android 管理端。

---

## 2. 通用自动化框架（部署与扩展结构）

### 方案 A：`waw666waw666/RegisterHub`（零 Docker 纯 Python 工作台）

* **仓库**：[waw666waw666/RegisterHub](https://github.com/waw666waw666/RegisterHub)
* **本地可复现启动步骤**：
  ```bash
  git clone https://github.com/waw666waw666/RegisterHub.git
  cd RegisterHub
  pip install -r requirements.txt
  playwright install chromium        # 可选再装 patchright 减少 Runtime.enable 特征
  cp config.example.json config.json # 按需修改代理、默认国家与邮箱配置
  python main.py --web --open        # 启动本地 Web 工作台（默认 http://127.0.0.1:18886）
  ```
* **核心目录与配置结构**：
  * `config.example.json`：定义 `browser`（`headless`、`use_chrome_channel`、`enable_stealth`、`proxy_mode`、`cdp_endpoint`）、`defaults`（`country`、`password_length`、`use_disposable_mail`）与 `mail`（`provider`、`imap_server` 等）。
  * `sites/`：站点适配器目录，新增平台只需在此按适配器接口实现独立站点模块。
  * `core/`：执行调度、内置邮箱池/代理池与校验引擎；`web/` 为单文件可视化控制台；`skills/` 与 `AGENTS.md` / `SETUP_FOR_AI.md` 用于配合外部 AI 编码助手自动装配与排错。

### 方案 B：`lxf746/any-auto-register`（FastAPI + Docker 双模框架）

* **仓库**：[lxf746/any-auto-register](https://github.com/lxf746/any-auto-register)（另提供 Mac/Windows 桌面客户端 Release）
* **Docker Compose 可复现部署**（仓库根目录自带 `docker-compose.yml`）：
  * 暴露端口：`8000`（FastAPI Web UI 与接口）、`6080`（noVNC，用于 `headed` 模式远程可视化观察浏览器）、`8889`（本地 Solver 服务）。
  * 持久化挂载：`./data:/app/data`（SQLite 数据库 `account_manager.db`），可选环境变量 `APP_PASSWORD`、`VNC_PASSWORD`。
  ```bash
  git clone https://github.com/lxf746/any-auto-register.git
  cd any-auto-register
  docker compose up -d
  ```
* **插件扩展结构**：
  * `platforms/`：各目标平台适配器（覆盖 ChatGPT、Cursor、Kiro、Trae.ai、Windsurf、Grok 等，支持协议 / Headless / Headed 三模式切换）。
  * `providers/`：解耦的邮箱通道（MoeMail、Cloudflare Worker、DuckMail、TempMail 等）与验证码/接码通道插件。

---

## 3. 特定 AI 平台可复现方案（WorkBuddy / 小浣熊 / Trae / Muse）

### 3.1 `RobbsLuo/Coding2API`（WorkBuddy Code / TRAE / Qoder / Copilot 等 14 渠道统一网关）

* **仓库**：[RobbsLuo/Coding2API](https://github.com/RobbsLuo/Coding2API)
* **协议与调度特性**：
  * 统一暴露 `/v1/chat/completions`、`/v1/responses`（Codex CLI）、`/v1/messages`（Claude Code）、`/v1beta/models/...`（Gemini SDK）、`/v1/tools/search` 与 Prometheus `/metrics`。
  * 内置多轮对话会话粘性、出口 IP 粘性（`CREDENTIAL_PROXY_POOL`）、`APP_SECRET` 加密入库、三角色权限与 WorkBuddy Code 成长中心自动任务。
* **本地启动（Linux / macOS，Python 3.12+ & Node 24+）**：
  ```bash
  git clone https://github.com/RobbsLuo/Coding2API.git
  cd Coding2API
  uv sync
  uv run python scripts/create_user.py admin --role admin --init
  cd web && pnpm install && pnpm build && cd ..
  APP_SECRET="替换为随机密钥" uv run python -m src.main
  # 访问 http://127.0.0.1:8000
  ```
* **Docker Compose 部署**（注意使用 named volume `coding2api-data`，避免 macOS virtiofs 上损坏 SQLite）：
  ```bash
  cat > .env <<'EOF'
  APP_SECRET=替换为随机密钥
  PUBLIC_BASE_URL=http://127.0.0.1:8000
  EOF
  docker compose up -d --build
  docker compose exec coding2api python scripts/create_user.py admin --role admin
  ```

### 3.2 `MUHUIX/AgentHub`（21 渠道号池管家 + 本地网关 + 记忆/技能中枢）

* **仓库**：[MUHUIX/AgentHub](https://github.com/MUHUIX/AgentHub)
* **定位**：覆盖 Trae / WorkBuddy / 商汤小浣熊 / Qoder / ZCode / Cline 等 21 个渠道的号池管家、统一签到与本地 OpenAI/Anthropic 兼容网关（提供 Windows 桌面版与 Docker Headless 版）。
* **Docker 版可复现部署**：
  ```bash
  git clone https://github.com/MUHUIX/AgentHub.git
  cd AgentHub
  cp gateway/.env.example gateway/.env
  # 编辑 gateway/.env，填入：
  #   AGENTHUB_SECRET_KEY=<32+字符凭据加密密钥>
  #   AGENTHUB_ADMIN_TOKEN=<管理面板密码>
  docker compose up -d
  ```

### 3.3 商汤小浣熊：`RegisterHub-xiaohuanxiong` → `xiaohuanxiong2api` 闭环

1. **账号获取与导出**：[opensosen-ai/RegisterHub-xiaohuanxiong](https://github.com/opensosen-ai/RegisterHub-xiaohuanxiong)
   ```bash
   git clone https://github.com/opensosen-ai/RegisterHub-xiaohuanxiong.git
   cd RegisterHub-xiaohuanxiong
   python3 -m pip install -r requirements.txt
   python3 -m playwright install chromium
   python main.py doctor
   ./run_web.sh   # 打开 http://127.0.0.1:18886，注册后在账号资产页导出 JSON
   ```
2. **标准 OpenAI 反代（Go 标准库，无第三方依赖）**：[haoxinyu1/xiaohuanxiong2api](https://github.com/haoxinyu1/xiaohuanxiong2api)
   ```bash
   git clone https://github.com/haoxinyu1/xiaohuanxiong2api.git
   cd xiaohuanxiong2api
   cp config.example.json config.json   # 注意：未知键会导致启动失败
   mkdir -p data
   # 将上一步导出的账号或 access_token / refresh_token 填入 data/accounts.json
   go run .
   ```

### 3.4 WorkBuddy：`RegisterHub-WorkBuddy`

* **仓库**：[opensosen-ai/RegisterHub-WorkBuddy](https://github.com/opensosen-ai/RegisterHub-WorkBuddy)
* **启动与产出**：
  ```bash
  git clone https://github.com/opensosen-ai/RegisterHub-WorkBuddy.git
  cd RegisterHub-WorkBuddy
  python3 -m venv .venv
  .venv/bin/pip install -r requirements.txt
  .venv/bin/python main.py doctor
  .venv/bin/python web_console.py --port 8765   # 访问 http://127.0.0.1:8765
  ```
* **输出格式**：支持导出 `workbuddy-desktop-ai.info`、`magpie_workbuddy_ai_auth.json`、`workbuddy_auth.json` 等桌面/插件凭据文件；国内版走 `workbuddy.cn` Keycloak 短信链路，海外版走 `workbuddy.ai` + X OAuth。

### 3.5 Trae / WorkBuddy 多合一面板、Cockpit Tools 与签到保活

* **WorkBuddy / CodeBuddy 补充活跃仓库（对照账号导出生态补齐）**：
  * [niyouqianma/workbuddy2api-hub](https://github.com/niyouqianma/workbuddy2api-hub) — WorkBuddy2API-Hub 多账号 OpenAI 兼容本地网关（另有 Go 原生版 `workbuddy2api-hub-go`）。
  * [EchoPing07/Buddy-2API-Go](https://github.com/EchoPing07/Buddy-2API-Go) — 将 WorkBuddy / CodeBuddy 转为 OpenAI 兼容 API 的 Go 实现。
  * [maiphucgiang/codebuddy2api](https://github.com/maiphucgiang/codebuddy2api) — CodeBuddy 订阅转本地 OpenAI API 网关。
  * [xu20060420fan-cell/workbuddy2api-trae-qoder-minimax-panel](https://github.com/xu20060420fan-cell/workbuddy2api-trae-qoder-minimax-panel) — 覆盖 WorkBuddy / CodeBuddy / Trae / Qoder / MiniMax / 豆包 / CodeArts 的统一网关与签到保活面板。
* **跨平台 IDE / AI 账号管家**：
  * [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)（22k+ Stars）— 通用 AI IDE 账号管理工具（Antigravity / Codex / Copilot / Windsurf / Kiro / Cursor / Gemini CLI / CodeBuddy），支持多账号切换、配额监控、自动唤醒与多开实例。
  * [ldjx7/multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager)（叠号）— 基于 Tauri 2 的跨平台（macOS / Windows / Android / iOS）多账号隔离与多智能体群聊工作台，原生协议直连 Muse / Hark / Cue / 小豆 / ChatGPT Dot，支持独立 `WKWebsiteDataStore` / WebView2 隔离、内置 `sing-box` 代理池、双层链式代理与多端加密同步（详见[专题 07](./07-protocol-translation-and-2api-patterns.md)）。
* **号池与每日签到保活**：
  * `RobbsLuo/Coding2API`、`MUHUIX/AgentHub`、`lxf746/any-auto-register`（内置 `Trae.ai` 平台适配器）。
  * [spirodelazz/ide-daily-checkin](https://github.com/spirodelazz/ide-daily-checkin) — WorkBuddy + Qoder + Trae CN 三合一 Windows 计划任务签到。
  * [Ayanguser/SigninHub](https://github.com/Ayanguser/SigninHub) — 手机端多平台（WorkBuddy、Trae Solo、Qoder、小浣熊等）一键签到助手。

### 3.6 Meta Muse / Muse Code

* **`2api` 聚合网关**：[router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)（60k+ Stars，持续活跃；支持 Meta 登录与 Muse Code、Claude Code、Codex、Antigravity、Kimi Code、Grok Build 等包装为标准 OpenAI / Claude / Gemini API；桌面端可用 [EasyCLIProxyAPI](https://github.com/router-for-me/EasyCLIProxyAPI)）。
* **客户端与控制面参考**：[HarjjotSinghh/helicon](https://github.com/HarjjotSinghh/helicon)（Muse Code 桌面端）、[BrokkAi/mjolnir](https://github.com/BrokkAi/mjolnir)（ACP 多 Agent 控制面）。
* **自动化注册说明**：GitHub 暂未检索到独立的 Muse 公开自动注册机，可基于 `RegisterHub/sites/` 或 `any-auto-register/platforms/` 扩展。

### 3.7 Arena.ai / LMArena 网页反代

* [DaBinBinah/arena-ai-bridge](https://github.com/DaBinBinah/arena-ai-bridge) — 零依赖 Node.js/Bun 的 Magpie / OpenCode 插件与独立本地网关（默认 `127.0.0.1:28191`）。通过本机 Chrome/Edge/Brave 独立 Profile + 随机 CDP 端口做同源流式 `fetch()`，动态拉取 `/nextjs-api/model-catalog`，解析 `ag:`/`a0:`/`a2:`/`ak:`/`ac:`/`a3:` 流式帧并支持 `<client_tool_call>` 跨分片工具调用桥接。
  ```bash
  npx arena-bridge-doctor            # 环境与模型目录诊断
  npx arena-bridge-api --browser-login
  npx arena-bridge-api               # 启动 OpenAI / Anthropic 兼容网关
  ```
* [CloudWaddie/LMArenaBridge](https://github.com/CloudWaddie/LMArenaBridge)（★423，2026-12 活跃）— LMArena 网页转 OpenAI 兼容接口参考实现。

### 3.8 高价值新锐网关、可观测面板与切号工作台

* [zyycn/codex-proxy-rs](https://github.com/zyycn/codex-proxy-rs)（Rust，★1.6k）— 多平台自托管代理网关（Codex / Grok / Antigravity），含 WebSocket 协议支持与独立插件 SDK。
* [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp)（Go，★4.2k）— CLIProxyAPI 自托管控制面与可观测性看板：提供 Full Mode（独立随机控制/推理前缀 + SQLite 脱敏追踪 + `models.dev` 优先计价）与零开销单文件 Panel Lite（`:8317/management.html`）。
* [Soju06/codex-lb](https://github.com/Soju06/codex-lb)（Python/FastAPI，★3.5k）— 多账号负载均衡与按 Key 限流/成本看板，内置 `1455` OAuth 回调与 `2455` 服务端口（支持 `uvx codex-lb` 或 Docker）。
* [qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)（TypeScript 浏览器扩展，★5.1k）— 面向 New-API / Sub2API 中转站的一站式资产管理（余额、自动签到、比价、健康检测）。
* [NextAgentX/qoder-trae-workbuddy-switch](https://github.com/NextAgentX/qoder-trae-workbuddy-switch)（Rust/Tauri，★688）— WorkBuddy / CodeBuddy / TraeWork / Qoder 6 作用域切号、失败自动回滚与本地兼容接口（注意 PolyForm Noncommercial 许可）。
* [misakano7545/workbuddy2api-panel](https://github.com/misakano7545/workbuddy2api-panel)（Go，★2.1k）— 原仓停更后的活跃接管分支。

---

## 4. 底层基建库（与专题 01–04 联动）

* **抓包与解钉（对应[专题 01](./01-traffic-capture-and-protocol-reversing.md)）**：`mitmproxy/mitmproxy`、`httptoolkit/frida-interception-and-unpinning`
* **TLS / HTTP2 指纹（对应[专题 02](./02-tls-fingerprint-and-client-emulation.md)）**：`refraction-networking/utls`（Go）、`bogdanfinn/tls-client`（Go/多语言绑定）、`apify/impit`（Rust/Node）、`lexiforest/curl_cffi`（Python）
* **反检测浏览器（对应[专题 02](./02-tls-fingerprint-and-client-emulation.md) / [08](./08-control-plane-automation-and-otp-infra.md)）**：`g1879/DrissionPage`、`ultrafunkamsterdam/nodriver`、`rebrowser/rebrowser-patches`、`daijro/camoufox`、`D4Vinci/Scrapling`
* **隧道穿透与代理（对应[专题 03](./03-proxy-topology-and-ip-strategy.md) / [04](./04-gateway-tuning-and-resilience.md)）**：`fatedier/frp`、`caddyserver/caddy`、`go-gost/gost`、`SagerNet/sing-box`、`MetaCubeX/mihomo`
* **AI 聚合路由底座（对应[专题 07](./07-protocol-translation-and-2api-patterns.md)）**：`QuantumNous/new-api`、`songquanpeng/one-api`、`BerriAI/litellm`、`Xerxes-2/clewdr`
