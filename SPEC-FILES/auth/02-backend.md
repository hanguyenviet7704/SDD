# Auth Module — Backend

> Module: `auth`  
> Version: v2.0 — API-01-01 Format  
> Inherits: API_COMMON_V2.4.MD

---

## 1. Service Layer

### `AuthService`

| Method | API ID | Description |
|---|---|---|
| `SSOLogin` | API-01-01 | SSO via SAML Entra ID |
| `Register` | API-01-02 | New account registration |
| `VerifyOtp` | API-01-03 | Verify registration OTP |
| `ResendOtp` | API-01-04 | Resend OTP |
| `Login` | API-01-05 | Email + password login |
| `LoginWithGoogle` | API-01-06 | Google OAuth login |
| `ForgotPassword` | API-01-07 | Send reset link |
| `ResetPassword` | API-01-08 | Set new password |
| `RefreshToken` | API-01-09 | Rotate access token |
| `Logout` | API-01-10 | Logout current device |
| `LogoutAll` | API-01-11 | Logout all devices |
| `GetMe` | API-01-12 | Get current user |
| `ListSessions` | API-01-13 | List active sessions |
| `TerminateSession` | API-01-14 | Remote logout |

---

## 2. SQL Queries

### 2.1 User Queries

```sql
-- sqlSelectUserByEmail (includes org JOIN for SSO)
SELECT u.id, u.user_code, u.email, u.full_name, u.user_role, u.org_id,
       u.is_active, u.delete_flag, u.start_date, u.end_date,
       u.password_hash, u.auth_provider, u.google_id,
       u.role, u.status, u.failed_login_attempts, u.locked_until,
       u.last_login_at, u.locale, u.avatar_url,
       o.dept_code, o.dept_name
FROM users u
LEFT JOIN organizations o ON u.org_id = o.id
WHERE u.email = $1
LIMIT 1

-- sqlSelectUserById
SELECT id, email, full_name, phone, role, status, locale, avatar_url, created_at
FROM users
WHERE id = $1

-- sqlCreateUser
INSERT INTO users
  (id, email, password_hash, auth_provider, google_id, full_name,
   role, status, locale, failed_login_attempts, created_at, updated_at)
VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, 0, NOW(), NOW())
RETURNING id

-- sqlUpdateLoginSuccess
UPDATE users
SET failed_login_attempts = 0,
    locked_until = NULL,
    last_login_at = NOW(),
    updated_at = NOW()
WHERE id = $1

-- sqlIncrementFailedLogin
UPDATE users
SET failed_login_attempts = failed_login_attempts + 1,
    updated_at = NOW()
WHERE id = $1
RETURNING failed_login_attempts

-- sqlLockAccount
UPDATE users
SET locked_until = NOW() + INTERVAL '15 minutes',
    updated_at = NOW()
WHERE id = $1

-- sqlUpdatePassword
UPDATE users
SET password_hash = $2,
    failed_login_attempts = 0,
    locked_until = NULL,
    updated_at = NOW()
WHERE id = $1

-- sqlActivateUser
UPDATE users
SET status = 'active',
    updated_at = NOW()
WHERE email = $1 AND status = 'inactive'

-- sqlCheckEmailExists
SELECT COUNT(*) FROM users WHERE email = $1
```

### 2.2 Refresh Token Queries

```sql
-- sqlCreateRefreshToken
INSERT INTO refresh_tokens
  (id, user_id, token_hash, device_info, ip_address, expires_at, created_at)
VALUES ($1, $2, $3, $4, $5, $6, NOW())

-- sqlFindRefreshToken
SELECT id, user_id, expires_at, revoked_at
FROM refresh_tokens
WHERE token_hash = $1
LIMIT 1

-- sqlRevokeRefreshToken
UPDATE refresh_tokens
SET revoked_at = NOW()
WHERE id = $1

-- sqlRevokeAllUserTokens
UPDATE refresh_tokens
SET revoked_at = NOW()
WHERE user_id = $1 AND revoked_at IS NULL

-- sqlListActiveSessions
SELECT id, device_info, ip_address, created_at
FROM refresh_tokens
WHERE user_id = $1
  AND revoked_at IS NULL
  AND expires_at > NOW()
ORDER BY created_at DESC

-- sqlFindSessionByIdAndUser
SELECT id FROM refresh_tokens
WHERE id = $1 AND user_id = $2 AND revoked_at IS NULL
```

