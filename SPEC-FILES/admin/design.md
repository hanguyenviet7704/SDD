# Admin Module — Design Specification

> Module: `admin`  
> Version: v2.0 — Detailed Screen-by-Screen

---

## Shared: Admin Layout

```
┌──────────────────────────────────────────────────────────────────┐
│  ┌──────────┐  🔍 Search...                    🔔(3)  ┌──────┐ │
│  │NihonMart │                                          │Admin ▾│ │
│  │  Admin   │                                          │avatar │ │
│  └──────────┘                                          └──────┘ │
├────────────┬─────────────────────────────────────────────────────┤
│            │                                                     │
│  SIDEBAR   │  Content Area                                       │
│  260px     │                                                     │
│  #1A1A2E   │  ┌─────────────────────────────────────────────┐    │
│            │  │  Page Title                                 │    │
│  📊 Dashboard│  │  Breadcrumb                                │    │
│  📦 Products│  └─────────────────────────────────────────────┘    │
│  📋 Orders │  │                                                 │
│  👥 Users  │  │  Main Content                                   │
│  ⭐ Reviews│  │                                                 │
│  🏷 Coupons│  │                                                 │
│  📄 CMS    │  │                                                 │
│  📈 Inventory│  │                                               │
│  🚛 Shipping│  │                                                │
│  ⚙ Settings│  │                                                │
│            │  │                                                 │
│            │  └─────────────────────────────────────────────┘    │
├────────────┴─────────────────────────────────────────────────────┤
│  NihonMart Admin v1.0                                            │
└──────────────────────────────────────────────────────────────────┘
```

### Admin Sidebar Specs

| Element | Property | Value |
|---|---|---|
| **Sidebar** | Width | `260px` |
| | Background | `#1A1A2E` (dark navy) |
| | Text | `#E0E0E0` |
| **Logo** | Height | `32px`, white version |
| | Padding | `20px` top and bottom |
| **Menu item** | Padding | `12px 20px` |
| | Font | `14px`, icon `18px`, `gap: 12px` |
| | Hover | `bg: rgba(255,255,255,0.08)`, 150ms |
| | Active | `bg: --color-accent`, `color: white`, `border-radius: 8px` |
| **Collapsed (tablet)** | Width | `64px`, icons only, tooltip on hover |
| **Mobile** | Not supported | Show "Please use desktop" banner |

### Admin Header Specs

| Element | Spec |
|---|---|
| Height | `64px`, `bg: white`, `border-bottom: 1px solid --color-border` |
| Search | `width: 400px`, `height: 40px`, `border-radius: 20px`, `bg: #F5F5F5` |
| Notifications | Bell icon + red dot badge with unread count |
| | Dropdown: notification list, `max-height: 400px`, 10 items |
| Admin menu | Avatar 32px + name + dropdown: Profile, Settings, Logout |

---

## Screen 1: Dashboard

**Route:** `/admin/dashboard`  
**Auth:** Admin only

### 1.1 Wireframe

```
┌────────────────────────────────────────────────────────────────┐
│  Dashboard                         Period: [Last 7 days ▾]     │
│                                                                │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐  │
│  │  Revenue   │ │  Orders    │ │  Customers │ │  Avg Order │  │
│  │  ¥1,254K   │ │    342     │ │   1,245    │ │   ¥3,666   │  │
│  │  ▲ +12.5%  │ │  ▲ +8.2%  │ │  ▲ +15.3% │ │  ▼ -2.1%  │  │
│  │  vs prev   │ │  vs prev  │ │  vs prev   │ │  vs prev   │  │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘  │
│                                                                │
│  ┌─────────────────────────────────┐ ┌───────────────────────┐ │
│  │  Revenue Trend                  │ │  Top Products         │ │
│  │  (Line chart — 7 day)           │ │                       │ │
│  │                                 │ │  1. Pocky Choco ¥250k │ │
│  │  ¥200k ┤         ╱\             │ │  2. Kit Kat     ¥180k │ │
│  │  ¥150k ┤    ╱\  ╱  \            │ │  3. Soy Sauce   ¥120k │ │
│  │  ¥100k ┤   ╱  ╲╱    \╱          │ │  4. Ramen       ¥95k  │ │
│  │  ¥50k  ┤──╱                     │ │  5. Mochi       ¥88k  │ │
│  │        └─────────────────       │ │                       │ │
│  │         Mon Tue Wed Thu Fr Sa Su│ │  [View All →]         │ │
│  └─────────────────────────────────┘ └───────────────────────┘ │
│                                                                │
│  ┌─────────────────────────────────┐ ┌───────────────────────┐ │
│  │  Recent Orders                  │ │  Alerts          ⚠ 19 │ │
│  │                                 │ │                       │ │
│  │  ORD-001  ●Processing  ¥3,560  │ │  📦 Low Stock (12)    │ │
│  │  ORD-002  ●Shipped     ¥2,240  │ │  ⭐ Pending Reviews(5)│ │
│  │  ORD-003  ○Pending     ¥4,890  │ │  🔄 Returns Pending(2)│ │
│  │  ORD-004  ●Delivered   ¥1,890  │ │  💰 Unpaid Orders (0) │ │
│  │  ORD-005  ○Pending     ¥5,120  │ │                       │ │
│  │                                 │ │  Each clickable →     │ │
│  │  [View All Orders →]           │ │  respective page      │ │
│  └─────────────────────────────────┘ └───────────────────────┘ │
└────────────────────────────────────────────────────────────────┘
```

