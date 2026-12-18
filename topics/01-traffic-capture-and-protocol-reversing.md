# 01 · 抓包分析与协议逆向基线

> 核心原则：在写第一行反代代码之前，先完整还原真实客户端的**全链路请求画像**，而不是只盯着单个业务接口的 URL 和 Body。

---

## 1. 流量捕获分层与工具选型

针对不同形态的官方客户端，抓包切入点不同：

| 客户端形态 | 常见技术栈 | 抓包与分析思路 |
| :--- | :--- | :--- |
| **Web / PWA** | 浏览器 | 直接使用 DevTools Network + HAR 导出；注意观察 `Service Worker`、WebSocket 与 `fetch` 携带的 `sec-ch-*`、`Origin`/`Referer` |
| **桌面端** | Electron / Tauri / 原生 C++/Go/Rust | 使用系统代理（mitmproxy / Charles / Reqable）捕获；若开启证书固定（SSL Pinning）或忽略系统代理，需结合 `Proxifier`/TUN 透明代理，或参考 `httptoolkit/frida-interception-and-unpinning` 对 BoringSSL / Node TLS 校验函数做运行时 Hook 绕过 |
| **移动端** | Android / iOS | Android 7+ 需处理用户证书信任与 SSL Pinning；优先使用 `frida-interception-and-unpinning` 覆盖 OkHttp / TrustManagerImpl / Flutter / BoringSSL 解钉，在抓包阶段记录**冷启动 -> 登录/授权 -> 心跳/配置拉取 -> 核心接口 -> 刷新**全流程；复杂接口可配合 `mitmproxy2swagger` 快速导出 Schema |

---

## 2. 必须还原的 4 类协议要素

只抄 `Authorization` 和 JSON Body 往往会在高风控上游直接失败，抓包时应系统性提取以下信息：

1. **Header 完整性与顺序**
   * 记录真实客户端每次请求携带的 `User-Agent`、`Accept-Encoding`、`sec-ch-ua*`、`Connection`、私有版本头（如 `X-Client-Version`、`X-Platform`）以及**字段排列顺序**。
   * 对每个关键接口（登录、刷新、状态查询、核心业务接口）分别模板化，避免不同接口混用同一套 Header。
2. **设备标识与动态签名**
   * 识别 `X-Device-Id`、`X-Machine-Id`、`X-Request-Id`、`X-Signature`、`timestamp` / `nonce` 等字段的生成规律。
   * **静态设备标识**（如机器码、安装 UUID）必须做到**一凭证一固定值持久化存库**，严禁每次请求随机生成。
3. **外围接口与遥测心跳**
   * 关注客户端启动和运行期顺带发出的配置拉取、版本检查、遥测埋点（Telemetry）或保活心跳。
   * 决定哪些需要低频模拟，哪些高频连发反而会触发风控。
4. **传输层与协议版本**
   * 确认上游协商的是 `HTTP/1.1` 还是 `HTTP/2`（ALPN `h2`），以及是否存在对 `h2` 帧特征的强依赖。

---

## 3. 上游风控分层规律：为什么“登录正常、一用就炸”？

很多上游服务采用**分层风控**策略，不能用外围接口的 `200 OK` 代表账号/IP 处于健康状态：

* **外围接口（低校验层）**：如 OAuth 授权、Token 刷新、用户信息/余额查询、签到或活动接口。即便账号或出口 IP 已被上游标灰，这些接口往往仍正常返回 `200`。
* **核心业务接口（强校验层）**：真正消耗计算资源或核心配额的接口（如生成、推理、下单、写入）。上游通常只在此处执行全量校验（TLS 指纹 + IP ASN + 行为上下文），直接拦截并返回 `403` / `429` 或风控 challenge。

### 工程基线

* **避免“连刷”特征**：不要在授权/登录成功后的瞬间，连续以固定节拍触发 `刷新 -> 查状态 -> 签到 -> 业务请求`。入库或初始化阶段仅做 **1 次轻量探活**，其余后台任务应异步错峰并加入随机抖动延迟。
* **建立真可用性探测**：健康检查应尽量贴近核心接口的最小代价路径（或统计真实业务流量状态码），而不是只看外围查询接口。
