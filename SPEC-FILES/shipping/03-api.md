# Shipping Module — API Specification

> Module: `shipping`  
> Version: v2.1 — API-01-01 Format  
> Base URL: `/api/v1/shipping`  
> Inherits: API_COMMON_V2.4.MD

---

## Global Errors (Apply to ALL Endpoints)

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/expired/invalid JWT | — |
| 403 | `FORBIDDEN` | Insufficient role (admin endpoints) | — |
| 429 | `SYS_RATE_LIMIT` | Exceeded rate limit | `{ "retry_after": 60 }` |
| 500 | `INTERNAL_ERROR` | Unexpected server error | — |

---

## API-08-01: Calculate Shipping Rate

| Item | Value |
|------|-------|
| **API ID** | API-08-01 |
| **Method** | POST |
| **Path** | `/api/v1/shipping/calculate` |
| **DB Tables** | `addresses`, `products` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type CalcShippingDTO struct {
    AddressID string              `json:"address_id" binding:"required"`
    Items     []ShippingItemDTO   `json:"items"      binding:"required,min=1"`
}

type ShippingItemDTO struct {
    ProductID string  `json:"product_id" binding:"required"`
    Quantity  int     `json:"quantity"   binding:"required,min=1"`
    WeightKg float64 `json:"weight_kg"  binding:"required,gt=0"`
}
```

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
        "service": "standard",
        "fee": 500,
        "currency": "JPY",
        "estimated_days": 3,
        "estimated_delivery": "2025-03-20",
        "delivery_slots": ["morning (9-12)", "afternoon (14-16)", "evening (18-21)"]
      },
      {
        "carrier": "japanpost",
        "carrier_name": "Japan Post",
        "service": "standard",
        "fee": 350,
        "currency": "JPY",
        "estimated_days": 5,
        "estimated_delivery": "2025-03-22",
        "delivery_slots": []
      }
    ],
    "total_weight_kg": 1.5,
    "free_shipping_eligible": false,
    "free_shipping_threshold": 5000
  }
}
```

### Handler Flow

```
Step 1: Verify address ownership → NOT_FOUND (404)
Step 2: Sum total weight from items
Step 3: Determine region from address (prefecture → zone mapping)
Step 4: Query Yamato API → fee based on weight + zone
Step 5: Query Japan Post API → fee based on weight + zone
Step 6: Check free shipping threshold (≥ ¥5000)
Step 7: Return sorted by fee ASC
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing address_id or items | `{ "field": "address_id" }` |
| 400 | `VAL_OUT_OF_RANGE` | Weight ≤ 0 or quantity < 1 | `{ "field": "weight_kg" }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 404 | `NOT_FOUND` | Address not found or doesn't belong to user | — |
| 422 | `SHIPPING_WEIGHT_EXCEEDED` | Total weight exceeds carrier maximum (30kg) | `{ "max_kg": 30, "actual_kg": 35.5 }` |
| 422 | `SHIPPING_REGION_NOT_SUPPORTED` | Address region not serviceable | `{ "region": "..." }` |
| 503 | `SYS_CARRIER_UNAVAILABLE` | Yamato/Japan Post API down | `{ "carrier": "yamato" }` |

---

## API-08-02: Get Tracking

| Item | Value |
|------|-------|
| **API ID** | API-08-02 |
| **Method** | GET |
| **Path** | `/api/v1/shipping/tracking/:trackingNumber` |
| **Auth** | Bearer JWT |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": {
    "tracking_number": "YMT-123456",
    "carrier": "yamato",
    "status": "in_transit",
    "estimated_delivery": "2025-03-20",
    "events": [
      { "status": "picked_up", "location": "Tokyo Warehouse", "timestamp": "2025-03-17T09:00:00Z" },
      { "status": "in_transit", "location": "Osaka Hub", "timestamp": "2025-03-18T06:00:00Z" }
    ]
  }
}
```

### Handler Flow

```
Step 1: Find shipment by tracking number → NOT_FOUND (404)
Step 2: Verify user owns the associated order → FORBIDDEN (403)
Step 3: Query carrier API for live tracking events
Step 4: Return tracking info
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User doesn't own the associated order | — |
| 404 | `NOT_FOUND` | Tracking number not found in our records | — |
| 503 | `SYS_CARRIER_UNAVAILABLE` | Carrier tracking API down | `{ "carrier": "yamato" }` |

---

## API-08-03: Mark as Shipped (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-08-03 |
| **Method** | POST |
| **Path** | `/api/v1/admin/shipping/:orderId/ship` |
| **Auth** | Bearer JWT (admin/manager) |

### Request Contract

```go
type ShipOrderDTO struct {
    Carrier        string `json:"carrier"         binding:"required,oneof=yamato japanpost"`
    TrackingNumber string `json:"tracking_number" binding:"required,max=50"`
}
```

### Handler Flow

```
Step 1: Verify admin role → FORBIDDEN (403)
Step 2: Find order → NOT_FOUND (404)
Step 3: Check order status = 'processing' → INVALID_STATUS (422)
Step 4: Check tracking number not already used → TRACKING_DUPLICATE (409)
Step 5: INSERT INTO shipments (order_id, carrier, tracking_number, shipped_at)
Step 6: UPDATE orders SET status='shipped'
Step 7: Emit 'order.shipped' → send tracking email to customer
Step 8: Return 200
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing carrier or tracking_number | `{ "field": "carrier" }` |
| 400 | `VAL_INVALID_FORMAT` | Carrier not yamato/japanpost | `{ "field": "carrier" }` |
| 400 | `VAL_TOO_LONG` | Tracking number > 50 chars | `{ "field": "tracking_number", "max": 50 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager | — |
| 404 | `NOT_FOUND` | Order not found | — |
| 409 | `TRACKING_DUPLICATE` | Tracking number already used | — |
| 422 | `INVALID_STATUS` | Order status ≠ 'processing' | `{ "status": "pending_payment", "required": "processing" }` |

---

## API-08-04: Carrier Delivery Webhook

| Item | Value |
|------|-------|
| **API ID** | API-08-04 |
| **Method** | POST |
| **Path** | `/api/v1/shipping/carrier-webhook` |
| **Auth** | Carrier signature verification |

### Handler Flow

```
Step 1: Verify carrier signature → 401
Step 2: Parse delivery event (delivered, failed, returned)
Step 3: Check idempotency → shipment already in final state → Return 200
Step 4: Update shipment status
Step 5: If delivered: UPDATE orders SET status='delivered', delivered_at=NOW()
Step 6: If failed/returned: Emit 'delivery.failed' for admin review
Step 7: Emit 'order.delivered' → send delivery email
Step 8: Return 200
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | — | Invalid carrier signature | No body |
| 200 | — | Always for valid signature | Prevents carrier retry |

---

## Rate Limits

| Endpoint | Limit | Window |
|---|---|---|
| `POST /shipping/calculate` | 30 requests | 1 min / user |
| `GET /shipping/tracking/:num` | 30 requests | 1 min / user |
| `POST /admin/shipping/:id/ship` | 30 requests | 1 min / user |
