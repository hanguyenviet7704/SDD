# Cart Module — API Specification

> Module: `cart`  
> Version: v2.1 — API-01-01 Format  
> Base URL: `/api/v1/cart`  
> Inherits: API_COMMON_V2.4.MD

---

## Global Errors (Apply to ALL Endpoints)

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/expired/invalid JWT | — |
| 429 | `SYS_RATE_LIMIT` | Exceeded rate limit | `{ "retry_after": 60 }` |
| 500 | `INTERNAL_ERROR` | Unexpected server error | — |

---

## API-03-01: Get Cart

| Item | Value |
|------|-------|
| **API ID** | API-03-01 |
| **Method** | GET |
| **Path** | `/api/v1/cart` |
| **DB Tables** | `cart_items`, `products`, `product_images` |
| **Auth** | Bearer JWT |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": {
    "items": [
      {
        "id": "ci_001",
        "product_id": "prod_001",
        "name": "Pocky Chocolate 6-Pack",
        "image_url": "https://cdn.nihonmart.jp/products/...",
        "price": 1280,
        "quantity": 2,
        "line_total": 2560,
        "in_stock": true,
        "max_stock": 8
      }
    ],
    "coupon": {
      "code": "WELCOME10",
      "type": "percent",
      "value": 10,
      "discount": 256
    },
    "subtotal": 2560,
    "discount": 256,
    "total": 2304,
    "currency": "JPY",
    "item_count": 2
  }
}
```

**Response → DB Mapping:**

| Response Field | Table | Column | Transform |
|----------------|-------|--------|-----------|
| `items[].id` | `cart_items` | `id` | Direct |
| `items[].product_id` | `cart_items` | `product_id` | Direct |
| `items[].name` | `products` | `name_{locale}` | JOIN |
| `items[].image_url` | `product_images` | `url` | JOIN WHERE is_main=true |
| `items[].price` | `products` | `price` | JOIN (current price) |
| `items[].quantity` | `cart_items` | `quantity` | Direct |
| `items[].line_total` | — | — | Computed: price × quantity |
| `items[].in_stock` | `products` | `stock` | Computed: stock > 0 |
| `items[].max_stock` | `products` | `stock` | Direct |

### Handler Flow

```
Step 1: Extract userId from JWT
Step 2: SELECT cart items joined with products + images
Step 3: Re-validate stock for all items:
        → If product deleted/archived: flag item as unavailable
        → If stock < quantity: auto-adjust OR flag
Step 4: Calculate coupon discount (if applied)
Step 5: Compute subtotal, discount, total
Step 6: Return 200
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |

---

## API-03-02: Add Item

| Item | Value |
|------|-------|
| **API ID** | API-03-02 |
| **Method** | POST |
| **Path** | `/api/v1/cart/items` |
| **DB Tables** | `cart_items`, `products` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type AddCartItemDTO struct {
    ProductID string `json:"product_id" binding:"required"`
    Quantity  int    `json:"quantity"   binding:"required,min=1,max=10"`
}
```

| Param | Location | Type | Required | DB Column | Validation |
|-------|----------|------|:--------:|-----------|------------|
| `product_id` | body | string | ✓ | `cart_items.product_id` | Must exist, must be published |
| `quantity` | body | integer | ✓ | `cart_items.quantity` | 1–10 |

### Handler Flow

```
Step 1: Parse & Bind
Step 2: Check product exists + status='published' → PRODUCT_NOT_FOUND (404)
Step 3: Check stock >= requested qty → CART_ITEM_OUT_OF_STOCK (422)
Step 4: Check if already in cart:
        → EXISTS: increment quantity (total ≤ stock)
          → New total > stock: CART_ITEM_OUT_OF_STOCK (422)
        → NOT EXISTS: INSERT INTO cart_items
Step 5: Return updated cart (same format as API-03-01)
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing product_id or quantity | `{ "field": "product_id" }` |
| 400 | `VAL_OUT_OF_RANGE` | Quantity < 1 or > 10 | `{ "field": "quantity", "min": 1, "max": 10 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 404 | `PRODUCT_NOT_FOUND` | Product doesn't exist or not published | — |
| 422 | `CART_ITEM_OUT_OF_STOCK` | Requested qty > stock | `{ "available": 5 }` |
| 422 | `CART_MAX_ITEMS` | Cart already has 50 items | `{ "max": 50 }` |

### Acceptance Criteria

| # | Test Case | Expected |
|---|-----------|----------|
| AC1 | Add new item, stock available | 200 + item in cart |
| AC2 | Add existing item (increment) | Quantity increased |
| AC3 | Qty exceeds stock | 422 with available stock |
| AC4 | Product not found | 404 |
| AC5 | Cart total updated correctly | subtotal/total recalculated |
| AC6 | Missing product_id | 400 `REQUIRED_FIELD` |
| AC7 | Quantity = 0 | 400 `VAL_OUT_OF_RANGE` |

---

## API-03-03: Update Item Quantity

| Item | Value |
|------|-------|
| **API ID** | API-03-03 |
| **Method** | PUT |
| **Path** | `/api/v1/cart/items/:itemId` |
| **DB Tables** | `cart_items`, `products` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type UpdateCartItemDTO struct {
    Quantity int `json:"quantity" binding:"required,min=0,max=10"`
}
```

| Param | Location | Type | Required | Validation |
|-------|----------|------|:--------:|------------|
| `itemId` | path | string | ✓ | Must belong to user |
| `quantity` | body | integer | ✓ | 0 = remove, 1–10, ≤ stock |

### Handler Flow

