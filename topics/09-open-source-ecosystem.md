# 09 · 开源参考仓库与工具生态索引

> 收录反代网关、自动化注册机、临时邮箱接码、TLS 指纹与反检测浏览器领域的代表性开源项目（仅供协议研究与工程架构学习）。

---

## 1. 通用注册机与多平台自动化框架

| 仓库 | 定位与特点 |
| :--- | :--- |
| [lxf746/any-auto-register](https://github.com/lxf746/any-auto-register) | 协议/浏览器双模多平台自动注册与号池管理（覆盖 ChatGPT、Cursor、Kiro、Grok、Windsurf、Trae 等 13+ 平台） |
| [waw666waw666/RegisterHub](https://github.com/waw666waw666/RegisterHub) | 插件化万能注册机模板，适合快速扩展新平台纯协议注册流 |
| [lxf746/outlook-auto-register](https://github.com/lxf746/outlook-auto-register) | Microsoft Outlook Fluent Web API 纯协议注册工具（无浏览器依赖） |
| [LainsNL/OutlookRegister](https://github.com/LainsNL/OutlookRegister) | Outlook 账号批量注册参考实现 |
| [myfanhua/turb-gpt-free-register](https://github.com/myfanhua/turb-gpt-free-register) | 指纹浏览器 + 纯协议结合的 ChatGPT 自动注册与接码授权流水线 |
| [7836246/gpt-auto-register](https://github.com/7836246/gpt-auto-register) | 基于 Python + Selenium 的全流程自动化与接码参考 |
| [Pluviobyte/Kiro-auto-register](https://github.com/Pluviobyte/Kiro-auto-register) | Kiro 自动注册、邮件验证码获取与多平台账号管理 |

---

## 2. 特定 AI 平台注册机、签到与 `2api` 生态

### WorkBuddy（腾讯）
* [opensosen-ai/RegisterHub-WorkBuddy](https://github.com/opensosen-ai/RegisterHub-WorkBuddy) — WorkBuddy 国内版/国际版注册与 Web 控制台（基于 RegisterHub）
* [linguo2625469/workbuddy2api-panel](https://github.com/linguo2625469/workbuddy2api-panel) — 多账号 OpenAI 兼容网关 + 自动任务中心 + Web 面板
* [RobbsLuo/Coding2API](https://github.com/RobbsLuo/Coding2API) — 将 WorkBuddy Code、TRAE、Qoder、Copilot 等 14 个渠道封装为兼容 API（含公共凭证池与会话粘性）

### 商汤小浣熊（Raccoon）
* [opensosen-ai/RegisterHub-xiaohuanxiong](https://github.com/opensosen-ai/RegisterHub-xiaohuanxiong) — 小浣熊自动注册机（基于 RegisterHub）
* [haoxinyu1/xiaohuanxiong2api](https://github.com/haoxinyu1/xiaohuanxiong2api) — 小浣熊客户端 AI 转 OpenAI 兼容接口（Go 标准库实现）
* [MUHUIX/AgentHub](https://github.com/MUHUIX/AgentHub) — 覆盖 Trae / WorkBuddy / 商汤小浣熊 / Qoder 等的号池管家、签到切号与用量账单

### Trae
* [object-1ve/OopsTraeRegister](https://github.com/object-1ve/OopsTraeRegister) — 基于纯请求（`requests`）的 Trae 国际版多线程注册实现
* [lxf746/any-auto-register](https://github.com/lxf746/any-auto-register) — 内置 Trae 等多平台协议/浏览器双模注册
* [spirodelazz/ide-daily-checkin](https://github.com/spirodelazz/ide-daily-checkin) / [Ayanguser/SigninHub](https://github.com/Ayanguser/SigninHub) — WorkBuddy / Trae / 小浣熊等平台每日自动签到与积分保活

### Meta Muse / Muse Code
* [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) — 支持将 Muse Code、Claude Code、Codex、Antigravity 等包装为标准 OpenAI / Gemini / Claude 兼容 API
* [HarjjotSinghh/helicon](https://github.com/HarjjotSinghh/helicon) / [BrokkAi/mjolnir](https://github.com/BrokkAi/mjolnir) — Muse Code 非官方桌面端与 ACP 控制面参考
* 注：目前 GitHub 暂未检索到专门针对 Muse 的独立公开自动注册机仓库，可基于 `RegisterHub` 或 `any-auto-register` 的插件模板自行扩展。

---

## 3. 临时邮箱与自动接码基建

| 仓库 | 架构与特点 |
| :--- | :--- |
| [dreamhunter2333/cloudflare_temp_email](https://github.com/dreamhunter2333/cloudflare_temp_email) | Cloudflare Workers + D1 自建域名临时邮箱，支持附件、SMTP/IMAP 与 Telegram 推送 |
| [beilunyang/moemail](https://github.com/beilunyang/moemail) | 基于 Next.js + Cloudflare 技术栈的临时邮箱服务，常见于各类注册机接码对接 |
| [akazwz/smail](https://github.com/akazwz/smail) | 基于 Cloudflare Workers 的轻量实时临时邮箱 |
| [MoonWeSif/DuckMail](https://github.com/MoonWeSif/DuckMail) | 临时邮箱客户端，支持 API 调用、私有域名与托管 Microsoft 邮箱 |
| [Lur1N77777/CloudMail](https://github.com/Lur1N77777/CloudMail) | 面向 `cloudflare_temp_email` 的移动端（Android）管理客户端 |

---

## 4. 底层基建：网关、指纹与隧道

* **AI 聚合网关**：`QuantumNous/new-api`、`songquanpeng/one-api`、`BerriAI/litellm`、`Xerxes-2/clewdr`
* **抓包与解钉**：`mitmproxy/mitmproxy`、`httptoolkit/frida-interception-and-unpinning`
* **TLS / HTTP2 指纹**：`refraction-networking/utls`、`bogdanfinn/tls-client`、`apify/impit`、`lexiforest/curl_cffi`
* **反检测浏览器**：`g1879/DrissionPage`、`ultrafunkamsterdam/nodriver`、`rebrowser/rebrowser-patches`、`daijro/camoufox`、`D4Vinci/Scrapling`
* **隧道穿透与代理**：`fatedier/frp`、`caddyserver/caddy`、`go-gost/gost`、`SagerNet/sing-box`、`MetaCubeX/mihomo`
