# NihonMart — Authentication & Authorization (Shared)

> Document: SDD-NM-2025-SHARED-04  
> Version: v1.0  
> Source: BRD-NM-2025-001 — UC-U01, UC-U02, UC-U03

---

## 1. Overview

NihonMart authentication uses **JWT-based authentication** combined with **Google OAuth 2.0** for social login. All APIs (except public endpoints) require a valid access token.

## 2. Token Strategy

### Access Token (JWT)

| Property | Value |
|---|---|
| Algorithm | RS256 |
| Expiry | 1 hour |
| Payload | `{ sub: userId, email, role, locale, iat, exp }` |
| Frontend Storage | Memory (React state) — NEVER in localStorage |
| Transmission | `Authorization: Bearer <token>` header |

### Refresh Token

| Property | Value |
|---|---|
| Format | Opaque random string (UUID v4) |
| Expiry | 30 days (if "Remember me"), 24 hours (if not) |
| Frontend Storage | HTTPOnly, Secure, SameSite=Strict cookie |
| Backend Storage | Database table `refresh_tokens` |
| Rotation | Every use → issue new token, revoke old one |

### Token Refresh Flow

```
Client                          Server
  │                                │
  ├── API call (expired token) ──► │
  │ ◄── 401 Unauthorized ──────── │
  │                                │
  ├── POST /api/v1/auth/refresh ─► │ (send refresh token via cookie)
  │ ◄── { accessToken } ───────── │ (new refresh token in cookie)
  │                                │
  ├── Retry original request ────► │
  │ ◄── 200 OK ───────────────── │
```

## 3. Login Methods

### 3.1 Email + Password

- Password hashed with **bcrypt** (salt rounds: 12)
- Minimum 8 characters, must include uppercase + number
- After 5 failed attempts → lock account for 15 minutes + alert email
- Counter resets after successful login

### 3.2 Google OAuth 2.0

- Flow: Authorization Code Grant
- Scopes: `openid`, `email`, `profile`
- If email doesn't exist → auto-create new account
- If email already exists → link with existing account (after confirmation)

### 3.3 OTP Verification

- 6 random digits
- Expiry: 10 minutes
- Delivery: email (primary) or SMS (secondary)
- Max 3 resends per hour
- Max 5 failed attempts → block for 30 minutes

## 4. Session Management

| Item | Rule |
|---|---|
| Concurrent sessions | Max 5 devices per account |
| Session display | User can view list of logged-in devices |
| Remote logout | User can log out a specific device remotely |
| Force logout | Admin can force logout any user |
| Password change | Revoke all refresh tokens on password change |

## 5. Password Reset Flow

1. User enters email → `POST /api/v1/auth/forgot-password`
2. Server generates **reset token** (UUID, single-use, expires in 30 min)
3. Send email with link: `https://nihonmart.jp/reset-password?token=xxx`
4. User clicks link → enters new password (must differ from old password)
5. Server verifies token → updates password → auto-login → revokes all sessions

## 6. Authorization Headers

```http
# Authenticated request
GET /api/v1/orders HTTP/1.1
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
Accept-Language: ja
X-Currency: JPY

# Public request (no token needed)
GET /api/v1/products HTTP/1.1
Accept-Language: ja
X-Currency: JPY
```

## 7. Public vs Protected Endpoints

| Type | Endpoint Pattern | Requirement |
|---|---|---|
| Public | `GET /products`, `GET /categories`, `POST /auth/login` | No token needed |
| Authenticated | `GET /orders`, `POST /cart`, `PUT /profile` | Valid access token |
| Admin only | `POST /admin/*`, `DELETE /products/*` | Access token + admin/staff role |

## 8. Middleware Chain

```
Request
  │
  ├── 1. Rate Limiter (Redis)
  ├── 2. CORS check
  ├── 3. Auth Middleware (verify JWT, attach user to request)
  ├── 4. Role Guard (check permission)
  ├── 5. Validation (Zod schema)
  ├── 6. Controller → Service → Repository
  └── 7. Error Handler (catch & format)
```
