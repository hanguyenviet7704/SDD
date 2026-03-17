# Inventory Module — API Specification

> Module: `inventory`  
> Version: v2.1 — API-01-01 Format  
> Base URL: `/api/v1/inventory`  
> Inherits: API_COMMON_V2.4.MD

---

## Global Errors (Apply to ALL Endpoints)

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/expired/invalid JWT (admin endpoints) | — |
| 403 | `FORBIDDEN` | Insufficient role (requires admin/manager) | — |
| 429 | `SYS_RATE_LIMIT` | Exceeded rate limit | `{ "retry_after": 60 }` |
| 500 | `INTERNAL_ERROR` | Unexpected server error | — |

---

## API-12-01: Get Product Stock (Public)

| Item | Value |
|------|-------|
| **API ID** | API-12-01 |
| **Method** | GET |
| **Path** | `/api/v1/inventory/:productId` |
| **DB Tables** | `products` |
| **Auth** | None (public) |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": {
    "product_id": "prod_001",
    "stock": 8,
    "in_stock": true,
    "low_stock": true,
    "low_stock_threshold": 10,
    "last_synced_at": "2025-03-17T08:00:00Z"
  }
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 404 | `NOT_FOUND` | Product not found | — |

---

## API-12-02: Admin Inventory Dashboard

| Item | Value |
|------|-------|
| **API ID** | API-12-02 |
| **Method** | GET |
| **Path** | `/api/v1/admin/inventory` |
| **DB Tables** | `products`, `categories` |
| **Auth** | Bearer JWT (admin/manager) |

### Request Contract

```go
type InventoryListQuery struct {
    Filter   string `form:"filter"   binding:"omitempty,oneof=all low_stock out_of_stock"`
    Category string `form:"category" binding:"omitempty"`
    Search   string `form:"search"   binding:"omitempty"`
    Sort     string `form:"sort"     binding:"omitempty,oneof=stock -stock name -name"`
    Page     int    `form:"page"     binding:"omitempty,min=1"`
    Limit    int    `form:"limit"    binding:"omitempty,min=1,max=100"`
}
```

### Response — 200 OK

```json
{
  "data": [
    {
      "product_id": "prod_001",
      "sku": "GLICO-POCKY-CHOCO-6",
      "name": "Pocky Chocolate 6-Pack",
      "category": "Sweets",
      "stock": 8,
      "low_stock_threshold": 10,
      "status": "low_stock",
      "last_synced_at": "2025-03-17T08:00:00Z",
      "estimated_oos_date": "2025-03-25"
    }
  ],
  "meta": { "page": 1, "total": 245 },
  "summary": {
    "total_products": 245,
    "in_stock": 200,
    "low_stock": 30,
    "out_of_stock": 15
  }
}
```

### Filter → WHERE Mapping

| Filter | WHERE |
|--------|-------|
| `low_stock` | `p.stock > 0 AND p.stock <= p.low_stock_threshold` |
| `out_of_stock` | `p.stock = 0` |
| `all` | No filter |

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_INVALID_FORMAT` | Invalid filter, sort enum, or category not found | `{ "field": "filter" }` |
| 400 | `VAL_OUT_OF_RANGE` | Limit > 100 | `{ "field": "limit", "max": 100 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager | — |

---

## API-12-03: Force SAP Sync (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-12-03 |
| **Method** | POST |
| **Path** | `/api/v1/admin/inventory/sync` |
| **Auth** | Bearer JWT (admin) |

### Handler Flow

```
Step 1: Verify admin role → FORBIDDEN (403)
Step 2: Check last sync > 5 min ago → SYS_RATE_LIMIT (429)
Step 3: Queue job: 'sap-inventory-sync'
Step 4: Return 202 (Accepted) — async processing
```

### Response — 202 Accepted

```json
{
  "status": "success",
  "code": 202,
  "message": "Sync job queued. Results will update shortly.",
  "data": { "job_id": "job_inv_001" }
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin | — |
| 429 | `SYS_RATE_LIMIT` | Last sync < 5 minutes ago | `{ "retry_after": 300, "last_sync": "2025-03-17T08:00:00Z" }` |
| 503 | `SYS_SAP_UNAVAILABLE` | SAP connection unreachable | — |

---

## API-12-04: Manual Stock Adjustment (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-12-04 |
| **Method** | PUT |
| **Path** | `/api/v1/admin/inventory/:productId` |
| **DB Tables** | `products`, `stock_adjustments` |
| **Auth** | Bearer JWT (admin) |

### Request Contract

```go
type StockAdjustmentDTO struct {
    Stock  int    `json:"stock"  binding:"required,min=0"`
    Reason string `json:"reason" binding:"required,max=500"`
}
```

### Handler Flow

```
Step 1: Verify admin role → FORBIDDEN (403)
Step 2: Find product → NOT_FOUND (404)
Step 3: Record adjustment → INSERT INTO stock_adjustments
        (product_id, old_stock, new_stock, reason, admin_id, created_at)
Step 4: UPDATE products SET stock = $stock, updated_at = NOW()
Step 5: If new_stock = 0: Emit 'inventory.out_of_stock'
Step 6: Emit 'inventory.adjusted'
Step 7: Return 200
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing stock or reason | `{ "field": "stock" }` |
| 400 | `VAL_OUT_OF_RANGE` | Stock < 0 | `{ "field": "stock", "min": 0 }` |
| 400 | `VAL_TOO_LONG` | Reason > 500 chars | `{ "field": "reason", "max": 500 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin | — |
| 404 | `NOT_FOUND` | Product not found | — |

### Acceptance Criteria

| # | Test Case | Expected |
|---|-----------|----------|
| AC1 | Set stock to 50 | 200 + stock updated + adjustment logged |
| AC2 | Set stock to 0 | Product marked as out_of_stock + event emitted |
| AC3 | Product not found | 404 `NOT_FOUND` |
| AC4 | Audit trail | stock_adjustments record created with old/new values |
| AC5 | Missing reason | 400 `REQUIRED_FIELD` |
| AC6 | Non-admin user | 403 `FORBIDDEN` |

---

## Rate Limits

| Endpoint | Limit | Window |
|---|---|---|
| `GET /inventory/:productId` | 60 requests | 1 min / IP |
| `GET /admin/inventory` | 30 requests | 1 min / user |
| `POST /admin/inventory/sync` | 1 request | 5 min / user |
| `PUT /admin/inventory/:productId` | 30 requests | 1 min / user |
