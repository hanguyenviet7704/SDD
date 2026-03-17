# Auth Module — API Specification

> Module: `auth`  
> Version: v2.0 — API-01-01 Format  
> Base URL: `/api/v1/auth`  
> Inherits: API_COMMON_V2.4.MD

---

## API-01-01: SSO Login

| Item | Value |
|------|-------|
| **API ID** | API-01-01 |
| **Method** | POST |
| **Path** | `/api/v1/auth/sso` |
| **FR** | FR1, FR36 |
| **DB Tables** | `users`, `organizations`, `login_history` |
| **Auth** | None (public endpoint) |

### Request Contract

```go
type SSOLoginDTO struct {
    SAMLResponse string `json:"saml_response" binding:"required"`
    RelayState   string `json:"relay_state"   binding:"omitempty,max=500"`
    Force        *bool  `json:"force"         binding:"omitempty"`
}
```

| Param | Location | Type | Required | DB Column | Validation |
|-------|----------|------|:--------:|-----------|------------|
| `saml_response` | body | string | ✓ | — | Required; Base64 SAML assertion |
| `relay_state` | body | string | | — | Optional; max 500 chars; whitelist check |
| `force` | body | boolean | | — | Optional; default `false` |

**Router:**
```go
rg.POST("/auth/sso",
    middleware.ValidateJSON[SSOLoginDTO](common.CtxKeyDTO),
    handler.SSOLogin,
)
```

### Response — 200 OK

**Headers:**
```
Set-Cookie: CMS_SESSION_ID=ses_{uuid}; HttpOnly; Secure; SameSite=Strict; Path=/
Set-Cookie: CMS_REFRESH_TOKEN=rt_{uuid}; HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth/refresh
```

**Body:**
```json
{
  "status": "success",
  "code": 200,
  "message": "Login successful.",
  "data": {
    "access_token": "eyJhbGciOiJSUzI1NiIs...",
    "refresh_token": "rt_x9y8z7w6...",
    "token_type": "Bearer",
    "expires_in": 1800,
    "user": {
      "user_id": "usr_001",
      "email": "tanaka@example.com",
      "full_name": "Tanaka Hiroshi",
      "user_role": "SO",
      "dept_code": "SEC01",
      "dept_name": "Safety Division"
    },
    "redirect_url": "/dashboard/safety"
  }
}
```

**Response → DB Mapping:**

| Response Field | Table | Column | Transform |
|----------------|-------|--------|-----------|
| `access_token` | — | — | JWT RS256, `sub`=users.id, `role`=user_role, `exp`=+1800s |
| `refresh_token` | — | — | Opaque token (one-time-use) |
| `user.user_id` | `users` | `user_code` | Alias: user_id ← user_code |
| `user.email` | `users` | `email` | Direct |
| `user.full_name` | `users` | `full_name` | Direct |
| `user.user_role` | `users` | `user_role` | Direct |
| `user.dept_code` | `organizations` | `dept_code` | JOIN users.org_id = organizations.id |
| `user.dept_name` | `organizations` | `dept_name` | JOIN users.org_id = organizations.id |
| `redirect_url` | — | — | Derived from user_role mapping |

**Redirect URL Mapping:**

| Role | redirect_url |
|------|-------------|
| CPIC, CM, APPROVER | `/dashboard` |
| SO | `/dashboard/safety` |
| GA | `/dashboard/labor-insurance` |
| ADMIN | `/admin` |

> Overridden by `relay_state` if provided and whitelisted.

### Errors

| HTTP | Code | Trigger |
|------|------|---------|
| 400 | `REQUIRED_FIELD` | `saml_response` missing/empty |
| 401 | `ERR_SSO_INVALID_ASSERTION` | SAML assertion invalid / expired / bad signature |
| 401 | `ERR_SSO_USER_NOT_FOUND` | Email from SAML not in `users` table |
| 403 | `ERR_USER_INACTIVE` | `is_active=false` OR `delete_flag=1` OR date expired |
| 403 | `ERR_USER_NO_ROLE` | `user_role` null/empty |
| 403 | `ERR_ACCOUNT_LOCKED` | 5+ failed logins in 15 min |
| 409 | `ERR_MAX_SESSIONS` | 3 active sessions; `force=false` |
| 500 | `INTERNAL_ERROR` | Entra ID timeout / DB unavailable |

