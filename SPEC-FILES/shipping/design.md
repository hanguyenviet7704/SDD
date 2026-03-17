# Shipping Module — Design Specification

> Module: `shipping`  
> Version: v2.0 — Detailed Screen-by-Screen

---

## Screen 1: Order Tracking Page (Customer)

**Route:** `/[locale]/account/orders/:orderId/tracking`  
**Auth:** Required (order owner)

### 1.1 Wireframe

```
┌────────────────────────────────────────────────────────────────┐
│  ← Back to Order Detail                                       │
│                                                                │
│  Track Shipment                                               │
│  Order #ORD-20250315-001                                      │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Carrier: 🚛 Yamato Transport                            │  │
│  │  Tracking Number: YMT-1234-5678-9012                     │  │
│  │                                                          │  │
│  │  [📋 Copy]  [🔗 Track on Yamato →]                       │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Estimated Delivery                                      │  │
│  │  ┌──────────────────────────────────────────────┐        │  │
│  │  │  📅 Mar 17, 2025                             │        │  │
│  │  │  🕑 14:00 — 16:00 (Afternoon slot)           │        │  │
│  │  └──────────────────────────────────────────────┘        │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  ── Tracking Timeline ──                                      │
│                                                                │
│  ✅  Delivered                                                 │
│  │  Mar 17, 15:32 · Signed by: T. Hiroshi                    │
│  │                                                             │
│  ✅  Out for Delivery                                          │
│  │  Mar 17, 08:15 · Yamato Shibuya Center                     │
│  │                                                             │
│  ●  In Transit (current)                                      │
│  │  Mar 17, 06:30 · Yamato Sorting Center, Tokyo              │
│  │                                                             │
│  ✅  Shipped from Warehouse                                    │
│  │  Mar 16, 09:00 · NihonMart Warehouse, Chiba               │
│  │                                                             │
│  ✅  Payment Confirmed                                         │
│  │  Mar 15, 14:31                                              │
│  │                                                             │
│  ✅  Order Placed                                              │
│  │  Mar 15, 14:30                                              │
│                                                                │
│  ── Shipment Details ──                                       │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Package: 1 of 1                                         │  │
│  │  Weight: 1.2 kg                                          │  │
│  │  Dimensions: 30 × 20 × 15 cm                            │  │
│  │  Items: Pocky Chocolate x2, Matcha Kit Kat x1            │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

### 1.2 Timeline Specs

| Element | Property | Value |
|---|---|---|
| **Completed step** | Dot | `24px`, `bg: --color-success`, white ✓ checkmark |
| | Text | `14px`, `font-weight: 500`, `color: --color-text-primary` |
| | Time | `13px`, `color: --color-text-secondary` |
| | Location | `13px`, `color: --color-text-secondary` |
| **Current step** | Dot | `24px`, `bg: --color-accent`, pulsing glow animation |
| | Text | `14px`, `font-weight: 600`, `color: --color-accent` |
| **Pending step** | Dot | `24px`, `bg: --color-border` |
| | Text | `14px`, `color: --color-text-secondary` |
| **Connector** | Line | `2px`, `border-left`, completed: `--color-success`, pending: `--color-border` |
| **Layout** | Vertical, reverse chronological (newest first) |
| **Spacing** | `24px` between steps |

### 1.3 Tracking Info Card Specs

| Element | Spec |
|---|---|
| Card | `bg: --color-bg-warm`, `padding: 20px`, `border-radius: 12px` |
| Carrier icon | `24px`, inline with carrier name |
| Tracking number | `font-family: monospace`, `font-size: 16px`, `bg: white`, `padding: 6px 12px`, `border-radius: 6px` |
| Copy button | Ghost, `14px`, click → "Copied!" tooltip |
| External link | Opens carrier tracking site in new tab |

### 1.4 Estimated Delivery Card

| Element | Spec |
|---|---|
| Card | `bg: white`, `border: 1px solid --color-border`, `border-radius: 12px`, `padding: 20px`, centered text |
| Date | `font-size: 20px`, `font-weight: 700` |
| Time slot | `font-size: 16px`, `color: --color-text-secondary` |
| If delayed | Date highlighted `--color-warning`, "Shipment delayed" badge |

### 1.5 UI States

| State | Visual |
|---|---|
| **Active tracking** | Live updates via polling (every 5 min) |
| **Delivered** | All steps green, "Package delivered" banner at top with ✅ |
| **Delayed** | Warning banner: "Your shipment is delayed. Updated estimate: Mar 19" |
| **No tracking** | "Tracking information not yet available. Please check back later." |
| **Mobile** | Single column, timeline takes full width, cards stack |

---

## Screen 2: Shipping Management (Admin)

**Route:** `/admin/shipping`  
**Auth:** Admin only

### 2.1 Wireframe

```
┌────────────────────────────────────────────────────────────────┐
│  Admin > Shipping Management                                   │
│                                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ Pending Shipment (12)  |  Shipped (45)  |  All (87)   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                │
│  Search: [Order ID or tracking...] ┌──────┐ Filter: [All ▾]  │
│                                     │Search│                   │
│                                     └──────┘                   │
│                                                                │
│  ┌────────────────────────────────────────────────────────────┐│
│  │ Order ID      │ Customer   │ Items │ Carrier │ Status     ││
│  ├────────────────────────────────────────────────────────────┤│
│  │ ORD-0315-001  │ Tanaka H.  │ 3     │ Yamato  │ [Shipped] ││
│  │               │            │       │ YMT-123 │ Mar 16     ││
│  ├────────────────────────────────────────────────────────────┤│
│  │ ORD-0316-004  │ Suzuki M.  │ 1     │ —       │ [Pending] ││
│  │               │            │       │         │ Mar 16     ││
│  │               │            │       │ [Ship ▾]│            ││
│  ├────────────────────────────────────────────────────────────┤│
│  │ ORD-0316-005  │ Sato K.    │ 2     │ —       │ [Pending] ││
│  │               │            │       │         │ Mar 16     ││
│  │               │            │       │ [Ship ▾]│            ││
│  └────────────────────────────────────────────────────────────┘│
│                                                                │
│  Selected: 2 orders        [Bulk Ship →]                      │
│                                                                │
│  [1] [2] [3]  10/page                                        │
└────────────────────────────────────────────────────────────────┘
```

### 2.2 Ship Order Dialog

```
┌─ Ship Order ───────────────────────────┐
│  Ship Order #ORD-0316-004         ✕    │
│                                         │
│  Carrier *                              │
│  ┌─────────────────────────────────┐    │
│  │ Yamato Transport            ▾   │    │
│  └─────────────────────────────────┘    │
│                                         │
│  Tracking Number *                      │
│  ┌─────────────────────────────────┐    │
│  │ YMT-                            │    │
│  └─────────────────────────────────┘    │
│                                         │
│  Estimated Delivery                     │
│  ┌─────────────────────────────────┐    │
│  │ 📅 2025-03-20                   │    │
│  └─────────────────────────────────┘    │
│                                         │
│  ☑ Send tracking email to customer     │
│                                         │
│  [Cancel]              [Confirm Ship]  │
└─────────────────────────────────────────┘
```

| Element | Spec |
|---|---|
| Table | Standard admin data table, sortable columns, row hover |
| "Ship" dropdown | Quick action per row — opens ship dialog |
| Bulk ship | Select multiple → bulk action bar at bottom |
| Status badges | Pending: orange, Shipped: purple, Delivered: green |

---

## Global: Shipping Animations

| Interaction | Animation |
|---|---|
| Timeline load | Steps appear staggered (100ms each), top-down |
| Current step pulse | `background` glow pulse, 2s infinite |
| Copy tracking | Button → "✓ Copied!", 200ms |
| Status update (admin) | Row → flash highlight, badge updates |
