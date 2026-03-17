# Order Module — Design Specification

> Module: `order`  
> Version: v2.0 — Detailed Screen-by-Screen

---

## Screen 1: Order List Page

**Route:** `/[locale]/account/orders`  
**Auth:** Required

### 1.1 Wireframe

```
┌────────────────────────────────────────────────────────────────────┐
│  Account Sidebar   │  My Orders                                    │
│  (see user/design) │                                               │
│                    │  ┌─────────────────────────────────────────┐  │
│                    │  │[All] [Pending] [Processing] [Shipped]   │  │
│                    │  │                  [Delivered] [Cancelled] │  │
│                    │  └─────────────────────────────────────────┘  │
│                    │                                               │
│                    │  ┌──────────────────────────────────────────┐ │
│                    │  │ ORD-20250315-001                        │ │
│                    │  │                                          │ │
│                    │  │ ┌────────────┐  Mar 15, 2025            │ │
│                    │  │ │  Shipped   │                          │ │
│                    │  │ └────────────┘  2 items · ¥3,416       │ │
│                    │  │                                          │ │
│                    │  │ ┌──┐ ┌──┐                               │ │
│                    │  │ │img│ │img│  Pocky Choco, Kit Kat...    │ │
│                    │  │ │40 │ │40 │                              │ │
│                    │  │ └──┘ └──┘                               │ │
│                    │  │                                          │ │
│                    │  │           [Track] [View Detail →]       │ │
│                    │  └──────────────────────────────────────────┘ │
│                    │                                               │
│                    │  ┌──────────────────────────────────────────┐ │
│                    │  │ ORD-20250312-002                        │ │
│                    │  │ ┌────────────┐  Mar 12, 2025            │ │
│                    │  │ │ Delivered  │                          │ │
│                    │  │ └────────────┘  1 item · ¥1,280        │ │
│                    │  │ ┌──┐                                    │ │
│                    │  │ │img│  Soy Sauce...                     │ │
│                    │  │ └──┘                                    │ │
│                    │  │   [Write Review] [View Detail →]        │ │
│                    │  │   [Buy Again]                           │ │
│                    │  └──────────────────────────────────────────┘ │
│                    │                                               │
│                    │  ┌──────────────────────────────────────────┐ │
│                    │  │ ORD-20250308-003                        │ │
│                    │  │ ┌────────────┐  Mar 8, 2025             │ │
│                    │  │ │ Cancelled  │  1 item · ¥2,500        │ │
│                    │  │ └────────────┘                          │ │
│                    │  │           [Buy Again] [View Detail →]   │ │
│                    │  └──────────────────────────────────────────┘ │
│                    │                                               │
│                    │  [1] [2] [3] ... [>]   10 orders/page        │
└────────────────────────────────────────────────────────────────────┘
```

### 1.2 Status Filter Tabs

| Status | Badge Color | Background |
|---|---|---|
| All | — | — |
| Pending | `--color-warning` | `#FEF3C7` |
| Processing | `#3B82F6` (blue) | `#EFF6FF` |
| Shipped | `#8B5CF6` (purple) | `#F5F3FF` |
| Delivered | `--color-success` | `#F0FDF4` |
| Cancelled | `--color-error` | `#FEF2F2` |

| Element | Spec |
|---|---|
| Tab bar | Horizontal scroll on mobile, `gap: 8px` |
| Tab | `padding: 8px 16px`, `border-radius: 20px`, `font-size: 14px` |
| Active tab | `bg: status-color`, `color: white`, `font-weight: 600` |
| Inactive | `bg: --color-bg-warm`, `color: --color-text-secondary` |

### 1.3 Order Card Specs

| Element | Spec |
|---|---|
| Card | `padding: 20px`, `border: 1px solid --color-border`, `border-radius: 12px`, `bg: white` |
| Hover | `border-color: --color-accent`, `shadow-sm`, 200ms |
| Order ID | `font-size: 14px`, `font-weight: 600`, monospace |
| Date | `font-size: 13px`, `color: --color-text-secondary` |
| Status badge | `padding: 4px 12px`, `border-radius: 12px`, `font-size: 12px`, `font-weight: 600` |
| Item count + total | `font-size: 14px`, `color: --color-text-primary` |
| Thumbnails | `40x40px`, `border-radius: 4px`, max 3 visible + "+X more" |
| Action buttons | Ghost style, `font-size: 13px`, right-aligned |
| "Write Review" | Shown only for delivered orders (24h-90d) |
| "Buy Again" | For delivered or cancelled orders |
| "Track" | For shipped orders |

