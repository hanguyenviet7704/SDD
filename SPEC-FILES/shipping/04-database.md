# Shipping Module — Database
> Module: `shipping` | Version: v1.0
---
### `shipments`
| Column | Type | Description |
|---|---|---|
| `id` | `VARCHAR(26)` | PK |
| `order_id` | `VARCHAR(26)` | FK → orders |
| `carrier` | `VARCHAR(20)` | yamato / japanpost |
| `tracking_number` | `VARCHAR(50)` | Unique |
| `label_url` | `VARCHAR(500)` | Shipping label PDF |
| `status` | `VARCHAR(20)` | created / picked_up / in_transit / delivered |
| `shipped_at` | `TIMESTAMPTZ` | — |
| `delivered_at` | `TIMESTAMPTZ` | — |
| `created_at` | `TIMESTAMPTZ` | — |

### `shipping_rates`
| Column | Type | Description |
|---|---|---|
| `id` | `VARCHAR(26)` | PK |
| `carrier` | `VARCHAR(20)` | — |
| `destination_country` | `VARCHAR(2)` | ISO code |
| `weight_min_kg` | `DECIMAL(5,2)` | — |
| `weight_max_kg` | `DECIMAL(5,2)` | — |
| `fee` | `DECIMAL(12,2)` | — |
| `estimated_days` | `INTEGER` | — |
| `is_active` | `BOOLEAN` | — |
