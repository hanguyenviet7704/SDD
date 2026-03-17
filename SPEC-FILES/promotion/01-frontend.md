# Promotion Module — Frontend

> Module: `promotion`  
> Version: v2.1 — Aligned with design.md and API-01-01 format

---

> **Visual Design**: [`design.md`](./design.md) | **API Contract**: [`03-api.md`](./03-api.md)

> Coupon components used in Cart/Checkout. Admin coupon management in Admin module.

## 1. Button / Interaction → API → Event Mapping

### 1.1 Coupon Input (Cart Page)

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **Coupon input field** | Type | — (local) | — | — | Enable "Apply" button when non-empty |
| **"Apply" button** | Click | `POST API-09-01 /coupons/validate` `{ code, cart_total }` | `200` → discount info | — | Show AppliedCoupon badge: "WELCOME10: ¥354 off" |
| **"Apply"** → invalid | Click | `API-09-01` → 400 | — | — | Inline error below input (specific message per error code) |
| **AppliedCoupon "✕" button** | Click | `DELETE API-03-07 /cart/coupon` | `200` → cart | — | Remove badge, recalculate totals |

### 1.2 Coupon Banner (Homepage / Category Pages)

| UI Element | Interaction | API Call | Frontend Side-Effect |
|---|---|---|---|
| **CouponBanner** | — (display) | — | Show active promotion text + code to copy |
| **"Copy Code" button** | Click | — (clipboard) | Copy code → toast "Copied!" |
| **Banner CTA link** | Click | — (navigate) | Navigate to promotion target URL |

### 1.3 Admin — Coupon Management (`/admin/coupons`)

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **Page load** | Auto | `GET API-09-02 /admin/coupons` | `200` → list | — | Render coupon table |
| **Status tab** (Active/Expired/All) | Click | `GET API-09-02` with `status=x` | `200` → filtered | — | Re-render table |
| **"+ Create Coupon" button** | Click | — | — | — | Open CreateCouponForm (modal/page) |
| **CreateForm "Save" button** | Click | `POST API-09-03 /admin/coupons` | `201` | `coupon.created` | Close form → toast "Coupon created" → refresh list |
| **Table row "Edit" button** | Click | — | — | — | Open EditCouponForm (pre-filled, code read-only) |
| **EditForm "Save" button** | Click | `PUT API-09-04 /admin/coupons/:id` | `200` | — | Close form → toast "Coupon updated" → refresh |
| **Table row "Deactivate" button** | Click | — | — | — | Open confirm dialog |
| **Deactivate confirm "Yes"** | Click | `DELETE API-09-05 /admin/coupons/:id` | `204` | — | Remove from active tab → toast "Coupon deactivated" |

---

## 2. Components

| Component | Description | API IDs | Used In |
|---|---|---|---|
| `CouponInput` | Input + "Apply" button + inline error display | API-09-01 | Cart page |
| `AppliedCoupon` | Badge: code + discount amount + "✕" remove | API-03-07 | Cart, Checkout |
| `CouponBanner` | Promotional banner with copy-code button | — | Homepage |
| `CouponTable` | Admin DataTable: code, type, value, uses, dates, status | API-09-02 | Admin |
| `CouponForm` | Admin form: code, type, value, limits, dates | API-09-03, 04 | Admin |

---

## 3. Error Handling

| API Error Code | HTTP | Trigger (Button) | Frontend Action |
|---|---|---|---|
| `COUPON_INVALID` | 400 | Apply button | Inline: "Invalid coupon code" |
| `COUPON_EXPIRED` | 400 | Apply button | Inline: "Coupon has expired" + strikethrough |
| `COUPON_NOT_STARTED` | 400 | Apply button | Inline: "This coupon is not yet active" |
| `COUPON_MAX_USES` | 400 | Apply button | Inline: "Coupon usage limit reached" |
| `COUPON_ALREADY_USED` | 400 | Apply button | Inline: "You have already used this coupon" |
| `COUPON_MIN_ORDER` | 400 | Apply button | Inline: "Minimum order ¥X required" |
| `COUPON_CODE_DUPLICATE` | 409 | Admin Create save | Inline: "Code already exists" |
