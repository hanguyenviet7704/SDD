# Payment Module — Backend

> Module: `payment`  
> Version: v2.0 — API-01-01 Format

---

## 1. Service Layer

| Method | API ID | Description |
|---|---|---|
| `CreatePayPay` | Internal | Create PayPay QR payment |
| `CreateStripe` | Internal | Create Stripe PaymentIntent |
| `CreateBankTransfer` | Internal | Generate bank reference |
| `HandlePayPayWebhook` | API-07-01 | Process PayPay callback |
| `HandleStripeWebhook` | API-07-02 | Process Stripe callback |
| `ConfirmBankTransfer` | API-07-03 | Admin confirms bank receipt |
| `Refund` | API-07-04 | Initiate refund via provider |

---

## 2. SQL Queries

```sql
-- sqlFindPaymentByOrder
SELECT id, order_id, method, amount, currency, status, provider_reference,
       refund_amount, created_at, confirmed_at
FROM payments WHERE order_id = $1

-- sqlFindPaymentByProviderRef
SELECT id, order_id, method, amount, status
FROM payments WHERE provider_reference = $1

-- sqlUpdatePaymentConfirmed
UPDATE payments SET status = 'confirmed', confirmed_at = NOW(), updated_at = NOW()
WHERE id = $1

-- sqlUpdatePaymentFailed
UPDATE payments SET status = 'failed', failure_reason = $2, updated_at = NOW()
WHERE id = $1

-- sqlUpdateRefund
UPDATE payments SET refund_amount = refund_amount + $2, refund_status = $3, updated_at = NOW()
WHERE id = $1
```

---

## 3. Webhook Security

| Provider | Verification |
|---|---|
| PayPay | HMAC-SHA256 of request body with webhook secret → compare with `X-PayPay-Signature` header |
| Stripe | `stripe.webhooks.constructEvent(body, sig, webhookSecret)` |

---

## 4. Idempotency

| Provider | Key | Purpose |
|---|---|---|
| PayPay | `merchantPaymentId = orderId` | Prevents duplicate create |
| Stripe | `idempotency_key = orderId` | Prevents duplicate charge |
| Webhook | Check `payments.status` before update | Skip if already confirmed/failed |

---

## 5. Event Emission

| Event | Trigger | Payload | Listeners |
|---|---|---|---|
| `payment.confirmed` | API-07-01, 02, 03 | `{ orderId, paymentId, method }` | Confirm order, email receipt |
| `payment.failed` | API-07-01, 02 | `{ orderId, reason }` | Release inventory, notify user |
| `payment.refunded` | API-07-04 | `{ orderId, amount, reason }` | Email, restore stock |

---

## 6. i18n Keys

| Key | en | ja |
|---|---|---|
| `i18n.PaymentConfirmed` | Payment confirmed. | お支払いが確認されました。 |
| `i18n.PaymentFailed` | Payment failed. | 決済に失敗しました。 |
| `i18n.RefundProcessed` | Refund processed successfully. | 返金が完了しました。 |
| `i18n.RefundExceeds` | Refund amount exceeds payment. | 返金額が支払額を超えています。 |
