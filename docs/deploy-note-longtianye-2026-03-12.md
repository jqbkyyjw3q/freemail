# freemail 部署备注：longtianye.com（2026-03-12）

这是一份实际部署 `idinging/freemail` 到 Cloudflare 时的简要备注，供后续复用和排障。

## 部署结果

- Worker：`freemail-longtianye-com`
- D1：`freemail-longtianye-com-db`
- R2：`freemail-longtianye-com-eml`
- 正式访问域名：`https://freemail.longtianye.com`
- 备用访问域名：`https://freemail-longtianye-com.longtianye.workers.dev`
- 业务域名：`longtianye.com`

## 已验证能力

- Cloudflare Email Routing → Worker 收件正常
- Resend 发件正常
- 自定义域名访问正常

## 踩坑记录

### 1. `mail.longtianye.com` 有旧 DNS 冲突
最初尝试把 Worker 直接挂到 `mail.longtianye.com`，但该子域名存在历史 DNS 冲突，因此最终改用新的子域名：

- `freemail.longtianye.com`

建议：如果旧子域名已有历史记录，优先换一个干净的新子域名，避免在 Cloudflare Custom Domain 阶段反复卡住。

### 2. `sent_emails` 表结构与代码不一致
实际发件测试时，接口报错：

```text
D1_ERROR: table sent_emails has no column named from_name
```

根因：代码在记录发件历史时会写入 `from_name`，但 `d1-init-basic.sql` 中创建 `sent_emails` 表时缺少该列。

## 本次修复

已将 `d1-init-basic.sql` 中的 `sent_emails` 表补齐：

```sql
from_name TEXT,
```

如果你的线上库已经按旧 schema 初始化过，还需要补执行：

```sql
ALTER TABLE sent_emails ADD COLUMN from_name TEXT;
```

## 建议

- 新部署：直接使用修正后的初始化 SQL。
- 老环境升级：执行 `ALTER TABLE sent_emails ADD COLUMN from_name TEXT;`
- 邮件类部署完成后，不要只测收件；要额外做一次真实发件验证，才能暴露这类 D1 schema drift 问题。