### Example — Normal Login

```
POST /api/v1/auth/sso
Content-Type: application/json

{
  "saml_response": "PHNhbWxwOlJlc3BvbnNlI...",
  "relay_state": "",
  "force": false
}

→ 200 OK
Set-Cookie: CMS_SESSION_ID=ses_a1b2c3d4; HttpOnly; Secure; SameSite=Strict
```

### Example — Max Sessions (409)

```json
{
  "status": "error",
  "code": 409,
  "message": "Maximum concurrent sessions reached.",
  "data": {
    "active_sessions": [
      { "device": "Chrome/Windows", "last_activity": "2026-03-17T09:15:00Z" },
      { "device": "Safari/macOS", "last_activity": "2026-03-17T08:30:00Z" },
      { "device": "Edge/Windows", "last_activity": "2026-03-17T07:00:00Z" }
    ]
  }
}
```

---

## API-01-02: Register

| Item | Value |
|------|-------|
| **API ID** | API-01-02 |
| **Method** | POST |
| **Path** | `/api/v1/auth/register` |
| **DB Tables** | `users` |
| **Auth** | None (public) |

### Request Contract

```go
type RegisterDTO struct {
    Email           string `json:"email"           binding:"required,email,max=255"`
    Password        string `json:"password"        binding:"required,min=8,max=128"`
    ConfirmPassword string `json:"confirmPassword" binding:"required,eqfield=Password"`
    Locale          string `json:"locale"          binding:"omitempty,oneof=ja en vi"`
}
```

| Param | Location | Type | Required | DB Column | Validation |
|-------|----------|------|:--------:|-----------|------------|
| `email` | body | string | ✓ | `users.email` | RFC 5322 format; max 255; unique |
| `password` | body | string | ✓ | `users.password_hash` | Min 8; ≥1 uppercase; ≥1 number |
| `confirmPassword` | body | string | ✓ | — | Must match `password` |
| `locale` | body | string | | `users.locale` | Optional; ja/en/vi; default `ja` |

**Router:**
```go
rg.POST("/auth/register",
    middleware.RateLimit("register", 5, time.Hour),
    middleware.ValidateJSON[RegisterDTO](common.CtxKeyDTO),
    handler.Register,
)
```

### Response — 201 Created

```json
{
  "status": "success",
  "code": 201,
  "message": "Verification code sent to your email.",
  "data": {
    "user_id": "usr_abc123",
    "email": "tanaka@example.com"
  }
}
```

**Response → DB Mapping:**

| Response Field | Table | Column | Transform |
|----------------|-------|--------|-----------|
| `user_id` | `users` | `id` | ULID generated |
| `email` | `users` | `email` | Direct |

### Handler Flow

```
Step 1: Parse & Bind → ValidateJSON[RegisterDTO]
Step 2: Validate — email format, password strength, passwords match
Step 3: Check email uniqueness → SELECT COUNT(*) FROM users WHERE email = $1
        → If exists: AUTH_EMAIL_TAKEN (409)
Step 4: Hash password → bcrypt(password, 12 rounds)
Step 5: Create user → INSERT INTO users (id, email, password_hash, status, role, locale)
        VALUES (ULID, $email, $hash, 'inactive', 'customer', $locale)
Step 6: Generate OTP → 6 random digits, store in Redis: otp:{email} TTL=600s
Step 7: Queue email → BullMQ 'send-otp-email' job
Step 8: Return 201 with user_id
```

### Errors

| HTTP | Code | Trigger |
|------|------|---------|
| 400 | `REQUIRED_FIELD` | Missing email or password |
| 400 | `VAL_INVALID_FORMAT` | Invalid email format |
| 400 | `VAL_TOO_SHORT` | Password < 8 chars |
| 400 | `VAL_PASSWORD_WEAK` | Missing uppercase or number |
| 400 | `VAL_MISMATCH` | confirmPassword ≠ password |
| 409 | `AUTH_EMAIL_TAKEN` | Email already registered |
| 429 | `SYS_RATE_LIMIT` | > 5 registrations/hour from same IP |

