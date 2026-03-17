# Checkout Module — Design Specification

> Module: `checkout`  
> Version: v2.0 — Detailed Screen-by-Screen

---

## Layout: Step Indicator (shared across all steps)

```
┌──────────────────────────────────────────────────────────────┐
│  NihonMart (logo only, simplified header)                    │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  ●──────────────○──────────────○──────────────○              │
│  1. Address     2. Shipping    3. Payment     4. Review      │
│  (active)       (upcoming)     (upcoming)     (upcoming)     │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

| Element | Spec |
|---|---|
| Step dot (completed) | `20px` circle, `bg: --color-success`, white checkmark |
| Step dot (active) | `20px` circle, `bg: --color-accent`, white number |
| Step dot (upcoming) | `20px` circle, `bg: --color-border`, gray number |
| Connector | `2px` line, completed: `--color-success`, upcoming: `--color-border` |
| Label | `14px`, active: `font-weight: 600, --color-accent`, completed: `--color-text-primary`, upcoming: `--color-text-secondary` |
| Mobile | Labels hidden, dots only (smaller `16px`) |

---

## Screen 1: Shipping Address

**Route:** `/[locale]/checkout` (step 1)  
**Auth:** Required

### 1.1 Wireframe

```
┌─────────────────────────────────────────┐  ┌──────────────────┐
│  Shipping Address                       │  │  Order Summary   │
│                                         │  │                  │
│  ┌───────────────────────────────────┐  │  │  ┌──┐ Pocky x2   │
│  │ ● Default Address                 │  │  │  │img│ ¥1,280     │
│  │   ┌─────────────────────────┐     │  │  │  └──┘            │
│  │   │ Tanaka Hiroshi          │     │  │  │  ┌──┐ Kit Kat x1 │
│  │   │ +81-90-1234-5678       │     │  │  │  │img│ ¥980       │
│  │   │ 150-0043               │     │  │  │                  │
│  │   │ Tokyo, Shibuya-ku      │     │  │  │  ──────────────  │
│  │   │ Dogenzaka 1-2-3        │     │  │  │  Subtotal        │
│  │   │ NH Bldg 5F             │     │  │  │  ¥3,240          │
│  │   └─────────────────────────┘     │  │  │  Discount        │
│  └───────────────────────────────────┘  │  │  -¥324           │
│                                         │  │  Shipping        │
│  ┌───────────────────────────────────┐  │  │  TBD             │
│  │ ○ Other Address                   │  │  │  ──────────────  │
│  │   Yamamoto Keiko                  │  │  │  Estimated       │
│  │   106-0032 Tokyo, Minato-ku...    │  │  │  ¥2,916          │
│  └───────────────────────────────────┘  │  │                  │
│                                         │  │  ┌────────────┐  │
│  ┌───────────────────────────────────┐  │  │  │  (disabled) │  │
│  │ ○ + Add new address               │  │  │  │            │  │
│  │   (expands inline form)            │  │  │  └────────────┘  │
│  └───────────────────────────────────┘  │  └──────────────────┘
│                                         │
│  ┌──────────────────────────────────┐   │
│  │  Delivery Notes (optional)       │   │
│  │  ┌──────────────────────────┐    │   │
│  │  │ Leave at door, ring bell │    │   │
│  │  └──────────────────────────┘    │   │
│  └──────────────────────────────────┘   │
│                                         │
│  [← Back to Cart]          [Next →]     │
└─────────────────────────────────────────┘
```

### 1.2 Address Card Specs

| Element | Spec |
|---|---|
| Card | `padding: 16px 20px`, `border: 2px solid --color-border`, `border-radius: 8px` |
| Selected card | `border: 2px solid --color-accent`, `bg: rgba(192,57,43,0.02)` |
| Radio | `20px`, `--color-accent` when selected |
| Name | `16px`, `font-weight: 600` |
| Phone | `14px`, `color: --color-text-secondary` |
| Address lines | `14px`, `color: --color-text-primary` |
| "DEFAULT" badge | `bg: --color-accent`, `color: white`, `padding: 2px 8px`, `border-radius: 4px`, `font-size: 11px` |

### 1.3 New Address Inline Form (expanded)

```
┌───────────────────────────────────────────┐
│ ● + New Address                           │
│                                           │
│  Full Name *           Phone *            │
│  ┌───────────────┐    ┌───────────────┐   │
│  │               │    │ +81-          │   │
│  └───────────────┘    └───────────────┘   │
│                                           │
│  Postal Code *         Country *          │
│  ┌───────────────┐    ┌───────────────┐   │
│  │ 150-0043      │    │ Japan       ▾ │   │
│  └───────────────┘    └───────────────┘   │
│  → Auto-fill city/prefecture from code    │
│                                           │
│  Prefecture *          City *             │
│  ┌───────────────┐    ┌───────────────┐   │
│  │ Tokyo         │    │ Shibuya-ku   │   │
│  └───────────────┘    └───────────────┘   │
│                                           │
│  Address Line *                           │
│  ┌─────────────────────────────────────┐  │
│  │ Dogenzaka 1-2-3 NH Building 5F     │  │
│  └─────────────────────────────────────┘  │
│                                           │
│  ☐ Save this address for future orders    │
│                                           │
└───────────────────────────────────────────┘
```

| Field | Type | Validation | Error |
|---|---|---|---|
| Full Name | text | Required, 2-100 chars | "Name is required" |
| Phone | tel | Required, valid format | "Invalid phone number" |
| Postal Code | text | Required, auto-lookup | "Invalid postal code" |
| Country | select | Required, default: Japan | — |
| Prefecture | text | Required (auto-filled from zip) | "Prefecture is required" |
| City | text | Required (auto-filled from zip) | "City is required" |
| Address Line | text | Required | "Address is required" |

---

## Screen 2: Shipping Method

**Route:** `/[locale]/checkout` (step 2)

### 2.1 Wireframe

```
┌─────────────────────────────────────────┐
│  Shipping Method                        │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │ ● Yamato Standard          ¥500  │  │
│  │   Est. delivery: Mar 20-22       │  │
│  │   Tracking available              │  │
│  └───────────────────────────────────┘  │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │ ○ Yamato Express           ¥980  │  │
│  │   Est. delivery: Mar 19          │  │
│  │   Next-day delivery               │  │
│  └───────────────────────────────────┘  │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │ ○ Japan Post               ¥350  │  │
│  │   Est. delivery: Mar 22-25       │  │
│  │   No tracking                     │  │
│  └───────────────────────────────────┘  │
│                                         │
│  Delivery Time Preference (optional)    │
│  ┌─────────────────────────────────┐    │
│  │ ○ Morning (9:00-12:00)         │    │
│  │ ● Afternoon (12:00-17:00)      │    │
│  │ ○ Evening (17:00-21:00)        │    │
│  │ ○ No preference                │    │
│  └─────────────────────────────────┘    │
│                                         │
│  [← Back]                     [Next →]  │
└─────────────────────────────────────────┘
```

| Element | Spec |
|---|---|
| Shipping option card | same styling as address card, radio selection |
| Provider logo | `24px` height, inline with name |
| Price | `16px`, `font-weight: 600`, right-aligned |
| Est. delivery | `14px`, `color: --color-text-secondary` |
| Time slot | Radio group, `padding: 12px`, `gap: 8px` |

---

## Screen 3: Payment Method

**Route:** `/[locale]/checkout` (step 3)

### 3.1 Wireframe

```
┌─────────────────────────────────────────┐
│  Payment Method                         │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │ ● PayPay                [PayPay] │  │
│  │   Pay via PayPay app or QR code  │  │
│  └───────────────────────────────────┘  │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │ ○ Credit / Debit Card            │  │
│  │   [VISA] [MC] [JCB] [AMEX]      │  │
│  │                                   │  │
│  │   ┌─────────────────────────────┐ │  │
│  │   │ Card number                 │ │  │  ← Stripe Element
│  │   └─────────────────────────────┘ │  │
│  │   ┌──────────┐ ┌──────┐ ┌──────┐ │  │
│  │   │ MM / YY  │ │ CVC  │ │ ZIP  │ │  │
│  │   └──────────┘ └──────┘ └──────┘ │  │
│  │                                   │  │
│  │   ☐ Save card for future orders  │  │
│  └───────────────────────────────────┘  │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │ ○ Bank Transfer                   │  │
│  │   Payment within 72 hours.        │  │
│  │   Order held until payment.       │  │
│  └───────────────────────────────────┘  │
│                                         │
│  🔒 Your payment info is encrypted     │
│  and secure.                            │
│                                         │
│  [← Back]                     [Next →]  │
└─────────────────────────────────────────┘
```

| Element | Spec |
|---|---|
| Payment card UI | Collapsible: expanded when selected, collapsed when not |
| Card brand icons | `24px` height, grayscale when unselected, color when selected |
| Stripe Elements | Iframe, styled to match: `height: 48px`, `border: 1px solid --color-border`, `border-radius: 8px` |
| Security note | `14px`, `color: --color-text-secondary`, lock icon `16px` |
| Save card checkbox | `font-size: 14px` |

---

## Screen 4: Review & Confirm

**Route:** `/[locale]/checkout` (step 4)

### 4.1 Wireframe

```
┌─────────────────────────────────────────┐  ┌──────────────────┐
│  Review & Confirm                       │  │  Order Summary   │
│                                         │  │                  │
│  Shipping Address            [Edit]     │  │  Items (3)       │
│  ┌───────────────────────────────────┐  │  │  Pocky x2  ¥1280 │
│  │ Tanaka Hiroshi                    │  │  │  Kit Kat x1 ¥980 │
│  │ +81-90-1234-5678                  │  │  │                  │
│  │ 150-0043 Tokyo, Shibuya-ku       │  │  │  ──────────────  │
│  │ Dogenzaka 1-2-3 NH Bldg 5F      │  │  │  Subtotal  ¥3240 │
│  └───────────────────────────────────┘  │  │  Shipping   ¥500 │
│                                         │  │  Coupon     -¥324 │
│  Shipping Method             [Edit]     │  │  Tax          ¥0 │
│  ┌───────────────────────────────────┐  │  │  ──────────────  │
│  │ Yamato Standard — ¥500           │  │  │                  │
│  │ Est. delivery: Mar 20-22         │  │  │  TOTAL           │
│  │ Time: Afternoon (12:00-17:00)    │  │  │  ¥3,416          │
│  └───────────────────────────────────┘  │  │  (tax included)  │
│                                         │  │                  │
│  Payment Method              [Edit]     │  │  ┌────────────┐  │
│  ┌───────────────────────────────────┐  │  │  │Place Order │  │
│  │ PayPay                           │  │  │  │   (52px)   │  │
│  └───────────────────────────────────┘  │  │  └────────────┘  │
│                                         │  │                  │
│  Items                       [Edit]     │  │  By placing this │
│  ┌───────────────────────────────────┐  │  │  order you agree │
│  │ ┌──┐ Pocky Choco 6-Pack    ¥1280 │  │  │  to our Terms.  │
│  │ │32│ x2                          │  │  └──────────────────┘
│  │ └──┘                              │  │
│  │ ┌──┐ Matcha Kit Kat        ¥980  │  │
│  │ │32│ x1                          │  │
│  │ └──┘                              │  │
│  └───────────────────────────────────┘  │
│                                         │
│  Delivery Notes                         │
│  "Leave at door, ring bell"             │
│                                         │
│  [← Back]                              │
└─────────────────────────────────────────┘
```

### 4.2 Place Order Button States

| State | Visual |
|---|---|
| Default | `height: 52px`, `font-size: 18px`, primary accent |
| Hover | `--color-accent-hover` |
| Processing | Spinner + "Processing...", disabled, all "Edit" links disabled |
| Payment redirect | "Redirecting to PayPay..." |
| Double-click prevention | Disabled immediately after first click |

---

## Screen 5: Order Success Page

**Route:** `/[locale]/checkout/success?orderId=xxx`  
**Auth:** Required

### 5.1 Wireframe

```
┌────────────────────────────────────────────────────┐
│  Header                                            │
├────────────────────────────────────────────────────┤
│                                                    │
│              ┌─────────────┐                       │
│              │  ✓ (green)  │                       │  ← 80px, animated
│              │  checkmark  │                       │     circle draw-in
│              └─────────────┘                       │
│                                                    │
│         Order Placed Successfully!                 │  ← text-2xl, bold
│                                                    │
│    Thank you for your order.                       │  ← text-base, secondary
│    We'll send you a confirmation email.            │
│                                                    │
│    Order #: ORD-20250317-001                       │  ← monospace, copiable
│    Estimated delivery: Mar 20-22                   │
│                                                    │
│    ┌──────────────────┐  ┌──────────────────┐      │
│    │  View Order      │  │ Continue Shopping │      │
│    │  (secondary)     │  │ (primary)        │      │
│    └──────────────────┘  └──────────────────┘      │
│                                                    │
│  ── You May Also Like ──                          │
│  (product recommendations grid)                    │
│                                                    │
└────────────────────────────────────────────────────┘
```

| Element | Spec |
|---|---|
| Checkmark | `80px` circle, `bg: --color-success`, animated: circle draws in + check strokes in |
| Confetti | Optional micro-animation: colored particles burst, 2s |
| Order number | `font-family: monospace`, `font-size: 16px`, click to copy |
| Buttons | `height: 48px`, side by side, `gap: 12px` |

### 5.2 Payment-Specific Variations

| Method | Behavior |
|---|---|
| PayPay | After PayPay redirect back → show success page |
| Credit Card | Immediate → success page |
| Bank Transfer | Success page with bank transfer info (see `payment/design.md`) |

---

## Global: Checkout Responsive

| Breakpoint | Layout |
|---|---|
| Desktop (>1024px) | 2-col: Steps left + Summary right (sticky) |
| Tablet (768-1024px) | 1-col, summary as collapsible accordion at top |
| Mobile (<768px) | 1-col, sticky bottom bar: total + Next/Place Order |

## Global: Checkout Animations

| Interaction | Animation | Duration |
|---|---|---|
| Step transition | Slide left/right (content area only) | 300ms ease |
| Address select | Border color transition | 200ms |
| Step indicator | Dot fill + connector extend | 300ms |
| Place Order | Button → spinner | 200ms |
| Payment success | Confetti burst + checkmark draw-in | 1s |
| Payment fail | Red pulse + shake, error slide in | 300ms |
| "Edit" click | Scroll to that step with slide transition | 300ms |
