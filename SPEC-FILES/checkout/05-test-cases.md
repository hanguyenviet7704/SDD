# Checkout Module — Test Cases

> Module: `checkout` | Version: v1.0

---

| TC-ID | Scenario | Expected |
|---|---|---|
| CK-TC-001 | Full checkout: address → shipping → PayPay → confirm → success | Order created, email sent |
| CK-TC-002 | Full checkout with Stripe card 4242... | Payment success, order confirmed |
| CK-TC-003 | Full checkout with bank transfer | Order pending_payment, instructions emailed |
| CK-TC-004 | Calculate shipping for different addresses | Fee/delivery updates realtime |
| CK-TC-010 | Cart item out of stock during checkout | 422, blocked with error message |
| CK-TC-011 | Payment fails (Stripe decline card 4000...9995) | Error shown, cart preserved, retry allowed |
| CK-TC-012 | Payment timeout (10min) | Inventory hold released, can retry |
| CK-TC-013 | Double-click "Place Order" | Only 1 order created (idempotency) |
| CK-TC-014 | Empty cart → try checkout | 422, CART_EMPTY |

### UAT
| TC-ID | E2E | Expected |
|---|---|---|
| CK-UAT-001 | Full checkout with PayPay sandbox → receive email → view order | Complete flow |
| CK-UAT-002 | Checkout → payment fail → retry → success | Retry flow works |