### Example

```
POST /api/v1/auth/register
Content-Type: application/json

{
  "email": "tanaka@example.com",
  "password": "SecurePass123",
  "confirmPassword": "SecurePass123",
  "locale": "ja"
}

→ 201 Created
{
  "status": "success",
  "code": 201,
  "message": "Verification code sent to your email.",
  "data": { "user_id": "usr_abc123", "email": "tanaka@example.com" }
}
```

### Acceptance Criteria

| # | Test Case | Expected |
|---|-----------|----------|
| AC1 | Valid registration | 201 + OTP email sent |
| AC2 | Duplicate email | 409 `AUTH_EMAIL_TAKEN` |
| AC3 | Weak password | 400 `VAL_PASSWORD_WEAK` |
| AC4 | Mismatched passwords | 400 `VAL_MISMATCH` |
| AC5 | User created with status='inactive' | DB row verified |
| AC6 | OTP stored in Redis with TTL=600s | Redis key verified |

---

## API-01-03: Verify OTP

| Item | Value |
|------|-------|
| **API ID** | API-01-03 |
| **Method** | POST |
| **Path** | `/api/v1/auth/verify-otp` |
| **DB Tables** | `users`, `refresh_tokens` |
| **Auth** | None (public) |

### Request Contract

```go
type VerifyOtpDTO struct {
    Email string `json:"email" binding:"required,email"`
    OTP   string `json:"otp"   binding:"required,len=6,numeric"`
}
```

| Param | Location | Type | Required | DB Column | Validation |
|-------|----------|------|:--------:|-----------|------------|
| `email` | body | string | ✓ | `users.email` | RFC 5322 |
| `otp` | body | string | ✓ | — | Exactly 6 digits |

### Response — 200 OK

**Headers:**
```
Set-Cookie: refreshToken=rt_{uuid}; HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth/refresh
```

```json
{
  "status": "success",
  "code": 200,
  "message": "Email verified successfully.",
  "data": {
    "access_token": "eyJhbGciOi...",
    "user": {
      "id": "usr_abc123",
      "email": "tanaka@example.com",
      "role": "customer",
      "locale": "ja"
    }
  }
}
```

### Handler Flow

```
Step 1: Parse & Bind → ValidateJSON[VerifyOtpDTO]
Step 2: Get OTP from Redis → key=otp:{email}
        → Not found: AUTH_OTP_EXPIRED (400)
Step 3: Compare OTP (constant-time)
        → Mismatch: increment attempt count in Redis
          → If attempts >= 5: set otp_block:{email} TTL=1800s, AUTH_OTP_BLOCKED (403)
          → Else: AUTH_OTP_INVALID (400)
Step 4: Activate user → UPDATE users SET status='active' WHERE email=$1
Step 5: Clear OTP from Redis → DEL otp:{email}
Step 6: Generate JWT + refresh token
Step 7: Set cookie + return tokens
```

### Errors

| HTTP | Code | Trigger |
|------|------|---------|
| 400 | `AUTH_OTP_INVALID` | Wrong OTP code |
| 400 | `AUTH_OTP_EXPIRED` | OTP expired (>10 min) or not found |
| 403 | `AUTH_OTP_BLOCKED` | 5+ wrong OTP attempts → blocked 30 min |

### Acceptance Criteria

| # | Test Case | Expected |
|---|-----------|----------|
| AC1 | Correct OTP within 10 min | 200 + tokens + user status='active' |
| AC2 | Wrong OTP | 400 `AUTH_OTP_INVALID`, attempts incremented |
| AC3 | Expired OTP | 400 `AUTH_OTP_EXPIRED` |
| AC4 | 5 wrong attempts | 403 `AUTH_OTP_BLOCKED` |

---

## API-01-04: Resend OTP

| Item | Value |
|------|-------|
| **API ID** | API-01-04 |
| **Method** | POST |
| **Path** | `/api/v1/auth/resend-otp` |
| **DB Tables** | — (Redis only) |
| **Auth** | None (public) |

### Request Contract

