# 02 · 客户端拟真与 TLS/HTTP2 指纹对抗

> 核心原则：光改 `User-Agent` 远远不够。高风控上游会同时校验 **网络层 IP ASN + 传输层 TLS/HTTP2 指纹 + 应用层协议头与设备标识 + 行为节律**。

---

## 1. 客户端拟真的 4 层模型

逆向反代工程中，对抗强度通常逐层递增：

1. **应用层 Header 与遥测**：按真实客户端模拟 UA、平台标识、Header 顺序、设备码及必要的遥测上报。
2. **传输层 TLS / HTTP2 指纹（JA3 / JA4 / Akamai H2）**：绝大多数自研网关的短板。常规语言标准库（如 Python `requests`/OpenSSL、Node 原生 `https`、Go 标准 `crypto/tls`）的握手特征与真实浏览器或桌面端明显不同。
3. **出口 IP ASN 属性**：若上游对机房/云厂商 ASN 设防，传输层拟真得再像，出口 IP 属性不对依然会被一刀切。
4. **行为节律与上下文一致性**：避免无核心业务消耗纯刷外围任务、避免同 IP 多账号整点齐发、避免地理跨度异常。

---

## 2. 为什么只模拟请求头（UA / User-ID）会穿帮？

* **TLS 指纹暴露（JA3 / JA4）**：TLS 指纹提取自握手阶段明文传输的 `ClientHello`（TLS 版本、密码套件及顺序、扩展列表及顺序、椭圆曲线组、签名算法、ALPN 等）。上游无需解密业务内容，在握手层就能识别出请求来自标准库脚本而非官方客户端。
* **HTTP/2 帧特征**：开启 `h2` 时，初始 `SETTINGS` 帧参数、`WINDOW_UPDATE` 大小、Header 压缩顺序同样构成指纹。
* **Header 顺序与缺失字段**：真实客户端每次请求带的 `Accept-Encoding`、`sec-ch-ua`、私有头顺序是固定的，漏字段或字母序重排都会暴露。

---

## 3. 工程落地方案（按适用场景）

### 方案 A：独立 TLS 伪装 HTTP 客户端库（推荐）

* **Node / Bun / TypeScript**：使用 **`impit`**（`apify/impit`，底层基于 Rust + BoringSSL），无需起额外 sidecar 进程；建议按 `(browser_profile, proxy_url)` 维护 LRU 实例池复用连接。
* **Python**：使用 **`curl_cffi`**（`lexiforest/curl_cffi`，底层基于 `libcurl` + BoringSSL）替代标准 `urllib`/`requests`/`httpx`；生产环境建议按 `(impersonate, proxy_url)` 维护有界 LRU `Session` 池以复用 TCP/TLS 连接，并支持环境变量覆盖指纹版本及无依赖时的平滑降级：
  ```python
  from collections import OrderedDict
  from curl_cffi import requests as cffi_requests

  # 按 (impersonate, proxy_url) 维护定长 LRU Session 池，复用 Keep-Alive 与 TLS 会话
  _SESSION_POOL: OrderedDict[tuple[str, str], cffi_requests.Session] = OrderedDict()

  def get_session(impersonate: str = "chrome131", proxy_url: str = "") -> cffi_requests.Session:
      key = (impersonate, proxy_url)
      if key in _SESSION_POOL:
          _SESSION_POOL.move_to_end(key)
          return _SESSION_POOL[key]
      sess = cffi_requests.Session(impersonate=impersonate, proxy=proxy_url or None)
      _SESSION_POOL[key] = sess
      if len(_SESSION_POOL) > 64:
          _, oldest = _SESSION_POOL.popitem(last=False)
          oldest.close()
      return sess
  ```
* **Go**：直接使用 **`uTLS`**（`refraction-networking/utls`）自定义 `ClientHelloSpec`，或直接使用封装好 `fhttp` + HTTP/2 指纹 + CookieJar 的 **`bogdanfinn/tls-client`**。

### 方案 B：本地 Go/uTLS 透明桥接（跨语言网关通用）

当主业务网关（如 Python / Node / Rust）不便替换底层 HTTP 客户端，或需要统一控制长连接与流式读取时，可采用本地 `uTLS` Sidecar 桥：

