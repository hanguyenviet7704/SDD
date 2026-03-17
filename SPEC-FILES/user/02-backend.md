# User Module — Backend

> Module: `user`  
> Version: v2.0 — API-01-01 Format

---

## 1. Service Layer

| Method | API ID | Description |
|---|---|---|
| `GetProfile` | API-04-01 | Get user profile |
| `UpdateProfile` | API-04-02 | Update profile fields |
| `UploadAvatar` | API-04-03 | Upload + resize avatar |
| `ChangeEmail` | API-04-04 | Change email with OTP |
| `DeleteAccount` | API-04-05 | Soft delete account |
| `ListAddresses` | API-04-06 | List addresses |
| `CreateAddress` | API-04-07 | Add new address |
| `UpdateAddress` | API-04-08 | Edit address |
| `DeleteAddress` | API-04-09 | Delete address |
| `SetDefaultAddress` | API-04-10 | Set default |
| `GetWishlist` | API-04-11 | List wishlist items |
| `AddToWishlist` | API-04-12 | Add item |
| `RemoveFromWishlist` | API-04-13 | Remove item |

---

## 2. SQL Queries

```sql
-- sqlSelectProfile
SELECT id, email, full_name, phone, date_of_birth, avatar_url, locale, role, created_at
FROM users WHERE id = $1

-- sqlUpdateProfile
UPDATE users SET full_name=COALESCE($2,full_name), phone=COALESCE($3,phone),
    date_of_birth=COALESCE($4,date_of_birth), locale=COALESCE($5,locale), updated_at=NOW()
WHERE id = $1 RETURNING *

-- sqlUpdateAvatar
UPDATE users SET avatar_url = $2, updated_at = NOW() WHERE id = $1

-- sqlUpdateEmail
UPDATE users SET email = $2, updated_at = NOW() WHERE id = $1

-- sqlSoftDeleteUser
UPDATE users SET status = 'deleted', updated_at = NOW() WHERE id = $1

-- sqlSelectAddresses
SELECT * FROM addresses WHERE user_id = $1 ORDER BY is_default DESC, created_at DESC

-- sqlCreateAddress
INSERT INTO addresses (id, user_id, recipient_name, phone, zip_code, country,
    prefecture, city, address_line, is_default, created_at, updated_at)
VALUES ($1..$n) RETURNING *

-- sqlUpdateAddress
UPDATE addresses SET recipient_name=$3, phone=$4, zip_code=$5, country=$6,
    prefecture=$7, city=$8, address_line=$9, updated_at=NOW()
WHERE id = $1 AND user_id = $2 RETURNING *

-- sqlDeleteAddress
DELETE FROM addresses WHERE id = $1 AND user_id = $2

-- sqlUnsetDefaultAddresses
UPDATE addresses SET is_default = false WHERE user_id = $1 AND is_default = true

-- sqlSetDefaultAddress
UPDATE addresses SET is_default = true WHERE id = $1 AND user_id = $2

-- sqlCountAddresses
SELECT COUNT(*) FROM addresses WHERE user_id = $1

-- sqlSelectWishlist
SELECT w.product_id, w.added_at, p.name_{locale} AS name, p.price, p.currency, p.stock,
       (SELECT url FROM product_images pi WHERE pi.product_id = p.id AND pi.is_main = true LIMIT 1) AS image_url
FROM wishlist_items w
JOIN products p ON w.product_id = p.id
WHERE w.user_id = $1
ORDER BY w.added_at DESC
LIMIT $limit OFFSET $offset

-- sqlAddWishlistItem
INSERT INTO wishlist_items (id, user_id, product_id, added_at) VALUES ($1, $2, $3, NOW())

-- sqlRemoveWishlistItem
DELETE FROM wishlist_items WHERE user_id = $1 AND product_id = $2

-- sqlCountWishlistItems
SELECT COUNT(*) FROM wishlist_items WHERE user_id = $1
```

---

## 3. Indexes

| Index | Table | Columns | Purpose | API |
|-------|-------|---------|---------|----|
| `idx_addresses_user` | `addresses` | `user_id` | List addresses | API-04-06 |
| `idx_wishlist_user` | `wishlist_items` | `user_id` | List wishlist | API-04-11 |
| `idx_wishlist_unique` | `wishlist_items` | `user_id, product_id` | Prevent duplicates | API-04-12 |

---

## 4. Event Emission

| Event | Trigger | Payload | Listeners |
|---|---|---|---|
| `user.profile.updated` | API-04-02 | `{ userId, changes }` | Audit log |
| `user.avatar.uploaded` | API-04-03 | `{ userId, url }` | CDN invalidation |
| `user.email.changed` | API-04-04 | `{ userId, oldEmail, newEmail }` | Audit, update related records |
| `user.deleted` | API-04-05 | `{ userId }` | Revoke tokens, anonymize, audit |

---

## 5. i18n Keys

| Key | en | ja |
|---|---|---|
| `i18n.ProfileUpdated` | Profile updated successfully. | プロフィールが更新されました。 |
| `i18n.AvatarUploaded` | Avatar updated. | アバターが更新されました。 |
| `i18n.EmailChanged` | Email changed successfully. | メールアドレスが変更されました。 |
| `i18n.AccountDeleted` | Account deleted. | アカウントが削除されました。 |
| `i18n.AddressLimit` | Maximum of 10 addresses reached. | 住所は最大10件までです。 |
| `i18n.WishlistLimit` | Maximum of 50 wishlist items reached. | ウィッシュリストは最大50件までです。 |
