# Notification Module — Backend

> Module: `notification`  
> Version: v1.0

---

## 1. Service Layer

| Method | Description | Trigger |
|---|---|---|
| `SendEmail` | Send transactional email via SendGrid/SES | Event-driven |
| `SendAdminAlert` | Create in-app admin notification | Event-driven |
| `GenerateWeeklyReport` | Generate PDF + send email | Cron (Monday 8:00 JST) |
| `GetAdminNotifications` | List admin notifications | API-13-01 |
| `MarkAsRead` | Mark notification(s) read | API-13-02 |
| `GetUnreadCount` | Count unread for badge | API-13-03 |

---

## 2. Email Template Registry

All emails use HTML responsive templates with locale-based content.

### 2.1 Auth Templates

| Template ID | Event | Subject (JP) | Subject (EN) |
|---|---|---|---|
| `auth-welcome` | `user.created` | NihonMartへようこそ！ | Welcome to NihonMart! |
| `auth-otp` | `auth.otp.requested` | 認証コード: {otp} | Your verification code: {otp} |
| `auth-password-reset` | `auth.reset.requested` | パスワードリセット | Password Reset Request |
| `auth-account-locked` | `auth.account.locked` | アカウントがロックされました | Account has been locked |

### 2.2 Order Templates

| Template ID | Event | Subject (JP) | Subject (EN) |
|---|---|---|---|
| `order-confirmation` | `order.created` | ご注文確認 — #{orderId} | Order Confirmation — #{orderId} |
| `order-status-changed` | `order.status.changed` | ご注文状況の更新 — #{orderId} | Order Status Update — #{orderId} |
| `order-cancelled` | `order.cancelled` | ご注文キャンセル — #{orderId} | Order Cancelled — #{orderId} |
| `order-shipped` | `order.shipped` | 発送のお知らせ — #{orderId} | Your order has shipped — #{orderId} |
| `order-delivered` | `order.delivered` | 配達完了 — #{orderId} | Your order has been delivered |

### 2.3 Payment Templates

| Template ID | Event | Subject (JP) | Subject (EN) |
|---|---|---|---|
| `payment-confirmed` | `payment.confirmed` | お支払い確認 — #{orderId} | Payment Confirmed — #{orderId} |
| `payment-failed` | `payment.failed` | お支払いに失敗しました | Payment Failed |
| `refund-processed` | `payment.refunded` | 返金処理のお知らせ | Refund Processed |
| `bank-transfer-info` | `order.created` (bank) | お振込先情報 — #{orderId} | Bank Transfer Details — #{orderId} |

### 2.4 Return Templates

| Template ID | Event | Subject (JP) | Subject (EN) |
|---|---|---|---|
| `return-received` | `order.return.requested` | 返品リクエスト受付 — #{orderId} | Return Request Received |
| `return-approved` | `order.return.approved` | 返品承認 — #{orderId} | Return Approved |
| `return-rejected` | `order.return.rejected` | 返品リクエストについて — #{orderId} | Return Request Update |

### 2.5 Admin Templates

| Template ID | Trigger | Recipients |
|---|---|---|
| `admin-low-stock` | `inventory.low_stock` | Configured admin emails |
| `admin-weekly-report` | Cron Monday 8:00 JST | Yamamoto Keiko, Tanaka Hiroshi |

---

## 3. Event → Email Mapping

