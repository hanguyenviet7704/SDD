# Order Module — API Specification

> Module: `order`  
> Version: v2.1 — API-01-01 Format  
> Base URL: `/api/v1/orders`  
> Inherits: API_COMMON_V2.4.MD

---

## Global Errors (Apply to ALL Endpoints)

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/expired/invalid JWT | — |
| 403 | `FORBIDDEN` | Insufficient role (admin endpoints) or order doesn't belong to user | — |
| 429 | `SYS_RATE_LIMIT` | Exceeded rate limit | `{ "retry_after": 60 }` |
| 500 | `INTERNAL_ERROR` | Unexpected server error | — |

---

## API-06-01: List Orders

| Item | Value |
|------|-------|
| **API ID** | API-06-01 |
| **Method** | GET |
| **Path** | `/api/v1/orders` |
| **DB Tables** | `orders`, `order_items`, `products` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type ListOrdersQuery struct {
    Status string `form:"status" binding:"omitempty,oneof=pending_payment confirmed processing shipped delivered cancelled returned"`
    From   string `form:"from"   binding:"omitempty,datetime=2006-01-02"`
    To     string `form:"to"     binding:"omitempty,datetime=2006-01-02"`
    Page   int    `form:"page"   binding:"omitempty,min=1"`
    Limit  int    `form:"limit"  binding:"omitempty,min=1,max=20"`
}
```

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": [
    {
      "id": "ord_001",
      "status": "shipped",
      "total": 3586,
      "currency": "JPY",
      "item_count": 3,
      "items_preview": [
        { "name": "Pocky Chocolate", "image_url": "...", "quantity": 2 }
      ],
      "created_at": "2025-03-15T10:30:00Z"
    }
  ],
  "meta": { "page": 1, "limit": 10, "total": 24 }
}
```

### Filter → WHERE Mapping

| Param | WHERE |
|-------|-------|
| `status` | `o.status = $status` |
| `from` | `o.created_at >= $from` |
| `to` | `o.created_at <= $to + '23:59:59'` |
| Default | `o.user_id = JWT.sub, ORDER BY o.created_at DESC` |

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_INVALID_FORMAT` | Invalid status enum or date format | `{ "field": "status" }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |

---

## API-06-02: Get Order Detail

| Item | Value |
|------|-------|
| **API ID** | API-06-02 |
| **Method** | GET |
| **Path** | `/api/v1/orders/:orderId` |
| **DB Tables** | `orders`, `order_items`, `payments`, `shipments` |
| **Auth** | Bearer JWT |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": {
    "id": "ord_001",
    "status": "shipped",
    "status_timeline": [
      { "status": "pending_payment", "timestamp": "2025-03-15T10:30:00Z" },
      { "status": "confirmed", "timestamp": "2025-03-15T10:35:00Z" },
      { "status": "processing", "timestamp": "2025-03-16T08:00:00Z" },
      { "status": "shipped", "timestamp": "2025-03-17T09:00:00Z" }
    ],
    "items": [
      {
        "product_id": "prod_001", "name": "Pocky Chocolate",
        "image_url": "...", "quantity": 2,
        "unit_price": 1280, "line_total": 2560
      }
    ],
    "address_snapshot": { "recipient_name": "Tanaka H.", "address_line": "..." },
    "shipping": {
      "method": "yamato", "fee": 500, "tracking_number": "YMT-123456",
      "tracking_url": "https://tracking.yamato.co.jp/...",
      "estimated_delivery": "2025-03-20"
    },
    "payment": { "method": "paypay", "status": "confirmed", "paid_at": "2025-03-15T10:35:00Z" },
    "subtotal": 2560, "shipping_fee": 500, "discount": 256, "total": 2804,
    "coupon_code": "WELCOME10",
    "note": "Leave at door",
    "can_cancel": false,
    "can_return": true,
    "created_at": "2025-03-15T10:30:00Z"
  }
}
```

### Handler Flow

```
Step 1: Extract userId from JWT
Step 2: SELECT order + items + payment + shipment WHERE order.id=$orderId AND user_id=$userId
        → Not found: NOT_FOUND (404)
Step 3: Build status_timeline from order_status_history
Step 4: Compute can_cancel: status IN ('pending_payment','confirmed') AND created_at > NOW() - 30min
Step 5: Compute can_return: status = 'delivered' AND delivered_at > NOW() - 14 days
Step 6: Return 200
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | Order doesn't belong to user | — |
| 404 | `NOT_FOUND` | Order not found | — |