### 1.2 KPI Card Specs

| Element | Spec |
|---|---|
| Card | `padding: 24px`, `border-radius: 12px`, `bg: white`, `shadow-sm` |
| Grid | 4 columns, `gap: 20px`, 2 cols on tablet |
| Value | `font-size: 28px`, `font-weight: 700`, `color: --color-text-primary` |
| Trend positive | `color: --color-success`, ▲ arrow, `font-size: 14px` |
| Trend negative | `color: --color-error`, ▼ arrow |
| "vs prev" | `font-size: 12px`, `color: --color-text-secondary` |
| Hover | `shadow-md`, 200ms |

### 1.3 Period Selector

| Element | Spec |
|---|---|
| Options | Today, Last 7 days, Last 30 days, This month, Last month, Custom range |
| Custom | Date range picker (2 calendars side by side) |
| Default | Last 7 days |

### 1.4 Chart Specs

| Element | Spec |
|---|---|
| Chart lib | Chart.js or Recharts |
| Height | `300px` |
| Line color | `--color-accent` |
| Grid | Light gray lines, `font-size: 12px` labels |
| Tooltip | On hover: date + exact value |
| Responsive | Chart resizes with container |

### 1.5 Alerts Card

| Alert | Icon | Count | Links to |
|---|---|---|---|
| Low Stock | 📦 | Dynamic | `/admin/inventory?filter=low` |
| Pending Reviews | ⭐ | Dynamic | `/admin/reviews?status=pending` |
| Returns Pending | 🔄 | Dynamic | `/admin/orders?filter=returns` |
| Unpaid Orders | 💰 | Dynamic | `/admin/orders?status=pending_payment` |
| Item hover | `bg: --color-bg-warm`, 150ms |
| Total badge | `⚠ 19` in header, `color: --color-warning` |

---

## Screen 2: User Management

**Route:** `/admin/users`  
**Auth:** Admin only

### 2.1 Wireframe

```
┌────────────────────────────────────────────────────────────────┐
│  User Management (1,245 users)              [Export CSV]        │
│                                                                │
│  Search: [Name, email, phone...]  Role: [All ▾]  Status: [All ▾] │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │☐│ User           │ Email              │ Role    │ Status │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │☐│ ┌──┐ Tanaka H. │ tanaka@ex.com      │Customer │●Active │  │
│  │ │ └──┘            │ +81-90-1234-5678   │         │Mar 15  │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │☐│ ┌──┐ Suzuki M. │ suzuki@ex.com      │Customer │○Locked │  │
│  │ │ └──┘            │ +81-80-5678-9012   │         │Mar 14  │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │☐│ ┌──┐ Admin      │ admin@nihonmart.jp │Admin    │●Active │  │
│  │ │ └──┘            │                    │         │Mar 1   │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  Selected: 0                        Showing 1-10 of 1,245     │
│  [Bulk: Lock | Unlock | Delete]     [< 1 2 3 ... 125 >]      │
└────────────────────────────────────────────────────────────────┘
```

### 2.2 User Detail Drawer (click row)

```
┌── User Detail ──────────────────────────┐
│                                    ✕    │
│  ┌──────┐                              │
│  │Avatar│  Tanaka Hiroshi              │
│  │ 80px │  tanaka@example.com          │
│  └──────┘  +81-90-1234-5678            │
│            Joined: Jan 15, 2025         │
│                                         │
│  Role: [Customer ▾]   Status: [Active ▾]│
│                                         │
│  ── Statistics ──                       │
│  Total Orders: 12                       │
│  Total Spent: ¥48,500                   │
│  Last Login: Mar 17, 2025 10:30        │
│                                         │
│  ── Recent Orders ──                    │
│  ORD-001  Shipped    ¥3,560             │
│  ORD-002  Delivered  ¥2,240             │
│                                         │
│  ── Actions ──                          │
│  [Reset Password]                       │
│  [Lock Account] / [Unlock Account]     │
│  [Delete User]                          │
└─────────────────────────────────────────┘
```

| Element | Spec |
|---|---|
| Drawer | Slides in from right, `width: 480px`, `shadow-2xl` |
| Role dropdown | Change role immediately (with confirmation) |
| Status toggle | Lock/unlock with reason input |
| Delete | Confirmation dialog with "type DELETE" |

---

## Screen 3: Order Management

**Route:** `/admin/orders`  
**Auth:** Admin only

### 3.1 Wireframe

