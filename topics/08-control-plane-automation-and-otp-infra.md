# 08 · 控制面、自动化保活与接码基建架构

> 核心参考：`workbuddy-manager`、`lxf746/any-auto-register`、`Regert888/gpt-auto-register`、`BorisSun0424-boop/zaoba`、`dreamhunter2333/cloudflare_temp_email`、`ZeroPointSix/outlookEmailPlus`。

---

## 1. 控制面（Manager）与数据面（Hub/Gateway）分离

参考 `workbuddy2api-hub` + `workbuddy-manager` 的组合架构，将系统拆为两层：

* **数据面（Proxy Hub）**：Go / Rust / 高性能异步服务，专注低延迟请求转发、协议转换、TLS 指纹拟真与内存级限流熔断。
* **控制面（Manager Panel）**：Web 控制台（常见技术栈：FastAPI/Go + SQLite/Postgres + React/Vue），负责：
  1. **扫码 / OAuth 快捷纳管**：提供可视化二维码或授权回调入口，自动完成凭证入库与初始探活。
  2. **子 Key 与白名单分发**：向上游调用方签发内部虚拟 Key（`sk-...`），支持按模型白名单、RPM/TPM、日额度与指定账号分组隔离权限。
  3. **可观测看板**：通过 SSE 实时推送任务日志、展示账号健康度、冷却倒计时（`cooldown_until`）与调用成功率。

---

## 2. 双模自动化执行引擎

在需要自动化入库、状态同步或页面交互的场景下，单纯依赖重型浏览器资源消耗过大，开源项目普遍采用**双模切换**架构：

| 执行模式 | 技术栈 | 适用场景 | 优缺点 |
| :--- | :--- | :--- | :--- |
| **纯协议模式** | `curl_cffi` / Go `tls-client` + 轻量 JS 运行时（如 QuickJS） | 接口链路清晰、仅含轻量签名或计算型校验的流程 | 并发极高、内存占用极低（可单机数十并发），但维护逆向协议成本高 |
| **浏览器接管模式** | `DrissionPage` / `nodriver` / `patchright` / `camoufox` | 强前端环境探测、复杂 OAuth 交互页面或重度混淆脚本 | 兼容真实渲染环境与原生指纹，但单实例内存高，需严格限制并发度 |

---

## 3. 定时保活与任务编排基线

参考 `zaoba`、`agentrouter-auto-signin` 与 `any-auto-register` 的任务调度设计：

* **异步任务队列 + 错峰调度**：签到、积分领取、Token 预刷新等后台任务不得阻塞转发主链路，也不得在整点（如 `00:00` / `08:00`）对全量账号同时触发；应按账号 ID 哈希分散到时间窗口内，并在步骤间注入随机抖动延迟。
* **周期性轮询的间隔抖动（Jittered Interval）**：对于固定周期轮询任务（如每 10 分钟扫一次），不要使用固定 `sleep` 形成机械的等距心跳；每次执行完毕后应按基础间隔的 **±15%~20%** 随机浮动（例如 `base_interval * uniform(0.82, 1.18)` 并设保底阈值）计算下次唤醒时间。
* **公共目标跨账号去重与单账号异常隔离**：当多账号轮询或监听存在重叠的公共目标（如同一群组/频道）时，调度器应对公共目标做跨账号去重（每轮只扫一次）；同时单账号的代理异常、限流退避（如 `FloodWait`）或移出/封禁标记必须隔离在账号自身上下文中，绝不阻塞或拖垮同批次其他健康账号。
* **漏任务补偿**：记录每个凭证的 `last_checkin_date`，服务重启或错过窗口后仅对未完成账号按错峰队列补执行，不重复刷同一接口。
* **安全边界**：一旦同出口 IP 下某账号在自动任务中触发 `403` / 异常校验，立即暂停该 IP 下全部账号的后台自动任务并告警。

---

## 4. Serverless 临时邮箱与自动接码基建

在测试环境或需要批量接收邮箱验证码（OTP）的自动化流水线中，开源社区已形成极低成本的标准基建模式（以 `cloudflare_temp_email`、`smail`、`outlookEmailPlus` 为代表）：

```text
目标服务发送验证邮件
       │
       ▼
[ Cloudflare Email Routing (Catch-All 泛解析) ]  ── 任意前缀 @yourdomain.com 统一路由
       │
       ▼
[ Cloudflare Workers + D1 (SQLite) ]               ── 持久化邮件正文，支持多域名后缀
       │
       ├──▶ 主动 Webhook 推送至任务编排器
       └──▶ REST API 轮询 (/api/mails?address=...) + 正则提取 OTP / 激活链接
```

### 工程选型要点

* **Catch-All 泛解析优势**：自有域名配合泛解析可动态生成无限随机前缀地址，避免公共临时邮箱域名被上游 WAF 直接拉黑。
* **专注“收信与提取”**：参考 `outlookEmailPlus` 的设计取舍，自动化场景可剥离复杂发件箱逻辑，只保留收信存储、正则模板提取验证码（4~8 位数字或确认链接）及 Admin Key 鉴权接口。
