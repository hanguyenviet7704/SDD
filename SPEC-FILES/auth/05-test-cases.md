# Auth Module — Test Cases

> Module: `auth`  
> Version: v1.0

---

## 1. Registration

### Happy Cases

| TC-ID | Scenario | Input | Expected |
|---|---|---|---|
| AUTH-TC-001 | Successful registration with valid email & password | `email: "new@test.com", password: "Secure123"` | 201, OTP sent via email |
| AUTH-TC-002 | Successful OTP verification | `otp: "123456"` (valid) | 200, accessToken + user returned, user status = active |
| AUTH-TC-003 | Successful OTP resend | `email: "new@test.com"` | 200, new OTP sent via email, old OTP invalidated |

### Edge Cases

| TC-ID | Scenario | Input | Expected |
|---|---|---|---|
| AUTH-TC-010 | Email already exists | `email: "existing@test.com"` | 409, `AUTH_EMAIL_TAKEN` |
| AUTH-TC-011 | Weak password (no uppercase) | `password: "secure123"` | 400, validation error |
| AUTH-TC-012 | Password too short (<8 chars) | `password: "Sec1"` | 400, validation error |
| AUTH-TC-013 | Confirm password mismatch | `password ≠ confirmPassword` | 400, validation error |
| AUTH-TC-014 | Invalid email format | `email: "not-an-email"` | 400, `VAL_INVALID_FORMAT` |

### Fail Cases

| TC-ID | Scenario | Input | Expected |
|---|---|---|---|
| AUTH-TC-020 | Wrong OTP | `otp: "000000"` (wrong) | 400, `AUTH_OTP_INVALID` |
| AUTH-TC-021 | Expired OTP (>10 min) | `otp: "123456"` (expired) | 400, `AUTH_OTP_EXPIRED` |
| AUTH-TC-022 | 5 wrong OTP attempts → block | 5 wrong attempts | 429, blocked for 30 min |
| AUTH-TC-023 | OTP resend >3 times/hour | 4th send request | 429, `SYS_RATE_LIMIT` |

---

## 2. Login

### Happy Cases

| TC-ID | Scenario | Input | Expected |
|---|---|---|---|
| AUTH-TC-030 | Successful login (email + password) | valid credentials | 200, accessToken + refreshToken cookie |
| AUTH-TC-031 | Successful login (Google OAuth) | valid Google ID token | 200, accessToken + user info |
| AUTH-TC-032 | Login with "Remember me" | `rememberMe: true` | refreshToken TTL = 30 days |
| AUTH-TC-033 | Login without "Remember me" | `rememberMe: false` | refreshToken TTL = 24 hours |

### Edge Cases

| TC-ID | Scenario | Input | Expected |
|---|---|---|---|
| AUTH-TC-040 | Correct email, wrong password (attempt 1-4) | wrong password | 401, `AUTH_INVALID_CREDENTIALS`, failedAttempts++ |
| AUTH-TC-041 | Non-existent email | `email: "no@test.com"` | 401, `AUTH_INVALID_CREDENTIALS` (no reveal) |
| AUTH-TC-042 | Inactive account (OTP not verified) | valid credentials but inactive | 401, require OTP verification |

### Fail Cases

| TC-ID | Scenario | Input | Expected |
|---|---|---|---|
| AUTH-TC-050 | 5th wrong password → lock account | wrong password 5th time | 403, `AUTH_ACCOUNT_LOCKED`, alert email sent |
| AUTH-TC-051 | Login while account is locked | valid credentials, locked | 403, `AUTH_ACCOUNT_LOCKED` + remaining time |
| AUTH-TC-052 | Login after 15 min lock → unlock | valid credentials, lock expired | 200, success, reset failedAttempts |
| AUTH-TC-053 | Google OAuth with invalid token | invalid idToken | 401, `AUTH_INVALID_CREDENTIALS` |

---

## 3. Forgot / Reset Password

### Happy Cases

| TC-ID | Scenario | Input | Expected |
|---|---|---|---|
| AUTH-TC-060 | Request reset — existing email | `email: "exist@test.com"` | 200, reset email sent |
| AUTH-TC-061 | Successful password reset | valid token + new password | 200, auto-login, all sessions revoked |

### Edge Cases

| TC-ID | Scenario | Input | Expected |
|---|---|---|---|
| AUTH-TC-070 | Request reset — non-existent email | `email: "no@test.com"` | 200 (always returns success) |
| AUTH-TC-071 | New password = old password | same password | 400, "New password must differ from old" |

### Fail Cases

| TC-ID | Scenario | Input | Expected |
|---|---|---|---|
| AUTH-TC-080 | Reset token expired (>30 min) | expired token | 400, `AUTH_TOKEN_EXPIRED` |
| AUTH-TC-081 | Reset token already used | used token | 400, `AUTH_TOKEN_EXPIRED` |
| AUTH-TC-082 | Reset request >3 times/hour | 4th request | 429, `SYS_RATE_LIMIT` |

---

## 4. Token Management

### Happy Cases

| TC-ID | Scenario | Input | Expected |
|---|---|---|---|
| AUTH-TC-090 | Successful token refresh | valid refresh token (cookie) | 200, new accessToken + rotated refreshToken |
| AUTH-TC-091 | Successful logout | POST /logout | 204, refreshToken revoked, cookie cleared |
| AUTH-TC-092 | Logout all devices | POST /logout-all | 204, all refreshTokens revoked |

### Fail Cases

| TC-ID | Scenario | Input | Expected |
|---|---|---|---|
| AUTH-TC-100 | Refresh with revoked token | revoked token | 401, `AUTH_TOKEN_EXPIRED` |
| AUTH-TC-101 | Refresh with expired token | expired token | 401, `AUTH_TOKEN_EXPIRED` |
| AUTH-TC-102 | API call with expired access token | expired JWT | 401, `AUTH_TOKEN_EXPIRED` |
| AUTH-TC-103 | API call without token | no Authorization header | 401, `AUTH_TOKEN_EXPIRED` |

---

## 5. UAT Scenarios

| TC-ID | End-to-End Scenario | Expected Result |
|---|---|---|
| AUTH-UAT-001 | Register → Receive OTP email → Verify → Login → View profile | Full flow succeeds, OTP ≤ 60s |
| AUTH-UAT-002 | Google login → View profile → Logout → Login again | OAuth flow succeeds |
| AUTH-UAT-003 | Forgot password → Click email link → Change password → Login with new password | Reset flow succeeds |
| AUTH-UAT-004 | 5 wrong logins → Locked → Wait 15 min → Login again | Lock/unlock works correctly |
