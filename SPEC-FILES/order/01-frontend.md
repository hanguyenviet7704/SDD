# Order Module — Frontend

> Module: `order`  
> Version: v2.1 — Aligned with design.md and API-01-01 format

---

> **Visual Design**: [`design.md`](./design.md) | **API Contract**: [`03-api.md`](./03-api.md)

## 1. Pages

### 1.1 Order List — `/[locale]/account/orders`

| Item | Detail |
|---|---|
| Auth | Authenticated only |
| API | `API-06-01` GET `/orders` |

**UI States → API Mapping:**

| State | API Response | Frontend Action |
|---|---|---|
| Loading | — | Skeleton (5 order cards) |
| Loaded | `200` → orders | OrderCard list with status badges |
| Empty | `200` → `data: []` | "No orders yet" + "Start Shopping" CTA |

### 1.2 Order Detail — `/[locale]/account/orders/:orderId`

| Item | Detail |
|---|---|
| Auth | Authenticated only |
| API | `API-06-02` GET `/orders/:orderId` |

---

## 2. Button / Interaction → API → Event Mapping

### 2.1 Order List Page

| UI Element | Interaction | API Call | Success | Frontend Side-Effect |
|---|---|---|---|---|
| **Status tab** (All/Pending/Shipped/etc.) | Click | `GET API-06-01` with `status=X` | `200` → filtered | Re-render list, highlight active tab |
| **Date range picker** | Select dates | `GET API-06-01` with `from, to` | `200` → filtered | Re-render list |
| **"Load More" button** | Click | `GET API-06-01` `{ page: next }` | `200` → append | Append order cards |
| **Order card** | Click | — (navigate) | — | Navigate to `/account/orders/:orderId` |
| **"Start Shopping" CTA** (empty) | Click | — (navigate) | — | Navigate to `/categories` |

### 2.2 Order Detail Page

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **"Cancel Order" button** | Click | — | — | — | Open CancelOrderDialog |
| **CancelDialog "Confirm" button** | Click | `POST API-06-03 /orders/:id/cancel` `{ reason }` | `200` | `order.cancelled` | Close dialog → toast "Order cancelled" → refresh detail → status badge updates |
| **"Request Return" button** | Click | — | — | — | Open ReturnRequestModal |
| **ReturnModal "Submit" button** | Click | `POST API-06-04 /orders/:id/return` multipart `{ reason, description, images }` | `201` | `order.return.requested` | Close modal → toast "Return request submitted" → status badge updates |
| **ReturnModal "Upload Image"** | Click | — (local file picker) | — | — | Preview images, max 5 files |
| **"Download Invoice" button** | Click | `GET API-06-05 /orders/:id/invoice` | PDF blob | — | Open PDF in new tab or download |
| **Tracking number link** | Click | — (external) | — | — | Open carrier tracking URL in new tab |
| **"Reorder" button** | Click | For each item: `POST API-03-02` | `200` | `cart.item.added` | Add all items to cart → redirect to `/cart` |
| **"Contact Support" link** | Click | — | — | — | Open support chat / email |
| **Status timeline node** | Hover | — | — | — | Tooltip with timestamp |

### 2.3 Conditional Button Visibility

| Button | Condition (from API-06-02 response) | Visible |
|---|---|---|
| "Cancel Order" | `can_cancel = true` (status ∈ pending/confirmed AND within 30 min) | ✅ |
| "Cancel Order" | `can_cancel = false` | Hidden |
| "Request Return" | `can_return = true` (status = delivered AND within 14 days) | ✅ |
| "Request Return" | `can_return = false` | Hidden |
| "Download Invoice" | `status ∈ confirmed, processing, shipped, delivered` | ✅ |
| "Reorder" | Always | ✅ |
| "Track Order" | `shipping.tracking_number` exists | ✅ |

---

## 3. Components

| Component | Description | API IDs |
|---|---|---|
| `OrderList` | Filterable list with status tabs + pagination | API-06-01 |
| `OrderCard` | Summary: ID, date, status badge, items preview (max 3), total | — |
| `OrderDetail` | Full order page with all sections | API-06-02 |
| `StatusTimeline` | Horizontal step indicators with timestamps | API-06-02 (status_timeline) |
| `StatusBadge` | Colored pill: pending(yellow), confirmed(blue), shipped(purple), delivered(green), cancelled(red) | — |
| `CancelOrderDialog` | Confirm dialog with textarea for reason (required) | API-06-03 |
| `ReturnRequestModal` | Form: reason dropdown, description textarea (min 10 chars), image upload (max 5) | API-06-04 |
| `InvoiceButton` | PDF download button | API-06-05 |

---

## 4. State Management

### React Query Keys

| Key | Endpoint | API ID | Stale Time |
|---|---|---|---|
| `['orders', filters]` | `GET /orders` | API-06-01 | 1 min |
| `['orders', orderId]` | `GET /orders/:id` | API-06-02 | 30 sec |

### Mutations

| Mutation | API | Invalidates |
|---|---|---|
| `cancelOrder` | `POST API-06-03` | `['orders', orderId]`, `['orders', filters]` |
| `requestReturn` | `POST API-06-04` | `['orders', orderId]` |

---

## 5. Error Handling

| API Error Code | HTTP | Trigger (Button) | Frontend Action |
|---|---|---|---|
| `NOT_FOUND` | 404 | Page load | "Order not found" full page |
| `ORDER_CANCEL_NOT_ALLOWED` | 422 | Cancel Confirm button | Alert: "This order cannot be cancelled" |
| `ORDER_CANCEL_TIMEOUT` | 422 | Cancel Confirm button | Alert: "Cancellation window (30 min) has expired" |
| `ORDER_RETURN_NOT_ALLOWED` | 422 | Return Submit button | Alert: "Returns not available for this order" |
| `ORDER_RETURN_EXPIRED` | 422 | Return Submit button | Alert: "Return window (14 days) has expired" |
| Network error | — | Any action | Toast: "Connection error" |

---

## 6. Loading & Empty States

| View | Loading | Empty |
|---|---|---|
| Order list | Skeleton: 5 order cards | "No orders yet" + "Start Shopping" CTA |
| Order detail | Skeleton: timeline + items + sidebar | "Order not found" (404) |
