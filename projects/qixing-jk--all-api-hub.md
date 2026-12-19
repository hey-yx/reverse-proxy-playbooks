# `qixing-jk/all-api-hub` 深度拆解报告（自包含快照）

- **定位**：**All API Hub** — 浏览器扩展形态的 New-API / Sub2API 等中转站一站式资产管理工具
- **技术栈**：TypeScript + WXT 浏览器扩展框架（Chrome / Edge / Firefox / Safari）+ Vitest + Playwright + i18next
- **AI 协作痕迹**：根目录同时包含 `AGENTS.md`、`CLAUDE.md`、`CONTEXT.md`、`REVIEW.md`、`.agents/`、`openspec/`、`knip.ts`（死代码检查），是极其规范的前端工程模板。
- **自包含说明**：记录其架构定位与核心模块布局，脱离原仓库也可复用设计思路。

---

## 1. 目录结构（`src/`）

- `entrypoints/`：浏览器扩展多入口（Popup、Options、Background Service Worker、Content Script）
- `features/`：按业务垂直切分的功能模块（站点余额、用量、自动签到、比价、密钥管理、通道同步）
- `services/`：对接 New-API / Sub2API 兼容站点的 API 适配与健康探测层
- `components/` / `contexts/` / `hooks/` / `styles/`：UI 组件与状态层
- `constants/` / `types/` / `utils/` / `lib/` / `locales/`：通用工具与多语言

---

## 2. 最值得抄的 3 个工程设计

1. **用「浏览器扩展」解决中转站登录态痛点**：
   - 相比服务端定时任务经常要手动抓 Cookie 续期，浏览器扩展天然复用用户在浏览器里的真实会话与指纹，用来管理十几个中转站的余额、自动签到与可用性测试成本极低。
2. **「资产汇总 + 比价 + 一键导出」闭环**：
   - 把分散在各站点的不同计费倍率归一化对比，并直接把可用 Key + Base URL 一键同步给下游工具（如 Cherry Studio / cc-switch），消灭反复复制粘贴。
3. **重型自动化质量门禁**：
   - `knip.ts`（清理死导出/孤立文件）+ `vitest` + `playwright`（Chrome & Firefox 双端 E2E）+ `commitlint` + `husky`，非常适合 AI 大规模改前端时兜底防回归。
