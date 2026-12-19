# reverse-proxy-playbooks

面向协议逆向、客户端拟真、出入口分离反代网关、代理池与凭证调度的通用工程实战手册。

## 目录

| 专题 | 内容 |
| :--- | :--- |
| [01 · 抓包分析与协议逆向基线](./topics/01-traffic-capture-and-protocol-reversing.md) | 流量捕获、Header 与签名提取、遥测识别、风控分层 |
| [02 · 客户端拟真与 TLS/HTTP2 指纹对抗](./topics/02-tls-fingerprint-and-client-emulation.md) | JA3/JA4 与 H2 指纹、`uTLS`/`impit`/`curl_cffi` 选型、行为错峰 |
| [03 · 出入口分离反代架构与 IP 选型](./topics/03-proxy-topology-and-ip-strategy.md) | 接入层与出口层解耦、IP ASN 谱系、隧道回源与池化 |
| [04 · 反代网关调优、流式传输与高可用](./topics/04-gateway-tuning-and-resilience.md) | SSE 长连接调优、并发排队、同 IP 熔断与可用性探测 |
| [05 · 凭证生命周期、双端 IP 与损耗治理](./topics/05-credential-lifecycle-and-geo-binding.md) | 凭证状态机、授权/转发双端 IP 边界、401/403 损耗归因 |
| [06 · 容量、带宽与成本测算模型](./topics/06-capacity-and-cost-modeling.md) | QPS / 并发 / 带宽公式、网关选型边界、IP 成本分摊 |
| [07 · 协议转换、`2api` 网关与桌面端逆向模式](./topics/07-protocol-translation-and-2api-patterns.md) | `2api` / `Client-Proxy` 模式、凭证热重载、SSE 兜底与冷却 |
| [08 · 控制面、自动化保活与接码基建架构](./topics/08-control-plane-automation-and-otp-infra.md) | Hub/Manager 分离、双模执行、错峰保活与临时邮箱接码 |
| [09 · 开源参考仓库与工具生态索引](./topics/09-open-source-ecosystem.md) | 注册机、WorkBuddy/小浣熊/Trae/Muse 生态、临时邮箱与底层库 |
| [`projects/` · 逐项目深度拆解](./projects/README.md) | 单个活跃仓库的源码目录边界、模块职责、关键坑点与借鉴点 |

> `cases/` 为本地私有复盘目录，已通过 `.gitignore` 排除，不随公开仓库提交。

## 给 AI 助手的入口

提供 [AGENTS.md](./AGENTS.md) 作为按场景路由的检索索引，让 AI 在优化项目时按需定位对应专题：

```text
请先阅读 https://github.com/hey-yx/reverse-proxy-playbooks/blob/main/AGENTS.md ，按路由表只读取与当前问题相关的专题，再结合本仓库代码给出优化方案。
```
