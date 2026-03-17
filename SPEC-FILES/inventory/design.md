# Inventory Module — Design Specification

> Module: `inventory`  
> Version: v2.0 — Detailed Screen-by-Screen

---

## Storefront: Stock Display Rules

Inventory display on product cards and detail pages follows these rules:

| Stock Level | Product Card | Product Detail | Add to Cart |
|---|---|---|---|
| > 10 | "In Stock" green text (optional) | Nothing shown | Enabled, max qty = 10 |
| 1–10 | "Only X left" warning text | "⚠ Only X left in stock" warning | Enabled, max qty = stock |
| 0 | "Out of Stock" red badge + overlay | "Out of Stock" red badge, full-width | Disabled, both buttons gray |

| Element | Spec |
|---|---|
| "In Stock" | `12px`, `color: --color-success`, hidden by default (only on grid view toggle) |
| "Only X left" | `12px`, `color: --color-warning`, icon ⚠ |
| "Out of Stock" badge | `bg: --color-error`, `color: white`, `padding: 4px 12px`, `border-radius: 4px`, `font-size: 12px` |
| Card overlay (OOS) | `rgba(255,255,255,0.7)` over image, badge centered |
| Animation | Stock count update: number counter animation, 200ms |

---

## Screen 1: Inventory Dashboard (Admin)

**Route:** `/admin/inventory`  
**Auth:** Admin only

### 1.1 Wireframe

```
┌────────────────────────────────────────────────────────────────┐
│  Admin > Inventory Dashboard                                   │
│                                                                │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐  │
│  │ Total SKUs │ │ In Stock   │ │ Low Stock  │ │ Out of     │  │
│  │   456      │ │   439      │ │    12      │ │ Stock: 5   │  │
│  │            │ │  96.3%     │ │   2.6%     │ │   1.1%     │  │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘  │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ [All Products] [Low Stock (12)] [Out of Stock (5)]      │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  Search: [Product name or SKU...]   Category: [All ▾]         │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Product          │ SKU          │ Stock │ SAP Sync │ Stat│  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │ ⚠ Pocky Choco    │ GLI-POKY-001│     8 │ 2m ago   │ LOW │  │
│  │   ┌──┐           │             │       │          │     │  │
│  │   │40│ Glico     │             │[Edit ▾]│ ✅      │     │  │
│  │   └──┘           │             │       │          │     │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │ 🔴 Matcha KitKat │ NST-KKAT-042│     0 │ 2m ago   │ OOS │  │
│  │   ┌──┐           │             │       │          │     │  │
│  │   │40│ Nestle    │             │[Edit ▾]│ ✅      │     │  │
│  │   └──┘           │             │       │          │     │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │   Soy Sauce      │ KIK-SOY-003 │   150 │ 2m ago   │ OK  │  │
│  │   ┌──┐           │             │       │          │     │  │
│  │   │40│ Kikkoman  │             │[Edit ▾]│ ✅      │     │  │
│  │   └──┘           │             │       │          │     │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  Last SAP sync: Mar 17, 2025 11:15:00                         │
│  ┌──────────────────┐                                          │
│  │ 🔄 Force Sync     │                                         │
│  └──────────────────┘                                          │
│                                                                │
│  Showing 1-20 of 456   [< 1 2 3 ... 23 >]                    │
└────────────────────────────────────────────────────────────────┘
```

### 1.2 KPI Cards

| Card | Color | Value |
|---|---|---|
| Total SKUs | Default | Count of all products |
| In Stock | Green | Count where stock > 10 + percentage |
| Low Stock | Warning/Orange | Count where 1 ≤ stock ≤ 10 |
| Out of Stock | Red | Count where stock = 0 |
| Specs | Same as admin dashboard KPI cards |

### 1.3 Table Specs

