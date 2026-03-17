# Inventory Module — Backend

> Module: `inventory`  
> Version: v2.0 — API-01-01 Format

---

## 1. Service Layer

| Method | API ID | Description |
|---|---|---|
| `GetProductStock` | API-12-01 | Public stock info |
| `AdminInventoryList` | API-12-02 | Dashboard with summary |
| `TriggerSAPSync` | API-12-03 | Queue SAP sync job |
| `AdjustStock` | API-12-04 | Manual adjustment |

---

## 2. SQL Queries

```sql
-- sqlSelectProductStock
SELECT id, stock, low_stock_threshold, last_synced_at FROM products WHERE id = $1

-- sqlSelectInventoryList
SELECT p.id, p.sku, p.name_{locale} AS name, p.stock, p.low_stock_threshold,
       p.last_synced_at, c.name_{locale} AS category,
       CASE
         WHEN p.stock = 0 THEN 'out_of_stock'
         WHEN p.stock <= p.low_stock_threshold THEN 'low_stock'
         ELSE 'in_stock'
       END AS status
FROM products p
LEFT JOIN categories c ON p.category_id = c.id
WHERE p.status != 'archived' {filter} {search}
ORDER BY {sort}
LIMIT $limit OFFSET $offset

-- sqlSelectInventorySummary
SELECT COUNT(*) AS total,
       SUM(CASE WHEN stock > low_stock_threshold THEN 1 ELSE 0 END) AS in_stock,
       SUM(CASE WHEN stock > 0 AND stock <= low_stock_threshold THEN 1 ELSE 0 END) AS low_stock,
       SUM(CASE WHEN stock = 0 THEN 1 ELSE 0 END) AS out_of_stock
FROM products WHERE status != 'archived'

-- sqlUpdateProductStock
UPDATE products SET stock = $2, last_synced_at = NOW(), updated_at = NOW() WHERE id = $1

-- sqlInsertStockAdjustment
INSERT INTO stock_adjustments
  (id, product_id, old_stock, new_stock, reason, admin_id, created_at)
VALUES ($1, $2, $3, $4, $5, $6, NOW())
```

---

## 3. SAP Integration

### Sync Job: `sap-inventory-sync`

```
Step 1: Call SAP OData API → GET material stock levels
Step 2: Map SAP material numbers → product SKUs
Step 3: For each product:
        → If stock changed: UPDATE products SET stock = $sap_stock
        → Record in stock_adjustments (reason: 'SAP Sync')
Step 4: Update last_synced_at for all synced products
Step 5: Report: { synced: N, changed: M, errors: [] }
```

| Config | Value |
|---|---|
| Schedule | Every 6 hours (cron) |
| Manual | API-12-03 (admin trigger) |
| Timeout | 5 min per run |
| Retry | 3 attempts, exponential backoff |

---

## 4. Indexes

| Index | Table | Columns | Purpose | API |
|-------|-------|---------|---------|----|
| `idx_products_stock` | `products` | `stock` | Stock filter/sort | API-12-02 |
| `idx_stock_adj_product` | `stock_adjustments` | `product_id` | Audit trail | API-12-04 |

---

## 5. Event Emission

| Event | Trigger | Payload | Listeners |
|---|---|---|---|
| `inventory.adjusted` | API-12-04 | `{ productId, oldStock, newStock, reason }` | Audit log |
| `inventory.synced` | SAP sync job | `{ synced, changed }` | Admin notification |
| `inventory.low_stock` | Stock below threshold | `{ productId, stock, threshold }` | Admin alert email |
| `inventory.out_of_stock` | Stock = 0 | `{ productId }` | Disable add-to-cart, admin alert |

---

## 6. i18n Keys

| Key | en | ja |
|---|---|---|
| `i18n.SyncQueued` | Inventory sync job queued. | 在庫同期ジョブがキューに追加されました。 |
| `i18n.StockAdjusted` | Stock updated successfully. | 在庫が更新されました。 |
| `i18n.LowStockAlert` | Product stock below threshold. | 商品の在庫が閾値を下回っています。 |
