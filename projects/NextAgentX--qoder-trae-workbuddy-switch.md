# `NextAgentX/qoder-trae-workbuddy-switch` 深度拆解报告（自包含快照）

- **定位**：**Buddy Switch** — 本地多账号工作台，覆盖 **WorkBuddy / CodeBuddy / TraeWork / Qoder** 四条产品线 × 国内/国际共 **6 个独立作用域**
- **技术栈**：Rust Workspace（`crates/` + `src-tauri/`）+ React/TS/Vite 前端 + Docker 可选部署
- **许可协议**：`PolyForm Noncommercial 1.0.0`（**仅限个人非商业使用**，禁止商用/售卖/托管）
- **自包含说明**：本文完整记录其 crate 边界、作用域模型与切号/网关设计，不依赖原仓库存活。

---

## 1. 仓库目录与 Rust Crate 边界

### 业务核心层（`crates/`）
| Crate | 职责 |
| :--- | :--- |
| `buddy-switch-core` | 核心领域模型、6 个作用域抽象、账号状态与待办推导规则 |
| `buddy-switch-vault` | 本地凭据库与安全持久化（只存本机） |
| `buddy-switch-gateway` | 核心 OpenAI / Anthropic 兼容协议转换与转发 |
| `buddy-switch-server` | 独立的无头服务端入口（供 `Dockerfile` / `docker-compose.yml` 部署） |

### 桌面壳与多端入口（`src-tauri/src/`）
- `commands.rs` / `lib.rs` / `main.rs` / `tray.rs`：Tauri IPC 命令与系统托盘
- `auth_webview.rs` / `external_login_webview.rs`：登录授权 WebView
- `gateway.rs` / `qoder_gateway.rs` / `trae_gateway.rs` / `unified_gateway.rs`：各产品线本地转发与统一网关聚合
- `qoder_web.rs` / `companion.rs`：辅助 Web 视图与伴生进程

---

## 2. 最值得抄的 4 个工程设计

1. **「产品线 × 区域」独立作用域隔离**：
   - 国内版与国际版绝不共用同一张账号表或同一个 Token 文件，强制拆分为独立 Scope，从模型层杜绝串区覆盖。
2. **原子切号 + 写失败自动回滚**：
   - 修改官方桌面端本地认证文件时带实时进度，任何一步写入失败自动回滚到切换前快照，避免把客户端配置写坏导致两边都登不上。
3. **待办驱动的概览页（Actionable Overview）**：
   - 不只堆静态余额卡片，而是主动汇总「需要重新登录 / 今日未签到 / 积分即将过期 / 客户端未启动 / 会话副本分叉」五类待办，点击直达修复动作。
4. **核心逻辑下沉 `crates/` 与 Tauri 解耦**：
   - `buddy-switch-core`、`vault`、`gateway` 全部独立于桌面 UI，因此同一套代码既能打成 macOS/Windows/Linux 桌面 App，也能用 `buddy-switch-server` 打成 Docker headless 服务。
