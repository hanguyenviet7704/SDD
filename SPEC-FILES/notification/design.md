# Notification Module — Screen Design

> Module: `notification`  
> Version: v1.0

---

## Screen List

| Screen ID | Name | Auth | Route |
|---|---|---|---|
| NTF-SCR-01 | Toast Notification (Global) | — | All pages |
| NTF-SCR-02 | Admin Notification Bell | admin/manager/staff | Admin layout header |
| NTF-SCR-03 | Admin Notification List | admin/manager/staff | `/admin/notifications` |
| NTF-SCR-04 | User Notification Preferences | customer | `/account/notifications` |
| NTF-SCR-05 | Admin Email Logs | super_admin | `/admin/notifications/email-logs` |

---

## NTF-SCR-01: Toast Notification

### Layout

```
┌─────────────────────────────────────────────────────────┐
│                     [Page Content]                       │
│                                                          │
│                              ┌── Toast ────────────────┐ │
│                              │ ✓ Added to cart          │ │
│                              │   Pocky Chocolate        │ │
│                              └─────────────── ✕ ───────┘ │
└─────────────────────────────────────────────────────────┘
```

### Specs

| Property | Value |
|---|---|
| Position | Fixed, top-right, 24px from edges |
| Width | 360px (desktop), full-width - 32px (mobile) |
| Max visible | 3 stacked, older ones slide up |
| Auto-dismiss | 5 seconds |
| Types | success (green-left-border), error (red), warning (yellow), info (blue) |
| Animation | Enter: slide-left + fade-in (300ms), Exit: fade-out + slide-up (200ms) |

---

## NTF-SCR-02: Admin Notification Bell

### Layout

```
┌─ Admin Header ───────────────────────────────────┐
│   NihonMart Admin    [Search]    🔔(5)  👤 Admin  │
│                                  ↓                │
│                    ┌── Dropdown ───────────────┐  │
│                    │ 🟢 New order #ord_123     │  │
│                    │    ¥3,586 — 2 min ago     │  │
│                    │ ↩️ Return request #ord_045 │  │
│                    │    5 min ago              │  │
│                    │ ⚠️ Pocky Choco — 3 left  │  │
│                    │    12 min ago             │  │
│                    │────────────────────────── │  │
│                    │ View all notifications →  │  │
│                    └──────────────────────────┘  │
└──────────────────────────────────────────────────┘
```

### Specs

| Property | Value |
|---|---|
| Badge | Red circle with unread count, hidden if 0 |
| Dropdown width | 380px |
| Max items | 10 most recent |
| Polling interval | Every 30 seconds |
| Click item | Navigate to linked admin page |
| "View all" | Navigate to `/admin/notifications` |

### Events

| Element | Event | Action | API |
|---|---|---|---|
| Bell icon | Click | Toggle dropdown | `GET /admin/notifications?limit=10` |
| Notification item | Click | Navigate to link + mark as read | `POST /admin/notifications/read` |
| "View all" link | Click | Navigate to notifications list | — |

---

## NTF-SCR-03: Admin Notification List

### Layout

```
┌── Admin Notification List ───────────────────────────────┐
│                                                           │
│ Notifications                    [Mark all as read]       │
│                                                           │
│ ┌─ Filter ──────────────────────────────────────────────┐ │
│ │ [All] [Unread only]                                    │ │
│ └────────────────────────────────────────────────────────┘ │
│                                                           │
│ ┌─ Today ───────────────────────────────────────────────┐ │
│ │ 🟢 New order #ord_123 — ¥3,586                2:30 PM │ │
│ │ ↩️ Return request for #ord_045                2:25 PM │ │
│ └────────────────────────────────────────────────────────┘ │
│ ┌─ Yesterday ───────────────────────────────────────────┐ │
│ │ ⚠️ Pocky Chocolate — only 3 left            11:00 AM │ │
│ │ 💳 Bank transfer confirmed — #ord_040        9:15 AM │ │
│ └────────────────────────────────────────────────────────┘ │
│                                                           │
│ [1] [2] [3] ... [5]                          10/page      │
└───────────────────────────────────────────────────────────┘
```

### Events

| Element | Event | Action | API |
|---|---|---|---|
| "Mark all as read" | Click | Mark all unread → read | `POST /admin/notifications/read { "all": true }` |
| Filter [Unread only] | Click | Filter list | `GET /admin/notifications?unread=true` |
| Notification row | Click | Navigate to link | — |

---

## NTF-SCR-04: User Notification Preferences

### Layout

```
┌── Notification Preferences ──────────────────────────────┐
│                                                           │
│ Email Notifications                                       │
│                                                           │
│ ┌──────────────────────────────────────────────────────┐  │
│ │ Order Updates                           [===ON===]   │  │
│ │ Receive emails when order status changes              │  │
│ ├──────────────────────────────────────────────────────┤  │
│ │ Shipping Updates                        [===ON===]   │  │
│ │ Receive emails about shipping and delivery            │  │
│ └──────────────────────────────────────────────────────┘  │
│                                                           │
│ ℹ️ Transactional emails (order confirmation, OTP,         │
│    password reset, refund) are always sent.               │
│                                                           │
│                                  [Save Preferences]       │
└───────────────────────────────────────────────────────────┘
```

### Events

| Element | Event | Action | API |
|---|---|---|---|
| Toggle switch | Change | Update local state | — |
| "Save Preferences" | Click | Save to server | `PUT /users/me/notification-preferences` |

---

## NTF-SCR-05: Admin Email Logs

### Layout

```
┌── Email Logs ────────────────────────────────────────────┐
│                                                           │
│ ┌─ Filters ─────────────────────────────────────────────┐ │
│ │ Status: [All ▼]  Template: [All ▼]  Date: [From][To] │ │
│ └────────────────────────────────────────────────────────┘ │
│                                                           │
│ ┌────┬──────────────┬─────────────────┬────────┬───────┐ │
│ │ ID │ Template      │ Recipient       │ Status │ Sent  │ │
│ ├────┼──────────────┼─────────────────┼────────┼───────┤ │
│ │ 01 │ order-confirm │ tanaka@...      │ ✅ Sent │ 10:31 │ │
│ │ 02 │ auth-otp      │ user@...        │ ✅ Sent │ 10:28 │ │
│ │ 03 │ order-shipped │ buyer@...       │ ❌ Fail │ 10:15 │ │
│ └────┴──────────────┴─────────────────┴────────┴───────┘ │
│                                                           │
│ [1] [2] [3] ... [32]                         50/page      │
└───────────────────────────────────────────────────────────┘
```

### Events

| Element | Event | Action | API |
|---|---|---|---|
| Status filter | Change | Filter email logs | `GET /admin/notifications/email-logs?status=failed` |
| Template filter | Change | Filter by template | `GET /admin/notifications/email-logs?template=order-confirmation` |
| Date filter | Change | Filter by date range | `GET /admin/notifications/email-logs?from=...&to=...` |
| Row click | Click | View email log detail (modal) | — |
