# Checkout Module — API Specification

> Module: `checkout`  
> Version: v2.1 — API-01-01 Format  
> Base URL: `/api/v1/checkout`  
> Inherits: API_COMMON_V2.4.MD

---

## Global Errors (Apply to ALL Endpoints)

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/expired/invalid JWT | — |
| 429 | `SYS_RATE_LIMIT` | Exceeded rate limit | `{ "retry_after": 60 }` |
| 500 | `INTERNAL_ERROR` | Unexpected server error | — |

---

## API-05-01: Calculate Shipping

| Item | Value |
|------|-------|
| **API ID** | API-05-01 |
| **Method** | POST |
| **Path** | `/api/v1/checkout/shipping` |
| **DB Tables** | `addresses`, `cart_items`, `products` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type CalcShippingDTO struct {
    AddressID string `json:"address_id" binding:"required"`
}
```

| Param | Location | Type | Required | DB Column | Validation |
|-------|----------|------|:--------:|-----------|------------|
| `address_id` | body | string | ✓ | `addresses.id` | Must belong to user |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": {
    "options": [
      {
        "carrier": "yamato",
        "carrier_name": "Yamato Transport",
        "fee": 500,
        "currency": "JPY",
        "estimated_delivery": "2025-03-20",
        "delivery_slots": ["morning", "afternoon", "evening"]
      },
      {
        "carrier": "japanpost",
        "carrier_name": "Japan Post",
        "fee": 350,
        "currency": "JPY",
        "estimated_delivery": "2025-03-22",
        "delivery_slots": []
      }
    ],
    "free_shipping_threshold": 5000,
    "cart_subtotal": 4500,
    "short_of_free": 500
  }
}
```

### Handler Flow

```
Step 1: Verify address belongs to user → NOT_FOUND (404)
Step 2: Get cart items with weight/dimensions
        → Empty cart: CART_EMPTY (422)
Step 3: Calculate shipping for each carrier:
        → Yamato API: weight + region → fee + delivery date
        → Japan Post API: weight + region → fee + delivery date
Step 4: Check free shipping threshold (≥ ¥5000)
        → If met: all fees = 0
Step 5: Return options sorted by fee ASC
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing address_id | `{ "field": "address_id" }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 404 | `NOT_FOUND` | Address not found or doesn't belong to user | — |
| 422 | `CART_EMPTY` | No items in cart | — |
| 503 | `SYS_CARRIER_UNAVAILABLE` | Yamato/Japan Post API down | `{ "carrier": "yamato" }` |

---

## API-05-02: Place Order

| Item | Value |
|------|-------|
| **API ID** | API-05-02 |
| **Method** | POST |
| **Path** | `/api/v1/checkout/place-order` |
| **DB Tables** | `orders`, `order_items`, `cart_items`, `products`, `payments`, `coupons` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type PlaceOrderDTO struct {
    AddressID      string  `json:"address_id"      binding:"required"`
    ShippingMethod string  `json:"shipping_method"  binding:"required,oneof=yamato japanpost"`
    DeliverySlot   string  `json:"delivery_slot"    binding:"omitempty,oneof=morning afternoon evening"`
    PaymentMethod  string  `json:"payment_method"   binding:"required,oneof=paypay stripe bank_transfer"`
    CouponCode     string  `json:"coupon_code"      binding:"omitempty,max=50"`
    Note           string  `json:"note"             binding:"omitempty,max=500"`
}
```

| Param | Location | Type | Required | DB Column | Validation |
|-------|----------|------|:--------:|-----------|------------|
| `address_id` | body | string | ✓ | `orders.address_id` | Must belong to user |
| `shipping_method` | body | string | ✓ | `orders.shipping_method` | yamato / japanpost |
| `delivery_slot` | body | string | | `orders.delivery_slot` | morning/afternoon/evening |
| `payment_method` | body | string | ✓ | `orders.payment_method` | paypay/stripe/bank_transfer |
| `coupon_code` | body | string | | `orders.coupon_code` | Valid coupon |
| `note` | body | string | | `orders.note` | Max 500 chars |

### Response — 201 Created

```json
{
  "status": "success",
  "code": 201,
  "data": {
    "order_id": "ord_001",
    "payment_method": "paypay",
    "payment_redirect_url": "https://pay.paypay.ne.jp/...",
    "total": 3586,
    "currency": "JPY"
  }
}
```

### Handler Flow

```
Step 1: Parse & Bind → ValidateJSON[PlaceOrderDTO]
Step 2: Validate cart not empty → CART_EMPTY (422)
Step 3: Re-validate stock for ALL items:
        → Any OOS: CART_ITEM_OUT_OF_STOCK (422) with list of OOS items