```
┌────────────────────────────────────────────────────────────────┐
│  Order Management (342 orders)                                 │
│                                                                │
│  ┌────────────────────────────────────────────────────────────┐│
│  │[All] [Pending(18)] [Processing(12)] [Shipped(45)]         ││
│  │                     [Delivered(250)] [Cancelled(17)]       ││
│  └────────────────────────────────────────────────────────────┘│
│                                                                │
│  Search: [Order ID, customer...]  Date: [From] [To]           │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │☐│Order ID      │Customer  │Total  │Status     │Date     │ │
│  ├──────────────────────────────────────────────────────────┤ │
│  │☐│ORD-0317-001  │Tanaka H. │¥3,416 │●Pending   │Mar 17  │ │
│  │ │              │3 items   │PayPay │           │14:30   │ │
│  │ │              │          │       │[Process ▾]│        │ │
│  ├──────────────────────────────────────────────────────────┤ │
│  │☐│ORD-0316-002  │Sato K.   │¥12,800│●Processing│Mar 16  │ │
│  │ │              │1 item    │Card   │           │09:15   │ │
│  │ │              │          │       │[Ship ▾]   │        │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                │
│  [Bulk: Update Status | Export]        [< 1 2 ... 35 >]      │
└────────────────────────────────────────────────────────────────┘
```

### 3.2 Quick Actions per Row

| Current Status | Available Action |
|---|---|
| Pending | [Process] → Confirmed |
| Confirmed | [Process] → Processing |
| Processing | [Ship ▾] → Opens ship dialog (see shipping/design.md) |
| Shipped | — (auto-updates via carrier) |
| Delivered | — |
| Cancelled | — |

### 3.3 Order Detail (as drawer or modal)

| Content | Same as customer order detail + admin extras |
|---|---|
| Admin extras | Status change dropdown, internal notes field, refund button, fraud flags |

---

## Screen 4: Settings Page

**Route:** `/admin/settings`  
**Auth:** Admin only

### 4.1 Wireframe

```
┌────────────────────────────────────────────────────────────────┐
│  Settings                                                      │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ [General] [Payments] [Shipping] [Notifications] [SEO]   │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  ── General ──                                                │
│                                                                │
│  Store Name                                                    │
│  ┌──────────────────────────────────────────────────┐          │
│  │ NihonMart                                        │          │
│  └──────────────────────────────────────────────────┘          │
│                                                                │
│  Store URL                                                     │
│  ┌──────────────────────────────────────────────────┐          │
│  │ https://nihonmart.jp                             │          │
│  └──────────────────────────────────────────────────┘          │
│                                                                │
│  Contact Email                                                 │
│  ┌──────────────────────────────────────────────────┐          │
│  │ support@nihonmart.jp                             │          │
│  └──────────────────────────────────────────────────┘          │
│                                                                │
│  Currency        Default Language     Timezone                 │
│  ┌──────────┐   ┌──────────┐         ┌──────────────────┐     │
│  │ JPY (¥) ▾│   │ Japanese▾│         │ Asia/Tokyo (GMT+9)▾│   │
│  └──────────┘   └──────────┘         └──────────────────┘     │
│                                                                │
│  Maintenance Mode                                              │
│  ┌────────┐                                                    │
│  │ ○ OFF  │  Enable to show maintenance page to visitors      │
│  └────────┘                                                    │
│                                                                │
│  ┌────────────┐                                                │
│  │ Save Changes│                                               │
│  └────────────┘                                                │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

### 4.2 Tab Contents

| Tab | Settings |
|---|---|
| General | Store name, URL, email, currency, language, timezone, maintenance |
| Payments | Enable/disable payment methods, Stripe keys, PayPay keys, bank details |
| Shipping | Default carrier, free shipping threshold, shipping zones |
| Notifications | Email templates, notification triggers, admin alert settings |
| SEO | Default meta title/desc, sitemap settings, robots.txt |

### 4.3 Settings Form Pattern

| Element | Spec |
|---|---|
| Section card | `bg: white`, `padding: 24px`, `border-radius: 12px`, `margin-bottom: 20px` |
| Section title | `18px`, `font-weight: 600`, `margin-bottom: 16px` |
| Input | Standard admin input, `height: 44px` |
| Toggle | Switch style, `width: 48px`, `height: 24px`, accent when on |
| Save | Bottom-right, primary style, `height: 44px` |
| Unsaved | Floating banner: "You have unsaved changes" + [Save] [Discard] |

---

## Global: Admin Responsive

| Breakpoint | Layout |
|---|---|
| Desktop (>1200px) | Sidebar 260px + content fluid |
| Tablet (768-1200px) | Sidebar collapsed 64px (icons + tooltip) |
| Mobile (<768px) | "This admin panel is optimized for desktop. Please use a wider screen." banner |

## Global: Admin Color Theme

| Element | Color |
|---|---|
| Sidebar bg | `#1A1A2E` |
| Sidebar text | `#E0E0E0` |
| Sidebar active | `--color-accent` bg |
| Sidebar hover | `rgba(255,255,255,0.08)` |
| Content bg | `#F5F5F5` |
| Cards bg | `#FFFFFF` |
| Accent | Same as storefront `--color-accent` |
