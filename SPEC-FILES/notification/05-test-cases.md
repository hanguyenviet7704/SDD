# Notification Module — Test Cases

> Module: `notification`  
> Version: v1.0

---

## 1. Unit Tests

| TC-ID | Test Case | Expected |
|---|---|---|
| NT-U01 | SendEmail with valid template + JP locale | Email rendered in Japanese, sent via SendGrid |
| NT-U02 | SendEmail with unknown template ID | Error logged, admin alerted |
| NT-U03 | SendEmail with user locale=EN | Email rendered in English |
| NT-U04 | SendEmail with user locale=VI, VI template missing | Fallback to JP template |
| NT-U05 | SendGrid fails (5xx) | Retry 3 times, then mark failed |
| NT-U06 | SendGrid fails, SES fallback | Email sent via SES |
| NT-U07 | GenerateWeeklyReport with real data | PDF generated with correct totals |
| NT-U08 | GenerateWeeklyReport with no orders | PDF shows zero revenue, email still sent |

## 2. Integration Tests

| TC-ID | Test Case | Expected |
|---|---|---|
| NT-I01 | `order.created` event → email sent | email_logs record created, status='sent' |
| NT-I02 | `order.cancelled` event → email sent | Cancellation email with reason |
| NT-I03 | `inventory.low_stock` event → admin alert | admin_notifications record + email to admins |
| NT-I04 | GET /admin/notifications | Returns notifications for logged-in admin |
| NT-I05 | POST /admin/notifications/read | Marks specified notifications as read |
| NT-I06 | GET /admin/notifications/unread-count | Returns correct count |
| NT-I07 | PUT /users/me/notification-preferences | Updates preferences |
| NT-I08 | SendGrid bounce webhook | Email marked bounced, email flagged |

## 3. E2E Tests

| TC-ID | Test Case | Expected |
|---|---|---|
| NT-E01 | Place order → receive confirmation email | Email received within 2 minutes (BRD §9.1) |
| NT-E02 | Admin dashboard shows new order notification | Bell badge shows unread count |
| NT-E03 | Weekly report cron triggers | PDF email received at configured time |
