# Auth Module — Frontend

> Module: `auth`  
> Version: v2.0 — Aligned with design.md and API-01-01 format

---

> **Visual Design**: Wireframes, layout specs, animations in [`design.md`](./design.md)  
> **API Contract**: DTOs, responses, errors in [`03-api.md`](./03-api.md)

## 1. Pages

### 1.1 Login — `/[locale]/login`

| Item | Detail |
|---|---|
| Route | `/ja/login`, `/en/login`, `/vi/login` |
| Auth | Guest only (redirect if already logged in → homepage) |
| API | `API-01-05` POST `/auth/login` |
| Layout | Center card (480px max-width), single column |

**Form Fields:**

| Field | Type | Component | Validation | Error Message |
|---|---|---|---|---|
| Email | `email` | `<Input>` | Required; RFC 5322; max 255 | "Invalid email format" |
| Password | `password` | `<PasswordInput>` | Required; min 1 char | "Password is required" |
| Remember me | `checkbox` | `<Checkbox>` | — | — |

**API Call:**

```typescript
const response = await api.post('/auth/login', {
  email, password, rememberMe
});
// Success: store accessToken → redirect
// Cookies: refreshToken set automatically (HttpOnly)
```

**UI States → API Mapping:**

| State | Trigger | API Response | Frontend Action |
|---|---|---|---|
| Default | Page load | — | Show form + Google/SSO buttons + links |
| Loading | Submit click | — | Button → spinner + disabled, inputs disabled |
| Success | Valid login | `200` → `{ access_token, user }` | Store token → redirect to `returnUrl` or homepage |
| Invalid credentials | Wrong email/pw | `401 AUTH_INVALID_CREDENTIALS` | Inline error: "Invalid email or password" |
| Account locked | 5+ failures | `403 AUTH_ACCOUNT_LOCKED` | Red alert with `retry_after` countdown |
| Account inactive | Not verified | `403 AUTH_ACCOUNT_INACTIVE` | Alert: "Please verify your email first" + resend link |
| Rate limited | Too many tries | `429 SYS_RATE_LIMIT` | Toast: "Too many attempts. Please try again later." |
| Network error | Request fails | — | Toast: "Connection error. Please try again." |

**SSO Login Button:**

| Item | Detail |
|---|---|
| Label | "Sign in with SSO" |
| API | `API-01-01` POST `/auth/sso` |
| Flow | Click → redirect to Entra ID → SAML callback → POST /auth/sso with saml_response |
| Max Sessions (409) | Show dialog: "You have 3 active sessions. Force login?" with session list → re-call with `force: true` |

**Links:**
- "Don't have an account? Register" → `/[locale]/register`
- "Forgot password?" → `/[locale]/forgot-password`

---

### 1.2 Register — `/[locale]/register`

| Item | Detail |
|---|---|
| Route | `/ja/register`, `/en/register`, `/vi/register` |
| Auth | Guest only |
| API | `API-01-02` POST `/auth/register` |

**Form Fields:**

| Field | Type | Component | Validation | Error Message |
|---|---|---|---|---|
| Email | `email` | `<Input>` | Required; RFC 5322; max 255 | "Invalid email format" |
| Password | `password` | `<PasswordInput>` + `<PasswordStrength>` | Required; min 8; ≥1 uppercase; ≥1 number | "At least 8 characters required", "Must contain an uppercase letter", "Must contain a number" |
| Confirm Password | `password` | `<PasswordInput>` | Required; must match password | "Passwords do not match" |
| Accept Terms | `checkbox` | `<Checkbox>` | Must be checked | "You must accept the terms" |

**Client-Side Validation (Zod):**

```typescript
const registerSchema = z.object({
  email: z.string().email('Invalid email format'),
  password: z.string()
    .min(8, 'At least 8 characters required')
    .regex(/[A-Z]/, 'Must contain an uppercase letter')
    .regex(/[0-9]/, 'Must contain a number'),
  confirmPassword: z.string(),
  acceptTerms: z.literal(true, {
    errorMap: () => ({ message: 'You must accept the terms' })
  }),
}).refine(data => data.password === data.confirmPassword, {
  message: 'Passwords do not match',
  path: ['confirmPassword'],
});
```

**UI States → API Mapping:**

