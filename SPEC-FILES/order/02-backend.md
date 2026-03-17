# Order Module — Backend

> Module: `order`  
> Version: v2.0 — API-01-01 Format

---

## 1. Service Layer

| Method | API ID | Description |
|---|---|---|
| `ListOrders` | API-06-01 | User's order history |
| `GetOrder` | API-06-02 | Order detail with timeline |
| `CancelOrder` | API-06-03 | Cancel within 30min window |
| `RequestReturn` | API-06-04 | Return within 14 days |
| `GenerateInvoice` | API-06-05 | PDF invoice |
| `AdminListOrders` | API-06-06 | All orders (admin) |
| `AdminUpdateStatus` | API-06-07 | Status change (admin) |
| `AdminHandleReturn` | API-06-08 | Approve/reject return (admin) |
| `ExportOrders` | API-06-09 | CSV/XLSX export (admin) |

---

## 2. SQL Queries

```sql
-- sqlSelectOrders
SELECT o.id, o.status, o.total, o.currency, o.created_at,
       COUNT(oi.id) AS item_count,
       (SELECT json_agg(json_build_object('name', oi2.product_snapshot->>'name',
        'image_url', oi2.product_snapshot->>'image_url', 'quantity', oi2.quantity))
        FROM order_items oi2 WHERE oi2.order_id = o.id LIMIT 3) AS items_preview
FROM orders o
LEFT JOIN order_items oi ON oi.order_id = o.id
WHERE o.user_id = $1 {status_filter} {date_filter}
GROUP BY o.id
ORDER BY o.created_at DESC
LIMIT $limit OFFSET $offset

-- sqlSelectOrderDetail
SELECT o.*, p.method AS payment_method, p.status AS payment_status, p.paid_at,
       s.carrier, s.tracking_number, s.tracking_url, s.estimated_delivery, s.shipped_at
FROM orders o
LEFT JOIN payments p ON p.order_id = o.id
LEFT JOIN shipments s ON s.order_id = o.id
WHERE o.id = $1 AND o.user_id = $2

-- sqlSelectOrderItems
SELECT oi.product_id, oi.product_snapshot, oi.quantity, oi.unit_price, oi.line_total
FROM order_items oi WHERE oi.order_id = $1

-- sqlSelectStatusHistory
SELECT status, note, created_at FROM order_status_history
WHERE order_id = $1 ORDER BY created_at ASC

-- sqlCancelOrder
UPDATE orders SET status = 'cancelled', cancel_reason = $2, updated_at = NOW()
WHERE id = $1

-- sqlRestoreStock
UPDATE products SET stock = stock + $2, updated_at = NOW() WHERE id = $1

-- sqlCreateReturnRequest
INSERT INTO return_requests (id, order_id, user_id, reason, description, images, status, created_at)
VALUES ($1..$n)

-- sqlInsertStatusHistory
INSERT INTO order_status_history (id, order_id, status, note, created_at)
VALUES ($1, $2, $3, $4, NOW())
```

---

## 3. Indexes

| Index | Table | Columns | Purpose | API |
|-------|-------|---------|---------|----|
| `idx_orders_user_created` | `orders` | `user_id, created_at DESC` | Order listing | API-06-01 |
| `idx_orders_status` | `orders` | `status` | Status filter | API-06-01, 06 |
| `idx_order_items_order` | `order_items` | `order_id` | Order items | API-06-02 |
| `idx_order_status_history` | `order_status_history` | `order_id` | Timeline | API-06-02 |

---

## 4. Cancellation & Return Rules

| Rule | Condition | Result |
|------|-----------|--------|
| Cancel window | `created_at > NOW() - 30min` AND status IN `pending_payment, confirmed` | Allowed |
| Return window | `delivered_at > NOW() - 14 days` AND status = `delivered` | Allowed |
| Refund on cancel | Payment status = `confirmed` | Auto-refund via provider |
| Stock restore | On cancel or approved return | `stock += ordered_qty` |

---

## 5. Event Emission

| Event | Trigger | Payload | Listeners |
|---|---|---|---|
| `order.status.changed` | API-06-07 | `{ orderId, oldStatus, newStatus }` | Email, audit, analytics |
| `order.cancelled` | API-06-03 | `{ orderId, reason }` | Refund, stock restore, SAP |
| `order.return.requested` | API-06-04 | `{ orderId, returnId }` | Admin notification, email |
| `order.return.approved` | API-06-08 | `{ orderId, returnId }` | Refund, email |
| `order.return.rejected` | API-06-08 | `{ orderId, reason }` | Email |

---

## 6. Scheduled Jobs

| Job | Schedule | Action |
|---|---|---|
| `auto-cancel-unpaid` | Every 5 min | Cancel `pending_payment` orders > 72h (bank transfer) |
| `auto-complete` | Daily | Move `delivered` → `completed` after 7 days |

---

## 7. i18n Keys

| Key | en | ja |
|---|---|---|
| `i18n.OrderCancelled` | Order cancelled successfully. | ご注文がキャンセルされました。 |
| `i18n.OrderCancelNotAllowed` | This order cannot be cancelled. | この注文はキャンセルできません。 |
| `i18n.OrderCancelTimeout` | Cancellation window has expired. | キャンセル期限が過ぎました。 |
| `i18n.ReturnRequested` | Return request submitted. | 返品リクエストが送信されました。 |
| `i18n.ReturnExpired` | Return window has expired. | 返品期限が過ぎました。 |
