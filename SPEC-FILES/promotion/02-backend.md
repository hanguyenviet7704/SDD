# Promotion Module — Backend

> Module: `promotion`  
> Version: v2.0 — API-01-01 Format

---

## 1. Service Layer

| Method | API ID | Description |
|---|---|---|
| `ValidateCoupon` | API-09-01 | Validate + calculate discount |
| `AdminListCoupons` | API-09-02 | List all with stats |
| `AdminCreateCoupon` | API-09-03 | Create new coupon |
| `AdminUpdateCoupon` | API-09-04 | Update coupon |
| `AdminDeleteCoupon` | API-09-05 | Deactivate coupon |

---

## 2. SQL Queries

```sql
-- sqlFindCouponByCode
SELECT * FROM coupons WHERE UPPER(code) = UPPER($1) LIMIT 1

-- sqlCheckCouponUsage
SELECT COUNT(*) FROM coupon_usage WHERE coupon_id = $1 AND user_id = $2

-- sqlRecordCouponUsage
INSERT INTO coupon_usage (id, coupon_id, user_id, order_id, discount_amount, used_at)
VALUES ($1, $2, $3, $4, $5, NOW())

-- sqlIncrementCouponUses
UPDATE coupons SET total_uses = total_uses + 1 WHERE id = $1

-- sqlSelectCoupons (admin)
SELECT c.*, (SELECT COUNT(*) FROM coupon_usage cu WHERE cu.coupon_id = c.id) AS usage_count
FROM coupons c
WHERE {status_filter}
ORDER BY c.created_at DESC
LIMIT $limit OFFSET $offset

-- sqlCreateCoupon
INSERT INTO coupons (id, code, type, value, max_discount, min_order_amount,
    max_uses, max_uses_per_user, start_date, end_date, is_active, total_uses, created_at)
VALUES ($1..$n) RETURNING *

-- sqlUpdateCoupon
UPDATE coupons SET type=COALESCE($2,type), value=COALESCE($3,value),
    max_discount=$4, min_order_amount=$5, max_uses=$6,
    start_date=$7, end_date=$8, is_active=$9, updated_at=NOW()
WHERE id = $1 RETURNING *

-- sqlDeactivateCoupon
UPDATE coupons SET is_active = false, updated_at = NOW() WHERE id = $1

-- sqlCheckCodeUnique
SELECT COUNT(*) FROM coupons WHERE UPPER(code) = UPPER($1)
```

---

## 3. Discount Calculation

```go
func CalculateDiscount(coupon Coupon, cartTotal int) int {
    var discount int
    switch coupon.Type {
    case "percent":
        discount = cartTotal * coupon.Value / 100
        if coupon.MaxDiscount != nil && discount > *coupon.MaxDiscount {
            discount = *coupon.MaxDiscount
        }
    case "fixed":
        discount = coupon.Value
        if discount > cartTotal {
            discount = cartTotal
        }
    }
    return discount
}
```

---

## 4. Indexes

| Index | Table | Columns | Purpose | API |
|-------|-------|---------|---------|----|
| `coupons_code_unique` | `coupons` | `UPPER(code)` | Code uniqueness | API-09-01, 03 |
| `idx_coupon_usage_user` | `coupon_usage` | `coupon_id, user_id` | Per-user usage check | API-09-01 |

---

## 5. Event Emission

| Event | Trigger | Payload | Listeners |
|---|---|---|---|
| `coupon.used` | Order confirmed | `{ couponId, userId, orderId, discount }` | Analytics |
| `coupon.created` | API-09-03 | `{ couponId, code }` | Audit |

---

## 6. i18n Keys

| Key | en | ja |
|---|---|---|
| `i18n.CouponValid` | Coupon applied: ¥X discount. | クーポン適用: ¥X割引。 |
| `i18n.CouponInvalid` | Invalid coupon code. | 無効なクーポンコードです。 |
| `i18n.CouponExpired` | This coupon has expired. | このクーポンは期限切れです。 |
| `i18n.CouponMinOrder` | Minimum order of ¥X required. | 最低注文額¥Xが必要です。 |
| `i18n.CouponAlreadyUsed` | You have already used this coupon. | このクーポンは既に使用済みです。 |
| `i18n.CouponCodeDuplicate` | This coupon code already exists. | このクーポンコードは既に存在します。 |