| State | API Response | Frontend Action |
|---|---|---|
| Default | — | Show form + login link + Google button |
| Loading | — | Button → spinner, inputs disabled |
| Success | `201` → `{ user_id }` | Redirect to `/[locale]/verify-otp?email={masked}` |
| Email taken | `409 AUTH_EMAIL_TAKEN` | Inline error below email: "Email is already registered" |
| Validation error | `400 VAL_*` | Inline error below each invalid field |
| Rate limited | `429` | Toast: "Too many registrations. Please try again later." |

---

### 1.3 OTP Verification — `/[locale]/verify-otp`

| Item | Detail |
|---|---|
| Route | `/ja/verify-otp?email=...` |
| Auth | Only accessible after register or resend-otp |
| API | `API-01-03` POST `/auth/verify-otp`, `API-01-04` POST `/auth/resend-otp` |

**Components:**

| Component | Spec |
|---|---|
| OTP Input | 6 cells, `48x56px` each, auto-focus next, backspace → previous |
| Masked email | `t***@example.com` |
| Countdown | 10 min timer, shows remaining time |
| Resend button | Disabled 60s cooldown → "Resend Code (45s)" then "Resend Code" |
| Auto-submit | Triggers on 6th digit entered |

**UI States → API Mapping:**

| State | API Response | Frontend Action |
|---|---|---|
| Default | — | 6 empty cells + masked email + countdown |
| Verifying | — | Cells disabled, spinner below |
| Success (verify) | `200` → `{ access_token, user }` | Green flash → redirect to homepage |
| Wrong code | `400 AUTH_OTP_INVALID` | Shake animation, clear cells, focus first, attempts remaining hint |
| Expired | `400 AUTH_OTP_EXPIRED` | "Code expired" message + "Resend Code" button highlighted |
| Blocked | `403 AUTH_OTP_BLOCKED` | "Too many attempts. Please wait 30 minutes." |
| Resend success | `200` (resend) | Toast: "New code sent" + reset countdown |
| Resend rate limit | `429` | Toast: "Maximum resend limit reached. Try again later." |

---

### 1.4 Forgot Password — `/[locale]/forgot-password`

| Item | Detail |
|---|---|
| Route | `/ja/forgot-password` |
| Auth | Guest only |
| API | `API-01-07` POST `/auth/forgot-password` |

**Form:** Single email input + submit button.

**UI States → API Mapping:**

| State | API Response | Frontend Action |
|---|---|---|
| Default | — | Email input + "Send Reset Link" button |
| Loading | — | Button → spinner |
| Success | `200` (always) | Switch to confirmation view: ✉ icon + "Instructions sent to {masked email}" |
| Validation error | `400` | Inline error below email field |

> ⚠ API always returns 200 regardless of email existence (prevents enumeration). Frontend always shows success.

---

### 1.5 Reset Password — `/[locale]/reset-password?token=xxx`

| Item | Detail |
|---|---|
| Route | `/ja/reset-password?token={uuid}` |
| Auth | Token-based (not JWT) |
| API | `API-01-08` POST `/auth/reset-password` |

**Form Fields:**

| Field | Type | Component | Validation | Error Message |
|---|---|---|---|---|
| New Password | `password` | `<PasswordInput>` + `<PasswordStrength>` | Min 8; ≥1 uppercase; ≥1 number | Same as register |
| Confirm Password | `password` | `<PasswordInput>` | Must match | "Passwords do not match" |

**UI States → API Mapping:**

| State | API Response | Frontend Action |
|---|---|---|
| Default | — | Password form (token read from URL query) |
| Loading | — | Button → spinner |
| Success | `200` → `{ access_token, user }` | Auto-login → redirect to homepage + toast "Password reset successfully" |
| Token expired | `400 AUTH_TOKEN_EXPIRED` | Error page: "This reset link has expired or been used" + "Request new link" button |
| Same password | `400 VAL_SAME_PASSWORD` | Inline error: "New password must differ from current" |

---

## 2. Components

| Component | Description | Props | Used In |
|---|---|---|---|
| `LoginForm` | Email + password login | `onSuccess`, `onError` | 1.1 |
| `RegisterForm` | Registration form with validation | `onSuccess` | 1.2 |
| `OtpInput` | 6-cell OTP input, auto-focus | `length`, `onComplete`, `disabled` | 1.3 |
| `GoogleOAuthButton` | "Sign in with Google" button | `onSuccess`, `onError` | 1.1, 1.2 |
| `SSOLoginButton` | "Sign in with SSO" button | `onSuccess`, `onMaxSessions` | 1.1 |
| `PasswordInput` | Password with visibility toggle | `value`, `onChange`, `error` | 1.2, 1.5 |
| `PasswordStrength` | Strength indicator bar (4 levels) | `password` | 1.2, 1.5 |
| `AuthCard` | Layout wrapper for auth pages | `title`, `subtitle`, `children` | All |
| `MaxSessionsDialog` | Force login confirmation modal | `sessions`, `onForce`, `onCancel` | 1.1 (SSO) |

