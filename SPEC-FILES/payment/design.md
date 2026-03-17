# Payment Module — Design Specification

> Module: `payment`  
> Version: v2.0 — Detailed Screen-by-Screen

---

## Screen 1: PayPay Payment Page

**Route:** `/[locale]/checkout/pay/paypay`  
**Auth:** Required  
**Trigger:** Redirect after placing order with PayPay selected

### 1.1 Wireframe — Desktop (QR Code)

```
┌────────────────────────────────────────────────────┐
│  NihonMart (simplified header)                     │
├────────────────────────────────────────────────────┤
│                                                    │
│              ┌──────────────────────┐              │
│              │                      │              │
│              │  [PayPay Logo]       │              │
│              │                      │              │
│              │  Pay with PayPay     │  ← text-xl   │
│              │                      │              │
│              │  ┌──────────────┐    │              │
│              │  │              │    │              │
│              │  │   QR CODE    │    │  ← 200x200px │
│              │  │   IMAGE      │    │              │
│              │  │              │    │              │
│              │  └──────────────┘    │              │
│              │                      │              │
│              │  Scan with PayPay    │  ← text-sm   │
│              │  app to pay          │              │
│              │                      │              │
│              │  Amount: ¥3,416      │  ← text-2xl  │
│              │                      │              │
│              │  ⏱ Expires in: 09:45 │  ← countdown │
│              │                      │              │
│              │  Waiting for         │              │
│              │  payment...  ⟳       │  ← spinner   │
│              │                      │              │
│              │  ──────── or ─────── │              │
│              │                      │              │
│              │  ┌──────────────┐    │              │
│              │  │ Open PayPay  │    │  ← only on   │
│              │  │     App      │    │    mobile     │
│              │  └──────────────┘    │              │
│              │                      │              │
│              │  [Cancel Payment]    │  ← link      │
│              └──────────────────────┘              │
│                                                    │
└────────────────────────────────────────────────────┘
```

### 1.2 Element Specs

| Element | Spec |
|---|---|
| Card | `max-width: 440px`, centered, `padding: 40px`, `border-radius: 12px`, `shadow-lg` |
| PayPay logo | `height: 32px` |
| QR Code | `200x200px`, `border: 8px solid white`, `shadow-sm` |
| Amount | `font-size: 28px`, `font-weight: 700`, `color: --color-text-primary` |
| Countdown | `font-size: 18px`, `color: --color-accent`, updates every second |
| | < 2 min: color changes to `--color-error`, pulse animation |
| Spinner | `24px`, `color: --color-accent`, rotate infinite |
| "Open App" button | Primary style, `height: 48px`, only on mobile (deep link `paypay://`) |
| Cancel link | `14px`, `color: --color-text-secondary`, hover: `--color-error` |

### 1.3 Payment States

| State | Visual |
|---|---|
| **Waiting** | QR visible, spinner "Waiting for payment...", periodic poll |
| **Expired** | QR grayed out, "Payment expired. Please try again." + "Return to checkout" button |
| **Success** | Redirect to order success page (auto-detect via polling) |
| **Failed** | Error message: "Payment failed. Please try again." + "Return to checkout" |
| **Cancelled** | Redirect back to checkout step 3 (payment method) |

---

## Screen 2: Credit Card Input (Stripe Elements)

**Location:** Embedded in checkout step 3 (see `checkout/design.md`)

### 2.1 Wireframe

```
┌───────────────────────────────────────────┐
│  ○ Credit / Debit Card                    │
│  [VISA] [MC] [JCB] [AMEX]               │
│                                           │
│  ┌─────────────────────────────────────┐  │
│  │ 💳 Card number                      │  │  ← Stripe CardNumber
│  └─────────────────────────────────────┘  │
│                                           │
│  ┌────────────┐ ┌──────────┐ ┌────────┐  │
│  │ MM / YY    │ │ CVC      │ │ ZIP    │  │  ← Stripe Expiry/CVC
│  └────────────┘ └──────────┘ └────────┘  │
│                                           │
│  ✗ Your card was declined                │  ← error (hidden)
│                                           │
│  ☐ Save this card for future purchases   │
│                                           │
│  🔒 Secured by Stripe                    │  ← trust badge
└───────────────────────────────────────────┘
```

### 2.2 Stripe Element Styling

| Element | Spec |
|---|---|
| Base height | `48px` |
| Font | `16px`, `color: --color-text-primary` |
| Border | `1px solid --color-border` |
| Border radius | `8px` |
| Focus | `border: 2px solid --color-accent`, `shadow: 0 0 0 3px rgba(192,57,43,0.1)` |
| Error | `border: 1px solid --color-error` |
| Placeholder | `color: #9CA3AF` |
| Icon (card brand) | Auto-detected, `20px`, appears in input left |
| Mobile | Stack vertically: card → expiry + CVC side by side |

### 2.3 Trust Indicators

| Element | Spec |
|---|---|
| Lock icon | `16px`, `color: --color-text-secondary` |
| "Secured by Stripe" | `12px`, Stripe logo inline |
| Card brand icons | `24px` height, grayscale → color when brand detected |

---

## Screen 3: Bank Transfer Instructions

**Route:** `/[locale]/checkout/success?orderId=xxx&method=bank`  
**Auth:** Required  
**Shows:** After placing order with bank transfer

### 3.1 Wireframe

