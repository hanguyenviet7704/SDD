# Notification Module — API Specification

> Module: `notification`  
> Version: v1.0 — API-01-01 Format  
> Base URL: `/api/v1`  
> Inherits: API_COMMON_V2.4.MD

---

## Global Errors (Apply to ALL Endpoints)

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/expired/invalid JWT | — |
| 403 | `FORBIDDEN` | Insufficient role | — |
| 429 | `SYS_RATE_LIMIT` | Exceeded rate limit | `{ "retry_after": 60 }` |
| 500 | `INTERNAL_ERROR` | Unexpected server error | — |

---

## API-13-01: Get Admin Notifications

| Item | Value |
|------|-------|
| **API ID** | API-13-01 |
| **Method** | GET |
| **Path** | `/api/v1/admin/notifications` |
| **DB Tables** | `admin_notifications` |
| **Auth** | Bearer JWT (admin/manager/staff) |

### Request Contract

```go
type ListNotificationsQuery struct {
    Unread bool `form:"unread" binding:"omitempty"`
    Page   int  `form:"page"   binding:"omitempty,min=1"`
    Limit  int  `form:"limit"  binding:"omitempty,min=1,max=50"`
}
```

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": [
    {
      "id": "ntf_001",
      "type": "new_order",
      "title": "New order #ord_123",
      "message": "New order — ¥3,586",
      "link": "/admin/orders/ord_123",
      "is_read": false,
      "created_at": "2025-03-17T10:30:00Z"
    }
  ],
  "meta": { "page": 1, "total": 42, "unread": 5 }
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager/staff | — |

---

## API-13-02: Mark Notification(s) as Read

| Item | Value |
|------|-------|
| **API ID** | API-13-02 |
| **Method** | POST |
| **Path** | `/api/v1/admin/notifications/read` |
| **Auth** | Bearer JWT (admin/manager/staff) |

### Request Contract

```go
type MarkReadDTO struct {
    IDs []string `json:"ids" binding:"omitempty,max=50"`
    All bool     `json:"all" binding:"omitempty"`
}
```

If `all: true`, marks ALL unread notifications as read. Otherwise, marks specified IDs.

### Response — 200 OK

```json
{ "status": "success", "code": 200, "data": { "marked": 5 } }
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Neither `ids` nor `all` provided | — |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager/staff | — |

---

## API-13-03: Get Unread Count

| Item | Value |
|------|-------|
| **API ID** | API-13-03 |
| **Method** | GET |
| **Path** | `/api/v1/admin/notifications/unread-count` |
| **Auth** | Bearer JWT (admin/manager/staff) |

### Response — 200 OK

```json
{ "status": "success", "code": 200, "data": { "count": 5 } }
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |

---

## API-13-04: Get Email Logs (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-13-04 |
| **Method** | GET |
| **Path** | `/api/v1/admin/notifications/email-logs` |
| **Auth** | Bearer JWT (super_admin) |

### Request Contract

```go
type EmailLogQuery struct {
    Status     string `form:"status"     binding:"omitempty,oneof=sent failed bounced"`
    TemplateID string `form:"template"   binding:"omitempty"`
    From       string `form:"from"       binding:"omitempty,datetime=2006-01-02"`
    To         string `form:"to"         binding:"omitempty,datetime=2006-01-02"`
    Page       int    `form:"page"       binding:"omitempty,min=1"`
    Limit      int    `form:"limit"      binding:"omitempty,min=1,max=50"`
}
```

### Response — 200 OK

```json
{
  "data": [
    {
      "id": "elog_001",
      "template_id": "order-confirmation",
      "recipient_email": "tanaka@example.com",
      "subject": "ご注文確認 — #ord_001",
      "status": "sent",
      "provider": "sendgrid",
      "sent_at": "2025-03-17T10:31:00Z",
      "opened_at": "2025-03-17T11:00:00Z"
    }
  ],
  "meta": { "page": 1, "total": 1560 }
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_INVALID_FORMAT` | Invalid status or date format | `{ "field": "status" }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not super_admin | — |

---

## API-13-05: SendGrid Webhook (Bounce/Delivery)

| Item | Value |
|------|-------|
| **API ID** | API-13-05 |
| **Method** | POST |
| **Path** | `/api/v1/notifications/sendgrid/webhook` |
| **Auth** | SendGrid webhook signature |

### Handler Flow

```
Step 1: Verify SendGrid event signature
Step 2: Parse events array
Step 3: For each event:
        → delivered: UPDATE email_logs SET status='delivered'
        → open: UPDATE email_logs SET opened_at=timestamp
        → bounce: UPDATE email_logs SET status='bounced', bounce_reason=$reason
          → Hard bounce: flag email address, alert admin
        → spam_report: log + flag user's email preference
Step 4: Return 200
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | — | Invalid SendGrid signature | No body |
| 200 | — | Always for valid events | Prevents retry |

---

## API-13-06: Update Notification Preferences (User)

| Item | Value |
|------|-------|
| **API ID** | API-13-06 |
| **Method** | PUT |
| **Path** | `/api/v1/users/me/notification-preferences` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type NotificationPreferencesDTO struct {
    OrderUpdates    bool `json:"order_updates"`
    ShippingUpdates bool `json:"shipping_updates"`
}
```

> Note: Transactional emails (OTP, password reset, order confirmation, refund) cannot be disabled.

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |

---

## Rate Limits

| Endpoint | Limit | Window |
|---|---|---|
| `GET /admin/notifications` | 60 requests | 1 min / user |
| `POST /admin/notifications/read` | 30 requests | 1 min / user |
| `GET /admin/notifications/unread-count` | 120 requests | 1 min / user |
| `GET /admin/notifications/email-logs` | 30 requests | 1 min / user |
