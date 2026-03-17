# Admin Module — Database
> Module: `admin` | Version: v1.0
---
### `audit_logs`
| Column | Type | Description |
|---|---|---|
| `id` | `VARCHAR(26)` | PK |
| `user_id` | `VARCHAR(26)` | Who performed the action |
| `action` | `VARCHAR(50)` | Action name (e.g. user.role.changed, order.status.updated) |
| `entity_type` | `VARCHAR(30)` | Target entity (user, order, product, etc.) |
| `entity_id` | `VARCHAR(26)` | Target entity ID |
| `old_value` | `JSONB` | Previous state |
| `new_value` | `JSONB` | New state |
| `ip_address` | `VARCHAR(45)` | Admin's IP |
| `user_agent` | `VARCHAR(255)` | — |
| `created_at` | `TIMESTAMPTZ` | — |

**Index:** `user_id`, `entity_type + entity_id`, `action`, `created_at`

### `system_settings`
| Column | Type | Description |
|---|---|---|
| `key` | `VARCHAR(50)` | PK, setting key |
| `value` | `JSONB` | Setting value |
| `updated_by` | `VARCHAR(26)` | Last editor |
| `updated_at` | `TIMESTAMPTZ` | — |
