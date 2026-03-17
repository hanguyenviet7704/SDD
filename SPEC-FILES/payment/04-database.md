# Payment Module — Database
> Module: `payment` | Version: v1.0
---
### `payments`
| Column | Type | Description |
|---|---|---|
| `id` | `VARCHAR(26)` | PK |
| `order_id` | `VARCHAR(26)` | FK → orders (1-1) |
| `method` | `VARCHAR(20)` | paypay / stripe / bank_transfer |
| `status` | `VARCHAR(20)` | pending / confirmed / failed / refunded |
| `gateway_txn_id` | `VARCHAR(255)` | PayPay/Stripe transaction ID |
| `gateway_response` | `JSONB` | Raw gateway response |
| `amount` | `DECIMAL(12,2)` | Payment amount |
| `currency` | `VARCHAR(3)` | ISO 4217 |
| `paid_at` | `TIMESTAMPTZ` | — |
| `refunded_at` | `TIMESTAMPTZ` | — |
| `refund_amount` | `DECIMAL(12,2)` | — |
| `created_at` | `TIMESTAMPTZ` | — |

**Rules:** Never delete payment records. Only update status. Audit trail.  
**Index:** `gateway_txn_id (UNIQUE)`, `order_id`