```
Event Bus (Redis Pub/Sub or RabbitMQ)
  │
  ├── user.created           → SendEmail('auth-welcome', userId)
  ├── auth.otp.requested     → SendEmail('auth-otp', email, { otp })
  ├── auth.reset.requested   → SendEmail('auth-password-reset', email, { resetUrl })
  ├── auth.account.locked    → SendEmail('auth-account-locked', userId)
  │
  ├── order.created          → SendEmail('order-confirmation', userId, { order })
  │                          → SendAdminAlert('new_order', { orderId, total })
  ├── order.status.changed   → SendEmail('order-status-changed', userId, { order, newStatus })
  ├── order.cancelled        → SendEmail('order-cancelled', userId, { order, reason })
  ├── order.shipped          → SendEmail('order-shipped', userId, { order, tracking })
  ├── order.delivered        → SendEmail('order-delivered', userId, { order })
  │
  ├── payment.confirmed      → SendEmail('payment-confirmed', userId, { order })
  ├── payment.failed         → SendEmail('payment-failed', userId, { order })
  ├── payment.refunded       → SendEmail('refund-processed', userId, { order, amount })
  │
  ├── order.return.requested → SendEmail('return-received', userId, { order })
  │                          → SendAdminAlert('return_request', { orderId })
  ├── order.return.approved  → SendEmail('return-approved', userId, { order })
  ├── order.return.rejected  → SendEmail('return-rejected', userId, { order, reason })
  │
  ├── inventory.low_stock    → SendAdminAlert('low_stock', { productId, stock })
  │                          → SendEmail('admin-low-stock', admins, { products })
  │
  └── review.flagged         → SendAdminAlert('review_flagged', { reviewId })
```

---

## 4. Email Sending Logic

```
SendEmail(templateId, recipientId, data):
  Step 1: Resolve recipient → get email, locale from users table
  Step 2: Load template by templateId + locale (JP/EN/VI)
         → Fallback chain: user.locale → 'ja' (default)
  Step 3: Render template with data (Handlebars/Nunjucks)
  Step 4: Send via SendGrid API (primary) or AWS SES (fallback)
         → Set From: noreply@nihonmart.jp
         → Set Reply-To: support@nihonmart.jp
  Step 5: Log → INSERT INTO email_logs (...)
  Step 6: If send fails:
         → Retry 3 times with exponential backoff (1s, 5s, 30s)
         → After 3 fails: log as failed, alert admin
```

### SendGrid Configuration

```json
{
  "api_key": "ENV: SENDGRID_API_KEY",
  "from_email": "noreply@nihonmart.jp",
  "from_name": "NihonMart",
  "reply_to": "support@nihonmart.jp",
  "templates_prefix": "nihonmart-",
  "tracking": { "click": true, "open": true },
  "unsubscribe_group_id": null,
  "ip_pool": "production"
}
```

### SES Fallback

Used when SendGrid API returns 5xx or timeout > 10s.

---

## 5. Weekly Report Generation (CR-005)

```
GenerateWeeklyReport():
  Cron: Every Monday 08:00 JST (= Sunday 23:00 UTC)
  
  Step 1: Query revenue data for previous week (Mon 00:00 → Sun 23:59 JST)
         → Total revenue, order count, avg order value
         → Top 10 products by revenue
         → Top 10 products by quantity
         → New users count
         → Return/refund summary
  Step 2: Generate PDF using Puppeteer or PDFKit
         → Template: A4, NihonMart branding, JP text
         → Charts: revenue by day (bar chart), top products (table)
  Step 3: Upload PDF → S3: reports/{year}/{week}/weekly-report-{date}.pdf
  Step 4: Send email 'admin-weekly-report':
         → To: Yamamoto Keiko, Tanaka Hiroshi (configurable in admin settings)
         → Attach PDF + inline summary in email body
  Step 5: Log in email_logs
```

---

## 6. Cache Strategy (Redis)

| Key Pattern | TTL | Purpose |
|---|---|---|
| `admin:notifications:{userId}:unread` | 300s | Unread count for badge |

---

## 7. Event Emission

| Event | Trigger | Payload |
|---|---|---|
| `email.sent` | After successful send | `{ emailLogId, templateId, recipient }` |
| `email.failed` | After 3 failed retries | `{ emailLogId, error }` |
| `email.bounced` | SendGrid bounce webhook | `{ email, reason }` |

---

## 8. i18n Keys

| Key | en | ja |
|---|---|---|
| `i18n.EmailSent` | Email sent successfully. | メールが送信されました。 |
| `i18n.EmailFailed` | Failed to send email. | メール送信に失敗しました。 |
| `i18n.NoUnread` | No unread notifications. | 未読の通知はありません。 |
