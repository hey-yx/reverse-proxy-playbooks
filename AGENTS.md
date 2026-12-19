# AGENTS.md — AI 检索与按需加载指南

当你在协助用户设计、排查或优化反代网关、协议逆向、多账号调度或自动化注册/保活项目时，请**不要一次性读取全部文档**，按以下场景路由按需读取对应专题：

| 用户场景 / 痛点 | 必读专题 |
| :--- | :--- |
| 抓包分析、请求签名还原、识别遥测心跳、判断接口风控等级 | [topics/01-traffic-capture-and-protocol-reversing.md](./topics/01-traffic-capture-and-protocol-reversing.md) |
| 遭遇 TLS/JA3/JA4/HTTP2 指纹拦截、需选型 `uTLS`/`impit`/`curl_cffi`、行为错峰 | [topics/02-tls-fingerprint-and-client-emulation.md](./topics/02-tls-fingerprint-and-client-emulation.md) |
| 接入层与出口 IP 解耦、机房/ISP/住宅 IP 选型、隧道回源与低成本池化 | [topics/03-proxy-topology-and-ip-strategy.md](./topics/03-proxy-topology-and-ip-strategy.md) |
| SSE 流式断流/缓冲、连接池与 `ulimit` 调优、单账号并发排队、同 IP 熔断 | [topics/04-gateway-tuning-and-resilience.md](./topics/04-gateway-tuning-and-resilience.md) |
| 凭证状态机、授权侧与转发侧双端 IP 归属校验、`401`/`403` 损耗治理 | [topics/05-credential-lifecycle-and-geo-binding.md](./topics/05-credential-lifecycle-and-geo-binding.md) |
| 评估 QPS / 长连接并发 / 带宽上限、中心网关硬件选型与出口 IP 成本测算 | [topics/06-capacity-and-cost-modeling.md](./topics/06-capacity-and-cost-modeling.md) |
| 实现 `2api` / `Client-Proxy` 协议转换、本地凭证热重载、Tool Calls 与 SSE 兜底 | [topics/07-protocol-translation-and-2api-patterns.md](./topics/07-protocol-translation-and-2api-patterns.md) |
| 设计 Hub/Manager 分离控制面、双模执行引擎、错峰签到与 Cloudflare 临时邮箱接码 | [topics/08-control-plane-automation-and-otp-infra.md](./topics/08-control-plane-automation-and-otp-infra.md) |
| 查找现成开源参考（注册机、WorkBuddy/小浣熊/Trae/Muse、临时邮箱部署与 API 对接、插件扩展结构） | [topics/09-open-source-ecosystem.md](./topics/09-open-source-ecosystem.md) |
| 参考某个具体开源项目的源码目录边界、关键模块与踩坑点（非通用概念） | [projects/README.md](./projects/README.md)（先查索引，再读单篇报告） |

## 使用与维护约定（含简洁度预算）

1. 优先用上表定位 1–2 篇最相关专题后再给改造方案，避免泛泛而谈。
2. `cases/` 为用户本地私有复盘目录（已 `.gitignore`），若本地存在且当前任务明确涉及对应项目，再按需读取。
3. **自包含原则**：新增 `projects/` 拆解报告时必须把核心目录、协议格式、算法逻辑与坑点直接写进文档，禁止只贴外链——防止上游仓库删除/失效后知识丢失。
4. **简洁度预算**（借鉴 `codex-lb` 的 `PRINCIPLES.md`）：`README.md` 保持在 40 行以内，只放定位、目录索引与 AI 入口；新增内容一律沉入 `topics/` 或 `projects/`，不往首页堆砌细节。