```go
type ResendOtpDTO struct {
    Email string `json:"email" binding:"required,email"`
}
```

| Param | Location | Type | Required | Validation |
|-------|----------|------|:--------:|------------|
| `email` | body | string | ✓ | RFC 5322 format |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "message": "Verification code resent.",
  "data": null
}
```

### Handler Flow

```
Step 1: Parse & Bind
Step 2: Rate limit check → INCR otp_rate:{email}
        → If count > 3 in 1 hour: SYS_RATE_LIMIT (429)
Step 3: Invalidate old OTP → DEL otp:{email}
Step 4: Generate new OTP (6 digits), store in Redis TTL=600s
Step 5: Queue email job → BullMQ 'send-otp-email'
Step 6: Return 200 (always success, even if email not found)
```

### Errors

| HTTP | Code | Trigger |
|------|------|---------|
| 429 | `SYS_RATE_LIMIT` | > 3 OTP sends in 1 hour |

---

## API-01-05: Login (Email + Password)

| Item | Value |
|------|-------|
| **API ID** | API-01-05 |
| **Method** | POST |
| **Path** | `/api/v1/auth/login` |
| **DB Tables** | `users`, `refresh_tokens` |
| **Auth** | None (public) |

### Request Contract

```go
type LoginDTO struct {
    Email      string `json:"email"      binding:"required,email"`
    Password   string `json:"password"   binding:"required,min=1"`
    RememberMe *bool  `json:"rememberMe" binding:"omitempty"`
}
```

| Param | Location | Type | Required | DB Column | Validation |
|-------|----------|------|:--------:|-----------|------------|
| `email` | body | string | ✓ | `users.email` | RFC 5322 |
| `password` | body | string | ✓ | `users.password_hash` | Min 1 char |
| `rememberMe` | body | boolean | | — | Optional; default `false`; affects cookie TTL |

**Router:**
```go
rg.POST("/auth/login",
    middleware.RateLimit("login", 10, 15*time.Minute),
    middleware.ValidateJSON[LoginDTO](common.CtxKeyDTO),
    handler.Login,
)
```

### Response — 200 OK

**Headers:**
```
Set-Cookie: refreshToken=rt_{uuid}; HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth/refresh
           Max-Age: 2592000 (if rememberMe) / 86400 (default)
```

```json
{
  "status": "success",
  "code": 200,
  "message": "Login successful.",
  "data": {
    "access_token": "eyJhbGciOi...",
    "user": {
      "id": "usr_abc123",
      "email": "tanaka@example.com",
      "full_name": "Tanaka Hiroshi",
      "role": "customer",
      "locale": "ja",
      "avatar_url": "https://cdn.nihonmart.jp/avatars/usr_abc123.jpg"
    }
  }
}
```

**Response → DB Mapping:**

| Response Field | Table | Column | Transform |
|----------------|-------|--------|-----------|
| `access_token` | — | — | JWT HS256, `sub`=users.id, `role`=role, `exp`=+3600s |
| `user.id` | `users` | `id` | Direct |
| `user.email` | `users` | `email` | Direct |
| `user.full_name` | `users` | `full_name` | Direct |
| `user.role` | `users` | `role` | Direct |
| `user.locale` | `users` | `locale` | Direct |
| `user.avatar_url` | `users` | `avatar_url` | Direct |

### Handler Flow

```
Step 1: Parse & Bind → ValidateJSON[LoginDTO]
Step 2: User lookup → SELECT * FROM users WHERE email = $1
        → Not found: AUTH_INVALID_CREDENTIALS (401)
Step 3: Check account status
        → status = 'inactive': AUTH_ACCOUNT_INACTIVE (403)
        → status = 'suspended' or 'deleted': AUTH_ACCOUNT_SUSPENDED (403)
Step 4: Account lockout check
        → failed_login_attempts >= 5 AND locked_until > NOW():
          AUTH_ACCOUNT_LOCKED (403) with retry_after
Step 5: Password verification → bcrypt.Compare(password, password_hash)
        → Mismatch:
          a. UPDATE users SET failed_login_attempts = failed_login_attempts + 1
          b. If failed_login_attempts >= 5: SET locked_until = NOW() + '15 min'
             → Queue 'send-lockout-alert' email
          c. Return AUTH_INVALID_CREDENTIALS (401)
