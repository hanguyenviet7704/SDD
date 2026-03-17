# Promotion Module — Database
> Module: `promotion` | Version: v1.0
---
### `coupons`
| Column | Type | Description |
|---|---|---|
| `id` | `VARCHAR(26)` | PK |
| `code` | `VARCHAR(50)` | Unique, uppercase stored |
| `type` | `VARCHAR(10)` | percent / fixed |
| `value` | `DECIMAL(12,2)` | Discount value (% or $) |
| `max_discount` | `DECIMAL(12,2)` | Cap for percent type |
| `min_order_value` | `DECIMAL(12,2)` | Minimum cart subtotal |
| `usage_limit` | `INTEGER` | Max total uses |
| `usage_count` | `INTEGER` | Current uses, default 0 |
| `valid_from` | `TIMESTAMPTZ` | Start date |
| `valid_until` | `TIMESTAMPTZ` | End date |
| `is_active` | `BOOLEAN` | default TRUE |
| `created_by` | `VARCHAR(26)` | Admin user ID |
| `created_at` | `TIMESTAMPTZ` | — |
| `updated_at` | `TIMESTAMPTZ` | — |

**Index:** `code (UNIQUE)`