Step 4: Lock inventory (Redis, 10min TTL per item):
        → SETNX cart_lock:{userId} → prevent double-submit
        → For each item: DECRBY stock:{productId} quantity
Step 5: Snapshot prices at this moment (prevent price change exploit)
Step 6: Validate coupon (if provided) → same logic as API-03-06
Step 7: Calculate totals: subtotal + shipping - discount = total
Step 8: Create Order record:
        → INSERT INTO orders (...) VALUES (...) — status: 'pending_payment'
Step 9: Create OrderItems records:
        → INSERT INTO order_items for each cart item (snapshot prices)
Step 10: Create Payment record:
        → INSERT INTO payments (...) — status: 'pending'
Step 11: Initiate payment:
        → PayPay: Create payment request → get redirect URL
        → Stripe: Create PaymentIntent → return client_secret
        → Bank Transfer: Generate reference number
Step 12: Clear cart → DELETE FROM cart_items WHERE user_id=$userId
Step 13: Emit 'order.created'
Step 14: Return 201 with orderId + payment redirect info
```

### Action × Condition × Result

**Validation:**

| # | Condition | Error Code | HTTP | Data |
|---|-----------|------------|------|------|
| V1 | Missing required fields | `REQUIRED_FIELD` | 400 | `{ "field": "address_id" }` |
| V2 | Invalid shipping_method | `VAL_INVALID_FORMAT` | 400 | `{ "field": "shipping_method" }` |
| V3 | Invalid payment_method | `VAL_INVALID_FORMAT` | 400 | `{ "field": "payment_method" }` |
| V4 | Note > 500 chars | `VAL_TOO_LONG` | 400 | `{ "field": "note", "max": 500 }` |
| V5 | Cart empty | `CART_EMPTY` | 422 | — |
| V6 | Item out of stock | `CART_ITEM_OUT_OF_STOCK` | 422 | `{ "items": [{ "product_id": "...", "available": 0 }] }` |
| V7 | Address not found | `NOT_FOUND` | 404 | — |

**Coupon Validation:**

| # | Condition | Error Code | HTTP | Data |
|---|-----------|------------|------|------|
| C1 | Invalid coupon code | `COUPON_INVALID` | 400 | — |
| C2 | Coupon expired | `COUPON_EXPIRED` | 400 | — |
| C3 | Coupon not started | `COUPON_NOT_STARTED` | 400 | `{ "starts_at": "..." }` |
| C4 | User already used | `COUPON_ALREADY_USED` | 400 | — |
| C5 | Cart below minimum | `COUPON_MIN_ORDER` | 400 | `{ "min_order": 3000 }` |

**Business Logic:**

| # | Condition | Result |
|---|-----------|--------|
| B1 | All valid, PayPay | 201 + redirect URL to PayPay |
| B2 | All valid, Stripe | 201 + client_secret for Stripe Elements |
| B3 | All valid, Bank Transfer | 201 + bank details + reference number |
| B4 | Double-submit (within 10min) | `ORDER_DUPLICATE` (409) |

**Edge Cases:**

| # | Scenario | Result |
|---|----------|--------|
| E1 | Price changed between cart view and checkout | Use snapshot price at order time |
| E2 | Stock depleted between "Add to Cart" and "Place Order" | 422 with list of unavailable items |
| E3 | Payment timeout (10min for PayPay/Stripe, 24h for bank) | Release inventory, mark order as failed |
| E4 | Coupon expired between cart and checkout | COUPON_EXPIRED (400) |

### Errors (Full List)

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing address_id, shipping_method, or payment_method | `{ "field": "..." }` |
| 400 | `VAL_INVALID_FORMAT` | Invalid shipping_method or payment_method enum | `{ "field": "..." }` |
| 400 | `VAL_TOO_LONG` | Note > 500 chars | `{ "field": "note", "max": 500 }` |
| 400 | `COUPON_INVALID` | Coupon code not found or inactive | — |
| 400 | `COUPON_EXPIRED` | Coupon past end_date | — |
| 400 | `COUPON_NOT_STARTED` | Coupon before start_date | `{ "starts_at": "..." }` |
| 400 | `COUPON_ALREADY_USED` | User already used this coupon | — |
| 400 | `COUPON_MIN_ORDER` | Cart below min_order_amount | `{ "min_order": 3000 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 404 | `NOT_FOUND` | Address not found | — |
| 409 | `ORDER_DUPLICATE` | Double-submit within 10 min window | — |
| 422 | `CART_EMPTY` | No items in cart | — |
| 422 | `CART_ITEM_OUT_OF_STOCK` | Item(s) out of stock | `{ "items": [{ "product_id": "...", "available": 0 }] }` |
| 503 | `SYS_PAYMENT_UNAVAILABLE` | PayPay/Stripe API down | — |

### Acceptance Criteria

| # | Test Case | Expected |
|---|-----------|----------|
| AC1 | Valid order with PayPay | 201 + redirect to PayPay |
| AC2 | Valid order with Stripe | 201 + client_secret |
| AC3 | Empty cart | 422 `CART_EMPTY` |
| AC4 | Item OOS | 422 with OOS item list |
| AC5 | Double submit | 409 `ORDER_DUPLICATE` |
| AC6 | Cart cleared after order | cart_items empty |
| AC7 | Inventory locked | Stock decremented in Redis |
| AC8 | Price snapshot | Order items have price at order time |
| AC9 | Missing address_id | 400 `REQUIRED_FIELD` |
| AC10 | Invalid payment_method | 400 `VAL_INVALID_FORMAT` |

---

## API-05-03: Get Order Result

| Item | Value |
|------|-------|
| **API ID** | API-05-03 |
| **Method** | GET |
| **Path** | `/api/v1/checkout/order-result/:orderId` |
| **DB Tables** | `orders`, `payments` |
| **Auth** | Bearer JWT |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": {
    "order_id": "ord_001",
    "payment_status": "confirmed",
    "order_status": "confirmed",
    "total": 3586,
    "currency": "JPY",
    "estimated_delivery": "2025-03-20"
  }
}
```

| `payment_status` | Meaning |
|-------------------|---------| 
| `confirmed` | Payment received |
| `pending` | Waiting for payment (bank transfer) |
| `failed` | Payment failed/declined |

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | Order doesn't belong to user | — |
| 404 | `NOT_FOUND` | Order not found | — |

---

## API-05-04: Buy Now (Express Checkout)

> Source: BRD CR-001 (Accepted) — "Buy Now" button alongside "Add to Cart"

| Item | Value |
|------|-------|
| **API ID** | API-05-04 |
| **Method** | POST |
| **Path** | `/api/v1/checkout/buy-now` |
| **DB Tables** | `orders`, `order_items`, `products`, `payments` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type BuyNowDTO struct {
    ProductID      string `json:"product_id"       binding:"required"`
    Quantity       int    `json:"quantity"          binding:"required,min=1,max=10"`
    AddressID      string `json:"address_id"       binding:"required"`
    ShippingMethod string `json:"shipping_method"   binding:"required,oneof=yamato japanpost"`
    PaymentMethod  string `json:"payment_method"    binding:"required,oneof=paypay stripe bank_transfer"`
    CouponCode     string `json:"coupon_code"       binding:"omitempty,max=50"`
}
```

