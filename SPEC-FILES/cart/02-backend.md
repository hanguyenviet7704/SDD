# Cart Module — Backend

> Module: `cart`  
> Version: v2.0 — API-01-01 Format

---

## 1. Service Layer

| Method | API ID | Description |
|---|---|---|
| `GetCart` | API-03-01 | Fetch cart with live price/stock |
| `AddItem` | API-03-02 | Add/increment cart item |
| `UpdateQuantity` | API-03-03 | Update item quantity |
| `RemoveItem` | API-03-04 | Remove single item |
| `ClearCart` | API-03-05 | Clear all items |
| `ApplyCoupon` | API-03-06 | Validate + apply coupon |
| `RemoveCoupon` | API-03-07 | Remove applied coupon |
| `MergeCart` | API-03-08 | Merge guest cart on login |

---

## 2. SQL Queries

```sql
-- sqlSelectCart (with product JOIN for live price/stock)
SELECT ci.id, ci.product_id, ci.quantity, ci.created_at,
       p.name_{locale} AS name, p.price, p.stock, p.status,
       (SELECT url FROM product_images pi WHERE pi.product_id = p.id AND pi.is_main = true LIMIT 1) AS image_url
FROM cart_items ci
JOIN products p ON ci.product_id = p.id
WHERE ci.user_id = $1
ORDER BY ci.created_at ASC

-- sqlAddCartItem
INSERT INTO cart_items (id, user_id, product_id, quantity, created_at, updated_at)
VALUES ($1, $2, $3, $4, NOW(), NOW())
ON CONFLICT (user_id, product_id) DO UPDATE
SET quantity = cart_items.quantity + EXCLUDED.quantity,
    updated_at = NOW()
RETURNING id, quantity

-- sqlUpdateCartItemQty
UPDATE cart_items
SET quantity = $3, updated_at = NOW()
WHERE id = $1 AND user_id = $2

-- sqlDeleteCartItem
DELETE FROM cart_items WHERE id = $1 AND user_id = $2

-- sqlClearCart
DELETE FROM cart_items WHERE user_id = $1

-- sqlCheckCartItemOwnership
SELECT id, product_id, quantity FROM cart_items
WHERE id = $1 AND user_id = $2

-- sqlCountCartItems
SELECT COUNT(*) FROM cart_items WHERE user_id = $1
```

---

## 3. Indexes

| Index | Table | Columns | Purpose | API |
|-------|-------|---------|---------|----|
| `cart_items_user_product_unique` | `cart_items` | `user_id, product_id` | UNIQUE — one row per user per product | API-03-02 |
| `idx_cart_items_user` | `cart_items` | `user_id` | Get all items for user | API-03-01 |

---

## 4. Stock Validation Logic

```
On GetCart (API-03-01):
  For each item:
    → If product status != 'published': mark item as unavailable
    → If stock = 0: mark in_stock=false
    → If stock < quantity: set max_stock = stock (frontend shows warning)

On AddItem (API-03-02):
  → Check product.stock >= requested qty
  → If already in cart: check product.stock >= (existing_qty + new_qty)

On UpdateQuantity (API-03-03):
  → Check product.stock >= new_qty
```

---

## 5. Guest → Auth Cart Merge

```
Step 1: Frontend sends guestItems[] from localStorage on login
Step 2: For each guest item:
        a. Validate product exists + published
        b. If product already in server cart:
           → quantity = MAX(server_qty, guest_qty)
           → Clamp to MIN(max_quantity, stock)
        c. If not in server cart:
           → INSERT (clamp qty to stock)
Step 3: Frontend clears localStorage cart after 200
```

---

## 6. Event Emission

| Event | Trigger | Payload | Listeners |
|---|---|---|---|
| `cart.item.added` | API-03-02 | `{ userId, productId, quantity }` | Analytics |
| `cart.item.removed` | API-03-04 | `{ userId, productId }` | Analytics |
| `cart.cleared` | API-03-05 | `{ userId }` | Analytics |
| `cart.coupon.applied` | API-03-06 | `{ userId, couponCode, discount }` | Analytics |
| `cart.merged` | API-03-08 | `{ userId, itemsMerged }` | Analytics |

---

## 7. i18n Keys

| Key | en | ja |
|---|---|---|
| `i18n.CartItemAdded` | Item added to cart. | カートに追加しました。 |
| `i18n.CartItemOutOfStock` | This item is out of stock. | この商品は在庫切れです。 |
| `i18n.CartStockExceeded` | Only X items available. | 在庫はX個のみです。 |
| `i18n.CouponInvalid` | Invalid coupon code. | 無効なクーポンコードです。 |
| `i18n.CouponExpired` | This coupon has expired. | このクーポンは期限切れです。 |
| `i18n.CouponMinOrder` | Minimum order of ¥X required. | 最低注文額¥Xが必要です。 |
| `i18n.CouponApplied` | Coupon applied successfully. | クーポンが適用されました。 |
