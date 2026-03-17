# Payment Module — Test Cases
> Module: `payment` | Version: v1.0
---
| TC-ID | Scenario | Expected |
|---|---|---|
| PAY-TC-001 | PayPay payment success → webhook | Payment confirmed, order updated |
| PAY-TC-002 | Stripe card 4242... success → webhook | Payment confirmed |
| PAY-TC-003 | Bank transfer → admin confirms | Payment confirmed, order processing |
| PAY-TC-004 | Stripe decline (4000...9995) | 422 PAY_CARD_DECLINED, order pending |
| PAY-TC-005 | PayPay timeout 10 min | Payment timeout, inventory released |
| PAY-TC-006 | Bank transfer unpaid 72h → auto cancel | Order cancelled, stock restored |
| PAY-TC-007 | Refund via PayPay | Instant refund, payment status updated |
| PAY-TC-008 | Refund via Stripe | Refund initiated, 5-10 days |
| PAY-TC-009 | Webhook with invalid signature | 400, request rejected |
| PAY-TC-010 | Duplicate webhook (idempotency) | No double processing |
