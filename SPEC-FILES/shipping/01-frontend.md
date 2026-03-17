# Shipping Module — Frontend

> Module: `shipping`  
> Version: v2.1 — Aligned with design.md and API-01-01 format

---

> **Visual Design**: [`design.md`](./design.md) | **API Contract**: [`03-api.md`](./03-api.md)

> Shipping components are used within the Checkout and Order Detail pages.

## 1. Button / Interaction → API → Event Mapping

### 1.1 Checkout Step 2 — Shipping Method

| UI Element | Interaction | API Call | Success | Frontend Side-Effect |
|---|---|---|---|---|
| **Step 2 enter** | Auto | `POST API-08-01 /shipping/calculate` `{ address_id }` | `200` → options | Show carrier radio cards |
| **Yamato radio card** | Click | — (local) | — | Highlight, show delivery slots dropdown, show fee |
| **Japan Post radio card** | Click | — (local) | — | Highlight, show fee (no slots) |
| **Delivery slot dropdown** | Select | — (local) | — | Store slot: "morning (9-12)" etc. |
| **"Next →" button** | Click | — (validation) | — | Validate carrier selected → Step 3 |

### 1.2 Free Shipping Bar (Cart + Checkout)

| UI Element | Interaction | API Call | Frontend Side-Effect |
|---|---|---|---|
| **FreeShippingBar** (cart < ¥5000) | — (display) | From `API-08-01` response | Progress bar: "Add ¥X more for free shipping" |
| **FreeShippingBar** (cart ≥ ¥5000) | — (display) | — | Green badge: "🎉 Free Shipping!" |

### 1.3 Order Detail — Tracking

| UI Element | Interaction | API Call | Success | Frontend Side-Effect |
|---|---|---|---|---|
| **Tracking number link** | Click | — (external URL) | — | Open carrier tracking site in new tab |
| **"View Tracking" button** | Click | `GET API-08-02 /shipping/tracking/:num` | `200` → events | Expand TrackingTimeline inline |
| **Timeline event node** | Hover | — | — | Tooltip: full timestamp + location |

### 1.4 Admin — Ship Order

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **"Ship Order" button** | Click | — | — | — | Open ship dialog |
| **Ship dialog: carrier select** | Select | — (local) | — | — | Yamato / Japan Post dropdown |
| **Ship dialog: tracking input** | Type | — | — | — | Tracking number field |
| **Ship dialog: "Confirm Ship"** | Click | `POST API-08-03 /admin/shipping/:orderId/ship` `{ carrier, tracking_number }` | `200` | `order.shipped` | Close dialog → toast "Order shipped" → status badge update |

---

## 2. Components

| Component | Description | API IDs | Used In |
|---|---|---|---|
| `ShippingMethodSelector` | Radio cards: carrier logo, fee, delivery date, slots | API-08-01 | Checkout Step 2 |
| `DeliverySlotSelector` | Dropdown: morning/afternoon/evening slots | API-08-01 | Checkout Step 2 |
| `FreeShippingBar` | Progress bar or success badge | API-08-01 | Cart, Checkout |
| `TrackingTimeline` | Vertical timeline of delivery events | API-08-02 | Order Detail |
| `TrackingLink` | Clickable tracking number → external URL | — | Order Detail |
| `ShipOrderDialog` | Admin: carrier select + tracking input + confirm | API-08-03 | Admin Order Detail |

---

## 3. Error Handling

| API Error Code | HTTP | Trigger | Frontend Action |
|---|---|---|---|
| `NOT_FOUND` | 404 | View Tracking | Toast: "Tracking not available yet" |
| `CART_EMPTY` | 422 | Calculate Shipping | Redirect to cart |
| `INVALID_STATUS` | 422 | Admin Ship Order | Alert: "Order not in processable status" |
| Network error | — | Any action | Toast: "Connection error" |
