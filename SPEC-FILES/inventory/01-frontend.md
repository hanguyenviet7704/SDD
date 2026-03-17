# Inventory Module — Frontend

> Module: `inventory`  
> Version: v2.1 — Aligned with design.md and API-01-01 format

---

> **Visual Design**: [`design.md`](./design.md) | **API Contract**: [`03-api.md`](./03-api.md)

## 1. Storefront (Public) — Stock Display Rules

| Condition | Display | Used In |
|---|---|---|
| `stock > 10` | Nothing (in stock implied) | ProductCard, ProductDetail |
| `1 ≤ stock ≤ 10` | Warning: "Only X left" (orange text) | ProductCard, ProductDetail |
| `stock = 0` | "Out of Stock" badge (red) + disable "Add to Cart" + disable "Buy Now" | ProductCard, ProductDetail, Cart |

---

## 2. Button / Interaction → API → Event Mapping

### 2.1 Product Detail — Stock Behavior

| UI Element | Condition | API Call | Frontend Side-Effect |
|---|---|---|---|
| **"Add to Cart" button** | `stock > 0` | `POST API-03-02` | Normal add-to-cart flow |
| **"Add to Cart" button** | `stock = 0` | — (disabled) | Gray button + "Out of Stock" badge |
| **"Buy Now" button** | `stock = 0` | — (disabled) | Gray button |
| **QuantitySelector "+"** | `qty >= stock` | — (disabled) | Max reached, "+" grayed out |
| **Stock badge** | `1 ≤ stock ≤ 10` | — (display) | Orange: "Only X left in stock" |

### 2.2 Cart Page — Stock Warnings

| UI Element | Condition | API Call | Frontend Side-Effect |
|---|---|---|---|
| **Cart item row** | `in_stock = false` | — | Row grayed, "Out of Stock" badge, prompt "Remove" |
| **Stock warning** | `max_stock < quantity` | — | Yellow warning: "Only X available" + "Adjust" button |
| **"Adjust" button** | Click | `PUT API-03-03` `{ quantity: max_stock }` | Auto-set qty to available stock |

### 2.3 Admin — Inventory Dashboard (`/admin/inventory`)

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **Page load** | Auto | `GET API-12-02 /admin/inventory` | `200` → list + summary | — | Render table + 4 summary KPI cards |
| **Filter tabs** (All/Low/OOS) | Click | `GET API-12-02` with `filter=X` | `200` → filtered | — | Re-render table, highlight active tab |
| **Search input** | Type (debounce 300ms) | `GET API-12-02` with `search=X` | `200` → filtered | — | Re-render table |
| **Sort header click** (Stock/Name) | Click | `GET API-12-02` with `sort=X` | `200` → sorted | — | Re-render table with sort indicator |
| **Table row** | Click | — | — | — | Open StockAdjustModal |
| **StockAdjustModal: stock input** | Type | — (local) | — | — | Input new stock value |
| **StockAdjustModal: reason input** | Type | — (local) | — | — | Required field |
| **StockAdjustModal "Save" button** | Click | `PUT API-12-04 /admin/inventory/:productId` `{ stock, reason }` | `200` | `inventory.adjusted` | Close modal → toast "Stock updated" → refresh row |
| **"Sync with SAP" button** | Click | `POST API-12-03 /admin/inventory/sync` | `202` → job_id | — | Toast: "Sync in progress..." + disable button 5 min |
| **"Sync with SAP"** (< 5 min since last) | Click | `API-12-03` → 429 | — | — | Toast: "Please wait before syncing again" |
| **Pagination** | Click page | `GET API-12-02` with `page=N` | `200` | — | Re-render table |

### 2.4 Admin — Low Stock Alerts (`/admin/inventory/alerts`)

| UI Element | Interaction | API Call | Frontend Side-Effect |
|---|---|---|---|
| **Page load** | Auto | `GET API-12-02` with `filter=low_stock` | Table with estimated OOS dates |
| **Threshold edit** (per product) | Click | — | Open modal: set `low_stock_threshold` |
| **Threshold "Save"** | Click | `PUT API-12-04` with threshold update | Toast: "Threshold updated" |

---

## 3. Components

| Component | Description | API IDs | Used In |
|---|---|---|---|
| `StockBadge` | Colored badge: "In Stock" (green) / "Low Stock" (orange) / "Out of Stock" (red) | API-12-01 | ProductCard, ProductDetail, Cart, Admin |
| `InventoryTable` | Admin sortable/filterable DataTable with status badges | API-12-02 | Admin Dashboard |
| `InventorySummary` | 4 KPI cards: Total, In Stock, Low Stock, Out of Stock | API-12-02 | Admin Dashboard |
| `StockAdjustModal` | Modal: product name + current stock + new stock input + reason + save | API-12-04 | Admin Dashboard |
| `SAPSyncButton` | Button with loading spinner + 5-min cooldown + progress toast | API-12-03 | Admin Dashboard |

---

## 4. React Query Keys

| Key | API ID | Stale Time |
|---|---|---|
| `['inventory', productId]` | API-12-01 | 1 min |
| `['admin', 'inventory', filters]` | API-12-02 | 30 sec |

### Mutations

| Mutation | API | Invalidates |
|---|---|---|
| `adjustStock` | `PUT API-12-04` | `['admin', 'inventory', filters]`, `['inventory', productId]` |
| `triggerSAPSync` | `POST API-12-03` | `['admin', 'inventory', filters]` (after job completes) |

---

## 5. Error Handling

| API Error Code | HTTP | Trigger | Frontend Action |
|---|---|---|---|
| `NOT_FOUND` | 404 | Stock adjust (product deleted) | Toast: "Product not found" |
| `SYS_RATE_LIMIT` | 429 | SAP Sync button (too frequent) | Toast: "Please wait 5 minutes between syncs" |
| Network error | — | Any action | Toast: "Connection error" |
