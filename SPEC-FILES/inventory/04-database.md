# Inventory Module — Database
> Module: `inventory` | Version: v1.0
---
Stock is stored in `products.stock` column (see `catalog/04-database.md`).

### `inventory_log`
| Column | Type | Description |
|---|---|---|
| `id` | `VARCHAR(26)` | PK |
| `product_id` | `VARCHAR(26)` | FK → products |
| `change_type` | `VARCHAR(20)` | sap_sync / order_deduct / order_restore / manual / hold |
| `quantity_before` | `INTEGER` | — |
| `quantity_after` | `INTEGER` | — |
| `reference_id` | `VARCHAR(26)` | orderId or syncBatchId |
| `changed_by` | `VARCHAR(26)` | userId (admin) or 'system' |
| `reason` | `TEXT` | — |
| `created_at` | `TIMESTAMPTZ` | — |

**Redis keys:**
- `stock:{productId}` → current stock (cache, TTL 5min)
- `inv_hold:{orderId}:{productId}` → held qty (TTL 10min)
- `sap_sync:last` → timestamp of last sync