Step 6: Reset lockout → UPDATE users SET failed_login_attempts=0,
        locked_until=NULL, last_login_at=NOW()
Step 7: Generate JWT (exp: 1hr) + refresh token
Step 8: Store refresh token → INSERT INTO refresh_tokens
Step 9: Set cookie (TTL based on rememberMe)
Step 10: Return 200 with tokens + user
```

### Action × Condition × Result

**Validation:**

| # | Condition | Error Code | HTTP |
|---|-----------|------------|------|
| V1 | `email` missing/invalid | `REQUIRED_FIELD` / `VAL_INVALID_FORMAT` | 400 |
| V2 | `password` missing | `REQUIRED_FIELD` | 400 |

**Business Logic:**

| # | Condition | Result |
|---|-----------|--------|
| B1 | Email not in users | `AUTH_INVALID_CREDENTIALS` (401) |
| B2 | User inactive | `AUTH_ACCOUNT_INACTIVE` (403) |
| B3 | User suspended/deleted | `AUTH_ACCOUNT_SUSPENDED` (403) |
| B4 | Account locked (5+ fails, within 15 min) | `AUTH_ACCOUNT_LOCKED` (403) |
| B5 | Wrong password, < 5 fails total | `AUTH_INVALID_CREDENTIALS` (401), increment counter |
| B6 | Wrong password, = 5th fail | `AUTH_INVALID_CREDENTIALS` (401), lock account |
| B7 | Correct password, no blocks | 200 OK with tokens |

**Edge Cases:**

| # | Scenario | Result |
|---|----------|--------|
| E1 | OAuth-only user (password_hash=NULL) attempts password login | `AUTH_INVALID_CREDENTIALS` (401) |
| E2 | Lockout expired (locked_until < NOW()) | Normal login proceeds |
| E3 | rememberMe=true | Refresh token cookie TTL = 30 days |
| E4 | rememberMe=false/absent | Refresh token cookie TTL = 24 hours |

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing email/password | — |
| 401 | `AUTH_INVALID_CREDENTIALS` | Wrong email or password | — |
| 403 | `AUTH_ACCOUNT_INACTIVE` | User status = 'inactive' | — |
| 403 | `AUTH_ACCOUNT_SUSPENDED` | User status = 'suspended'/'deleted' | — |
| 403 | `AUTH_ACCOUNT_LOCKED` | 5+ failed attempts | `{ "retry_after": 900, "locked_until": "ISO timestamp" }` |
| 429 | `SYS_RATE_LIMIT` | > 10 login attempts in 15 min from IP | — |

### Example

```
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "tanaka@example.com",
  "password": "SecurePass123",
  "rememberMe": true
}

→ 200 OK
Set-Cookie: refreshToken=rt_abc123; HttpOnly; Secure; SameSite=Strict; Max-Age=2592000
```

### Acceptance Criteria

| # | Test Case | Expected |
|---|-----------|----------|
| AC1 | Valid credentials | 200 with tokens |
| AC2 | Wrong password (1st-4th attempt) | 401 + counter incremented |
| AC3 | Wrong password (5th attempt) | 401 + account locked + lockout alert email |
| AC4 | Login while locked | 403 `AUTH_ACCOUNT_LOCKED` with retry_after |
| AC5 | Login after lockout expires | 200 normal login |
| AC6 | rememberMe=true | Cookie Max-Age=2592000 |
| AC7 | Inactive user | 403 `AUTH_ACCOUNT_INACTIVE` |
| AC8 | last_login_at updated | DB timestamp verified |

---

## API-01-06: Login with Google

| Item | Value |
|------|-------|
| **API ID** | API-01-06 |
| **Method** | POST |
| **Path** | `/api/v1/auth/login/google` |
| **DB Tables** | `users`, `refresh_tokens` |
| **Auth** | None (public) |

### Request Contract

```go
type GoogleLoginDTO struct {
    IDToken string `json:"idToken" binding:"required"`
}
```

| Param | Location | Type | Required | Validation |
|-------|----------|------|:--------:|------------|
| `idToken` | body | string | ✓ | Valid Google OAuth2 ID token |

### Response — 200 OK

Same format as API-01-05 Login.

### Handler Flow

```
Step 1: Parse & Bind → ValidateJSON[GoogleLoginDTO]
Step 2: Verify Google token → Google OAuth2Client.VerifyIDToken(idToken)
        → Invalid: AUTH_INVALID_CREDENTIALS (401)
