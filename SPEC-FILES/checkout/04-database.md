# Checkout Module — Database

> Module: `checkout` | Version: v1.0

---

Checkout does not have its own tables — it creates records in the `orders`, `order_items`, `payments` tables defined in `order/04-database.md` and `payment/04-database.md`.

## Inventory Hold (Redis)

| Key Pattern | Value | TTL | Description |
|---|---|---|---|
| `inv_hold:{orderId}:{productId}` | `{ qty, lockedAt }` | 600s (10 min) | Inventory lock during payment |

If payment succeeds → deduct from DB stock + remove hold.  
If payment fails / TTL expires → hold auto-released, stock returns.
