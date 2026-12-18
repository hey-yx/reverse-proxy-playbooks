# 04 · 反代网关调优、流式传输与高可用

> 核心原则：逆向反代网关的瓶颈极少在 CPU，而在**长连接并发数、流式缓冲控制、单凭证并发锁**以及**异常时的快速隔离能力**。

---

## 1. 流式传输（SSE / WebSocket / Chunked）调优清单

反代流式响应（如 LLM SSE、实时事件流）时，默认网关配置经常导致“卡顿后一次性吐出”或“长响应中途断流”：

* **关闭响应缓冲**：Nginx / 反向代理层必须显式关闭缓冲（如 `proxy_buffering off`、`X-Accel-Buffering: no`），确保上游每吐出一个 chunk 立即推给下游。
* **拉长读超时与空闲超时**：流式生成前段可能存在数秒至数十秒的首包等待（TTFB），需合理调大 `proxy_read_timeout`（如 `120s~300s`），同时保留较短的 `connect_timeout`（如 `5s~10s`）以便快速失败。
* **开启上游连接复用**：在 TLS 桥或 HTTP 客户端层开启 `keep-alive` 连接池，减少频繁 TCP + TLS 握手带来的延迟与指纹抖动。
* **系统级文件描述符（FD）扩容**：高并发长连接下，一条链路通常占用 2 个以上 FD（下游入站 + 上游出站/隧道），务必在系统与进程层调大 `ulimit -n`（建议 `65535` 起步）。

### Nginx SSE / 流式反代最小配置模板

```nginx
location /v1/ {
    proxy_pass http://127.0.0.1:8080;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;

    # 关键：关闭缓冲与压缩，确保流式 chunk 实时下发
    proxy_buffering off;
    proxy_request_buffering off;
    proxy_cache off;
    gzip off;
    chunked_transfer_encoding on;

    # 关键：短建连超时 + 长读超时，容忍上游首包思考时间（TTFB）
    proxy_connect_timeout 10s;
    proxy_send_timeout 60s;
    proxy_read_timeout 300s;
}
```

---

## 2. 并发控制与单凭证调度

逆向接口通常对单个账号/凭证有严格的并发或速率限制，网关侧必须做精细化排队，而不是无脑透传：

* **单凭证并发锁 / 信号量**：限制同一凭证同时在线的请求数（如 1~2 并发），超出则排队等待或路由至池内其他健康凭证。
* **出站连接池隔离**：按出口代理节点（`proxy_url`）隔离连接池与超时计数，避免单个出口节点抖动拖垮整台中心网关的协程/事件循环。

---

## 3. 异常熔断与连坐隔离

当上游返回异常状态码时，网关需要区分**单凭证问题**与**出口 IP 级风控**：

| 状态码 / 现象 | 常见归因 | 推荐网关动作 |
| :--- | :--- | :--- |
| **`401` Unauthorized** | Token 过期、被原主顶号、会话失效 | 摘除当前凭证并标记失效（或尝试单次受控刷新），不触发出口 IP 熔断 |
| **`403` Forbidden / Challenge** | 上游风控拦截（可能是账号被封，也可能是出口 IP 被标黑） | 立即停用该凭证；若**同出口 IP 下连续出现多个账号 `403`**，触发 **IP 级熔断**，暂停该 IP 下全部账号的自动任务与调度并告警 |
| **`429` Too Many Requests** | 触发单账号或单 IP 速率上限 | 退避冷却（Exponential Backoff + Jitter），动态降低该凭证/IP 的权重 |
| **外围 `200` 但核心接口报错** | 上游分层风控标记（“假活”） | 禁止仅靠外围接口判活；核心接口连续失败即摘除出调度池 |

---

## 4. 日志脱敏与可观测性

* **严禁明文落盘敏感凭证**：网关日志只记录凭证 ID 摘要、出口节点标识、状态码、TTFB、总耗时与错误分类，不记录完整 `Authorization`、Cookie 或请求敏感载荷。
* **核心监控指标**：按 `出口 IP` 和 `凭证分组` 两个维度统计 `401/403/429` 占比、首包延迟（TTFB）与握手失败率，用于第一时间定位渠道质量劣化。
