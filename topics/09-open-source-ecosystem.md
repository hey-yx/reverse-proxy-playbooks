# 09 · 开源参考仓库与可复现落地方案

> 收录临时邮箱接码、插件化自动化框架、AI 平台 `2api` 网关及底层指纹/隧道工具的代表性开源项目，并整理各核心组件的可复现部署、配置与接口对接路径（仅供协议研究与工程架构学习）。

---

## 1. 临时邮箱与自动接码基建（可复现对接）

### 方案 A：`dreamhunter2333/cloudflare_temp_email`（Cloudflare Workers + D1）

* **仓库**：[dreamhunter2333/cloudflare_temp_email](https://github.com/dreamhunter2333/cloudflare_temp_email)（官方快速部署文档：`https://temp-mail-docs.awsl.uk/en/guide/quick-start`）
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

## 2. 插件化自动化框架（部署与扩展结构）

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
  * 可通过导出或推送至配套网关 [lxf746/any2api](https://github.com/lxf746/any2api) 转为 OpenAI / Claude 兼容接口。

### 其他专项参考
* [lxf746/outlook-auto-register](https://github.com/lxf746/outlook-auto-register) — Microsoft Outlook Fluent Web API 纯协议实现（无浏览器依赖）。
* [LainsNL/OutlookRegister](https://github.com/LainsNL/OutlookRegister) / [myfanhua/turb-gpt-free-register](https://github.com/myfanhua/turb-gpt-free-register) / [7836246/gpt-auto-register](https://github.com/7836246/gpt-auto-register) / [Pluviobyte/Kiro-auto-register](https://github.com/Pluviobyte/Kiro-auto-register)。

---

## 3. 特定 AI 平台生态（WorkBuddy / 小浣熊 / Trae / Muse）

| 目标平台 | 自动化 / 注册参考 | `2api` 网关 / 号池 | 签到保活 & 现状备注 |
| :--- | :--- | :--- | :--- |
| **WorkBuddy（腾讯）** | [RegisterHub-WorkBuddy](https://github.com/opensosen-ai/RegisterHub-WorkBuddy) | [workbuddy2api-panel](https://github.com/linguo2625469/workbuddy2api-panel)、[Coding2API](https://github.com/RobbsLuo/Coding2API) | [ide-daily-checkin](https://github.com/spirodelazz/ide-daily-checkin)；注：`workbuddy2api-panel` 已于 2026-10-21 归档停更，上游已收紧非官方客户端校验 |
| **商汤小浣熊** | [RegisterHub-xiaohuanxiong](https://github.com/opensosen-ai/RegisterHub-xiaohuanxiong) | [xiaohuanxiong2api](https://github.com/haoxinyu1/xiaohuanxiong2api)（Go 标准库）、[AgentHub](https://github.com/MUHUIX/AgentHub) | [SigninHub](https://github.com/Ayanguser/SigninHub)（移动端多平台签到） |
| **Trae** | [OopsTraeRegister](https://github.com/object-1ve/OopsTraeRegister)（`requests` 多线程）、[any-auto-register](https://github.com/lxf746/any-auto-register) | [Coding2API](https://github.com/RobbsLuo/Coding2API)、[AgentHub](https://github.com/MUHUIX/AgentHub) | [ide-daily-checkin](https://github.com/spirodelazz/ide-daily-checkin)、[SigninHub](https://github.com/Ayanguser/SigninHub) |
| **Meta Muse / Muse Code** | 暂未检索到独立公开自动注册机，可基于 `RegisterHub/sites/` 或 `any-auto-register/platforms/` 扩展 | [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)（支持 Meta 登录与 Muse Code 兼容接口） | 桌面端/控制面参考：[helicon](https://github.com/HarjjotSinghh/helicon)、[mjolnir](https://github.com/BrokkAi/mjolnir) |

### `2api` 网关常见落地形态（以 `CLIProxyAPI` 与 `workbuddy2api-panel` 为例）
* **多渠道统一聚合（[router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)）**：将 Kimi Code、Codex、Claude Code、Antigravity、Grok Build、Muse Code 等本地 CLI/OAuth 凭据统一包装为 OpenAI（含 Responses）、Claude、Gemini 兼容端点；桌面端可直接使用配套图形壳 [EasyCLIProxyAPI](https://github.com/router-for-me/EasyCLIProxyAPI)。
* **Go 单二进制 / Docker 网关（`workbuddy2api-panel` / `Coding2API`）**：通过 OAuth 设备授权（如 `login.sh` 或面板扫码）落盘凭证，对外暴露 `/v1/chat/completions` 与 `/healthz` 探活端点，网关内部实现按 `conversation_id` 的会话粘性、429/404/402 分级冷却与定时活跃/签到排程（技术模式详见 [07](./07-protocol-translation-and-2api-patterns.md) 与 [08](./08-control-plane-automation-and-otp-infra.md)）。

---

## 4. 底层基建库（与专题 01–04 联动）

* **抓包与解钉（对应[专题 01](./01-traffic-capture-and-protocol-reversing.md)）**：`mitmproxy/mitmproxy`、`httptoolkit/frida-interception-and-unpinning`
* **TLS / HTTP2 指纹（对应[专题 02](./02-tls-fingerprint-and-client-emulation.md)）**：`refraction-networking/utls`（Go）、`bogdanfinn/tls-client`（Go/多语言绑定）、`apify/impit`（Rust/Node）、`lexiforest/curl_cffi`（Python）
* **反检测浏览器（对应[专题 02](./02-tls-fingerprint-and-client-emulation.md) / [08](./08-control-plane-automation-and-otp-infra.md)）**：`g1879/DrissionPage`、`ultrafunkamsterdam/nodriver`、`rebrowser/rebrowser-patches`、`daijro/camoufox`、`D4Vinci/Scrapling`
* **隧道穿透与代理（对应[专题 03](./03-proxy-topology-and-ip-strategy.md) / [04](./04-gateway-tuning-and-resilience.md)）**：`fatedier/frp`、`caddyserver/caddy`、`go-gost/gost`、`SagerNet/sing-box`、`MetaCubeX/mihomo`
* **AI 聚合路由底座（对应[专题 07](./07-protocol-translation-and-2api-patterns.md)）**：`QuantumNous/new-api`、`songquanpeng/one-api`、`BerriAI/litellm`、`Xerxes-2/clewdr`