### 2.3 SSO / Login History Queries

```sql
-- sqlCountRecentFailedLogins
SELECT COUNT(*) FROM login_history
WHERE user_id = $1
  AND login_result = 'FAILURE'
  AND login_timestamp > NOW() - INTERVAL '15 minutes'

-- sqlInsertLoginHistory
INSERT INTO login_history
  (login_id, user_id, username, login_timestamp, login_result,
   failure_reason, ip_address, user_agent, session_id,
   sso_provider, sso_transaction_id)
VALUES ($1, $2, $3, NOW(), $4, $5, $6, $7, $8, $9, $10)
```

### 2.4 Filter → WHERE Mapping

N/A (auth endpoints are not list endpoints with dynamic filters).

### 2.5 Sortable Fields

N/A.

---

## 3. Indexes

| Index | Table | Columns | Purpose | API |
|-------|-------|---------|---------|----|
| `users_pkey` | `users` | `id` | PK | All |
| `users_email_unique` | `users` | `email` | User lookup | API-01-01 to 08 |
| `users_google_id_idx` | `users` | `google_id` | Google OAuth lookup | API-01-06 |
| `users_status_idx` | `users` | `status` | Status filter | API-01-05 |
| `refresh_tokens_token_hash_idx` | `refresh_tokens` | `token_hash` | Token lookup | API-01-09,10 |
| `refresh_tokens_user_id_idx` | `refresh_tokens` | `user_id` | Session listing | API-01-11,13 |
| `refresh_tokens_expires_at_idx` | `refresh_tokens` | `expires_at` | Cleanup | Cron |
| `idx_login_history_user_timestamp` | `login_history` | `user_id, login_timestamp` | Lockout check | API-01-01 |

---

## 4. Redis Keys

| Key Pattern | Value | TTL | Purpose | API |
|---|---|---|---|---|
| `otp:{email}` | `{ code: "123456", attempts: 0 }` | 600s | OTP storage | API-01-03 |
| `otp_rate:{email}` | Counter | 3600s | OTP send rate limit | API-01-04 |
| `otp_block:{email}` | `1` | 1800s | Block after 5 wrong OTPs | API-01-03 |
| `reset:{token}` | `userId` | 1800s | Password reset token | API-01-08 |

---

## 5. i18n Keys

| Key Constant | en | ja |
|---|---|---|
| `i18n.LoginSuccess` | Login successful. | ログインに成功しました。 |
| `i18n.RegisterSuccess` | Verification code sent to your email. | 確認コードをメールに送信しました。 |
| `i18n.OtpVerified` | Email verified successfully. | メール認証が完了しました。 |
| `i18n.OtpResent` | Verification code resent. | 確認コードを再送信しました。 |
| `i18n.PasswordResetSent` | If the email is registered, password reset instructions have been sent. | パスワードリセットの手順をメールに送信しました。 |
| `i18n.PasswordResetSuccess` | Password has been reset successfully. | パスワードがリセットされました。 |
| `i18n.ErrSSOInvalidAssertion` | SSO authentication failed. | SSO認証に失敗しました。 |
| `i18n.ErrSSOUserNotFound` | This account is not registered in the system. | このアカウントはシステムに登録されていません。 |
| `i18n.ErrUserInactive` | Account is deactivated. | アカウントが無効化されています。 |
| `i18n.ErrUserNoRole` | No system role assigned. Contact Administrator. | システムの役割が割り当てられていません。管理者に連絡してください。 |
| `i18n.ErrAccountLocked` | Account locked. Please retry after 15 minutes. | アカウントがロックされています。15分後に再試行してください。 |
| `i18n.ErrMaxSessions` | Maximum concurrent sessions reached. | 同時接続数の上限に達しました。 |
| `i18n.ErrInvalidCredentials` | Invalid email or password. | メールアドレスまたはパスワードが正しくありません。 |
| `i18n.ErrEmailTaken` | Email is already registered. | このメールアドレスは既に登録されています。 |
| `i18n.ErrOtpInvalid` | Invalid verification code. | 確認コードが正しくありません。 |
| `i18n.ErrOtpExpired` | Verification code has expired. | 確認コードの有効期限が切れています。 |
| `i18n.ErrTokenExpired` | Token has expired or been used. | トークンの有効期限が切れているか、使用済みです。 |