Step 3: Extract { email, name, picture } from token payload
Step 4: User lookup → SELECT * FROM users WHERE email = $email
        → If not found:
          a. Create user: INSERT INTO users (id, email, full_name, avatar_url,
             auth_provider, google_id, status, role)
             VALUES (ULID, $email, $name, $picture, 'google', $googleId, 'active', 'customer')
          b. Emit event 'user.registered'
        → If found with auth_provider='local':
          Update google_id → user now has dual auth
        → If found with status='suspended'/'deleted':
          AUTH_ACCOUNT_SUSPENDED (403)
Step 5: Generate JWT + refresh token
Step 6: Set cookie + return tokens + user
```

### Errors

| HTTP | Code | Trigger |
|------|------|---------|
| 401 | `AUTH_INVALID_CREDENTIALS` | Invalid/expired Google token |
| 403 | `AUTH_ACCOUNT_SUSPENDED` | User suspended or deleted |

### Acceptance Criteria

| # | Test Case | Expected |
|---|-----------|----------|
| AC1 | Valid Google token, new user | 201 + new user created with google provider |
| AC2 | Valid token, existing user | 200 + login, google_id linked |
| AC3 | Invalid token | 401 |
| AC4 | Suspended user | 403 |

---

## API-01-07: Forgot Password

| Item | Value |
|------|-------|
| **API ID** | API-01-07 |
| **Method** | POST |
| **Path** | `/api/v1/auth/forgot-password` |
| **DB Tables** | `users` |
| **Auth** | None (public) |

### Request Contract

```go
type ForgotPasswordDTO struct {
    Email string `json:"email" binding:"required,email"`
}
```

| Param | Location | Type | Required | Validation |
|-------|----------|------|:--------:|------------|
| `email` | body | string | ✓ | RFC 5322 format |

### Response — 200 OK

> ⚠️ ALWAYS returns 200 regardless of whether email exists (prevents enumeration).

```json
{
  "status": "success",
  "code": 200,
  "message": "If the email is registered, password reset instructions have been sent.",
  "data": null
}
```

### Handler Flow

```
Step 1: Parse & Bind
Step 2: User lookup → SELECT id FROM users WHERE email = $1
        → Not found: return 200 anyway (security)
        → Found but status='deleted': return 200 anyway
Step 3: Generate reset token → UUID v4
Step 4: Store in Redis → key=reset:{token}, value=userId, TTL=1800s (30 min)
Step 5: Queue email → BullMQ 'send-reset-email' with link: /reset-password?token={token}
Step 6: Return 200
```

### Errors

| HTTP | Code | Trigger |
|------|------|---------|
| 400 | `REQUIRED_FIELD` | Missing email |
| 400 | `VAL_INVALID_FORMAT` | Invalid email format |
| 429 | `SYS_RATE_LIMIT` | > 3 requests/hour per email |

---

## API-01-08: Reset Password

| Item | Value |
|------|-------|
| **API ID** | API-01-08 |
| **Method** | POST |
| **Path** | `/api/v1/auth/reset-password` |
| **DB Tables** | `users`, `refresh_tokens` |
| **Auth** | None (public — token-based) |

### Request Contract

```go
type ResetPasswordDTO struct {
    Token           string `json:"token"           binding:"required,uuid"`
    NewPassword     string `json:"newPassword"     binding:"required,min=8,max=128"`
    ConfirmPassword string `json:"confirmPassword" binding:"required,eqfield=NewPassword"`
}
```

| Param | Location | Type | Required | Validation |
|-------|----------|------|:--------:|------------|
| `token` | body | string | ✓ | UUID v4 format |
| `newPassword` | body | string | ✓ | Min 8; ≥1 uppercase; ≥1 number |
| `confirmPassword` | body | string | ✓ | Must match newPassword |

### Response — 200 OK

Same format as Login (returns tokens + auto-login).

### Handler Flow

```
Step 1: Parse & Bind
Step 2: Validate token → GET reset:{token} from Redis
        → Not found / expired: AUTH_TOKEN_EXPIRED (400)
