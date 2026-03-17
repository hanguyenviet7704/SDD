# Admin Module — API Specification

> Module: `admin`  
> Version: v2.1 — API-01-01 Format  
> Base URL: `/api/v1/admin`  
> Inherits: API_COMMON_V2.4.MD

---

> **Note:** Product, Order, Coupon, CMS, Inventory admin APIs are in their module specs. This file covers Dashboard, User Management, and Settings.

## Global Errors (Apply to ALL Endpoints)

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/expired/invalid JWT | — |
| 403 | `FORBIDDEN` | Insufficient role (requires admin/manager or super_admin) | `{ "required": "admin" }` |
| 429 | `SYS_RATE_LIMIT` | Exceeded rate limit | `{ "retry_after": 60 }` |
| 500 | `INTERNAL_ERROR` | Unexpected server error | — |

---

## API-10-01: Dashboard KPIs

| Item | Value |
|------|-------|
| **API ID** | API-10-01 |
| **Method** | GET |
| **Path** | `/api/v1/admin/dashboard` |
| **Auth** | Bearer JWT (admin/manager) |

### Request Contract

```go
type DashboardQuery struct {
    Period string `form:"period" binding:"omitempty,oneof=1d 7d 30d 90d"`
}
```

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": {
    "period": "7d",
    "kpis": {
      "total_revenue": 1250000,
      "total_orders": 342,
      "new_users": 56,
      "conversion_rate": 3.2,
      "avg_order_value": 3654
    },
    "comparison": {
      "revenue_change": 12.5,
      "orders_change": 8.3,
      "users_change": -2.1
    },
    "alerts": [
      { "type": "low_stock", "count": 5, "message": "5 products below threshold" },
      { "type": "pending_returns", "count": 3, "message": "3 returns awaiting review" }
    ]
  }
}
```

### Handler Flow

```
Step 1: Verify admin/manager role → FORBIDDEN (403)
Step 2: Aggregate queries per period:
        → Revenue: SUM(orders.total) WHERE status NOT IN ('cancelled')
        → Orders: COUNT(orders) in period
        → Users: COUNT(users) WHERE created_at in period
        → Conversion: orders / unique_visitors (from analytics)
Step 3: Compare with previous period for change %
Step 4: Fetch alerts (low stock, pending returns, pending reviews)
Step 5: Cache result → Redis TTL=60s
Step 6: Return 200
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_INVALID_FORMAT` | Invalid period enum | `{ "field": "period", "allowed": ["1d", "7d", "30d", "90d"] }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager | — |

---

## API-10-02: Revenue Chart Data

| Item | Value |
|------|-------|
| **API ID** | API-10-02 |
| **Method** | GET |
| **Path** | `/api/v1/admin/dashboard/revenue` |
| **Auth** | Bearer JWT (admin/manager) |

### Request Contract

```go
type RevenueChartQuery struct {
    Period      string `form:"period"      binding:"omitempty,oneof=7d 30d 90d 1y"`
    Granularity string `form:"granularity" binding:"omitempty,oneof=day week month"`
}
```

### Response — 200 OK