```
┌────────────────────────────────────────────────────┐
│                                                    │
│  ┌────────────────────────────────────────────┐    │
│  │                                            │    │
│  │  ⏱ (clock icon, 48px)                     │    │
│  │                                            │    │
│  │  Please complete your payment              │    │  ← text-xl
│  │  within 72 hours                           │    │
│  │                                            │    │
│  │  Deadline: Mar 20, 2025 14:30              │    │  ← bold
│  │  Order will be cancelled if unpaid.        │    │  ← secondary
│  │                                            │    │
│  └────────────────────────────────────────────┘    │
│                                                    │
│  ┌────────────────────────────────────────────┐    │
│  │  Bank Transfer Details                     │    │
│  │                                            │    │
│  │  Bank:        Mizuho Bank                  │    │
│  │  Branch:      Shibuya (Code: 210)          │    │
│  │  Account:     1234567 (Savings)            │    │
│  │  Name:        Nihon Digital Co., Ltd.      │    │
│  │                                            │    │
│  │  Transfer Amount:  ¥3,416                  │    │  ← large, bold
│  │  Reference:        ORD-20250317-001        │    │  ← monospace
│  │                                            │    │
│  │  ⚠ Use the order number as your           │    │
│  │  transfer memo/reference                    │    │
│  │                                            │    │
│  │  ┌──────────────────────────────────┐      │    │
│  │  │  📋 Copy Bank Details            │      │    │
│  │  └──────────────────────────────────┘      │    │
│  │                                            │    │
│  └────────────────────────────────────────────┘    │
│                                                    │
│  Also sent to your email: t***@example.com         │
│                                                    │
│  [View Order]        [Continue Shopping]            │
│                                                    │
└────────────────────────────────────────────────────┘
```

| Element | Spec |
|---|---|
| Info card | `bg: --color-bg-warm`, `padding: 24px`, `border-radius: 12px` |
| Bank details | Table layout, label `14px secondary`, value `14px font-weight: 500` |
| Amount | `font-size: 24px`, `font-weight: 700`, `color: --color-accent` |
| Reference | `font-family: monospace`, `font-size: 16px` |
| Warning | `14px`, `color: --color-warning`, with ⚠ icon |
| Copy button | Secondary style, `height: 44px`, click → "Copied!" tooltip (2s) |
| Deadline | `font-weight: 600`, `color: --color-error` after < 24h remaining |

---

## Screen 4: Payment Status Page

**Route:** `/[locale]/checkout/payment-status?orderId=xxx`  
**Auth:** Required  
**Shows:** During async payment processing or on return from external gateway

### 4.1 Processing State

```
┌────────────────────────────────────┐
│                                    │
│         ⟳ (spinner, 48px)          │
│                                    │
│    Processing your payment...      │  ← text-xl
│                                    │
│    Please don't close this page.   │  ← text-sm, secondary
│    This usually takes a few        │
│    seconds.                        │
│                                    │
└────────────────────────────────────┘
```

### 4.2 Success State

```
┌────────────────────────────────────┐
│                                    │
│         ✓ (green, 80px)            │  ← animated draw-in
│                                    │
│    Payment Successful!             │  ← text-2xl
│    ¥3,416 paid via PayPay          │
│                                    │
│    → Redirecting to order...       │  ← auto-redirect 3s
│                                    │
└────────────────────────────────────┘
```

### 4.3 Failure State

```
┌────────────────────────────────────┐
│                                    │
│         ✗ (red, 80px)              │
│                                    │
│    Payment Failed                  │  ← text-2xl
│                                    │
│    Your card was declined.         │  ← text-sm, secondary
│    Please try a different          │
│    payment method.                 │
│                                    │
│    Error: insufficient_funds       │  ← text-xs, monospace
│                                    │
│    ┌──────────────────────────┐    │
│    │   Try Again              │    │  ← Primary button
│    └──────────────────────────┘    │    → checkout step 3
│                                    │
│    [Contact Support]              │  ← link
│                                    │
└────────────────────────────────────┘
```

### 4.4 State Specs

| State | Icon | Color | Auto-action |
|---|---|---|---|
| Processing | Spinner rotate | `--color-accent` | Poll every 2s |
| Success | ✓ checkmark | `--color-success` | Redirect to order in 3s |
| Failed | ✗ cross | `--color-error` | Stay, show "Try Again" |
| Timeout | ⏱ clock | `--color-warning` | Show "Check order status" link |

---

## Global: Payment Accessibility

| Item | Requirement |
|---|---|
| QR Code | `alt="PayPay payment QR code"` |
| Countdown | `aria-live="polite"`, announce every minute |
| Stripe Elements | Handled by Stripe (built-in accessibility) |
| Copy button | `aria-label="Copy bank transfer details"`, announce "Copied" |
| Status icons | `role="status"`, `aria-label` for each state |

## Global: Payment Animations

| Interaction | Animation | Duration |
|---|---|---|
| QR page load | Fade in, QR scales from 0.8→1 | 300ms |
| Countdown < 2 min | Red pulse on countdown text | 1s loop |
| Payment success | Checkmark circle draws in + confetti | 800ms |
| Payment fail | Cross icon shake + red pulse | 300ms |
| Copy button click | Icon → checkmark, tooltip "Copied!" | 200ms + 2s display |
| Status polling | Subtle spinner next to "Waiting..." text | 1s loop |
