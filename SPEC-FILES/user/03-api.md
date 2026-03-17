# User Module — API Specification

> Module: `user`  
> Version: v2.1 — API-01-01 Format  
> Base URL: `/api/v1/users`  
> Inherits: API_COMMON_V2.4.MD

---

## Global Errors (Apply to ALL Endpoints)

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/expired/invalid JWT | — |
| 429 | `SYS_RATE_LIMIT` | Exceeded rate limit | `{ "retry_after": 60 }` |
| 500 | `INTERNAL_ERROR` | Unexpected server error | — |

---

## API-04-01: Get Profile

| Item | Value |
|------|-------|
| **API ID** | API-04-01 |
| **Method** | GET |
| **Path** | `/api/v1/users/me` |
| **DB Tables** | `users` |
| **Auth** | Bearer JWT |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": {
    "id": "usr_abc123",
    "email": "tanaka@example.com",
    "full_name": "Tanaka Hiroshi",
    "phone": "+81-90-1234-5678",
    "date_of_birth": "1985-06-15",
    "avatar_url": "https://cdn.nihonmart.jp/avatars/usr_abc123.jpg",
    "locale": "ja",
    "role": "customer",
    "created_at": "2025-01-15T08:30:00Z"
  }
}
```

**Response → DB Mapping:**

| Response Field | Table | Column | Transform |
|----------------|-------|--------|-----------|
| `id` | `users` | `id` | Direct |
| `email` | `users` | `email` | Direct |
| `full_name` | `users` | `full_name` | Direct |
| `phone` | `users` | `phone` | Direct |
| `date_of_birth` | `users` | `date_of_birth` | ISO 8601 date |
| `avatar_url` | `users` | `avatar_url` | Direct |
| `locale` | `users` | `locale` | Direct |
| `role` | `users` | `role` | Direct |

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |

---

## API-04-02: Update Profile

| Item | Value |
|------|-------|
| **API ID** | API-04-02 |
| **Method** | PUT |
| **Path** | `/api/v1/users/me` |
| **DB Tables** | `users` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type UpdateProfileDTO struct {
    FullName    string `json:"full_name"      binding:"omitempty,max=100"`
    Phone       string `json:"phone"          binding:"omitempty,e164"`
    DateOfBirth string `json:"date_of_birth"  binding:"omitempty,datetime=2006-01-02"`
    Locale      string `json:"locale"         binding:"omitempty,oneof=ja en vi"`
}
```

| Param | Location | Type | Required | DB Column | Validation |
|-------|----------|------|:--------:|-----------|------------|
| `full_name` | body | string | | `users.full_name` | Max 100 chars |
| `phone` | body | string | | `users.phone` | E.164 international format |
| `date_of_birth` | body | string | | `users.date_of_birth` | YYYY-MM-DD, not future |
| `locale` | body | string | | `users.locale` | ja/en/vi |

### Handler Flow

```
Step 1: Extract userId from JWT
Step 2: Validate fields
Step 3: UPDATE users SET {fields} WHERE id=$userId
Step 4: Emit 'user.profile.updated'
Step 5: Return 200 with updated user
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_TOO_LONG` | full_name > 100 chars | `{ "field": "full_name", "max": 100 }` |
| 400 | `VAL_INVALID_FORMAT` | Invalid phone (E.164), date (YYYY-MM-DD), or locale | `{ "field": "phone" }` |
| 400 | `VAL_FUTURE_DATE` | date_of_birth is in the future | `{ "field": "date_of_birth" }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |

---

## API-04-03: Upload Avatar

| Item | Value |
|------|-------|
| **API ID** | API-04-03 |
| **Method** | POST |
| **Path** | `/api/v1/users/me/avatar` |
| **Auth** | Bearer JWT |

### Request Contract

Content-Type: `multipart/form-data`

| Param | Type | Required | Validation |
|-------|------|:--------:|------------|
| `avatar` | file | ✓ | ≤ 5MB, JPG/PNG only |

### Handler Flow

```
Step 1: Validate file size ≤ 5MB, type JPG/PNG
Step 2: Resize + crop to 1:1 (200x200, 400x400)
Step 3: Upload to S3/CDN → generate URL
Step 4: UPDATE users SET avatar_url=$url WHERE id=$userId
Step 5: Emit 'user.avatar.uploaded'
Step 6: Return 200 with new avatar_url
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | No file uploaded | `{ "field": "avatar" }` |
| 400 | `VAL_FILE_TOO_LARGE` | File > 5MB | `{ "max_mb": 5 }` |
| 400 | `VAL_FILE_TYPE` | Not JPG/PNG | `{ "allowed": ["image/jpeg", "image/png"] }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |

---

## API-04-04: Change Email

| Item | Value |
|------|-------|
| **API ID** | API-04-04 |
| **Method** | POST |
| **Path** | `/api/v1/users/me/change-email` |
| **DB Tables** | `users` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type ChangeEmailDTO struct {
    NewEmail string `json:"new_email" binding:"required,email"`
    OTP      string `json:"otp"       binding:"required,len=6,numeric"`
}
```