1. 业务网关将发往上游的 HTTPS 请求通过本地 `HTTP CONNECT` 交给 `uTLS` 桥。
2. 桥负责建立 TCP 连接并完成自定义的 `ClientHello` 握手（精确对齐目标客户端的密码套件、扩展与曲线组）。
3. 握手完成后，桥只做流式转发；Header 构造、keep-alive、SSE 解析仍留在业务层，TLS 证书校验由桥负责。

> *注：上游是否严格校验 TLS 指纹、以及开源指纹库与最新官方客户端是否 100% 一致，通常难以直接验证；在反代架构中将其作为**防御性基线**成本极低、收益明确。*

### 方案 C：指纹浏览器自动化（适合重前端 / 强 JS 挑战场景）

* 主流指纹浏览器底层多为定制 Chromium（使用真实 BoringSSL），**天生具备真实 Chrome TLS 指纹**，不需要额外改 TLS。
* **常见避坑**：保持**浏览器内核版本与 `User-Agent` 主版本号一致**（例如旧内核配最新大版本 UA 会直接穿帮）。
* 普通 SOCKS5 / HTTP `CONNECT` 代理只做 TCP 透传，不会破坏浏览器的 TLS 指纹。

### 边界说明：非 HTTPS 私有二进制协议（如 MTProto）

当目标客户端走原生 TCP 私有二进制协议（如 Telegram MTProto 或各类桌面端/IM 自定义二进制协议）而非标准 HTTPS 时，**不存在浏览器内核，也不存在 JA3/JA4 TLS 指纹与 Canvas/WebGL 指纹**，切勿盲目套用 `curl_cffi` 或浏览器伪装心智模型。此类协议真正有效的防关联维度只有三项：

1. **App 级身份凭证隔离**：若上游将“客户端 App 身份”（如 `api_id` / `api_hash`）与“用户会话身份”（Session）分层校验，严禁多账号共用开源工具的默认公开 App ID（全网脚本都在撞池），应按账号或分组分配独立的客户端凭证。
2. **握手设备元信息避撞**：在连接初始化报文（如设备型号、系统版本字段）中，避免把脚本伪装成与本机或同 IP 正在运行的官方桌面端完全一致的标识（例如已知公开桌面端 ID 混用 `Desktop` 标识极易触发官方会话冲突踢下线）。
3. **出口 IP 与行为权重**：无 TLS 层的协议，风控核心直接回归 **出口 IP ASN 稳定性** 与 **操作节律/行为特征**。

---

## 4. 设备标识、去特征派生与行为节律基线

* **一账号一设备**：设备 ID / 机器码在账号入库或首次初始化时生成并持久化，全生命周期复用。
* **加盐确定性派生与「伪 UUIDv4」合规修正**：若需从账号标识确定性派生设备 ID，**严禁直接对公开 ID 做无盐 `MD5`/`SHA256`**（易与同源开源脚本撞出相同特征）。正确做法是：
  1. **私有盐值隔离**：首次启动时随机生成实例盐值并持久化（多节点集群通过环境变量注入同一盐值），再做加盐哈希派生，去掉开源默认特征。
  2. **RFC 4122 格式修正**：当上游要求标准 UUIDv4 格式（`8-4-4-4-12`）时，需对哈希摘要的 hex 串手动修正版本号与变体位（第 13 位强制为 `'4'`，第 17 位强制为 `'8'`/`'9'`/`'a'`/`'b'` 之一），避免畸形 UUID 触发基础校验。
* **遥测字段的交付边界**：仅用于客户端/桌面端遥测上报的模拟设备指纹（如 `machineId`、`sessionId`），在向外部下游导出或交付凭证时**不应**写入导出文件，避免与下游真实运行环境的硬件标识冲突。
* **错峰与随机抖动**：同一出口 IP 下挂载多个凭证时，**严禁整点定时批量签到、刷新或保活**，必须串行错开并加入随机抖动延迟（Jitter）。
* **异常联动熔断**：详见 [04 · 反代网关调优、流式传输与高可用](./04-gateway-tuning-and-resilience.md)。
