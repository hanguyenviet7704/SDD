# Checkout Module — Backend

> Module: `checkout`  
> Version: v2.0 — API-01-01 Format

---

## 1. Service Layer

| Method | API ID | Description |
|---|---|---|
| `CalculateShipping` | API-05-01 | Shipping fee + delivery estimate |
| `PlaceOrder` | API-05-02 | Create order + initiate payment |
| `GetOrderResult` | API-05-03 | Payment status after redirect |
| `HandlePaymentCallback` | Internal | Webhook: payment confirmed/failed |

---

## 2. SQL Queries

```sql
-- sqlCreateOrder
INSERT INTO orders
  (id, user_id, address_snapshot, shipping_method, delivery_slot,
   shipping_fee, payment_method, coupon_code, coupon_discount,
   subtotal, total, currency, note, status, created_at, updated_at)
VALUES ($1..$n)
RETURNING id

-- sqlCreateOrderItems
INSERT INTO order_items
  (id, order_id, product_id, product_snapshot, quantity, unit_price, line_total)
VALUES ($1..$n)

-- sqlCreatePayment
INSERT INTO payments
  (id, order_id, method, amount, currency, status, provider_reference, created_at)
VALUES ($1..$n)

-- sqlGetOrderResult
SELECT o.id, o.status, o.total, o.currency, o.estimated_delivery,
       p.status AS payment_status
FROM orders o
JOIN payments p ON p.order_id = o.id
WHERE o.id = $1 AND o.user_id = $2

-- sqlUpdateOrderStatus
UPDATE orders SET status = $2, updated_at = NOW() WHERE id = $1

-- sqlUpdatePaymentStatus
UPDATE payments SET status = $2, provider_reference = $3, updated_at = NOW()
WHERE order_id = $1
```

---

## 3. Inventory Lock (Redis)

| Key | Value | TTL | Purpose |
|---|---|---|---|
| `cart_lock:{userId}` | `orderId` | 600s | Prevent double-submit |
| `stock_hold:{productId}:{orderId}` | qty held | 600s | Inventory reservation |

```
Lock Flow:
1. SETNX cart_lock:{userId} → if exists: ORDER_DUPLICATE (409)
2. For each item: DECRBY stock:{productId} qty
   → If result < 0: INCRBY to restore, abort → CART_ITEM_OUT_OF_STOCK
3. On payment success: commit stock (UPDATE products SET stock in DB)
4. On payment timeout/failure: INCRBY to restore, DEL locks
```

---

## 4. Payment Integration

| Method | Provider | Flow |
|---|---|---|
| `paypay` | PayPay SDK | Create payment → redirect URL → webhook callback |
| `stripe` | Stripe SDK | Create PaymentIntent → client_secret → confirm on frontend |
| `bank_transfer` | Internal | Generate reference number → 24h TTL → manual confirmation |

---

## 5. Event Emission

| Event | Trigger | Payload | Listeners |
|---|---|---|---|
| `checkout.started` | Frontend step 1 | `{ userId, cartItems }` | Analytics |
| `order.created` | API-05-02 | `{ orderId, userId, total }` | Email confirm, admin notify, SAP sync |
| `payment.confirmed` | Webhook | `{ orderId, paymentId }` | Confirm order, release lock, email receipt |
| `payment.failed` | Webhook | `{ orderId, reason }` | Release inventory, notify user |
| `checkout.abandoned` | 30min timeout | `{ userId, step }` | Analytics, recovery email |

---

## 6. i18n Keys

| Key | en | ja |
|---|---|---|
| `i18n.OrderCreated` | Order placed successfully. | ご注文が完了しました。 |
| `i18n.CartEmpty` | Your cart is empty. | カートが空です。 |
| `i18n.ItemOutOfStock` | Some items are out of stock. | 在庫切れの商品があります。 |
| `i18n.OrderDuplicate` | Order already being processed. | 注文は既に処理中です。 |
| `i18n.PaymentFailed` | Payment failed. Please try again. | 決済に失敗しました。もう一度お試しください。 |