### Handler Flow

```
Step 1: Verify OTP for new email → Redis otp:{newEmail}
        → Not found: AUTH_OTP_EXPIRED (400)
        → Wrong: AUTH_OTP_INVALID (400)
Step 2: Check new email not taken → sqlCheckEmailExists
        → Taken: AUTH_EMAIL_TAKEN (409)
Step 3: UPDATE users SET email=$newEmail WHERE id=$userId
Step 4: Clear OTP → DEL otp:{newEmail}
Step 5: Emit 'user.email.changed'
Step 6: Return 200
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing new_email or otp | `{ "field": "new_email" }` |
| 400 | `VAL_INVALID_FORMAT` | Invalid email format | `{ "field": "new_email" }` |
| 400 | `VAL_INVALID_FORMAT` | OTP not exactly 6 digits | `{ "field": "otp" }` |
| 400 | `AUTH_OTP_INVALID` | Wrong OTP code | — |
| 400 | `AUTH_OTP_EXPIRED` | OTP expired or not found | — |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 409 | `AUTH_EMAIL_TAKEN` | New email already registered | — |

---

## API-04-05: Delete Account

| Item | Value |
|------|-------|
| **API ID** | API-04-05 |
| **Method** | DELETE |
| **Path** | `/api/v1/users/me` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type DeleteAccountDTO struct {
    Password     string `json:"password"     binding:"required"`
    Confirmation string `json:"confirmation" binding:"required,eq=DELETE"`
}
```

### Handler Flow

```
Step 1: Verify password → bcrypt compare
        → Wrong: AUTH_INVALID_CREDENTIALS (401)
Step 2: Verify confirmation = "DELETE"
        → Wrong: VAL_MISMATCH (400)
Step 3: Check no active orders
        → Active orders exist: ACCOUNT_HAS_ACTIVE_ORDERS (422)
Step 4: Soft delete → UPDATE users SET status='deleted', updated_at=NOW()
Step 5: Revoke all refresh tokens
Step 6: Clear session cookies
Step 7: Emit 'user.deleted'
Step 8: Return 204
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing password or confirmation | `{ "field": "password" }` |
| 400 | `VAL_MISMATCH` | Confirmation ≠ "DELETE" | — |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 401 | `AUTH_INVALID_CREDENTIALS` | Wrong password | — |
| 422 | `ACCOUNT_HAS_ACTIVE_ORDERS` | Pending/processing/shipped orders exist | `{ "active_orders": 2 }` |

---

## API-04-06: List Addresses

| Item | Value |
|------|-------|
| **API ID** | API-04-06 |
| **Method** | GET |
| **Path** | `/api/v1/users/me/addresses` |
| **DB Tables** | `addresses` |
| **Auth** | Bearer JWT |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": [
    {
      "id": "addr_001",
      "recipient_name": "Tanaka Hiroshi",
      "phone": "+81-90-1234-5678",
      "zip_code": "150-0043",
      "country": "JP",
      "prefecture": "東京都",
      "city": "渋谷区",
      "address_line": "道玄坂1-2-3 NHビル5F",
      "is_default": true
    }
  ]
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |

---

## API-04-07: Create Address

| Item | Value |
|------|-------|
| **API ID** | API-04-07 |
| **Method** | POST |
| **Path** | `/api/v1/users/me/addresses` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type CreateAddressDTO struct {
    RecipientName string `json:"recipient_name" binding:"required,max=100"`
    Phone         string `json:"phone"          binding:"required,e164"`
    ZipCode       string `json:"zip_code"       binding:"required,max=20"`
    Country       string `json:"country"        binding:"required,oneof=JP VN US AU"`
    Prefecture    string `json:"prefecture"     binding:"required,max=100"`
    City          string `json:"city"           binding:"required,max=100"`
    AddressLine   string `json:"address_line"   binding:"required,max=500"`
    IsDefault     bool   `json:"is_default"     binding:"omitempty"`
}
```