```
Step 1: Verify item belongs to user → NOT_FOUND (404)
Step 2: If quantity = 0: DELETE cart item
Step 3: If quantity > 0:
        → Check stock >= quantity → CART_ITEM_OUT_OF_STOCK (422)
        → UPDATE cart_items SET quantity=$qty, updated_at=NOW()
Step 4: Return updated cart
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing quantity | `{ "field": "quantity" }` |
| 400 | `VAL_OUT_OF_RANGE` | Quantity > 10 | `{ "field": "quantity", "max": 10 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 404 | `NOT_FOUND` | Item not found or doesn't belong to user | — |
| 422 | `CART_ITEM_OUT_OF_STOCK` | Requested qty > available stock | `{ "available": 3 }` |

---

## API-03-04: Remove Item

| Item | Value |
|------|-------|
| **API ID** | API-03-04 |
| **Method** | DELETE |
| **Path** | `/api/v1/cart/items/:itemId` |
| **Auth** | Bearer JWT |

### Handler Flow

```
Step 1: Verify item belongs to user → NOT_FOUND (404)
Step 2: DELETE FROM cart_items WHERE id=$itemId AND user_id=$userId
Step 3: Return updated cart
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 404 | `NOT_FOUND` | Item not found or doesn't belong to user | — |

---

## API-03-05: Clear Cart

| Item | Value |
|------|-------|
| **API ID** | API-03-05 |
| **Method** | DELETE |
| **Path** | `/api/v1/cart` |
| **Auth** | Bearer JWT |

### Handler Flow

```
Step 1: DELETE FROM cart_items WHERE user_id=$userId
Step 2: Return 204
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |

---

## API-03-06: Apply Coupon

| Item | Value |
|------|-------|
| **API ID** | API-03-06 |
| **Method** | POST |
| **Path** | `/api/v1/cart/coupon` |
| **DB Tables** | `cart_items`, `coupons` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type ApplyCouponDTO struct {
    Code string `json:"code" binding:"required,max=50"`
}
```

### Handler Flow

```
Step 1: Lookup coupon → SELECT * FROM coupons WHERE code=$code
        → Not found: COUPON_INVALID (400)
Step 2: Validate:
        → Not active (is_active=false): COUPON_INVALID (400)
        → Expired (end_date < NOW()): COUPON_EXPIRED (400)
        → Not started (start_date > NOW()): COUPON_NOT_STARTED (400)
        → Max uses reached: COUPON_MAX_USES (400)
        → User already used: COUPON_ALREADY_USED (400)
        → Cart below min_order_amount: COUPON_MIN_ORDER (400)
Step 3: Calculate discount
        → percent: subtotal × value / 100 (capped at max_discount)
        → fixed: value (capped at subtotal)
Step 4: Store coupon in session/cart context
Step 5: Return updated cart with discount applied
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing code | `{ "field": "code" }` |
| 400 | `COUPON_INVALID` | Code not found or not active | — |
| 400 | `COUPON_EXPIRED` | Past end_date | `{ "expired_at": "2025-12-31T..." }` |
| 400 | `COUPON_NOT_STARTED` | Before start_date | `{ "starts_at": "2025-06-01T..." }` |
| 400 | `COUPON_MAX_USES` | Global or per-user limit reached | — |
| 400 | `COUPON_ALREADY_USED` | User already used this coupon | — |
| 400 | `COUPON_MIN_ORDER` | Cart below minimum order amount | `{ "min_order": 3000 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |

---

## API-03-07: Remove Coupon

| Item | Value |
|------|-------|
| **API ID** | API-03-07 |
| **Method** | DELETE |
| **Path** | `/api/v1/cart/coupon` |
| **Auth** | Bearer JWT |

### Handler Flow

```
Step 1: Clear coupon from cart context
Step 2: Return updated cart (total without discount)
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 404 | `NOT_FOUND` | No coupon currently applied | — |

---

## API-03-08: Merge Guest Cart

| Item | Value |
|------|-------|
| **API ID** | API-03-08 |
| **Method** | POST |
| **Path** | `/api/v1/cart/merge` |
| **DB Tables** | `cart_items`, `products` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type MergeCartDTO struct {
    Items []GuestCartItem `json:"items" binding:"required,min=1,max=50"`
}

type GuestCartItem struct {
    ProductID string `json:"product_id" binding:"required"`
    Quantity  int    `json:"quantity"   binding:"required,min=1,max=10"`
}
```

### Handler Flow

```
Step 1: Validate all product IDs exist
Step 2: For each guest item:
        → If product already in server cart:
          → Keep MAX(server_qty, guest_qty) (within stock limit)
        → If not in server cart:
          → INSERT (check stock first)
Step 3: Return merged cart
Step 4: Frontend clears localStorage cart
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing items or empty array | `{ "field": "items" }` |
| 400 | `VAL_OUT_OF_RANGE` | > 50 items in request | `{ "field": "items", "max": 50 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |

> Note: Invalid product IDs are silently skipped during merge (no error thrown for individual items).

### Acceptance Criteria

| # | Test Case | Expected |
|---|-----------|----------|
| AC1 | Guest has 2 items, server empty | 2 items added |
| AC2 | Overlap item (guest:3, server:5) | Quantity = 5 (max) |
| AC3 | Product out of stock | Skipped with warning |
| AC4 | Called on login | Cart merged seamlessly |

---

## Rate Limits

| Endpoint | Limit | Window |
|---|---|---|
| `GET /cart` | 60 requests | 1 min / user |
| `POST /cart/items` | 30 requests | 1 min / user |
| `PUT /cart/items/:id` | 30 requests | 1 min / user |
| `POST /cart/coupon` | 10 requests | 1 min / user |
| `POST /cart/merge` | 5 requests | 1 min / user |