Step 3: Load user by userId from Redis value
Step 4: Check new password ≠ current password (bcrypt compare)
        → Same: VAL_SAME_PASSWORD (400)
Step 5: Hash new password → bcrypt(newPassword, 12 rounds)
Step 6: Update user → UPDATE users SET password_hash=$hash,
        failed_login_attempts=0, locked_until=NULL, updated_at=NOW()
Step 7: Invalidate all refresh tokens → UPDATE refresh_tokens
        SET revoked_at=NOW() WHERE user_id=$userId AND revoked_at IS NULL
Step 8: Delete reset token → DEL reset:{token}
Step 9: Generate new JWT + refresh token (auto-login)
Step 10: Return tokens
```

### Errors

| HTTP | Code | Trigger |
|------|------|---------|
| 400 | `AUTH_TOKEN_EXPIRED` | Token expired, used, or not found |
| 400 | `VAL_INVALID_FORMAT` | Password doesn't meet strength requirements |
| 400 | `VAL_SAME_PASSWORD` | New password same as current |
| 400 | `VAL_MISMATCH` | confirmPassword ≠ newPassword |

### Acceptance Criteria

| # | Test Case | Expected |
|---|-----------|----------|
| AC1 | Valid token + new password | 200 + password changed + auto-login |
| AC2 | Expired token | 400 `AUTH_TOKEN_EXPIRED` |
| AC3 | Same password | 400 `VAL_SAME_PASSWORD` |
| AC4 | All existing sessions revoked | refresh_tokens.revoked_at set for all user records |
| AC5 | Token single-use | Second reset with same token → 400 |

---

## API-01-09: Refresh Token

| Item | Value |
|------|-------|
| **API ID** | API-01-09 |
| **Method** | POST |
| **Path** | `/api/v1/auth/refresh` |
| **DB Tables** | `refresh_tokens` |
| **Auth** | Cookie-based (refreshToken) |

### Request Contract

No body. Refresh token read from `refreshToken` HttpOnly cookie.

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": {
    "access_token": "eyJhbGciOi..."
  }
}
```

**Headers:** New `refreshToken` cookie (rotation).

### Handler Flow

```
Step 1: Read refreshToken from cookie
        → Missing: AUTH_TOKEN_EXPIRED (401)
Step 2: Hash token → SHA-256, lookup in refresh_tokens
        → Not found or revoked_at IS NOT NULL or expires_at < NOW():
          AUTH_TOKEN_EXPIRED (401)
Step 3: Load user → verify still active
Step 4: Token rotation:
        a. Revoke old → UPDATE refresh_tokens SET revoked_at=NOW() WHERE id=$id
        b. Create new → INSERT refresh_tokens (...)
Step 5: Generate new JWT access token
Step 6: Set new refresh cookie + return access token
```

### Errors

| HTTP | Code | Trigger |
|------|------|---------|
| 401 | `AUTH_TOKEN_EXPIRED` | Missing, expired, or revoked refresh token |

---

## API-01-10: Logout

| Item | Value |
|------|-------|
| **API ID** | API-01-10 |
| **Method** | POST |
| **Path** | `/api/v1/auth/logout` |
| **DB Tables** | `refresh_tokens` |
| **Auth** | Cookie-based |

### Request Contract

No body. Refresh token from cookie.

### Response — 204 No Content

Clears `refreshToken` cookie.

### Handler Flow

```
Step 1: Read refreshToken from cookie
Step 2: Revoke → UPDATE refresh_tokens SET revoked_at=NOW()
        WHERE token_hash=SHA256($token) AND revoked_at IS NULL
Step 3: Clear cookie → Set-Cookie: refreshToken=; Max-Age=0
Step 4: Return 204
```

---

## API-01-11: Logout All Devices

