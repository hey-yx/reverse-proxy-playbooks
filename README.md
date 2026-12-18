# reverse-proxy-playbooks · 逆向反代工程实战手册

> 面向**协议逆向、客户端拟真、出入口分离反代网关、代理池与凭证调度**的通用工程资料库。
>
> * `topics/`：脱敏后的通用技术方案、架构模式、排查清单与测算模型（可共享/托管）。
> * `cases/`：具体项目的私有参数、抓包记录、线上复盘与渠道备忘（受 `.gitignore` 保护，不公开）。

---

## 目录结构

### `topics/` · 通用工程专题

| 专题 | 核心内容 |
| :--- | :--- |
| [01 · 抓包分析与协议逆向基线](./topics/01-traffic-capture-and-protocol-reversing.md) | 流量捕获分层、Header 顺序与签名提取、遥测心跳识别、上游接口风控分层规律 |
| [02 · 客户端拟真与 TLS/HTTP2 指纹对抗](./topics/02-tls-fingerprint-and-client-emulation.md) | 四层对抗模型、JA3/JA4 与 HTTP/2 指纹、`uTLS` / `impit` / `curl_cffi` 工程选型、设备标识与行为错峰 |
| [03 · 出入口分离反代架构与 IP 选型](./topics/03-proxy-topology-and-ip-strategy.md) | 入口接入层与出口代理层解耦、IP ASN 谱系（机房 / ISP / 住宅）、分布式隧道回源与低成本池化 |
| [04 · 反代网关调优、流式传输与高可用](./topics/04-gateway-tuning-and-resilience.md) | SSE / 长连接反代参数、连接池与 `ulimit`、单账号并发排队、同 IP 熔断隔离与真可用性探测 |
| [05 · 凭证生命周期、双端 IP 与损耗治理](./topics/05-credential-lifecycle-and-geo-binding.md) | 凭证状态机、授权侧与转发侧双 IP 归属校验边界、`401` 与 `403` 损耗归因及应对策略 |
| [06 · 容量、带宽与成本测算模型](./topics/06-capacity-and-cost-modeling.md) | QPS / 在线长连接 / 峰值带宽通用公式、中心网关硬件与带宽选型边界、出口 IP 分摊成本模型 |
| [07 · 协议转换、`2api` 网关与桌面端逆向模式](./topics/07-protocol-translation-and-2api-patterns.md) | `2api` 与 `Client-Proxy` 双向模式、本地凭证热重载、Tool Calls 透传、SSE 结束帧兜底、`Retry-After` 冷却 |
| [08 · 控制面、自动化保活与接码基建架构](./topics/08-control-plane-automation-and-otp-infra.md) | Hub/Manager 分离、双模执行引擎、错峰定时保活、Serverless Catch-All 临时邮箱接码流水线 |

### `cases/` · 本地私有复盘

* [cases/README.md](./cases/README.md) — 按具体目标服务或项目存放私有配置、渠道报价、抓包模板与排障日志。

---

## 精选开源参考仓库索引

> 以下开源项目为本手册提炼工程模式的核心参考样本（仅供协议研究与工程架构学习）：

* **AI 聚合网关与 `2api`**：`QuantumNous/new-api`、`songquanpeng/one-api`、`router-for-me/CLIProxyAPI`、`BerriAI/litellm`、`Portkey-AI/gateway`、`xtekky/gpt4free`、`Xerxes-2/clewdr`、`zexadev/gemini-web2api-go`
* **桌面 / IDE 逆向与控制面**：`workbuddy2api-hub`、`workbuddy-manager`、`Alphaxiaoteng/raccoon2api`、`linqiu919/trae2api`、`arch3rPro/Trae-Proxy`
* **抓包与解钉**：`mitmproxy/mitmproxy`、`httptoolkit/frida-interception-and-unpinning`、`mitmproxy2swagger`
* **TLS / HTTP2 指纹**：`refraction-networking/utls`、`bogdanfinn/tls-client`、`apify/impit`、`lexiforest/curl_cffi`
* **反检测浏览器与自动化**：`g1879/DrissionPage`、`ultrafunkamsterdam/nodriver`、`rebrowser/rebrowser-patches`、`daijro/camoufox`、`D4Vinci/Scrapling`、`lxf746/any-auto-register`、`BorisSun0424-boop/zaoba`
* **接码与隧道穿透**：`dreamhunter2333/cloudflare_temp_email`、`ZeroPointSix/outlookEmailPlus`、`fatedier/frp`、`caddyserver/caddy`、`go-gost/gost`、`SagerNet/sing-box`、`MetaCubeX/mihomo`

---

## 核心工程原则（速览）

1. **职责分离**：把**公网接入/鉴权/调度**（入口反代）与**真实出口 IP/指纹伪装**（出口隧道/代理池）解耦，互不绑死。
2. **全链路拟真**：高风控上游会联合校验 `IP ASN + TLS/HTTP2 指纹 + 应用层 Header/签名 + 行为节律`，单改 `User-Agent` 极易穿帮。
3. **以指标驱动配置**：按实际业务形态（短请求 REST vs 长连接 SSE 流）套用带宽与并发公式，避免盲目采购高溢价独享硬件或高带宽住宅 IP。
4. **可观测与快速熔断**：区分外围接口“假活”与核心接口真实放行状态；同一出口 IP 或凭证出现异常时及时隔离冷却，防止连坐损耗。