---

## API-06-03: Cancel Order

| Item | Value |
|------|-------|
| **API ID** | API-06-03 |
| **Method** | POST |
| **Path** | `/api/v1/orders/:orderId/cancel` |
| **DB Tables** | `orders`, `payments`, `products` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type CancelOrderDTO struct {
    Reason string `json:"reason" binding:"required,min=1,max=500"`
}
```

### Handler Flow

```
Step 1: Verify ownership → NOT_FOUND (404)
Step 2: Check cancellable:
        → Status NOT IN ('pending_payment','confirmed'): ORDER_CANCEL_NOT_ALLOWED (422)
        → Created > 30 min ago: ORDER_CANCEL_TIMEOUT (422)
Step 3: Update order → status = 'cancelled', cancel_reason = $reason
Step 4: If payment confirmed: initiate refund (PayPay/Stripe API)
Step 5: Restore stock → UPDATE products SET stock = stock + qty for each item
Step 6: Insert status_history record
Step 7: Emit 'order.cancelled'
Step 8: Return 200
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing reason | `{ "field": "reason" }` |
| 400 | `VAL_TOO_LONG` | Reason > 500 chars | `{ "field": "reason", "max": 500 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | Order doesn't belong to user | — |
| 404 | `NOT_FOUND` | Order not found | — |
| 422 | `ORDER_CANCEL_NOT_ALLOWED` | Status not cancellable (shipped/delivered/cancelled) | `{ "status": "shipped" }` |
| 422 | `ORDER_CANCEL_TIMEOUT` | Past 30-minute cancellation window | `{ "created_at": "...", "deadline": "..." }` |
| 503 | `SYS_PAYMENT_UNAVAILABLE` | Refund API (PayPay/Stripe) unavailable | — |

### Acceptance Criteria

| # | Test Case | Expected |
|---|-----------|----------|
| AC1 | Cancel pending order within 30 min | 200 + status='cancelled' |
| AC2 | Cancel shipped order | 422 `ORDER_CANCEL_NOT_ALLOWED` |
| AC3 | Cancel after 30 min | 422 `ORDER_CANCEL_TIMEOUT` |
| AC4 | Stock restored after cancel | products.stock incremented |
| AC5 | Refund initiated if paid | PayPay/Stripe refund API called |
| AC6 | Missing reason | 400 `REQUIRED_FIELD` |

---

## API-06-04: Request Return

| Item | Value |
|------|-------|
| **API ID** | API-06-04 |
| **Method** | POST |
| **Path** | `/api/v1/orders/:orderId/return` |
| **DB Tables** | `orders`, `return_requests` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type ReturnRequestDTO struct {
    Reason      string `json:"reason"      binding:"required,oneof=defective wrong_item not_as_described changed_mind other"`
    Description string `json:"description" binding:"required,min=10,max=1000"`
}
```

| Param | Type | Required | Validation |
|-------|------|:--------:|------------|
| `reason` | string | ✓ | Enum: defective, wrong_item, not_as_described, changed_mind, other |
| `description` | string | ✓ | 10–1000 chars |
| `images` | file[] | | Max 5, each ≤ 5MB |

### Handler Flow