| Element | Spec |
|---|---|
| Row height | `64px` |
| Thumbnail | `40x40px`, `border-radius: 4px` |
| Stock cell | Number, right-aligned, `font-weight: 600` |
| | If stock ≤ 10: `color: --color-warning`, ⚠ prefix icon |
| | If stock = 0: `color: --color-error`, 🔴 prefix icon |
| Low stock row | `bg: #FFFBEB` (warm yellow) |
| OOS row | `bg: #FEF2F2` (light red) |
| SAP Sync | Green dot: < 5min, Yellow: 5-10min, Red: > 10min |
| Edit dropdown | Quick set stock: input field + save |
| Sortable | Click headers to sort by stock level, name, SKU |

### 1.4 Manual Stock Edit

```
┌─ Edit Stock ─────────────────────────┐
│  Pocky Chocolate 6-Pack         ✕    │
│  SKU: GLI-POKY-001                   │
│                                       │
│  Current Stock: 8                     │
│                                       │
│  New Stock *                          │
│  ┌───────────────────────────────┐    │
│  │ 50                            │    │
│  └───────────────────────────────┘    │
│                                       │
│  Reason                               │
│  ┌───────────────────────────────┐    │
│  │ Restock from supplier         │    │
│  └───────────────────────────────┘    │
│                                       │
│  ⚠ Manual changes will be             │
│  overwritten at next SAP sync.        │
│                                       │
│  [Cancel]               [Update]     │
└───────────────────────────────────────┘
```

### 1.5 Force Sync

| Element | Spec |
|---|---|
| Button | Secondary style, 🔄 icon |
| Loading | Button → spinner + "Syncing..." |
| Success | Toast: "Inventory synced. X products updated." |
| Error | Toast: "Sync failed. Please try again." |
| Cooldown | Disabled for 5 min after last sync |

---

## Screen 2: Low Stock Alerts

**Route:** `/admin/inventory/alerts`  
**Auth:** Admin only

### 2.1 Wireframe

```
┌────────────────────────────────────────────────────────────────┐
│  Admin > Inventory > Low Stock Alerts                         │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Alert Threshold Settings                                │  │
│  │                                                          │  │
│  │  Low stock threshold: [10] units                        │  │
│  │  (Products at or below this level trigger alerts)       │  │
│  │                                                          │  │
│  │  Email notifications: [● ON]                            │  │
│  │  Send to: admin@nihonmart.jp                            │  │
│  │  Frequency: [Daily digest ▾]                            │  │
│  │                                                          │  │
│  │  [Save Settings]                                        │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  ── Current Alerts (12 products) ──                           │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Product          │ SKU          │ Stock │ Last Sale │ Act│  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │ ⚠ Pocky Choco    │ GLI-001      │     8 │ 2h ago   │    │  │
│  │   Avg. 5/day     │              │       │          │[→] │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │ ⚠ Mochi Ice Crm  │ MOC-015      │     3 │ 30m ago  │    │  │
│  │   Avg. 8/day     │              │       │          │[→] │  │
│  │   ⚡ Est. OOS: tomorrow                              │  │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │ 🔴 Matcha KitKat │ NST-042      │     0 │ 1d ago   │    │  │
│  │   ⚡ OUT OF STOCK                                    │  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  [→] links to product detail in admin                         │
└────────────────────────────────────────────────────────────────┘
```

### 2.2 Alert Features

| Feature | Spec |
|---|---|
| Threshold | Configurable, default 10, stored in settings |
| Estimated OOS date | `stock / avg_daily_sales` = days until OOS |
| | If < 2 days: ⚡ "Est. OOS: tomorrow" in red |
| | If < 7 days: ⚡ "Est. OOS: X days" in orange |
| Avg. daily sales | Calculated from last 30 days |
| Sort | Default: stock ascending (lowest first) |
| Email digest | Daily at 9:00 AM JST, lists all low stock items |
| [→] action | Navigate to admin product edit → inventory section |

---

## Global: Inventory Accessibility

| Item | Requirement |
|---|---|
| Stock badges | `aria-label="Stock status: X units remaining"` |
| Alert rows | `role="alert"` for OOS items |
| Sync button | `aria-label="Force inventory sync with SAP"` |
| Tables | `role="table"`, sortable headers with `aria-sort` |
