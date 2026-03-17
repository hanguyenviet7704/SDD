# Payment Module — Frontend

> Module: `payment`  
> Version: v2.1 — Aligned with design.md and API-01-01 format

---

> **Visual Design**: [`design.md`](./design.md) | **API Contract**: [`03-api.md`](./03-api.md)

## 1. Button / Interaction → API → Event Mapping

### 1.1 Payment Method Selection (Checkout Step 3)

| UI Element | Interaction | API Call | Frontend Side-Effect |
|---|---|---|---|
| **PayPay radio card** | Click | — (local) | Show PayPay logo + info text. Hide Stripe form. |
| **Card (Stripe) radio card** | Click | — (local) | Show Stripe CardElement. Validate card in real-time. |
| **Bank Transfer radio card** | Click | — (local) | Show bank info text: "Transfer within 24h" |

### 1.2 Stripe Card Form

| UI Element | Interaction | API Call | Frontend Side-Effect |
|---|---|---|---|
| **CardElement input** | Type | — (Stripe.js validation) | Real-time validation: card number, expiry, CVC |
| **CardElement invalid** | — | — | Red border + inline error: "Your card number is incomplete" |
| **Confirm payment** (auto on Place Order) | Auto | `stripe.confirmCardPayment(clientSecret)` | Loading overlay → success/fail redirect |
| **3D Secure modal** | Auto (Stripe) | — (Stripe handles) | Stripe modal appears for 3DS |
| **3D Secure success** | Auto | — | Redirect to `/checkout/success` |
| **3D Secure failure** | Auto | — | Error: "Authentication failed. Try another card." |

### 1.3 PayPay Flow

| UI Element | Interaction | API Call | Frontend Side-Effect |
|---|---|---|---|
| **Place Order (PayPay selected)** | Click | `POST API-05-02` → `redirect_url` | Redirect to `redirect_url` (PayPay payment page) |
| **PayPay callback** (return) | Auto | `GET API-05-03` | Show order result on success page |
| **PayPay cancel** (return) | Auto | — | Alert: "Payment cancelled" + retry option |
| **PayPay timeout** (10 min) | Auto | — | Alert: "Payment timed out" + retry |

### 1.4 Bank Transfer Flow

| UI Element | Interaction | API Call | Frontend Side-Effect |
|---|---|---|---|
| **Place Order (Bank selected)** | Click | `POST API-05-02` → order_id | Redirect to success page with bank details |
| **Bank name "Copy" button** | Click | — (clipboard) | Copy bank name → toast "Copied" |
| **Account "Copy" button** | Click | — (clipboard) | Copy account number → toast "Copied" |
| **Reference "Copy" button** | Click | — (clipboard) | Copy reference number → toast "Copied" |

### 1.5 Refund Status (Order Detail)

| UI Element | Interaction | API Call | Frontend Side-Effect |
|---|---|---|---|
| **Refund progress bar** | — (display) | From `API-06-02` order detail | Show: "Refund ¥X of ¥Y processed" |
| **Refund status text** | — (display) | — | "Pending" / "Partial" / "Completed" |

---

## 2. Components

| Component | Description | API IDs | Used In |
|---|---|---|---|
| `PaymentMethodSelector` | Radio cards: PayPay logo, Stripe card icon, Bank icon | — | Checkout Step 3 |
| `StripeCardForm` | Stripe Elements: CardElement (PCI-compliant, styled) | — | Checkout Step 3 |
| `PayPayRedirect` | QR code display + countdown + deeplink button | — | PayPay flow |
| `BankTransferInfo` | Bank details card with copy buttons + deadline countdown | — | Success page |
| `PaymentStatus` | Icon + message: ✅ Confirmed / 🕐 Pending / ❌ Failed | API-05-03 | Success page |
| `RefundStatus` | Progress bar + amount display | API-06-02 | Order Detail |

## 3. Stripe Integration

```typescript
// Setup
import { loadStripe } from '@stripe/stripe-js';
import { Elements, CardElement, useStripe, useElements } from '@stripe/react-stripe-js';

const stripePromise = loadStripe(process.env.NEXT_PUBLIC_STRIPE_KEY!);

// CardElement styling (match NihonMart design)
const cardStyle = {
  base: {
    fontSize: '16px',
    fontFamily: '"Inter", sans-serif',
    color: '#1A1A2E',
    '::placeholder': { color: '#B0B0B0' },
  },
  invalid: { color: '#E53E3E' },
};

// Payment confirmation (called after Place Order API returns client_secret)
const handleStripePayment = async (clientSecret: string) => {
  const { error, paymentIntent } = await stripe!.confirmCardPayment(clientSecret, {
    payment_method: { card: elements!.getElement(CardElement)! },
  });
  if (error) {
    // Show error to user
  } else if (paymentIntent?.status === 'succeeded') {
    // Redirect to success page
  }
};
```

## 4. Error Handling

| Scenario | Trigger | Frontend Action |
|---|---|---|
| Stripe card declined | `stripe.confirmCardPayment` error | Inline error: "Your card was declined" |
| Stripe 3DS failed | 3DS modal completion | Modal: "Authentication failed. Try another card." |
| Stripe invalid card | CardElement onChange error | Real-time inline error below card field |
| PayPay timeout | Return from PayPay with timeout | Alert: "Payment timed out" + "Retry" button |
| PayPay cancelled | Return from PayPay with cancel | Alert: "Payment cancelled" + "Retry" button |
| Bank transfer expired | 24h+ no payment | Order auto-cancelled, email notification |
| Network error | Any payment action | Toast + retry button |