---

## 6. Job Queue (BullMQ)

| Job Name | Queue | Trigger | Action | Retry |
|---|---|---|---|---|
| `send-otp-email` | `email` | API-01-02, API-01-04 | Send OTP via SendGrid/SES | 3x, backoff 30s |
| `send-reset-email` | `email` | API-01-07 | Send reset link email | 3x, backoff 30s |
| `send-lockout-alert` | `email` | API-01-05 (5th fail) | Account locked alert | 3x |
| `send-welcome-email` | `email` | API-01-03 (verified) | Welcome after verification | 3x |

---

## 7. Event Emission

| Event | Trigger | Payload | Listeners |
|---|---|---|---|
| `user.registered` | API-01-02 | `{ userId, email }` | Analytics, welcome email |
| `user.verified` | API-01-03 | `{ userId, email }` | Analytics |
| `user.login` | API-01-05, 06 | `{ userId, method, ip }` | Audit log |
| `user.login.sso` | API-01-01 | `{ userId, ssoProvider, sessionId, redirectUrl }` | Audit log, login_history |
| `user.login.sso.failed` | API-01-01 | `{ email, reason, ip }` | Audit log, lockout check |
| `user.session.forced` | API-01-01 | `{ userId, terminatedSessionId }` | Audit log |
| `user.password.reset` | API-01-08 | `{ userId }` | Audit log, revoke sessions |
| `user.locked` | API-01-05 | `{ userId, lockedUntil }` | Audit log, admin notification |
| `user.session.terminated` | API-01-14 | `{ userId, sessionId }` | Audit log |

---

## 8. Security Measures

| Category | Implementation | Related APIs |
|---|---|---|
| Password hashing | bcrypt, 12 salt rounds | API-01-02, 05, 08 |
| Token storage | Refresh token hash (SHA-256) in DB | API-01-09 |
| OTP storage | Redis with TTL (not in DB) | API-01-03, 04 |
| SSO signing | JWT RS256 (asymmetric) | API-01-01 |
| Cookie security | HttpOnly, Secure, SameSite=Strict | All login APIs |
| SAML verification | Signature + timestamp + audience | API-01-01 |
| Brute force (password) | 5 fails → lock 15 min + email alert | API-01-05 |
| Brute force (SSO) | 5 SAML failures → lock 15 min (login_history) | API-01-01 |
| Concurrent sessions | Max 3, force-login to terminate oldest | API-01-01 |
| OTP rate limit | 3 sends/hour per email | API-01-04 |
| OTP brute force | 5 wrong OTPs → block 30 min | API-01-03 |
| Reset token | UUID v4, single-use, 30 min TTL | API-01-08 |
| Timing attack | Constant-time for password + OTP compare | API-01-03, 05 |
| Email enumeration | Forgot-password always returns 200 | API-01-07 |
| Audit logging | All auth events recorded | All |

---

## 9. Cron Jobs

| Job | Schedule | Action |
|---|---|---|
| `cleanup-expired-tokens` | Daily 03:00 | DELETE FROM refresh_tokens WHERE expires_at < NOW() - INTERVAL '7 days' |
| `cleanup-login-history` | Monthly 1st | DELETE FROM login_history WHERE login_timestamp < NOW() - INTERVAL '90 days' |