### Handler Flow

```
Step 1: Check address count ≤ 10 → ADDRESS_LIMIT (422)
Step 2: If is_default = true: unset all other defaults for user
Step 3: If first address: auto-set as default
Step 4: INSERT INTO addresses (...)
Step 5: Return 201
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing recipient_name, phone, zip_code, country, prefecture, city, address_line | `{ "field": "recipient_name" }` |
| 400 | `VAL_TOO_LONG` | Field exceeds max length | `{ "field": "recipient_name", "max": 100 }` |
| 400 | `VAL_INVALID_FORMAT` | Invalid phone (E.164) or country not in allowed | `{ "field": "phone" }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 422 | `ADDRESS_LIMIT` | Already 10 addresses | `{ "max": 10 }` |

---

## API-04-08: Update Address

| Item | Value |
|------|-------|
| **API ID** | API-04-08 |
| **Method** | PUT |
| **Path** | `/api/v1/users/me/addresses/:addressId` |
| **Auth** | Bearer JWT |

Same fields as Create. Verify ownership first.

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_INVALID_FORMAT` | Invalid field values | `{ "field": "..." }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | Address doesn't belong to user | — |
| 404 | `NOT_FOUND` | Address not found | — |

---

## API-04-09: Delete Address

| Item | Value |
|------|-------|
| **API ID** | API-04-09 |
| **Method** | DELETE |
| **Path** | `/api/v1/users/me/addresses/:addressId` |
| **Auth** | Bearer JWT |

Verify ownership. If deleting default, promote next address to default.

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | Address doesn't belong to user | — |
| 404 | `NOT_FOUND` | Address not found | — |

---

## API-04-10: Set Default Address

| Item | Value |
|------|-------|
| **API ID** | API-04-10 |
| **Method** | PATCH |
| **Path** | `/api/v1/users/me/addresses/:addressId/default` |
| **Auth** | Bearer JWT |

Unset all → set selected. Return 200.

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | Address doesn't belong to user | — |
| 404 | `NOT_FOUND` | Address not found | — |

---

## API-04-11: Get Wishlist

| Item | Value |
|------|-------|
| **API ID** | API-04-11 |
| **Method** | GET |
| **Path** | `/api/v1/users/me/wishlist` |
| **DB Tables** | `wishlist_items`, `products` |
| **Auth** | Bearer JWT |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": [
    {
      "product_id": "prod_001",
      "name": "Pocky Chocolate",
      "price": 1280,
      "currency": "JPY",
      "image_url": "...",
      "in_stock": true,
      "added_at": "2025-03-10T05:00:00Z"
    }
  ],
  "meta": { "page": 1, "limit": 10, "total": 5 }
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |

---

## API-04-12: Add to Wishlist

| Item | Value |
|------|-------|
| **API ID** | API-04-12 |
| **Method** | POST |
| **Path** | `/api/v1/users/me/wishlist` |
| **Auth** | Bearer JWT |

Request: `{ "product_id": "prod_001" }`

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing product_id | `{ "field": "product_id" }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 404 | `PRODUCT_NOT_FOUND` | Product doesn't exist or not published | — |
| 409 | `WISHLIST_DUPLICATE` | Already in wishlist | — |
| 422 | `WISHLIST_LIMIT` | > 50 items in wishlist | `{ "max": 50 }` |

---

## API-04-13: Remove from Wishlist

| Item | Value |
|------|-------|
| **API ID** | API-04-13 |
| **Method** | DELETE |
| **Path** | `/api/v1/users/me/wishlist/:productId` |
| **Auth** | Bearer JWT |

Return 204.

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 404 | `NOT_FOUND` | Product not in wishlist | — |

---

## Rate Limits

| Endpoint | Limit | Window |
|---|---|---|
| `GET /users/me` | 60 requests | 1 min / user |
| `PUT /users/me` | 10 requests | 1 min / user |
| `POST /users/me/avatar` | 5 requests | 1 min / user |
| `POST /users/me/change-email` | 3 requests | 1 hour / user |
| `DELETE /users/me` | 3 requests | 1 hour / user |
| `POST /users/me/addresses` | 10 requests | 1 min / user |
| `POST /users/me/wishlist` | 30 requests | 1 min / user |