---

## 3. State Management

### Zustand Store: `useAuthStore`

```typescript
interface AuthState {
  // State
  user: User | null;
  accessToken: string | null;
  isAuthenticated: boolean;
  isLoading: boolean;

  // Actions matching API IDs
  login: (dto: LoginDTO) => Promise<void>;              // API-01-05
  loginWithGoogle: (credential: string) => Promise<void>; // API-01-06
  ssoLogin: (samlResponse: string, force?: boolean) => Promise<SSOResult>; // API-01-01
  register: (dto: RegisterDTO) => Promise<void>;        // API-01-02
  logout: () => Promise<void>;                           // API-01-10
  logoutAll: () => Promise<void>;                        // API-01-11
  refreshToken: () => Promise<void>;                     // API-01-09
  setUser: (user: User) => void;
  clearAuth: () => void;
}

interface SSOResult {
  success: boolean;
  redirectUrl?: string;
  maxSessions?: ActiveSession[]; // when 409
}
```

### React Query Keys

| Key | Endpoint | API ID | Stale Time |
|---|---|---|---|
| `['auth', 'me']` | `GET /auth/me` | API-01-12 | 5 min |
| `['auth', 'sessions']` | `GET /auth/sessions` | API-01-13 | 1 min |

---

## 4. Error Handling (Frontend → API Code Mapping)

| API Error Code | HTTP | Frontend Action |
|---|---|---|
| `AUTH_INVALID_CREDENTIALS` | 401 | Inline: "Invalid email or password" |
| `AUTH_ACCOUNT_LOCKED` | 403 | Red alert with countdown timer from `retry_after` |
| `AUTH_ACCOUNT_INACTIVE` | 403 | Alert: "Please verify your email" + resend OTP link |
| `AUTH_ACCOUNT_SUSPENDED` | 403 | Alert: "Account has been suspended. Contact support." |
| `AUTH_EMAIL_TAKEN` | 409 | Inline below email field |
| `AUTH_OTP_INVALID` | 400 | Shake OTP cells, clear, show remaining attempts |
| `AUTH_OTP_EXPIRED` | 400 | "Code expired" + highlight resend button |
| `AUTH_OTP_BLOCKED` | 403 | "Too many attempts. Wait 30 minutes." |
| `AUTH_TOKEN_EXPIRED` | 400/401 | Reset Password: error page. Refresh: silent retry → login redirect |
| `ERR_SSO_INVALID_ASSERTION` | 401 | Toast: "SSO authentication failed. Please try again." |
| `ERR_SSO_USER_NOT_FOUND` | 401 | Alert: "Account not registered. Contact your admin." |
| `ERR_USER_INACTIVE` | 403 | Alert: "Account deactivated." |
| `ERR_USER_NO_ROLE` | 403 | Alert: "No role assigned. Contact Administrator." |
| `ERR_MAX_SESSIONS` | 409 | Open `MaxSessionsDialog` with session list |
| `VAL_*` | 400 | Map to inline field errors |
| `SYS_RATE_LIMIT` | 429 | Toast: "Too many requests. Please try again later." |
| Network error | — | Toast: "Connection error. Please try again." |

---

## 5. Loading & Empty States

| Page | Loading | Empty/Error |
|---|---|---|
| Login | Full skeleton form (card + 2 inputs + button) | — |
| Register | Full skeleton form | — |
| OTP | Skeleton: 6 cells + timer | — |
| Forgot PW | Skeleton: email input + button | — |
| Reset PW | Skeleton: 2 inputs + button | Token invalid → full error page with illustration |

---

## 6. Security (Frontend)

| Concern | Implementation |
|---|---|
| Token storage | `accessToken` in memory (Zustand), NOT localStorage |
| Refresh | HttpOnly cookie, auto-refresh via interceptor |
| CSRF | SameSite=Strict cookies |
| XSS | No token in DOM/localStorage |
| Redirect | Validate `returnUrl` against whitelist before redirect |
| SSO relay_state | Only whitelisted internal paths |
