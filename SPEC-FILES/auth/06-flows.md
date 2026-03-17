# Auth Module — Flows

> Module: `auth`  
> Version: v1.0

---

## 1. Registration Flow

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant API as API Server
    participant DB as PostgreSQL
    participant Redis as Redis
    participant Email as Email Service

    User->>FE: Enter email, password
    FE->>FE: Client-side validation
    FE->>API: POST /auth/register
    API->>DB: Check email unique
    alt Email already exists
        API-->>FE: 409 AUTH_EMAIL_TAKEN
        FE-->>User: Show error
    else Email valid
        API->>DB: Create user (status: inactive)
        API->>Redis: Store OTP (TTL: 10min)
        API->>Email: Queue send OTP email
        API-->>FE: 201 Success
        FE-->>User: Navigate to OTP page

        User->>FE: Enter OTP
        FE->>API: POST /auth/verify-otp
        API->>Redis: Validate OTP
        alt OTP correct
            API->>DB: Update user status → active
            API->>DB: Create refresh_token
            API-->>FE: 200 { accessToken, user }
            FE-->>User: Redirect Homepage
        else OTP wrong
            API-->>FE: 400 AUTH_OTP_INVALID
            FE-->>User: Show error
        end
    end
```

## 2. Login Flow

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant API as API Server
    participant DB as PostgreSQL

    User->>FE: Enter email, password
    FE->>API: POST /auth/login
    API->>DB: Find user by email
    
    alt User not found
        API-->>FE: 401 AUTH_INVALID_CREDENTIALS
    else User exists
        API->>API: Check account locked?
        alt Currently locked
            API-->>FE: 403 AUTH_ACCOUNT_LOCKED
        else Not locked
            API->>API: Compare password (bcrypt)
            alt Wrong password
                API->>DB: Increment failedLoginAttempts
                alt Attempts >= 5
                    API->>DB: Set lockedUntil = now + 15min
                    API->>Email: Queue lock alert email
                end
                API-->>FE: 401 AUTH_INVALID_CREDENTIALS
            else Correct password
                API->>DB: Reset failedAttempts = 0
                API->>DB: Update lastLoginAt
                API->>DB: Create refresh_token
                API-->>FE: 200 { accessToken, user } + Set-Cookie
                FE-->>User: Redirect Homepage
            end
        end
    end
```

## 3. Google OAuth Flow

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant Google as Google OAuth
    participant API as API Server
    participant DB as PostgreSQL

    User->>FE: Click "Sign in with Google"
    FE->>Google: Redirect to Google Authorization
    Google-->>User: Consent screen
    User->>Google: Authorize
    Google-->>FE: Authorization code
    FE->>Google: Exchange code → ID token
    Google-->>FE: ID token
    FE->>API: POST /auth/login/google { idToken }
    API->>Google: Verify ID token
    Google-->>API: { email, name, picture }
    API->>DB: Find user by email
    alt User not found
        API->>DB: Create new user (active, provider=google)
    end
    API->>DB: Create refresh_token
    API-->>FE: 200 { accessToken, user } + Set-Cookie
    FE-->>User: Redirect Homepage
```

## 4. Password Reset Flow

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant API as API Server
    participant Redis as Redis
    participant Email as Email Service
    participant DB as PostgreSQL

    User->>FE: Enter email
    FE->>API: POST /auth/forgot-password
    API->>DB: Find user by email
    Note over API: Always return 200 (even if email not found)
    alt Email exists
        API->>Redis: Store reset token (TTL: 30min)
        API->>Email: Queue reset email
    end
    API-->>FE: 200 "Instructions sent"

    Note over User: User opens email, clicks link
    User->>FE: Open /reset-password?token=xxx
    User->>FE: Enter new password
    FE->>API: POST /auth/reset-password
    API->>Redis: Validate & consume token
    alt Token valid
        API->>API: Check new ≠ old password
        API->>DB: Update password_hash
        API->>DB: Revoke ALL refresh_tokens
        API->>DB: Create new refresh_token
        API-->>FE: 200 { accessToken, user }
        FE-->>User: Auto-login, redirect homepage
    else Token expired / already used
        API-->>FE: 400 AUTH_TOKEN_EXPIRED
        FE-->>User: Show error, resend link
    end
```

## 5. Token Refresh Flow (Token Rotation)

```mermaid
sequenceDiagram
    actor FE as Frontend
    participant API as API Server
    participant DB as PostgreSQL

    Note over FE: Access token expired
    FE->>API: POST /auth/refresh (refreshToken in cookie)
    API->>DB: Find refresh_token by hash
    alt Token valid & not expired
        API->>DB: Revoke old token
        API->>DB: Create new refresh_token
        API-->>FE: 200 { accessToken } + Set-Cookie (new RT)
        FE->>FE: Retry original request
    else Token invalid / expired / revoked
        API-->>FE: 401 AUTH_TOKEN_EXPIRED
        FE->>FE: Clear auth state
        FE-->>FE: Redirect /login
    end
```

## 6. Account Lockout Flow

```mermaid
flowchart TD
    A[User enters wrong password] --> B{failedAttempts < 5?}
    B -->|Yes| C[Increment counter]
    C --> D[Return 401]
    B -->|No - 5th attempt| E[Set lockedUntil = now + 15min]
    E --> F[Queue alert email]
    F --> G[Return 403 ACCOUNT_LOCKED]
    
    H[User tries to login] --> I{lockedUntil > now?}
    I -->|Still locked| J[Return 403 + remaining time]
    I -->|Lock expired| K[Allow retry]
    K --> L{Correct password?}
    L -->|Yes| M[Reset counter = 0, login successful]
    L -->|No| A
```
