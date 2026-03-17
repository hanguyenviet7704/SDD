# Admin Module — Backend

> Module: `admin`  
> Version: v2.0 — API-01-01 Format

---

## 1. Service Layer

| Method | API ID | Description |
|---|---|---|
| `GetDashboardKPIs` | API-10-01 | Aggregate KPIs |
| `GetRevenueChart` | API-10-02 | Time-series revenue |
| `GetTopProducts` | API-10-03 | Top N products |
| `AdminListUsers` | API-10-04 | User management list |
| `UpdateUserRole` | API-10-05 | Change role |
| `SuspendUser` | API-10-06 | Suspend account |
| `ReactivateUser` | API-10-07 | Reactivate |
| `GetSettings` | API-10-08 | App settings |
| `UpdateSettings` | API-10-09 | Update settings |

---

## 2. SQL Queries

```sql
-- sqlDashboardRevenue
SELECT COALESCE(SUM(total), 0) FROM orders
WHERE status NOT IN ('cancelled') AND created_at >= $1 AND created_at <= $2

-- sqlDashboardOrders
SELECT COUNT(*) FROM orders WHERE created_at >= $1 AND created_at <= $2

-- sqlDashboardNewUsers
SELECT COUNT(*) FROM users WHERE created_at >= $1 AND created_at <= $2

-- sqlRevenueChart (day granularity)
SELECT DATE(created_at) AS date, SUM(total) AS revenue, COUNT(*) AS orders
FROM orders WHERE status NOT IN ('cancelled')
  AND created_at >= $1 AND created_at <= $2
GROUP BY DATE(created_at) ORDER BY date ASC

-- sqlTopProducts
SELECT oi.product_id, oi.product_snapshot->>'name' AS name,
       SUM(oi.quantity) AS total_qty, SUM(oi.line_total) AS total_revenue
FROM order_items oi
JOIN orders o ON oi.order_id = o.id
WHERE o.status NOT IN ('cancelled') AND o.created_at >= $1
GROUP BY oi.product_id, oi.product_snapshot->>'name'
ORDER BY total_revenue DESC LIMIT $2

-- sqlAdminListUsers
SELECT u.id, u.email, u.full_name, u.role, u.status, u.created_at,
       COUNT(o.id) AS order_count, COALESCE(SUM(o.total), 0) AS total_spent
FROM users u
LEFT JOIN orders o ON o.user_id = u.id AND o.status NOT IN ('cancelled')
WHERE {search_filter} {role_filter} {status_filter}
GROUP BY u.id
ORDER BY u.created_at DESC
LIMIT $limit OFFSET $offset

-- sqlUpdateUserRole
UPDATE users SET role = $2, updated_at = NOW() WHERE id = $1

-- sqlSuspendUser
UPDATE users SET status = 'suspended', updated_at = NOW() WHERE id = $1

-- sqlReactivateUser
UPDATE users SET status = 'active', updated_at = NOW() WHERE id = $1

-- sqlGetSettings
SELECT * FROM app_settings LIMIT 1

-- sqlUpdateSettings
UPDATE app_settings SET {dynamic_fields}, updated_at = NOW()
```

---

## 3. Event Emission

| Event | Trigger | Payload | Listeners |
|---|---|---|---|
| `user.role.changed` | API-10-05 | `{ userId, oldRole, newRole }` | Audit log, email |
| `user.suspended` | API-10-06 | `{ userId, reason }` | Email, revoke tokens |
| `user.reactivated` | API-10-07 | `{ userId }` | Email |
| `settings.updated` | API-10-09 | `{ changes }` | Cache invalidate |

---

## 4. i18n Keys

| Key | en | ja |
|---|---|---|
| `i18n.RoleChanged` | User role updated. | ユーザーの役割が更新されました。 |
| `i18n.UserSuspended` | User account suspended. | ユーザーアカウントが停止されました。 |
| `i18n.UserReactivated` | User account reactivated. | ユーザーアカウントが再有効化されました。 |
| `i18n.SettingsUpdated` | Settings saved. | 設定が保存されました。 |