| Item | Value |
|------|-------|
| **API ID** | API-01-11 |
| **Method** | POST |
| **Path** | `/api/v1/auth/logout-all` |
| **DB Tables** | `refresh_tokens` |
| **Auth** | Bearer JWT |

### Request Contract

No body. `Authorization: Bearer <accessToken>` required.

### Response — 204 No Content

### Handler Flow

```
Step 1: Extract userId from JWT
Step 2: Revoke all →
        UPDATE refresh_tokens SET revoked_at=NOW()
        WHERE user_id=$userId AND revoked_at IS NULL
Step 3: Clear current cookie
Step 4: Return 204
```

---

## API-01-12: Get Current User

| Item | Value |
|------|-------|
| **API ID** | API-01-12 |
| **Method** | GET |
| **Path** | `/api/v1/auth/me` |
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
    "role": "customer",
    "locale": "ja",
    "avatar_url": "https://cdn.nihonmart.jp/avatars/usr_abc123.jpg",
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
| `role` | `users` | `role` | Direct |
| `locale` | `users` | `locale` | Direct |
| `avatar_url` | `users` | `avatar_url` | Direct |
| `created_at` | `users` | `created_at` | ISO 8601 |

### Handler Flow

```
Step 1: Extract userId from JWT (sub claim)
Step 2: SELECT * FROM users WHERE id = $userId
Step 3: Return user profile (exclude password_hash, internal fields)
```

---

## API-01-13: List Active Sessions

| Item | Value |
|------|-------|
| **API ID** | API-01-13 |
| **Method** | GET |
| **Path** | `/api/v1/auth/sessions` |
| **DB Tables** | `refresh_tokens` |
| **Auth** | Bearer JWT |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": [
    {
      "id": "sess_001",
      "device": "Chrome on Windows",
      "ip": "203.0.113.1",
      "last_active": "2025-03-17T10:00:00Z",
      "is_current": true
    }
  ]
}
```

### Handler Flow

```
Step 1: Extract userId from JWT
Step 2: SELECT id, device_info, ip_address, created_at
        FROM refresh_tokens
        WHERE user_id=$userId AND revoked_at IS NULL AND expires_at > NOW()
        ORDER BY created_at DESC
Step 3: Mark current session (match current token hash)
Step 4: Return list
```

---

## API-01-14: Terminate Session

| Item | Value |
|------|-------|
| **API ID** | API-01-14 |
| **Method** | DELETE |
| **Path** | `/api/v1/auth/sessions/:sessionId` |
| **DB Tables** | `refresh_tokens` |
| **Auth** | Bearer JWT |

### Response — 204 No Content

### Handler Flow

```
Step 1: Extract userId from JWT
Step 2: Verify session belongs to user →
        SELECT id FROM refresh_tokens WHERE id=$sessionId AND user_id=$userId
        → Not found: 404
Step 3: Revoke → UPDATE refresh_tokens SET revoked_at=NOW() WHERE id=$sessionId
Step 4: Return 204
```

### Errors

| HTTP | Code | Trigger |
|------|------|---------|
| 404 | `NOT_FOUND` | Session not found or doesn't belong to user |

---

## Global: Rate Limits

| Endpoint | Limit | Window |
|---|---|---|
| `POST /auth/sso` | Infrastructure-level rate limit | Per-IP |
| `POST /auth/register` | 5 requests | 1 hour / IP |
| `POST /auth/login` | 10 requests | 15 min / IP |
| `POST /auth/login/google` | 10 requests | 15 min / IP |
| `POST /auth/forgot-password` | 3 requests | 1 hour / email |
| `POST /auth/resend-otp` | 3 requests | 1 hour / email |
| `POST /auth/refresh` | 30 requests | 1 min / user |

## Global: Headers

| Header | Description | Required |
|---|---|---|
| `Content-Type` | `application/json` | ✅ |
| `Accept-Language` | `ja` / `en` / `vi` — for error message localization | ❌ (default: `ja`) |
| `Authorization` | `Bearer <accessToken>` — for protected endpoints | ✅ (protected) |
| `X-Request-Id` | UUID trace ID for logging | ❌ (auto-generated) |
