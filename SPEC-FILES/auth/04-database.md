# Auth Module — Database

> Module: `auth`  
> Version: v1.0

---

## 1. Tables

### `users` (auth-related columns)

> The full `users` table is defined in `user/04-database.md`. Only auth-related columns are listed here.

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `VARCHAR(26)` | NO | ULID generated | Primary key |
| `email` | `VARCHAR(255)` | NO | — | Login email (unique) |
| `password_hash` | `VARCHAR(255)` | YES | NULL | bcrypt hash (NULL if OAuth-only) |
| `auth_provider` | `VARCHAR(20)` | NO | `'local'` | `'local'` / `'google'` |
| `google_id` | `VARCHAR(255)` | YES | NULL | Google OAuth ID |
| `role` | `VARCHAR(20)` | NO | `'customer'` | `customer` / `staff` / `manager` / `super_admin` |
| `status` | `VARCHAR(20)` | NO | `'inactive'` | `inactive` / `active` / `suspended` / `deleted` |
| `failed_login_attempts` | `INTEGER` | NO | `0` | Consecutive failed login count |
| `locked_until` | `TIMESTAMPTZ` | YES | NULL | Lock expiry time |
| `last_login_at` | `TIMESTAMPTZ` | YES | NULL | Last login timestamp |
| `created_at` | `TIMESTAMPTZ` | NO | `NOW()` | Creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | NO | `NOW()` | Last update timestamp |

**Indexes:**

| Name | Columns | Type | Description |
|---|---|---|---|
| `users_pkey` | `id` | PRIMARY KEY | — |
| `users_email_unique` | `email` | UNIQUE | Ensure email uniqueness |
| `users_google_id_idx` | `google_id` | INDEX | Google OAuth lookup |
| `users_status_idx` | `status` | INDEX | Filter by status |

---

### `refresh_tokens`

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `VARCHAR(26)` | NO | ULID | Primary key |
| `user_id` | `VARCHAR(26)` | NO | — | FK → users.id |
| `token_hash` | `VARCHAR(255)` | NO | — | SHA-256 hash of refresh token |
| `device_info` | `VARCHAR(255)` | YES | NULL | Parsed User-Agent |
| `ip_address` | `VARCHAR(45)` | YES | NULL | Client IP |
| `expires_at` | `TIMESTAMPTZ` | NO | — | Expiry timestamp |
| `revoked_at` | `TIMESTAMPTZ` | YES | NULL | Revocation timestamp (NULL = active) |
| `created_at` | `TIMESTAMPTZ` | NO | `NOW()` | — |

**Indexes:**

| Name | Columns | Type |
|---|---|---|
| `refresh_tokens_pkey` | `id` | PRIMARY KEY |
| `refresh_tokens_token_hash_idx` | `token_hash` | UNIQUE |
| `refresh_tokens_user_id_idx` | `user_id` | INDEX |
| `refresh_tokens_expires_at_idx` | `expires_at` | INDEX |

**Constraints:**

- `FK refresh_tokens.user_id → users.id ON DELETE CASCADE`

---

### `otp_codes` (Redis — documented for reference)

> OTP stored in Redis, not in relational DB.

| Key Pattern | Value | TTL | Description |
|---|---|---|---|
| `otp:{email}` | `{ code: "123456", attempts: 0 }` | 600s (10 min) | OTP code + attempt count |
| `otp_rate:{email}` | Counter | 3600s (1 hour) | OTP send rate limit |
| `otp_block:{email}` | `1` | 1800s (30 min) | Block after 5 failed attempts |

---

### `password_reset_tokens` (Redis — documented for reference)

| Key Pattern | Value | TTL | Description |
|---|---|---|---|
| `reset:{token}` | `userId` | 1800s (30 min) | Reset token → user mapping |

---

## 2. Data Rules

| Rule | Description |
|---|---|
| Email unique | No two users can share the same email |
| Soft delete | On account deletion: status → `'deleted'`, record retained |
| Password history | Not stored (only check != current password on reset) |
| Token rotation | Each refresh token use → delete old, create new |
| Cleanup | Cron job deletes expired/revoked refresh_tokens every 24h |

## 3. Migration

```sql
-- Migration: 20250301_create_auth_tables

CREATE TABLE refresh_tokens (
  id VARCHAR(26) PRIMARY KEY,
  user_id VARCHAR(26) NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token_hash VARCHAR(255) NOT NULL UNIQUE,
  device_info VARCHAR(255),
  ip_address VARCHAR(45),
  expires_at TIMESTAMPTZ NOT NULL,
  revoked_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_refresh_tokens_user_id ON refresh_tokens(user_id);
CREATE INDEX idx_refresh_tokens_expires_at ON refresh_tokens(expires_at);
```