### Handler Flow

```
Step 1: Validate product exists + published → PRODUCT_NOT_FOUND (404)
Step 2: Check stock >= qty → CART_ITEM_OUT_OF_STOCK (422)
Step 3: Lock inventory (same as place-order)
Step 4: Snapshot price
Step 5: Validate coupon (if provided)
Step 6: Calculate total (price × qty + shipping - discount)
Step 7: Create Order + OrderItem (single item)
Step 8: Initiate payment
Step 9: Return 201 (same response as place-order)
```

> **Note:** Buy Now does NOT touch the cart. The user's existing cart remains unchanged.

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing product_id, address_id, etc. | `{ "field": "..." }` |
| 400 | `VAL_INVALID_FORMAT` | Invalid shipping/payment method | `{ "field": "..." }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 404 | `PRODUCT_NOT_FOUND` | Product not found or not published | — |
| 404 | `NOT_FOUND` | Address not found | — |
| 422 | `CART_ITEM_OUT_OF_STOCK` | Qty > stock | `{ "available": 5 }` |
| 503 | `SYS_PAYMENT_UNAVAILABLE` | Payment gateway down | — |

---

## Rate Limits

| Endpoint | Limit | Window |
|---|---|---|
| `POST /checkout/shipping` | 10 requests | 1 min / user |
| `POST /checkout/place-order` | 3 requests | 1 min / user |
| `POST /checkout/buy-now` | 3 requests | 1 min / user |
| `GET /checkout/order-result` | 30 requests | 1 min / user |
