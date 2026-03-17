# Payment Module — API Specification

> Module: `payment`  
> Version: v2.1 — API-01-01 Format  
> Base URL: `/api/v1/payments`  
> Inherits: API_COMMON_V2.4.MD

---

## Global Errors (Apply to ALL Admin Endpoints)

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/expired/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager | — |
| 429 | `SYS_RATE_LIMIT` | Exceeded rate limit | `{ "retry_after": 60 }` |
| 500 | `INTERNAL_ERROR` | Unexpected server error | — |

---

## API-07-01: PayPay Webhook

| Item | Value |
|------|-------|
| **API ID** | API-07-01 |
| **Method** | POST |
| **Path** | `/api/v1/payments/paypay/webhook` |
| **DB Tables** | `payments`, `orders` |
| **Auth** | HMAC signature verification |

### Request Contract

Payload from PayPay servers. Verified via `X-PayPay-Signature` header.

### Handler Flow

```
Step 1: Verify HMAC signature using PayPay webhook secret
        → Invalid: Return 401 (silent, no body)
Step 2: Parse payload → extract merchantPaymentId (= orderId), status
Step 3: Find payment by gateway_txn_id
        → Not found: Return 200 (idempotent — already processed or not ours)
Step 4: Check idempotency → payment already in final state
        → Already confirmed/failed: Return 200 (skip)
Step 5: Update payment:
        → COMPLETED: SET status='confirmed', confirmed_at=NOW()
        → EXPIRED/FAILED: SET status='failed', failure_reason=$reason
Step 6: Update order:
        → Payment confirmed: SET order.status='confirmed'
        → Payment failed: Release inventory (Redis INCRBY)
Step 7: Emit event: 'payment.confirmed' or 'payment.failed'
Step 8: Return 200 OK
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | — | Invalid HMAC signature | No body (silent rejection) |
| 200 | — | Always (even if payment not found) | Prevents PayPay retry storms |

> **Note:** Webhooks NEVER return 4xx/5xx except for signature failure. This is by design — PayPay retries on non-200 responses.

---

## API-07-02: Stripe Webhook

| Item | Value |
|------|-------|
| **API ID** | API-07-02 |
| **Method** | POST |
| **Path** | `/api/v1/payments/stripe/webhook` |
| **Auth** | Stripe signature verification |

### Handler Flow

```
Step 1: Verify Stripe signature (stripe.webhooks.constructEvent)
        → Invalid: 400 (Stripe expects this)
Step 2: Handle event types:
        → payment_intent.succeeded: confirm payment + order
        → payment_intent.payment_failed: mark failed + release inventory
        → charge.refunded: mark refund complete
        → charge.dispute.created: flag order for review
Step 3: Check idempotency → event.id already processed
        → Already processed: Return 200 (skip)
Step 4: Process event → update payment + order
Step 5: Return 200
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | — | Invalid Stripe signature | Stripe webhook specification requires 400 |
| 200 | — | Always for valid signature | Prevents Stripe retry |

---

## API-07-03: Confirm Bank Transfer (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-07-03 |
| **Method** | POST |
| **Path** | `/api/v1/admin/payments/:orderId/confirm-transfer` |
| **DB Tables** | `payments`, `orders` |
| **Auth** | Bearer JWT (admin) |

### Handler Flow

```
Step 1: Verify admin role → FORBIDDEN (403)
Step 2: Find payment WHERE order_id=$orderId AND method='bank_transfer' AND status='pending'
        → Not found: NOT_FOUND (404)
        → Already confirmed: PAYMENT_ALREADY_CONFIRMED (409)
Step 3: UPDATE payments SET status='confirmed', confirmed_at=NOW(), confirmed_by=$adminId
Step 4: UPDATE orders SET status='confirmed'
Step 5: Emit 'payment.confirmed'
Step 6: Queue email → 'payment-confirmed' notification to customer
Step 7: Return 200
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin | — |
| 404 | `NOT_FOUND` | Payment not found or not bank_transfer | — |
| 409 | `PAYMENT_ALREADY_CONFIRMED` | Payment already in confirmed status | `{ "confirmed_at": "..." }` |

---

## API-07-04: Initiate Refund (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-07-04 |
| **Method** | POST |
| **Path** | `/api/v1/admin/payments/:orderId/refund` |
| **DB Tables** | `payments`, `refunds` |
| **Auth** | Bearer JWT (admin) |

### Request Contract

```go
type RefundDTO struct {
    Amount int    `json:"amount" binding:"required,gt=0"`
    Reason string `json:"reason" binding:"required,max=500"`
}
```

### Handler Flow

```
Step 1: Verify admin role → FORBIDDEN (403)
Step 2: Find payment → must be status='confirmed'
        → Not found: NOT_FOUND (404)
        → Not confirmed: REFUND_NOT_ALLOWED (422)
Step 3: Validate: refund_amount ≤ payment_amount - already_refunded
        → Exceeds: REFUND_EXCEEDS_AMOUNT (400)
Step 4: Route to provider:
        → PayPay: PayPay Refund API
        → Stripe: stripe.refunds.create({ payment_intent })
        → Bank: Record for manual bank transfer refund
Step 5: INSERT INTO refunds (order_id, amount, reason, admin_id, provider_response)
Step 6: UPDATE payments SET refund_amount += $amount, refund_status = 'refunded'/'partial'
Step 7: Emit 'payment.refunded'
Step 8: Return 200
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing amount or reason | `{ "field": "amount" }` |
| 400 | `VAL_OUT_OF_RANGE` | Amount ≤ 0 | `{ "field": "amount", "min": 1 }` |
| 400 | `VAL_TOO_LONG` | Reason > 500 chars | `{ "field": "reason", "max": 500 }` |
| 400 | `REFUND_EXCEEDS_AMOUNT` | Refund total > original payment | `{ "paid": 3000, "already_refunded": 1000, "max_refundable": 2000 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin | — |
| 404 | `NOT_FOUND` | Payment not found | — |
| 422 | `REFUND_NOT_ALLOWED` | Payment not in confirmed status | `{ "payment_status": "pending" }` |
| 503 | `SYS_PAYMENT_UNAVAILABLE` | PayPay/Stripe refund API down | — |

### Acceptance Criteria

| # | Test Case | Expected |
|---|-----------|----------|
| AC1 | Full refund PayPay | 200 + refund_status='refunded' |
| AC2 | Partial refund Stripe | 200 + refund_status='partial' |
| AC3 | Refund exceeds amount | 400 `REFUND_EXCEEDS_AMOUNT` |
| AC4 | Payment not confirmed | 422 `REFUND_NOT_ALLOWED` |
| AC5 | Refund audit trail | refunds record created |
| AC6 | Non-admin user | 403 `FORBIDDEN` |

---

## Rate Limits

| Endpoint | Limit | Window |
|---|---|---|
| `POST /admin/payments/:id/confirm-transfer` | 30 requests | 1 min / user |
| `POST /admin/payments/:id/refund` | 10 requests | 1 min / user |
