# Checkout Module — Frontend

> Module: `checkout`  
> Version: v2.1 — Aligned with design.md and API-01-01 format

---

> **Visual Design**: Step indicator, forms in [`design.md`](./design.md)  
> **API Contract**: [`03-api.md`](./03-api.md)

## 1. Pages

### 1.1 Checkout — `/[locale]/checkout`

| Item | Detail |
|---|---|
| Route | `/ja/checkout` |
| Auth | Authenticated only (redirect to `/login?returnUrl=/checkout` if guest) |
| API | `API-05-01` (shipping), `API-05-02` (place order) |
| Layout | Multi-step wizard (4 steps) + sticky summary sidebar |

---

## 2. Button / Interaction → API → Event Mapping

### Step 1 — Address Selection

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **Address radio card** | Click | — (local state) | — | — | Highlight selected address, enable "Next" |
| **"+ Add New Address" button** | Click | — | — | — | Expand inline AddressForm |
| **AddressForm "Save" button** | Click | `POST API-04-07 /users/me/addresses` | `201` → new address | — | Add to list, auto-select, collapse form |
| **"Next →" button** | Click | — (validation) | — | — | Validate address selected → advance to Step 2 |
| **"Next →"** (no address) | Click | — | — | — | Error: "Please select a shipping address" |

### Step 2 — Shipping Method

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **Step 2 on-enter** | Auto | `POST API-05-01 /checkout/shipping` `{ address_id }` | `200` → options | — | Show carrier radio cards with fee + delivery date |
| **Carrier radio card** | Click | — (local) | — | — | Highlight selected carrier, enable slot + "Next" |
| **Delivery slot dropdown** | Select | — (local) | — | — | Store selected slot in state |
| **"Next →" button** | Click | — (validation) | — | — | Validate carrier selected → advance to Step 3 |
| **"← Back" button** | Click | — | — | — | Return to Step 1 (state preserved) |

### Step 3 — Payment Method

| UI Element | Interaction | API Call | Success | Frontend Side-Effect |
|---|---|---|---|---|
| **PayPay radio card** | Click | — (local) | — | Show PayPay info text + logo |
| **Card radio card** | Click | — (local) | — | Show Stripe CardElement inline form |
| **Bank Transfer radio card** | Click | — (local) | — | Show bank info + "24h deadline" text |
| **Stripe CardElement** | Input | — (Stripe.js local) | — | Card validation via Stripe.js (real-time) |
| **"Next →" button** | Click | — (validation) | — | Validate payment method selected → advance to Step 4 |
| **"← Back" button** | Click | — | — | Return to Step 2 |

### Step 4 — Confirm & Place Order

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **"Edit" link** (address) | Click | — | — | — | Jump back to Step 1 |
| **"Edit" link** (shipping) | Click | — | — | — | Jump back to Step 2 |
| **"Edit" link** (payment) | Click | — | — | — | Jump back to Step 3 |
| **"Place Order" button** | Click | `POST API-05-02 /checkout/place-order` | `201` → order result | `order.created` | Button → spinner "Processing...", all inputs disabled |
| **Place Order → PayPay** | Auto | — (redirect) | `redirect_url` | — | Redirect to PayPay payment page |
| **Place Order → Stripe** | Auto | `stripe.confirmCardPayment(clientSecret)` | Stripe confirm | `payment.confirmed` | Redirect to `/checkout/success?orderId=x` |
| **Place Order → Bank** | Auto | — (redirect) | `order_id` | — | Redirect to success page with bank details |
| **Order note input** | Type | — (local) | — | — | Store note in checkout state |

### Success Page — `/[locale]/checkout/success?orderId=xxx`

| UI Element | Interaction | API Call | Frontend Side-Effect |
|---|---|---|---|
| **Page load** | Auto | `GET API-05-03 /checkout/order-result/:orderId` | Show order result |
| **"Continue Shopping" button** | Click | — (navigate) | Navigate to homepage |
| **"View Order" button** | Click | — (navigate) | Navigate to `/account/orders/:orderId` |
| **"Retry Payment" button** | Click (failed) | — (navigate) | Navigate back to checkout |

---

## 3. Components

| Component | Description | API IDs |
|---|---|---|
| `CheckoutWizard` | Step container + navigation + step validation | — |
| `StepIndicator` | Steps 1-4 horizontal bar (clickable for previous steps) | — |
| `AddressStep` | Address radio list + inline add form | API-04-06, 07 |
| `ShippingStep` | Carrier radio cards + slot dropdown | API-05-01 |
| `PaymentStep` | Payment method radio + Stripe Elements | — |
| `ConfirmStep` | Full review + edit links + "Place Order" | API-05-02 |
| `OrderSummary` | Sticky sidebar: items, subtotal, shipping, discount, total | — |
| `SuccessPage` | Order confirmation with animation + next steps | API-05-03 |

---

## 4. State Management

### Zustand Store: `useCheckoutStore`

```typescript
interface CheckoutState {
  step: 1 | 2 | 3 | 4;
  addressId: string | null;
  shippingMethod: 'yamato' | 'japanpost' | null;
  deliverySlot: string | null;
  shippingFee: number;
  estimatedDelivery: string | null;
  paymentMethod: 'paypay' | 'stripe' | 'bank_transfer' | null;
  couponCode: string | null;
  note: string;
  isProcessing: boolean;

  // Actions → API
  setStep: (step: number) => void;                            // local
  setAddress: (id: string) => void;                            // local
  setShipping: (method: string, slot?: string) => void;         // local
  setPayment: (method: string) => void;                        // local
  calculateShipping: (addressId: string) => Promise<ShippingOptions>; // API-05-01
  placeOrder: () => Promise<PlaceOrderResult>;                  // API-05-02
  reset: () => void;                                           // after success
}
```

---

## 5. Error Handling

| API Error Code | HTTP | Trigger (Step / Button) | Frontend Action |
|---|---|---|---|
| `CART_EMPTY` | 422 | Place Order (Step 4) | Redirect to empty cart page |
| `CART_ITEM_OUT_OF_STOCK` | 422 | Place Order (Step 4) | Alert listing OOS items + "Back to Cart" button |
| `NOT_FOUND` | 404 | Shipping calc (Step 2) | Toast: "Address not found" |
| `COUPON_INVALID` | 400 | Place Order (Step 4) | Alert: "Coupon is no longer valid" |
| `COUPON_EXPIRED` | 400 | Place Order (Step 4) | Alert: "Coupon has expired" |
| `ORDER_DUPLICATE` | 409 | Place Order (Step 4) | Alert: "Order already being processed" |
| Stripe card declined | — | Place Order (Step 4) | Inline error below card: "Card was declined" |
| Stripe 3DS fail | — | Stripe confirm | Modal: "Authentication failed. Try another card." |
| Network error | — | Any step | Toast + retry button |
