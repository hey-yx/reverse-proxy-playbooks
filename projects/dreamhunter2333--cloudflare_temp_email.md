# `dreamhunter2333/cloudflare_temp_email` 深度拆解报告（自包含快照）

- **定位**：基于 Cloudflare 全家桶的零成本自建域名临时邮箱（收发邮件、附件、SMTP/IMAP/Telegram 推送与 Agent API）
- **技术栈**：Cloudflare Email Routing + Cloudflare Workers（Hono + `postal-mime`）+ **Cloudflare D1（SQLite，非 K2）**
- **许可协议**：MIT
- **自包含说明**：保留完整 D1 表结构、邮件接收与解析链路、JWT 鉴权接口，即便原仓库删除也可直接按本文复现。

---

## 1. D1 核心表结构（`db/schema.sql` 精要）

```sql
-- 原始邮件表（D1 单字段/单行上限 2,000,000 字节）
CREATE TABLE IF NOT EXISTS raw_mails (
    id INTEGER PRIMARY KEY,
    message_id TEXT,
    source TEXT,
    address TEXT,
    raw TEXT,               -- 明文原始 MIME 报文
    raw_blob BLOB,          -- 开启 ENABLE_MAIL_GZIP 时的 gzip 压缩报文
    raw_chunk_key TEXT,     -- 超大邮件分片外键（唯一索引）
    metadata TEXT,
    is_unread INTEGER,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 超大邮件分片表（开启 ENABLE_RAW_MAIL_CHUNKS 且 > 1,000,000 字节时启用）
CREATE TABLE IF NOT EXISTS raw_mail_chunks (
    chunk_key TEXT NOT NULL,
    seq INTEGER NOT NULL,
    data BLOB NOT NULL,
    PRIMARY KEY (chunk_key, seq),
    FOREIGN KEY (chunk_key) REFERENCES raw_mails(raw_chunk_key) ON DELETE CASCADE
);

-- 邮箱地址与过期管理
CREATE TABLE IF NOT EXISTS address (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT UNIQUE,
    password TEXT,
    source_meta TEXT,
    expires_at DATETIME,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

关键索引提示：`raw_mails` 上为 `address`、`created_at`、`message_id`、`raw_chunk_key` 都建了索引——这在 D1 免费版（**500 万读/天，按扫描行数计费**）下极其关键，漏建索引会让一次列表查询迅速烧光日额度。

---

## 2. 邮件接收、存储与解析全链路（`worker/src/`）

1. **接收入口（`email/index.ts` → `receiveEmail`）**：
   - Cloudflare Email Routing 将 Catch-All 邮件转给 Worker `email()` handler（`ForwardableEmailMessage`）。
   - 依次执行：发件人黑名单（`black_list.ts`）→ 垃圾邮件策略（`check_junk.ts` / `junk_mail_policy.ts`）→ 未知地址拦截（查 `address` 表，受 `blockReceiveUnknowAddressEmail` 控制）→ 超大附件剥离（`check_attachment.ts`，`> 2MB` 或按配置裁剪）。
2. **落库与分片（`email/storage.ts` → `storeRawMail`）**：
   - 读取 `message.raw` 文本；若开启 `ENABLE_MAIL_GZIP` 则压缩写入 `raw_blob`。
   - 若开启 `ENABLE_RAW_MAIL_CHUNKS` 且超过 `RAW_MAIL_CHUNK_BYTES`（`1_000_000`），写入 `raw_mail_chunks` 分片表；**写入前会检查表结构是否存在对应列/表**（`PRAGMA table_info`），兼容未迁移老库。
3. **MIME 解析（`utils/mail_parser.ts` → `commonParseMail`）**：
   - 早期 `mail-parser-wasm-worker` 路径已注释，当前实际使用 **`postal-mime`（`PostalMime.parse(raw_mail)`）** 解析出 `{ sender, subject, text, html, headers, attachments }`。
4. **后续触发**：按配置异步执行 AI 提取（`mail_ai_processing/`）、Telegram 推送（`telegram_api/`）、自动回复（`auto_reply.ts`）、转发（`forward.ts`）或 Webhook。

---

## 3. Agent / 脚本标准对接接口

- 统一请求头：`Authorization: Bearer <ADDRESS_JWT>`（站点启用密码时附加 `x-custom-auth: <SITE_PASSWORD>`；**不要误填为 `x-user-token`**）。
- `GET /api/settings` → 探活校验，返回 `{ address, send_balance }`。
- `GET /api/parsed_mails?limit=20&offset=0` → 拉取已解析列表（遇 `429` 指数退避）。
- `GET /api/parsed_mail/:id` → 读取单封详情（`attachments` 仅含元数据）。
- **D1 免费额度边界**（Workers Free）：读 **500 万行/天**、写 **10 万行/天**、总存储 **5 GB**（单库 500 MB，最多 10 库），超限拦截至次日 UTC `00:00` 重置。