```json
{
  "data": {
    "labels": ["2025-03-11", "2025-03-12", "..."],
    "datasets": [
      { "label": "Revenue", "data": [180000, 220000, "..."] },
      { "label": "Orders", "data": [48, 62, "..."] }
    ]
  }
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_INVALID_FORMAT` | Invalid period or granularity enum | `{ "field": "granularity" }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager | — |

---

## API-10-03: Top Products

| Item | Value |
|------|-------|
| **API ID** | API-10-03 |
| **Method** | GET |
| **Path** | `/api/v1/admin/dashboard/top-products` |
| **Auth** | Bearer JWT (admin/manager) |

Request: `?limit=10&period=7d`  
Response: Top N products by revenue/quantity in period.

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_OUT_OF_RANGE` | limit < 1 or > 50 | `{ "field": "limit", "max": 50 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager | — |

---

## API-10-04: Admin List Users

| Item | Value |
|------|-------|
| **API ID** | API-10-04 |
| **Method** | GET |
| **Path** | `/api/v1/admin/users` |
| **Auth** | Bearer JWT (super_admin) |

### Request Contract

```go
type AdminListUsersQuery struct {
    Search string `form:"search" binding:"omitempty"`
    Role   string `form:"role"   binding:"omitempty,oneof=customer staff manager super_admin"`
    Status string `form:"status" binding:"omitempty,oneof=active inactive suspended deleted"`
    Page   int    `form:"page"   binding:"omitempty,min=1"`
    Limit  int    `form:"limit"  binding:"omitempty,min=1,max=50"`
}
```

### Response — 200 OK

```json
{
  "data": [
    {
      "id": "usr_001", "email": "tanaka@example.com", "full_name": "Tanaka H.",
      "role": "customer", "status": "active", "order_count": 12,
      "total_spent": 45600, "created_at": "2025-01-15T..."
    }
  ],
  "meta": { "page": 1, "total": 1024 }
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_INVALID_FORMAT` | Invalid role or status enum | `{ "field": "role" }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not super_admin | `{ "required": "super_admin" }` |

---

## API-10-05: Update User Role

| Item | Value |
|------|-------|
| **API ID** | API-10-05 |
| **Method** | PUT |
| **Path** | `/api/v1/admin/users/:id/role` |
| **Auth** | Bearer JWT (super_admin) |

Request: `{ "role": "manager" }`  
Handler: Verify super_admin → update user role → emit 'user.role.changed'

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing role | `{ "field": "role" }` |
| 400 | `VAL_INVALID_FORMAT` | Invalid role enum | `{ "field": "role", "allowed": ["customer", "staff", "manager", "super_admin"] }` |
| 400 | `USER_SELF_ROLE_CHANGE` | Admin trying to change their own role | — |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not super_admin | — |
| 404 | `NOT_FOUND` | Target user not found | — |

---

## API-10-06: Suspend User

| Item | Value |
|------|-------|
| **API ID** | API-10-06 |
| **Method** | PUT |
| **Path** | `/api/v1/admin/users/:id/suspend` |
| **Auth** | Bearer JWT (super_admin) |

Request: `{ "reason": "Policy violation" }`  
Handler: Set status='suspended' → revoke all tokens → emit 'user.suspended'

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing reason | `{ "field": "reason" }` |
| 400 | `USER_SELF_SUSPEND` | Admin trying to suspend themselves | — |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not super_admin | — |
| 404 | `NOT_FOUND` | Target user not found | — |
| 422 | `USER_ALREADY_SUSPENDED` | User already suspended | `{ "suspended_at": "..." }` |

---

## API-10-07: Reactivate User

| Item | Value |
|------|-------|
| **API ID** | API-10-07 |
| **Method** | PUT |
| **Path** | `/api/v1/admin/users/:id/reactivate` |
| **Auth** | Bearer JWT (super_admin) |

Handler: Set status='active' → emit 'user.reactivated'

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not super_admin | — |
| 404 | `NOT_FOUND` | Target user not found | — |
| 422 | `USER_NOT_SUSPENDED` | User is not in suspended status | `{ "status": "active" }` |

---

## API-10-08: Get Settings

| Item | Value |
|------|-------|
| **API ID** | API-10-08 |
| **Method** | GET |
| **Path** | `/api/v1/admin/settings` |
| **Auth** | Bearer JWT (super_admin) |

### Response — 200 OK

```json
{
  "data": {
    "free_shipping_threshold": 5000,
    "max_cart_items": 50,
    "review_auto_approve": false,
    "low_stock_threshold": 10,
    "currency": "JPY",
    "supported_locales": ["ja", "en", "vi"],
    "maintenance_mode": false
  }
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not super_admin | `{ "required": "super_admin" }` |

---

## API-10-09: Update Settings

| Item | Value |
|------|-------|
| **API ID** | API-10-09 |
| **Method** | PUT |
| **Path** | `/api/v1/admin/settings` |
| **Auth** | Bearer JWT (super_admin) |

Request: Partial update of settings object.  
Handler: Validate → update `app_settings` table → invalidate cache → emit 'settings.updated'

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_INVALID_FORMAT` | Invalid field values | `{ "field": "..." }` |
| 400 | `VAL_OUT_OF_RANGE` | Numeric values out of valid range (e.g. threshold < 0) | `{ "field": "free_shipping_threshold", "min": 0 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not super_admin | — |

---

## Rate Limits

| Endpoint | Limit | Window |
|---|---|---|
| `GET /admin/dashboard` | 60 requests | 1 min / user |
| `GET /admin/dashboard/revenue` | 30 requests | 1 min / user |
| `GET /admin/users` | 30 requests | 1 min / user |
| `PUT /admin/users/:id/*` | 10 requests | 1 min / user |
| `PUT /admin/settings` | 5 requests | 1 min / user |
