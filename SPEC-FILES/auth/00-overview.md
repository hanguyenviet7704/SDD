# Auth Module — Overview

> Module: `auth`  
> Version: v1.0  
> Source: BRD-NM-2025-001 — UC-U01, UC-U02, UC-U03

---

## 1. Module Description

The **Auth** module handles all authentication flows in the NihonMart system, including account registration, login, OTP verification, Google OAuth, password reset, and session management.

## 2. Scope

### ✅ In-Scope

- New account registration (email + password)
- OTP verification (email/SMS)
- Email + password login
- Google OAuth 2.0 login
- Forgot / Reset password
- Refresh token
- Logout (single device / all devices)
- Account lockout after 5 failed login attempts

### ❌ Out-of-Scope

- LINE / Facebook / other social login
- 2FA (Two-Factor Authentication) — considered for Phase 2
- SSO with external systems

## 3. Related Modules

| Module | Relationship |
|---|---|
| `user` | Auth creates user record on successful registration |
| `_shared/04-auth-shared` | JWT strategy, token format, middleware chain |
| `_shared/06-permission-model` | Role assignment on account creation |

## 4. Business Rules

| # | Rule | Source |
|---|---|---|
| BR-A01 | Password minimum 8 characters, must include uppercase and number | UC-U01 |
| BR-A02 | OTP is 6 digits, expires in 10 minutes | UC-U01 |
| BR-A03 | After 5 wrong passwords → lock for 15 minutes + alert email | UC-U02 |
| BR-A04 | Session: 30 days (remember me), 24 hours (no remember me) | UC-U02 |
| BR-A05 | Password reset link is single-use, expires in 30 minutes | UC-U03 |
| BR-A06 | New password must differ from old password | UC-U03 |
| BR-A07 | Email must be unique | BRD 8.1 |
| BR-A08 | Max 3 OTP resends per hour | Auth spec |
| BR-A09 | Max 5 wrong OTP attempts → block for 30 minutes | Auth spec |