### 1.4 UI States

| State | Visual |
|---|---|
| Loading | Skeleton: 3 order cards with pulse animation |
| Empty | "No orders yet" + illustration + "Start Shopping" CTA |
| Empty with filter | "No [status] orders" + "View all orders" link |
| Error | Retry button + message |

### 1.5 Pagination

| Element | Spec |
|---|---|
| Style | Numbered pages, `36x36px` buttons, `border-radius: 8px` |
| Active page | `bg: --color-accent`, `color: white` |
| Inactive | `border: 1px solid --color-border` |
| Per page | 10 orders |

---

## Screen 2: Order Detail Page

**Route:** `/[locale]/account/orders/:orderId`  
**Auth:** Required (owner only)

### 2.1 Wireframe

```
┌────────────────────────────────────────────────────────────────────┐
│  ← Back to Orders                                                  │
│                                                                    │
│  Order #ORD-20250315-001                        [Print Invoice]    │
│  Placed: Mar 15, 2025 at 14:30                                    │
│                                                                    │
├── Status Timeline ──────────────────────────────────────────────── │
│                                                                    │
│  ✓ Placed       ✓ Confirmed     ✓ Processing    ● Shipped    ○ Delivered │
│  Mar 15         Mar 15          Mar 16          Mar 17             │
│  14:30          14:45           09:00           11:00              │
│                                                                    │
├── Items ────────────────────────────────────────────────────────── │
│                                                                    │
│  ┌──┐  Pocky Chocolate 6-Pack                          ¥1,280     │
│  │64│  Glico · SKU: GLI-POCKY-CHOCO-6                            │
│  │x64│ Qty: 2                              Line total: ¥2,560     │
│  └──┘                                                              │
│                                                                    │
│  ┌──┐  Matcha Kit Kat 10-Piece                         ¥980       │
│  │64│  Nestle · SKU: NST-KITKAT-MTCH-10                          │
│  │x64│ Qty: 1                              Line total: ¥980       │
│  └──┘                                                              │
│                                                                    │
│  ──────────────────────────────────────────────────────            │
│  Subtotal:                                             ¥3,540     │
│  Shipping (Yamato Standard):                           ¥500       │
│  Coupon (WELCOME10):                                  -¥354       │
│  Tax:                                                  ¥0         │
│  ──────────────────────────────────────────────────────            │
│  Total:                                                ¥3,686     │
│                                                                    │
├── Shipping & Payment ──────────────────────────────────────────── │
│                                                                    │
│  ┌─────────────────────────┐  ┌─────────────────────────┐         │
│  │ Shipping Address        │  │ Payment                 │         │
│  │ Tanaka Hiroshi          │  │ PayPay                  │         │
│  │ +81-90-1234-5678       │  │ Paid: Mar 15, 2025      │         │
│  │ 150-0043 Tokyo,        │  │                         │         │
│  │ Shibuya-ku             │  │ [Download Invoice PDF]  │         │
│  │ Dogenzaka 1-2-3        │  │                         │         │
│  │                        │  │                         │         │
│  │ Tracking: YMT-12345678 │  │                         │         │
│  │ [Track Shipment →]     │  │                         │         │
│  └─────────────────────────┘  └─────────────────────────┘         │
│                                                                    │
├── Actions ──────────────────────────────────────────────────────── │
│                                                                    │
│  [Cancel Order] (danger)    [Request Return] (if eligible)        │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### 2.2 Status Timeline Specs

| Element | Spec |
|---|---|
| Completed dot | `24px`, `bg: --color-success`, white checkmark inside |
| Active dot | `24px`, `bg: --color-accent`, pulsing animation |
| Upcoming dot | `24px`, `bg: --color-border`, gray |
| Connector line | `2px`, completed: `--color-success`, upcoming: `--color-border` |
| Date/time below | `12px`, `color: --color-text-secondary` |
| Mobile | Vertical timeline, dots on left side, text right |

### 2.3 Action Button Visibility

| Status | Cancel | Return | Track | Review | Buy Again |
|---|---|---|---|---|---|
| Pending | ✅ | — | — | — | — |
| Confirmed | ✅ | — | — | — | — |
| Processing | — | — | — | — | — |
| Shipped | — | — | ✅ | — | — |
| Delivered (≤14d) | — | ✅ | ✅ | ✅ | ✅ |
| Delivered (>14d) | — | — | — | ✅ | ✅ |
| Cancelled | — | — | — | — | ✅ |

---

## Screen 3: Cancel Order Dialog

**Trigger:** Click "Cancel Order" on order detail  

### 3.1 Wireframe

```
┌───────────────────────────────────────┐
│  Cancel Order                    ✕    │
│───────────────────────────────────────│
│                                       │
│  Are you sure you want to cancel      │
│  order #ORD-20250315-001?             │
│                                       │
│  Reason for cancellation *            │
│  ┌───────────────────────────────┐    │
│  │ Select a reason            ▾  │    │
│  └───────────────────────────────┘    │
│  • Changed my mind                    │
│  • Found a better price              │
│  • Ordered by mistake                │
│  • Delivery too slow                  │
│  • Other                              │
│                                       │
│  Additional comments (optional)       │
│  ┌───────────────────────────────┐    │
│  │                               │    │
│  └───────────────────────────────┘    │
│                                       │
│  ⚠ This action cannot be undone.      │
│  Your refund will be processed within │
│  3-5 business days.                   │
│                                       │
│  [Keep Order]     [Cancel Order]      │
│   (secondary)      (danger red)       │
└───────────────────────────────────────┘
```

| Element | Spec |
|---|---|
| Modal | `max-width: 480px`, `border-radius: 12px`, `padding: 24px` |
| Warning text | `font-size: 13px`, `color: --color-warning`, with ⚠ icon |
| Cancel button | `bg: --color-error`, `color: white`, `height: 44px` |
| Keep button | Secondary/ghost style |
| Loading | Cancel button → spinner + "Cancelling..." |
| Success | Modal closes → toast "Order cancelled" → status updates on page |

---

## Screen 4: Return Request Modal

**Trigger:** Click "Request Return" on order detail  

### 4.1 Wireframe

```
┌───────────────────────────────────────────┐
│  Request Return / Refund            ✕    │
│──────────────────────────────────────────│
│                                           │
│  Select items to return:                  │
│                                           │
│  ☑  ┌──┐ Pocky Chocolate x2    ¥2,560   │
│     │img│ Return Qty: [- 1 +]            │
│     └──┘                                  │
│  ☐  ┌──┐ Matcha Kit Kat x1      ¥980    │
│     │img│                                 │
│     └──┘                                  │
│                                           │
│  Reason *                                 │
│  ┌─────────────────────────────────┐      │
│  │ Select a reason              ▾  │      │
│  └─────────────────────────────────┘      │
│  • Defective product                      │
│  • Wrong item received                    │
│  • Not as described                       │
│  • Changed my mind                        │
│  • Damaged in transit                     │
│                                           │
│  Description *                            │
│  ┌─────────────────────────────────┐      │
│  │ Please describe the issue...   │      │  ← min 20 chars
│  │                                 │      │
│  └─────────────────────────────────┘      │
│                                           │
│  Photos (required for defects)            │
│  ┌──────┐ ┌──────┐ ┌──────┐              │
│  │  +   │ │ img1 │ │ img2 │  max 5       │
│  │ Add  │ │  ✕   │ │  ✕   │              │
│  └──────┘ └──────┘ └──────┘              │
│                                           │
│  Estimated refund: ¥2,560                 │
│  Refund to: PayPay original payment       │
│                                           │
│  [Cancel]                  [Submit]       │
└───────────────────────────────────────────┘
```

| Element | Spec |
|---|---|
| Modal | `max-width: 560px`, `max-height: 90vh`, `overflow-y: auto`, `border-radius: 12px` |
| Item checkbox | Select which items to return |
| Return qty | Quantity selector (for partial return) |
| Photo upload | `80x80px` thumbnails, `border-radius: 4px`, drag-drop or click |
| Photos required | Only when reason = "Defective" or "Damaged" |
| Refund estimate | `font-size: 16px`, `font-weight: 600`, `color: --color-success` |
| Submit | Primary style, `height: 44px`, disabled until form valid |

---

## Global: Order Responsive

| Breakpoint | Layout |
|---|---|
| Desktop | Account sidebar left + content right |
| Tablet | Sidebar collapsed (icons) + content |
| Mobile | Bottom tab nav, full-width content, timeline vertical |

## Global: Order Animations

| Interaction | Animation |
|---|---|
| Status filter change | Cards fade out/in | 200ms |
| Order card hover | Border color + shadow transition | 200ms |
| Timeline progress | Dots fill in sequence on page load | 500ms stagger |
| Modal open | Overlay fade + modal scale 0.95→1 | 200ms |
| Cancel/Return success | Modal fade out → toast slide in | 300ms |
