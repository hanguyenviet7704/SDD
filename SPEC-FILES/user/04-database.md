# User Module — Database

> Module: `user`  
> Version: v1.0

---

## 1. Tables

### `users`

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `VARCHAR(26)` | NO | ULID | Primary key |
| `email` | `VARCHAR(255)` | NO | — | Email (unique) |
| `password_hash` | `VARCHAR(255)` | YES | NULL | bcrypt hash |
| `auth_provider` | `VARCHAR(20)` | NO | `'local'` | local / google |
| `google_id` | `VARCHAR(255)` | YES | NULL | Google OAuth ID |
| `full_name` | `VARCHAR(100)` | YES | NULL | Full name |
| `phone` | `VARCHAR(20)` | YES | NULL | International phone number |
| `date_of_birth` | `DATE` | YES | NULL | Date of birth |
| `avatar_url` | `VARCHAR(500)` | YES | NULL | Avatar URL (S3) |
| `locale` | `VARCHAR(5)` | NO | `'ja'` | ja / en / vi |
| `role` | `VARCHAR(20)` | NO | `'customer'` | customer / staff / manager / super_admin |
| `status` | `VARCHAR(20)` | NO | `'inactive'` | inactive / active / suspended / deleted |
| `failed_login_attempts` | `INTEGER` | NO | `0` | Login fail counter |
| `locked_until` | `TIMESTAMPTZ` | YES | NULL | Account lock expiry |
| `last_login_at` | `TIMESTAMPTZ` | YES | NULL | Last login timestamp |
| `deleted_at` | `TIMESTAMPTZ` | YES | NULL | Soft delete timestamp |
| `created_at` | `TIMESTAMPTZ` | NO | `NOW()` | — |
| `updated_at` | `TIMESTAMPTZ` | NO | `NOW()` | — |

### `addresses`

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `VARCHAR(26)` | NO | ULID | Primary key |
| `user_id` | `VARCHAR(26)` | NO | — | FK → users.id |
| `recipient_name` | `VARCHAR(100)` | NO | — | Recipient name |
| `phone` | `VARCHAR(20)` | NO | — | Recipient phone |
| `zip_code` | `VARCHAR(20)` | NO | — | Postal code |
| `country` | `VARCHAR(2)` | NO | — | ISO 3166-1 alpha-2 |
| `prefecture` | `VARCHAR(100)` | YES | NULL | Prefecture/State (JP) |
| `city` | `VARCHAR(100)` | NO | — | City |
| `address_line` | `VARCHAR(500)` | NO | — | Detailed address |
| `is_default` | `BOOLEAN` | NO | `FALSE` | Default address flag |
| `created_at` | `TIMESTAMPTZ` | NO | `NOW()` | — |
| `updated_at` | `TIMESTAMPTZ` | NO | `NOW()` | — |

### `wishlist_items`

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `VARCHAR(26)` | NO | ULID | Primary key |
| `user_id` | `VARCHAR(26)` | NO | — | FK → users.id |
| `product_id` | `VARCHAR(26)` | NO | — | FK → products.id |
| `created_at` | `TIMESTAMPTZ` | NO | `NOW()` | Added timestamp |

**Unique constraint:** `(user_id, product_id)` — no duplicates.

## 2. Indexes

| Table | Index | Columns | Type |
|---|---|---|---|
| `users` | `users_pkey` | `id` | PRIMARY KEY |
| `users` | `users_email_unique` | `email` | UNIQUE |
| `addresses` | `addresses_user_id_idx` | `user_id` | INDEX |
| `addresses` | `addresses_user_default_idx` | `user_id, is_default` | INDEX |
| `wishlist_items` | `wishlist_user_product_unique` | `user_id, product_id` | UNIQUE |
| `wishlist_items` | `wishlist_user_id_idx` | `user_id` | INDEX |

## 3. Constraints & Rules

- `FK addresses.user_id → users.id ON DELETE CASCADE`
- `FK wishlist_items.user_id → users.id ON DELETE CASCADE`
- `FK wishlist_items.product_id → products.id ON DELETE CASCADE`
- Max 10 addresses per user (enforced at application layer)
- Max 50 wishlist items per user (enforced at application layer)
- Only 1 address with `is_default = true` per user (enforced at application layer)
