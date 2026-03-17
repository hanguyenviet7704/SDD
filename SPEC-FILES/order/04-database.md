# Order Module — Database
> Module: `order` | Version: v1.0
---
## Tables

### `orders`
| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `VARCHAR(26)` | NO | ULID | PK |
| `order_number` | `VARCHAR(30)` | NO | — | Human-readable (ORD-YYYYMMDD-XXX) |
| `user_id` | `VARCHAR(26)` | NO | — | FK → users |
| `status` | `VARCHAR(30)` | NO | `'pending_payment'` | Order status enum |
| `subtotal` | `DECIMAL(12,2)` | NO | — | Sum of items |
| `shipping_fee` | `DECIMAL(12,2)` | NO | `0` | Shipping cost |
| `discount_amount` | `DECIMAL(12,2)` | NO | `0` | Coupon discount |
| `tax_amount` | `DECIMAL(12,2)` | NO | `0` | Tax |
| `total_amount` | `DECIMAL(12,2)` | NO | — | Final total |
| `currency` | `VARCHAR(3)` | NO | `'JPY'` | ISO 4217 |
| `payment_method` | `VARCHAR(20)` | NO | — | paypay/stripe/bank_transfer |
| `shipping_address` | `JSONB` | NO | — | Snapshot of address at order time |
| `coupon_code` | `VARCHAR(50)` | YES | NULL | Applied coupon |
| `note` | `TEXT` | YES | NULL | Customer note |
| `cancelled_at` | `TIMESTAMPTZ` | YES | NULL | — |
| `cancelled_reason` | `TEXT` | YES | NULL | — |
| `created_at` | `TIMESTAMPTZ` | NO | `NOW()` | — |
| `updated_at` | `TIMESTAMPTZ` | NO | `NOW()` | — |

### `order_items`
| Column | Type | Description |
|---|---|---|
| `id` | `VARCHAR(26)` | PK |
| `order_id` | `VARCHAR(26)` | FK → orders |
| `product_id` | `VARCHAR(26)` | FK → products |
| `product_name` | `VARCHAR(255)` | Snapshot |
| `product_image_url` | `VARCHAR(500)` | Snapshot |
| `sku` | `VARCHAR(50)` | Product SKU snapshot |
| `quantity` | `INTEGER` | Qty ordered |
| `unit_price` | `DECIMAL(12,2)` | Snapshot price |
| `total_price` | `DECIMAL(12,2)` | qty × unit_price |
| `created_at` | `TIMESTAMPTZ` | `NOW()` |

### `order_status_log`
| Column | Type | Description |
|---|---|---|
| `id` | `VARCHAR(26)` | PK |
| `order_id` | `VARCHAR(26)` | FK → orders |
| `from_status` | `VARCHAR(30)` | Previous status |
| `to_status` | `VARCHAR(30)` | New status |
| `changed_by` | `VARCHAR(26)` | User/admin who changed |
| `reason` | `TEXT` | Reason for change |
| `created_at` | `TIMESTAMPTZ` | — |

### `return_requests`
| Column | Type | Description |
|---|---|---|
| `id` | `VARCHAR(26)` | PK |
| `order_id` | `VARCHAR(26)` | FK → orders |
| `user_id` | `VARCHAR(26)` | FK → users |
| `reason` | `VARCHAR(50)` | defective/wrong/not_as_described/changed_mind |
| `description` | `TEXT` | Detail |
| `images` | `JSONB` | Array of image URLs |
| `status` | `VARCHAR(20)` | pending/approved/rejected |
| `admin_note` | `TEXT` | Admin response |
| `created_at` | `TIMESTAMPTZ` | — |
| `resolved_at` | `TIMESTAMPTZ` | — |

## Foreign Key Constraints
- `FK orders.user_id → users.id ON DELETE RESTRICT`
- `FK order_items.order_id → orders.id ON DELETE CASCADE`
- `FK order_items.product_id → products.id ON DELETE RESTRICT`
- `FK order_status_log.order_id → orders.id ON DELETE CASCADE`
- `FK return_requests.order_id → orders.id ON DELETE CASCADE`
- `FK return_requests.user_id → users.id ON DELETE RESTRICT`
- `CHECK (order_items.quantity > 0)`
- `CHECK (orders.total_amount >= 0)`

## Indexes
- `orders`: `user_id`, `status`, `order_number (UNIQUE)`, `created_at`
- `order_items`: `order_id`, `product_id`
- `order_status_log`: `order_id`, `created_at`
- `return_requests`: `order_id`, `user_id`, `status`