```
Step 1: Verify ownership
Step 2: Check returnable:
        → Status != 'delivered': ORDER_RETURN_NOT_ALLOWED (422)
        → Delivered > 14 days ago: ORDER_RETURN_EXPIRED (422)
        → Return already requested: ORDER_RETURN_DUPLICATE (409)
Step 3: Upload images (if any) → S3
Step 4: INSERT INTO return_requests (...)
Step 5: Update order status → 'return_requested'
Step 6: Emit 'order.return.requested'
Step 7: Return 201
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing reason or description | `{ "field": "reason" }` |
| 400 | `VAL_INVALID_FORMAT` | Reason not one of allowed values | `{ "field": "reason" }` |
| 400 | `VAL_TOO_SHORT` | Description < 10 chars | `{ "field": "description", "min": 10 }` |
| 400 | `VAL_TOO_LONG` | Description > 1000 chars | `{ "field": "description", "max": 1000 }` |
| 400 | `VAL_FILE_TOO_LARGE` | Image > 5MB | — |
| 400 | `VAL_FILE_TYPE` | Image not JPG/PNG/WebP | — |
| 400 | `VAL_FILE_COUNT` | More than 5 images | `{ "max": 5 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | Order doesn't belong to user | — |
| 404 | `NOT_FOUND` | Order not found | — |
| 409 | `ORDER_RETURN_DUPLICATE` | Return already requested for this order | — |
| 422 | `ORDER_RETURN_NOT_ALLOWED` | Order not in 'delivered' status | `{ "status": "shipped" }` |
| 422 | `ORDER_RETURN_EXPIRED` | Past 14-day return window | `{ "delivered_at": "...", "deadline": "..." }` |

---

## API-06-05: Download Invoice

| Item | Value |
|------|-------|
| **API ID** | API-06-05 |
| **Method** | GET |
| **Path** | `/api/v1/orders/:orderId/invoice` |
| **Auth** | Bearer JWT |

### Response

Content-Type: `application/pdf`

### Handler Flow

```
Step 1: Verify ownership → FORBIDDEN (403)
Step 2: Check order status ∈ confirmed, processing, shipped, delivered
        → Pending/cancelled: INVOICE_NOT_AVAILABLE (422)
Step 3: Generate PDF from order data (cached if already generated)
Step 4: Return PDF stream
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | Order doesn't belong to user | — |
| 404 | `NOT_FOUND` | Order not found | — |
| 422 | `INVOICE_NOT_AVAILABLE` | Order status is pending or cancelled | `{ "status": "pending_payment" }` |

---

## API-06-06 to 06-09: Admin Order Endpoints

### API-06-06: Admin List Orders

| Item | Value |
|------|-------|
| **API ID** | API-06-06 |
| **Method** | GET |
| **Path** | `/api/v1/admin/orders` |
| **Auth** | Bearer JWT (admin/manager) |

Additional filters: all users, date range, payment method, export.

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager | — |

### API-06-07: Admin Update Order Status

| Item | Value |
|------|-------|
| **API ID** | API-06-07 |
| **Method** | PUT |
| **Path** | `/api/v1/admin/orders/:orderId/status` |
| **Auth** | Bearer JWT (admin/manager) |

```go
type UpdateOrderStatusDTO struct {
    Status         string `json:"status" binding:"required,oneof=confirmed processing shipped delivered"`
    TrackingNumber string `json:"tracking_number" binding:"omitempty"`
    Note           string `json:"note" binding:"omitempty,max=500"`
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing status | `{ "field": "status" }` |
| 400 | `VAL_INVALID_FORMAT` | Invalid status enum | `{ "field": "status" }` |
| 400 | `ORDER_INVALID_TRANSITION` | Invalid status transition (e.g. pending → delivered) | `{ "from": "pending", "to": "delivered", "allowed": ["confirmed"] }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager | — |
| 404 | `NOT_FOUND` | Order not found | — |

### API-06-08: Admin Approve/Reject Return

| Item | Value |
|------|-------|
| **API ID** | API-06-08 |
| **Method** | POST |
| **Path** | `/api/v1/admin/orders/:orderId/return/handle` |
| **Auth** | Bearer JWT (admin/manager) |

```go
type HandleReturnDTO struct {
    Action string `json:"action" binding:"required,oneof=approve reject"`
    Reason string `json:"reason" binding:"omitempty,max=500"`
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing action | `{ "field": "action" }` |
| 400 | `VAL_INVALID_FORMAT` | Action not approve/reject | `{ "field": "action" }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager | — |
| 404 | `NOT_FOUND` | Order or return request not found | — |
| 422 | `RETURN_NOT_PENDING` | Return request not in pending status | `{ "status": "approved" }` |

### API-06-09: Export Orders

| Item | Value |
|------|-------|
| **API ID** | API-06-09 |
| **Method** | GET |
| **Path** | `/api/v1/admin/orders/export` |
| **Auth** | Bearer JWT (admin/manager) |

Query: `?from=2025-03-01&to=2025-03-31&format=csv`  
Response: CSV/XLSX file download.

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_INVALID_FORMAT` | Invalid date format or unsupported export format | `{ "field": "format", "allowed": ["csv", "xlsx"] }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager | — |
| 422 | `EXPORT_TOO_LARGE` | Date range results in > 10,000 orders | `{ "max_rows": 10000, "actual": 15230 }` |

---

## Rate Limits

| Endpoint | Limit | Window |
|---|---|---|
| `GET /orders` | 30 requests | 1 min / user |
| `GET /orders/:id` | 60 requests | 1 min / user |
| `POST /orders/:id/cancel` | 5 requests | 1 min / user |
| `POST /orders/:id/return` | 3 requests | 1 hour / user |
| `GET /admin/orders/export` | 5 requests | 1 hour / user |
