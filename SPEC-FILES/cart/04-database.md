# Cart Module — Database

> Module: `cart` | Version: v1.0

---

## 1. Tables

### `cart_items`
| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `VARCHAR(26)` | NO | ULID | PK |
| `user_id` | `VARCHAR(26)` | NO | — | FK → users.id |
| `product_id` | `VARCHAR(26)` | NO | — | FK → products.id |
| `quantity` | `INTEGER` | NO | `1` | Quantity |
| `created_at` | `TIMESTAMPTZ` | NO | `NOW()` | — |
| `updated_at` | `TIMESTAMPTZ` | NO | `NOW()` | — |

**Indexes:**
- `UNIQUE (user_id, product_id)` — one row per user per product
- `INDEX (user_id)` — get all cart items for user

**Constraints:**
- `FK cart_items.user_id → users.id ON DELETE CASCADE`
- `FK cart_items.product_id → products.id ON DELETE CASCADE`
- `CHECK (quantity > 0)`
