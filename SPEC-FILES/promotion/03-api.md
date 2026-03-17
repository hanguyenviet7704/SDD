# Promotion Module — API Specification

> Module: `promotion`  
> Version: v2.1 — API-01-01 Format  
> Base URL: `/api/v1`  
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

## API-09-01: Validate Coupon

| Item | Value |
|------|-------|
| **API ID** | API-09-01 |
| **Method** | POST |
| **Path** | `/api/v1/coupons/validate` |
| **DB Tables** | `coupons`, `coupon_usage` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type ValidateCouponDTO struct {
    Code      string `json:"code"       binding:"required,max=50"`
    CartTotal int    `json:"cart_total"  binding:"required,gt=0"`
}
```

| Param | Location | Type | Required | DB Column | Validation |
|-------|----------|------|:--------:|-----------|------------|
| `code` | body | string | ✓ | `coupons.code` | Max 50, case-insensitive |
| `cart_total` | body | integer | ✓ | — | Current cart subtotal |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": {
    "code": "WELCOME10",
    "type": "percent",
    "value": 10,
    "max_discount": 1000,
    "discount_amount": 354,
    "min_order_amount": 1000,
    "valid_until": "2025-12-31T23:59:59Z"
  }
}
```

### Handler Flow

```
Step 1: Normalize code → uppercase, trim
Step 2: Lookup → SELECT * FROM coupons WHERE UPPER(code) = $1
        → Not found: COUPON_INVALID (400)
Step 3: Validate:
        → is_active = false: COUPON_INVALID (400)
        → NOW() < start_date: COUPON_NOT_STARTED (400)
        → NOW() > end_date: COUPON_EXPIRED (400)
        → total_uses >= max_uses: COUPON_MAX_USES (400)
        → User already used (coupon_usage check): COUPON_ALREADY_USED (400)
        → cart_total < min_order_amount: COUPON_MIN_ORDER (400)
Step 4: Calculate discount:
        → percent: cart_total × value / 100 (capped at max_discount)
        → fixed: value (capped at cart_total)
Step 5: Return coupon details + calculated discount
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing code or cart_total | `{ "field": "code" }` |
| 400 | `VAL_OUT_OF_RANGE` | cart_total ≤ 0 | `{ "field": "cart_total", "min": 1 }` |
| 400 | `COUPON_INVALID` | Code not found or not active | — |
| 400 | `COUPON_EXPIRED` | Past end_date | `{ "expired_at": "2025-12-31T..." }` |
| 400 | `COUPON_NOT_STARTED` | Before start_date | `{ "starts_at": "2025-06-01T..." }` |
| 400 | `COUPON_MAX_USES` | Global limit reached | `{ "max_uses": 100 }` |
| 400 | `COUPON_ALREADY_USED` | User already used | — |
| 400 | `COUPON_MIN_ORDER` | Cart below minimum | `{ "min_order": 1000 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |

### Acceptance Criteria

| # | Test Case | Expected |
|---|-----------|----------|
| AC1 | Valid coupon, cart above min | 200 + discount calculated |
| AC2 | Invalid code | 400 `COUPON_INVALID` |
| AC3 | Expired coupon | 400 `COUPON_EXPIRED` |
| AC4 | Cart below minimum | 400 `COUPON_MIN_ORDER` |
| AC5 | Percent coupon capped at max_discount | discount ≤ max_discount |
| AC6 | User already used | 400 `COUPON_ALREADY_USED` |
| AC7 | Missing code | 400 `REQUIRED_FIELD` |

---

## API-09-02: Admin List Coupons

| Item | Value |
|------|-------|
| **API ID** | API-09-02 |
| **Method** | GET |
| **Path** | `/api/v1/admin/coupons` |
| **Auth** | Bearer JWT (admin) |

### Request Contract

```go
type ListCouponsQuery struct {
    Status string `form:"status" binding:"omitempty,oneof=active expired upcoming all"`
    Page   int    `form:"page"   binding:"omitempty,min=1"`
    Limit  int    `form:"limit"  binding:"omitempty,min=1,max=50"`
}
```

### Response — 200 OK

```json
{
  "data": [
    {
      "id": "cpn_001",
      "code": "WELCOME10",
      "type": "percent",
      "value": 10,
      "max_discount": 1000,
      "min_order_amount": 1000,
      "max_uses": 100,
      "total_uses": 42,
      "is_active": true,
      "start_date": "2025-01-01",
      "end_date": "2025-12-31"
    }
  ],
  "meta": { "page": 1, "total": 15 }
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_INVALID_FORMAT` | Invalid status enum | `{ "field": "status" }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin | — |

---

## API-09-03: Admin Create Coupon

| Item | Value |
|------|-------|
| **API ID** | API-09-03 |
| **Method** | POST |
| **Path** | `/api/v1/admin/coupons` |
| **Auth** | Bearer JWT (admin) |

### Request Contract

```go
type CreateCouponDTO struct {
    Code           string  `json:"code"            binding:"required,max=50,alphanum"`
    Type           string  `json:"type"            binding:"required,oneof=percent fixed"`
    Value          float64 `json:"value"           binding:"required,gt=0"`
    MaxDiscount    *int    `json:"max_discount"    binding:"omitempty,gt=0"`
    MinOrderAmount *int    `json:"min_order_amount" binding:"omitempty,gte=0"`
    MaxUses        *int    `json:"max_uses"        binding:"omitempty,gt=0"`
    MaxUsesPerUser *int    `json:"max_uses_per_user" binding:"omitempty,gt=0"`
    StartDate      string  `json:"start_date"      binding:"required,datetime=2006-01-02"`
    EndDate        string  `json:"end_date"        binding:"required,datetime=2006-01-02"`
}
```

### Handler Flow

```
Step 1: Validate admin role → FORBIDDEN (403)
Step 2: Check code uniqueness → COUPON_CODE_DUPLICATE (409)
Step 3: Validate end_date > start_date → VAL_DATE_RANGE (400)
Step 4: Validate percent value ≤ 100 → VAL_OUT_OF_RANGE (400)
Step 5: INSERT INTO coupons (...)
Step 6: Emit 'coupon.created'
Step 7: Return 201
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing code, type, value, start_date, or end_date | `{ "field": "..." }` |
| 400 | `VAL_INVALID_FORMAT` | Type not percent/fixed or invalid date format | `{ "field": "type" }` |
| 400 | `VAL_OUT_OF_RANGE` | Percent value > 100 or value ≤ 0 | `{ "field": "value", "max": 100 }` |
| 400 | `VAL_TOO_LONG` | Code > 50 chars | `{ "field": "code", "max": 50 }` |
| 400 | `VAL_DATE_RANGE` | end_date ≤ start_date | `{ "start_date": "...", "end_date": "..." }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin | — |
| 409 | `COUPON_CODE_DUPLICATE` | Code already exists | `{ "code": "WELCOME10" }` |

---

## API-09-04: Admin Update Coupon

| Item | Value |
|------|-------|
| **API ID** | API-09-04 |
| **Method** | PUT |
| **Path** | `/api/v1/admin/coupons/:id` |
| **Auth** | Bearer JWT (admin) |

Same fields as create (partial update). Cannot change `code` after creation.

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_INVALID_FORMAT` | Validation errors on fields | `{ "field": "..." }` |
| 400 | `VAL_DATE_RANGE` | end_date ≤ start_date | — |
| 400 | `COUPON_CODE_IMMUTABLE` | Attempted to change code | — |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin | — |
| 404 | `NOT_FOUND` | Coupon not found | — |

---

## API-09-05: Admin Delete Coupon

| Item | Value |
|------|-------|
| **API ID** | API-09-05 |
| **Method** | DELETE |
| **Path** | `/api/v1/admin/coupons/:id` |
| **Auth** | Bearer JWT (admin) |

Soft delete: SET `is_active = false`. Return 204.

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin | — |
| 404 | `NOT_FOUND` | Coupon not found | — |

---

## Rate Limits

| Endpoint | Limit | Window |
|---|---|---|
| `POST /coupons/validate` | 10 requests | 1 min / user |
| `GET /admin/coupons` | 30 requests | 1 min / user |
| `POST /admin/coupons` | 10 requests | 1 min / user |
