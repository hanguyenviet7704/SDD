# Auth Module — Design Specification

> Module: `auth`  
> Version: v2.0 — Detailed Screen-by-Screen

---

## Screen 1: Login Page

**Route:** `/[locale]/login`  
**Auth:** Guest only (redirect to homepage if logged in)

### 1.1 Wireframe

```
┌─────────────────────────────────────────────────────────────────┐
│  ┌─────────┐                              [JP ▾] Language      │
│  │NihonMart│                                                    │
│  └─────────┘                                                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Background: --color-bg-warm (#F7F3EE), full viewport height     │
│                                                                  │
│              ┌─────────────────────────────┐                     │
│              │                             │                     │
│              │     ┌─────────────────┐     │                     │
│              │     │   NihonMart ☀   │     │  ← Logo 40px       │
│              │     └─────────────────┘     │                     │
│              │                             │                     │
│              │  Welcome back               │  ← text-2xl, bold  │
│              │  Sign in to your account    │  ← text-sm, gray   │
│              │                             │                     │
│              │  Email                      │  ← label text-sm   │
│              │  ┌─────────────────────┐    │                     │
│              │  │ you@example.com     │    │  ← input 48px      │
│              │  └─────────────────────┘    │                     │
│              │  ✗ Please enter a valid email│ ← error (hidden)  │
│              │                             │                     │
│              │  Password                   │                     │
│              │  ┌────────────────── 👁 ┐    │  ← toggle show/hide│
│              │  │ ••••••••••          │    │                     │
│              │  └─────────────────────┘    │                     │
│              │  ✗ Password is required     │  ← error (hidden)  │
│              │                             │                     │
│              │  ┌──────────────────────┐   │                     │
│              │  │ ☐ Remember me        │   │                     │
│              │  └──────────────────────┘   │                     │
│              │                Forgot password? │ ← link, right   │
│              │                             │                     │
│              │  ┌─────────────────────┐    │                     │
│              │  │      LOG IN         │    │  ← Primary btn     │
│              │  └─────────────────────┘    │    accent red       │
│              │                             │                     │
│              │  ─────────── or ──────────  │  ← divider         │
│              │                             │                     │
│              │  ┌─────────────────────┐    │                     │
│              │  │ G  Sign in with     │    │  ← Google btn      │
│              │  │    Google           │    │    white + border   │
│              │  └─────────────────────┘    │                     │
│              │                             │                     │
│              │  Don't have an account?     │                     │
│              │  Register here              │  ← link, accent    │
│              │                             │                     │
│              └─────────────────────────────┘                     │
│              Auth Card: max-w 440px, shadow-lg                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Element Specs

| Element | Property | Value |
|---|---|---|
| **Page** | Background | `--color-bg-warm` (#F7F3EE) |
| | Min height | `100vh` |
| | Display | `flex`, center both axes |
| **Auth Card** | Width | `max-width: 440px`, `width: 100%` |
| | Padding | `40px` |
| | Background | `#FFFFFF` |
| | Border radius | `12px` (--radius-lg) |
| | Shadow | `--shadow-lg` |
| **Logo** | Height | `40px` |
| | Alignment | Center |
| | Margin bottom | `32px` |
| **Heading** | Font | `--text-2xl` (24px), `font-weight: 700` |
| | Color | `--color-text-primary` |
| **Subheading** | Font | `--text-sm` (14px) |
| | Color | `--color-text-secondary` |
| | Margin | `4px 0 24px` |
| **Form labels** | Font | `--text-sm` (14px), `font-weight: 500` |
| | Color | `--color-text-primary` |
| | Margin bottom | `6px` |
| **Input fields** | Height | `48px` |
| | Border | `1px solid --color-border` |
| | Border radius | `8px` (--radius-md) |
| | Padding | `0 16px` |
| | Font | `--text-base` (16px) |
| | Placeholder color | `#9CA3AF` |
| **Input focus** | Border | `2px solid --color-accent` |
| | Box shadow | `0 0 0 3px rgba(192,57,43,0.1)` |
| **Input error** | Border | `1px solid --color-error` |
| | Background | `#FFF5F5` |
| **Error text** | Font | `--text-xs` (12px) |
| | Color | `--color-error` |
| | Margin top | `4px` |
| | Icon | ✗ warning, 12px, left of text |
| **Eye toggle** | Position | `absolute`, right 12px, center vertical |
| | Size | `20px` |
| | Color | `--color-text-secondary`, hover: `--color-text-primary` |
| **Remember me** | Checkbox | `18x18px`, `border-radius: 4px` |
| | Label | `--text-sm`, `color: --color-text-primary` |
| **Forgot link** | Font | `--text-sm` |
| | Color | `--color-accent` |
| | Position | Right-aligned, same row as remember me |
| **Login button** | Height | `48px`, `width: 100%` |
| | Background | `--color-accent` (#C0392B) |
| | Color | `#FFFFFF` |
| | Font | `--text-base`, `font-weight: 600` |
| | Border radius | `8px` |
| | Hover | `--color-accent-hover` (#A93226) |
| | Active | `transform: scale(0.98)` |
| **Divider** | Line | `1px solid --color-border` |
| | Text | "or", `--text-sm`, `--color-text-secondary`, centered |
| | Margin | `24px 0` |
| **Google button** | Height | `48px`, `width: 100%` |
| | Background | `#FFFFFF` |
| | Border | `1px solid --color-border` |
| | Font | `--text-base`, `font-weight: 500` |
| | Google icon | `20px`, official Google "G" logo |
| | Hover | `bg: #F9FAFB` |
| **Register link** | Text | `--text-sm`, "Don't have an account?" in secondary |
| | Link | "Register here", `color: --color-accent`, `font-weight: 500` |
| **Field spacing** | Gap between fields | `16px` |
| **Button margins** | Login btn margin top | `8px` |
| | Google btn margin top | after divider |

### 1.3 Form Validation

| Field | Rules | Error Message |
|---|---|---|
| Email | Required, valid email format | "Please enter a valid email address" |
| Password | Required, min 1 char | "Password is required" |

> Note: Login does NOT enforce password strength — only register does.

### 1.4 UI States

| State | Behavior |
|---|---|
| **Default** | Empty form, Login button enabled |
| **Typing** | Real-time validation on blur, not on keystroke |
| **Submitting** | Login button → spinner icon + "Signing in...", all fields disabled |
| **Error: Invalid credentials** | Red toast top-center: "Invalid email or password", form shake 4px |
| **Error: Account locked** | Inline alert box below password: red bg, "Account locked. Try again in X minutes." with countdown |
| **Error: Network** | Toast top-right: "Connection error. Please try again." |
| **Success** | Button → green checkmark briefly (300ms), then redirect to homepage |
| **Redirect (logged in)** | If user is already logged in → immediate redirect to homepage, no flash |

### 1.5 Mobile Layout (< 768px)

```
┌────────────────────────────┐
│  NihonMart     [JP ▾]      │  ← Simplified header
├────────────────────────────┤
│                            │
│  ┌──────────────────────┐  │
│  │     NihonMart ☀      │  │  ← Card: full width
│  │                      │  │     no shadow, no radius
│  │  Welcome back        │  │     padding: 24px 16px
│  │  Sign in to...       │  │
│  │                      │  │
│  │  Email               │  │
│  │  ┌──────────────┐    │  │
│  │  │              │    │  │
│  │  └──────────────┘    │  │
│  │                      │  │
│  │  Password             │  │
│  │  ┌──────────── 👁 ┐   │  │
│  │  │              │    │  │
│  │  └──────────────┘    │  │
│  │                      │  │
│  │  ☐ Remember me       │  │
│  │           Forgot PW? │  │
│  │                      │  │
│  │  ┌──────────────┐    │  │
│  │  │    LOG IN     │    │  │
│  │  └──────────────┘    │  │
│  │                      │  │
│  │  ────── or ───────   │  │
│  │                      │  │
│  │  ┌──────────────┐    │  │
│  │  │ G  Google     │    │  │
│  │  └──────────────┘    │  │
│  │                      │  │
│  │  Register here       │  │
│  └──────────────────────┘  │
└────────────────────────────┘
```

| Change | Detail |
|---|---|
| Card | Full width, `padding: 24px 16px`, no shadow, `bg: white` |
| Inputs | Full width, font-size `16px` (prevents iOS zoom) |
| Buttons | Full width, `height: 52px` (larger touch target) |

### 1.6 Accessibility

| Item | Requirement |
|---|---|
| Focus order | Email → Password → Remember me → Forgot PW → Login → Google → Register |
| Tab navigation | All interactive elements focusable |
| aria-label | Eye toggle: "Show password" / "Hide password" |
| aria-live | Error messages use `aria-live="polite"` |
| Form | Uses native `<form>` with `role="form"`, `aria-labelledby="login-heading"` |
| Color contrast | All text meets WCAG AA (4.5:1 ratio minimum) |

### 1.7 Animations

| Interaction | Animation | Duration |
|---|---|---|
| Page enter | Card fade in + slide up 20px | 300ms ease |
| Form error (invalid credentials) | Card shake horizontal 4px | 300ms |
| Button click | Scale 0.98 | 100ms ease |
| Button loading | Text → spinner icon, fade transition | 200ms |
| Success | Button bg → green, icon → checkmark | 300ms |
| Redirect out | Card fade out + scale 0.95 | 200ms |
| Input focus | Border color transition | 150ms ease |
| Eye toggle | Icon crossfade | 150ms |

---

## Screen 2: Register Page

**Route:** `/[locale]/register`  
**Auth:** Guest only

### 2.1 Wireframe

```
┌─────────────────────────────────┐
│         NihonMart ☀             │
│                                 │
│  Create your account            │  ← text-2xl
│  Start shopping authentic       │  ← text-sm, secondary
│  Japanese products              │
│                                 │
│  Email *                        │
│  ┌─────────────────────────┐    │
│  │ you@example.com         │    │
│  └─────────────────────────┘    │
│                                 │
│  Password *                     │
│  ┌───────────────────── 👁 ┐    │
│  │                         │    │
│  └─────────────────────────┘    │
│  [████████░░░░░░] Strong       │  ← Strength bar
│  ✓ 8+ characters               │  ← green if met
│  ✓ Uppercase letter             │  ← green if met
│  ✓ Number                       │  ← green if met
│                                 │
│  Confirm Password *             │
│  ┌─────────────────────────┐    │
│  │                         │    │
│  └─────────────────────────┘    │
│  ✗ Passwords do not match       │  ← error (if mismatch)
│                                 │
│  ┌─────────────────────────┐    │
│  │    CREATE ACCOUNT       │    │  ← Primary button
│  └─────────────────────────┘    │
│                                 │
│  ────────── or ─────────────    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ G  Sign up with Google  │    │
│  └─────────────────────────┘    │
│                                 │
│  Already have an account?       │
│  Sign in here                   │  ← link
│                                 │
│  By creating an account, you    │  ← text-xs, gray
│  agree to our Terms of Service  │
│  and Privacy Policy.            │
│                                 │
└─────────────────────────────────┘
```

### 2.2 Form Fields

| Field | Type | Placeholder | Validation | Error Messages |
|---|---|---|---|---|
| Email | `email` | "you@example.com" | Required, valid format, not taken | "Email is required" / "Invalid email format" / "Email already registered" |
| Password | `password` | "Create a password" | Required, min 8 chars, 1 uppercase, 1 number | "Password must be at least 8 characters" / "Must include uppercase letter" / "Must include a number" |
| Confirm Password | `password` | "Confirm your password" | Required, must match password | "Please confirm your password" / "Passwords do not match" |

### 2.3 Password Strength Indicator

```
Weak:   [████░░░░░░░░░░░░]  color: --color-error     text: "Weak"
Fair:   [████████░░░░░░░░]  color: --color-warning    text: "Fair"
Strong: [████████████░░░░]  color: --color-success    text: "Strong"
```

| Spec | Value |
|---|---|
| Bar height | `4px` |
| Bar border-radius | `2px` |
| Bar background | `--color-border` (unfilled) |
| Requirements text | `font-size: 12px`, checkmark green (met) / circle gray (not met) |

### 2.4 UI States

| State | Behavior |
|---|---|
| **Default** | Empty form, button enabled |
| **Real-time validation** | Password requirements update live as user types |
| **Email check** | Debounced (500ms): async check if email is taken, show spinner in field |
| **Submitting** | Button → spinner + "Creating account...", all fields disabled |
| **Error: Email taken** | Inline error below email: "This email is already registered. Sign in instead?" |
| **Success** | Redirect to OTP verification page |

### 2.5 Mobile Differences

| Change | Detail |
|---|---|
| Same layout as login | Full width card, `padding: 24px 16px` |
| Password requirements | Shown below strength bar, stacked vertically |

---

## Screen 3: OTP Verification Page

**Route:** `/[locale]/verify-otp`  
**Auth:** Accessible after registration or email change

### 3.1 Wireframe

```
┌─────────────────────────────────┐
│         NihonMart ☀             │
│                                 │
│  Verify your email              │  ← text-2xl
│                                 │
│  We sent a 6-digit code to     │  ← text-sm, secondary
│  t***@example.com               │  ← masked email, bold
│                                 │
│   ┌──┐ ┌──┐ ┌──┐ ┌──┐ ┌──┐ ┌──┐│
│   │  │ │  │ │  │ │  │ │  │ │  ││ ← 6 OTP cells
│   └──┘ └──┘ └──┘ └──┘ └──┘ └──┘│   48x56px each
│                                 │
│        09:45 remaining          │  ← countdown, accent color
│                                 │
│  ✗ Invalid code. Please try     │  ← error (hidden)
│    again. (4 attempts left)     │
│                                 │
│  Didn't receive the code?       │  ← text-sm
│  Resend code (available in 45s) │  ← link, disabled with timer
│                                 │
│  ← Back to login               │  ← link, left-aligned
└─────────────────────────────────┘
```

### 3.2 OTP Cell Specs

| Element | Property | Value |
|---|---|---|
| **Cell** | Width × Height | `48px × 56px` |
| | Border | `1px solid --color-border` |
| | Border radius | `8px` |
| | Font | `24px`, `font-weight: 700`, center |
| | Gap between cells | `8px` |
| **Active cell** | Border | `2px solid --color-accent` |
| | Shadow | `0 0 0 3px rgba(192,57,43,0.1)` |
| **Filled cell** | Background | `--color-bg-warm` |
| | Border | `1px solid --color-text-primary` |
| **Error state** | All cells | `border: 1px solid --color-error` |
| | Shake | horizontal 4px, 300ms |

### 3.3 Behavior

| Action | Behavior |
|---|---|
| Typing | Auto-advance to next cell, only digits allowed |
| Paste | Accept full 6-digit paste, distribute across cells |
| Backspace | Clear current cell, move to previous |
| Auto-submit | Submit automatically when all 6 digits filled |
| Countdown | Shows "09:45 remaining", updates every second |
| Countdown zero | "Code expired. Please request a new one." |
| Resend | Disabled for 60s after send, shows countdown: "Resend code (45s)" |
| Max attempts | After 5 failures: "Too many attempts. Please wait 30 minutes." |

### 3.4 UI States

| State | Visual |
|---|---|
| **Default** | First cell focused, cursor blinking |
| **Entering** | Auto-advance, filled cells get bg-warm |
| **Submitting** | All cells disabled, small spinner below cells |
| **Error: Wrong OTP** | Cells shake + red border, error text shows attempts remaining |
| **Error: Expired** | Warning alert: "Code expired" with "Resend" button highlighted |
| **Error: Blocked** | Error alert: "Too many attempts. Try again in 30 minutes." |
| **Success** | All cells → green border, checkmark, redirect |

---

## Screen 4: Forgot Password Page

**Route:** `/[locale]/forgot-password`  
**Auth:** Guest only

### 4.1 Wireframe

```
┌─────────────────────────────────┐
│         NihonMart ☀             │
│                                 │
│  Forgot your password?          │  ← text-2xl
│                                 │
│  Enter your email address and   │  ← text-sm, secondary
│  we'll send you a reset link.   │
│                                 │
│  Email                          │
│  ┌─────────────────────────┐    │
│  │ you@example.com         │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │   SEND RESET LINK       │    │  ← Primary button
│  └─────────────────────────┘    │
│                                 │
│  ← Back to login               │  ← link
└─────────────────────────────────┘
```

### 4.2 Success State (same card, content changes)

```
┌─────────────────────────────────┐
│         NihonMart ☀             │
│                                 │
│  ┌──────────────────┐           │
│  │   ✉ (mail icon)  │           │  ← 64px, accent color
│  └──────────────────┘           │
│                                 │
│  Check your email               │  ← text-2xl
│                                 │
│  We've sent password reset      │  ← text-sm, secondary
│  instructions to                │
│  tanaka@example.com             │  ← bold
│                                 │
│  Didn't receive the email?      │
│  Check spam folder or           │
│  Resend email                   │  ← link
│                                 │
│  ← Back to login               │
└─────────────────────────────────┘
```

### 4.3 UI States

| State | Visual |
|---|---|
| **Default** | Email input + submit button |
| **Submitting** | Button → spinner + "Sending..." |
| **Success** | Fade transition to check-email view (within same card) |
| **Error: Rate limit** | Inline warning: "Too many attempts. Please wait 1 hour." |
| **Error: Network** | Toast: "Connection error. Please try again." |

---

## Screen 5: Reset Password Page

**Route:** `/[locale]/reset-password?token=xxx`  
**Auth:** Guest only, requires valid token

### 5.1 Wireframe

```
┌─────────────────────────────────┐
│         NihonMart ☀             │
│                                 │
│  Create new password            │  ← text-2xl
│                                 │
│  Your new password must be      │  ← text-sm, secondary
│  different from your previous   │
│  password.                      │
│                                 │
│  New Password                   │
│  ┌───────────────────── 👁 ┐    │
│  │                         │    │
│  └─────────────────────────┘    │
│  [████████████░░░░] Strong     │  ← Strength bar
│  ✓ 8+ characters               │
│  ✓ Uppercase letter             │
│  ✓ Number                       │
│                                 │
│  Confirm New Password           │
│  ┌─────────────────────────┐    │
│  │                         │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │   RESET & SIGN IN       │    │  ← Primary button
│  └─────────────────────────┘    │
└─────────────────────────────────┘
```

### 5.2 Form Fields

| Field | Validation | Error Messages |
|---|---|---|
| New Password | Same as register (min 8, uppercase, number) | Same as register |
| Confirm Password | Must match new password | "Passwords do not match" |

### 5.3 UI States

| State | Visual |
|---|---|
| **Default** | Empty form with strength indicator |
| **Submitting** | Button → spinner + "Resetting..." |
| **Error: Token expired** | Full error view in card: "This link has expired. Request a new one." + link to forgot-password |
| **Error: Token used** | Same error view: "This link has already been used." |
| **Error: Same password** | Inline error: "New password must be different from your previous password" |
| **Success** | Button → checkmark, auto-redirect to homepage (auto-login) |

### 5.4 Token Expired / Invalid View

```
┌─────────────────────────────────┐
│         NihonMart ☀             │
│                                 │
│  ┌──────────────────┐           │
│  │   ⚠ (warn icon)  │           │  ← 64px, warning color
│  └──────────────────┘           │
│                                 │
│  Link expired                   │  ← text-2xl
│                                 │
│  This password reset link has   │  ← text-sm
│  expired or has already been    │
│  used.                          │
│                                 │
│  ┌─────────────────────────┐    │
│  │  REQUEST NEW LINK       │    │  ← Primary button → /forgot-pw
│  └─────────────────────────┘    │
│                                 │
│  ← Back to login               │
└─────────────────────────────────┘
```

---

## Global: Auth Layout Responsive Summary

| Breakpoint | Auth Card | Notes |
|---|---|---|
| Desktop (>1024px) | `max-w: 440px`, centered, `shadow-lg`, `radius: 12px` | Decorative background pattern optional |
| Tablet (768-1024px) | `max-w: 440px`, centered, `shadow-lg` | Same as desktop |
| Mobile (<768px) | Full width, `padding: 24px 16px`, no shadow, no radius | Card fills viewport, bg: white |

## Global: Auth Shared Components

### Language Switcher (Header)

```
┌──────────────────┐
│  [🌐 JP ▾]       │
│  ┌──────────┐    │
│  │ 🇯🇵 日本語 │    │  ← dropdown
│  │ 🇬🇧 English│    │
│  │ 🇻🇳 Tiếng Việt│ │
│  └──────────┘    │
└──────────────────┘
```

| Element | Spec |
|---|---|
| Trigger | `padding: 8px 12px`, `border-radius: 6px`, `font-size: 14px` |
| Dropdown | `min-width: 160px`, `shadow-lg`, `border-radius: 8px` |
| Item | `padding: 10px 16px`, hover: `bg: --color-bg-warm` |
| Flag icon | `16px`, inline before text |

### Toast Notifications

| Type | Style |
|---|---|
| Error | `bg: #FEF2F2`, `border-left: 4px solid --color-error`, icon: ✗ |
| Success | `bg: #F0FDF4`, `border-left: 4px solid --color-success`, icon: ✓ |
| Info | `bg: #EFF6FF`, `border-left: 4px solid --color-info`, icon: ℹ |
| Position | Top-right (desktop), top-center (mobile) |
| Duration | Auto-dismiss 5s, manual close button |
| Animation | Slide in from right (desktop) / slide down (mobile), 300ms |

---

## Screen 6: SSO Max Sessions Dialog

**Trigger:** API-01-01 returns `409 ERR_MAX_SESSIONS`  
**Context:** Login page, after SSO attempt

### 6.1 Wireframe

```
┌───────────────────────────────────────────┐
│  Active Sessions Limit              ✕    │
│──────────────────────────────────────────│
│                                           │
│  You have reached the maximum             │
│  number of active sessions (3).           │
│                                           │
│  ┌─────────────────────────────────────┐  │
│  │ 💻  Chrome on Windows              │  │
│  │     Last active: 2 hours ago       │  │
│  ├─────────────────────────────────────┤  │
│  │ 🍎  Safari on macOS                │  │
│  │     Last active: 3 hours ago       │  │
│  ├─────────────────────────────────────┤  │
│  │ 🌐  Edge on Windows                │  │
│  │     Last active: 5 hours ago       │  │
│  └─────────────────────────────────────┘  │
│                                           │
│  Continuing will terminate the oldest     │
│  session (Edge on Windows).               │
│                                           │
│  [Cancel]              [Continue Login]   │
│   (secondary)           (primary)         │
└───────────────────────────────────────────┘
```

### 6.2 Element Specs

| Element | Spec |
|---|---|
| Modal | `max-width: 480px`, `border-radius: 12px`, `padding: 24px` |
| Session row | `padding: 12px 16px`, `border: 1px solid --color-border`, `border-radius: 8px` |
| Device icon | `20px`, device-type emoji or SVG |
| Device name | `14px`, `font-weight: 500` |
| Last active | `13px`, `color: --color-text-secondary`, relative time |
| Oldest session | Highlighted with `bg: #FEF2F2` border |
| Warning text | `13px`, `color: --color-text-secondary` |
| Cancel | Secondary/ghost style |
| Continue | Primary accent, calls API-01-01 with `force: true` |

### 6.3 UI States

| State | Visual |
|---|---|
| Open | Modal with session list from `409` response data |
| Continue clicked | Button → spinner + "Logging in..." |
| Force success | Modal closes → normal login success flow |
| Force failed | Toast error, modal stays open |
