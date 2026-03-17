# Notification Module — Database

> Module: `notification`  
> Version: v1.0

---

## 1. Tables

### admin_notifications

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | VARCHAR(26) | PK, ULID | Notification ID |
| `user_id` | VARCHAR(26) | FK → users.id, NOT NULL | Target admin user |
| `type` | VARCHAR(50) | NOT NULL | new_order, return_request, low_stock, payment_confirmed, review_flagged |
| `title` | VARCHAR(200) | NOT NULL | Notification title |
| `message` | VARCHAR(500) | NOT NULL | Notification message |
| `link` | VARCHAR(500) | | Relative URL to relevant admin page |
| `ref_id` | VARCHAR(26) | | Reference ID (orderId, productId, etc.) |
| `is_read` | BOOLEAN | DEFAULT false | Read status |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() | — |

### email_logs

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | VARCHAR(26) | PK, ULID | Log ID |
| `template_id` | VARCHAR(100) | NOT NULL | Template identifier |
| `recipient_email` | VARCHAR(255) | NOT NULL | Recipient email |
| `recipient_user_id` | VARCHAR(26) | FK → users.id | May be null for admin-only emails |
| `subject` | VARCHAR(500) | NOT NULL | Rendered email subject |
| `status` | VARCHAR(20) | NOT NULL, DEFAULT 'queued' | queued, sent, delivered, failed, bounced |
| `provider` | VARCHAR(20) | NOT NULL | sendgrid, ses |
| `provider_message_id` | VARCHAR(255) | | Provider's message ID for tracking |
| `error_message` | TEXT | | Error details if failed |
| `retry_count` | INTEGER | DEFAULT 0 | Number of retries |
| `sent_at` | TIMESTAMPTZ | | When sent to provider |
| `delivered_at` | TIMESTAMPTZ | | When delivered (from webhook) |
| `opened_at` | TIMESTAMPTZ | | When opened (from webhook) |
| `bounced_at` | TIMESTAMPTZ | | When bounced |
| `bounce_reason` | VARCHAR(500) | | Bounce reason |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() | — |

### notification_preferences

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `user_id` | VARCHAR(26) | PK, FK → users.id | User |
| `order_updates` | BOOLEAN | DEFAULT true | Order status email opt-in |
| `shipping_updates` | BOOLEAN | DEFAULT true | Shipping email opt-in |
| `updated_at` | TIMESTAMPTZ | DEFAULT NOW() | — |

---

## 2. Indexes

| Index | Table | Columns | Purpose |
|-------|-------|---------|---------|
| `idx_admin_notif_user_read` | `admin_notifications` | `user_id, is_read, created_at DESC` | Unread list + count |
| `idx_email_logs_status` | `email_logs` | `status, created_at` | Failed email retry queue |
| `idx_email_logs_recipient` | `email_logs` | `recipient_email` | Lookup by email |
| `idx_email_logs_template` | `email_logs` | `template_id, created_at` | Template analytics |

---

## 3. SQL Queries

```sql
-- sqlSelectAdminNotifications
SELECT id, type, title, message, link, is_read, created_at
FROM admin_notifications
WHERE user_id = $1 {unread_filter}
ORDER BY created_at DESC
LIMIT $limit OFFSET $offset

-- sqlCountUnread
SELECT COUNT(*) FROM admin_notifications
WHERE user_id = $1 AND is_read = false

-- sqlMarkRead
UPDATE admin_notifications SET is_read = true
WHERE id = ANY($1) AND user_id = $2

-- sqlMarkAllRead
UPDATE admin_notifications SET is_read = true
WHERE user_id = $1 AND is_read = false

-- sqlInsertAdminNotification
INSERT INTO admin_notifications (id, user_id, type, title, message, link, ref_id, created_at)
VALUES ($1, $2, $3, $4, $5, $6, $7, NOW())

-- sqlInsertEmailLog
INSERT INTO email_logs (id, template_id, recipient_email, recipient_user_id, subject,
    status, provider, created_at)
VALUES ($1, $2, $3, $4, $5, 'queued', $6, NOW())
RETURNING id

-- sqlUpdateEmailLogSent
UPDATE email_logs SET status = 'sent', provider_message_id = $2, sent_at = NOW()
WHERE id = $1

-- sqlUpdateEmailLogFailed
UPDATE email_logs SET status = 'failed', error_message = $2, retry_count = retry_count + 1
WHERE id = $1

-- sqlSelectFailedEmails (for retry job)
SELECT * FROM email_logs
WHERE status = 'failed' AND retry_count < 3 AND created_at > NOW() - INTERVAL '24 hours'
ORDER BY created_at ASC LIMIT 50

-- sqlCleanupOldNotifications (scheduled — keep 90 days)
DELETE FROM admin_notifications WHERE created_at < NOW() - INTERVAL '90 days'

-- sqlSelectNotificationPreferences
SELECT * FROM notification_preferences WHERE user_id = $1

-- sqlUpsertNotificationPreferences
INSERT INTO notification_preferences (user_id, order_updates, shipping_updates, updated_at)
VALUES ($1, $2, $3, NOW())
ON CONFLICT (user_id) DO UPDATE SET
    order_updates = $2, shipping_updates = $3, updated_at = NOW()
```

---

## 4. Data Retention

| Table | Retention | Action |
|---|---|---|
| `admin_notifications` | 90 days | Auto-delete old read notifications |
| `email_logs` | 1 year | Archive to S3 after 90 days, delete after 1 year |
| `notification_preferences` | Permanent | Deleted with user account |
