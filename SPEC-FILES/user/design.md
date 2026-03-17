# User Module — Design Specification

> Module: `user`  
> Version: v2.0 — Detailed Screen-by-Screen

---

## Shared: Account Layout

```
┌────────────────────────────────────────────────────────────────┐
│  Header (shared)                                               │
├────────────┬───────────────────────────────────────────────────┤
│            │                                                   │
│  Sidebar   │  Content Area                                     │
│  240px     │                                                   │
│            │  ┌───────────────────────────────────────────┐    │
│  ┌──────┐  │  │  Page Title                               │    │
│  │Avatar│  │  │  Subtitle                                 │    │
│  │80x80 │  │  └───────────────────────────────────────────┘    │
│  │ Name │  │  │                                               │
│  └──────┘  │  │  Content                                      │
│            │  │                                               │
│  • Profile │  │                                               │
│    Address │  │                                               │
│    Wishlist│  │                                               │
│    Orders  │  │                                               │
│    Settings│  │                                               │
│            │  │                                               │
│  [Logout]  │  └───────────────────────────────────────────┘    │
│            │                                                   │
├────────────┴───────────────────────────────────────────────────┤
│  Footer (shared)                                               │
└────────────────────────────────────────────────────────────────┘
```

### Sidebar Specs

| Element | Property | Value |
|---|---|---|
| **Desktop** | Width | `240px`, `bg: white`, `border-right: 1px solid --color-border` |
| **Tablet** | Width | `64px` (icons only, tooltip on hover) |
| **Mobile** | Type | Bottom tab navigation bar, `height: 56px` |
| **Avatar** | Size | `80x80px`, `border-radius: 50%`, `border: 3px solid --color-bg-warm` |
| **Name** | Font | `16px`, `font-weight: 600`, centered |
| **Menu item** | Font | `14px`, `padding: 12px 16px`, `border-radius: 8px` |
| **Active** | Bg | `--color-bg-warm`, `color: --color-accent`, `font-weight: 600`, left border `3px --color-accent` |
| **Hover** | Bg | `--color-bg-warm`, 150ms transition |
| **Logout** | Color | `--color-text-secondary`, hover: `--color-error` |

---

## Screen 1: Profile Page

**Route:** `/[locale]/account/profile`  
**Auth:** Required

### 1.1 Wireframe

```
┌───────────────────────────────────────────────────┐
│  Profile                                          │
│  Manage your personal information                 │
│                                                   │
│  ┌───────────────────────────────────────────┐    │
│  │            ┌──────────┐                   │    │
│  │            │  Avatar  │                   │    │  ← 120x120
│  │            │  📷 Edit │                   │    │  ← hover overlay
│  │            └──────────┘                   │    │
│  │                                           │    │
│  │  ┌─ 2 column grid ─────────────────────┐ │    │
│  │  │                                     │ │    │
│  │  │  Email (read-only)    🔒            │ │    │
│  │  │  ┌──────────────────────────┐       │ │    │
│  │  │  │ tanaka@example.com      │       │ │    │
│  │  │  └──────────────────────────┘       │ │    │
│  │  │  [Change Email →]                  │ │    │
│  │  │                                     │ │    │
│  │  │  Phone                              │ │    │
│  │  │  ┌──────────────────────────┐       │ │    │
│  │  │  │ +81-90-1234-5678        │       │ │    │
│  │  │  └──────────────────────────┘       │ │    │
│  │  │                                     │ │    │
│  │  │  Full Name *                        │ │    │
│  │  │  ┌──────────────────────────┐       │ │    │
│  │  │  │ Tanaka Hiroshi          │       │ │    │
│  │  │  └──────────────────────────┘       │ │    │
│  │  │                                     │ │    │
│  │  │  Date of Birth                      │ │    │
│  │  │  ┌──────────────────────────┐       │ │    │
│  │  │  │ 📅 1990-05-15           │       │ │    │
│  │  │  └──────────────────────────┘       │ │    │
│  │  │                                     │ │    │
│  │  │  Language                           │ │    │
│  │  │  ┌──────────────────────────┐       │ │    │
│  │  │  │ English               ▾ │       │ │    │
│  │  │  └──────────────────────────┘       │ │    │
│  │  │                                     │ │    │
│  │  └─────────────────────────────────────┘ │    │
│  │                                           │    │
│  │  ┌──────────────┐                        │    │
│  │  │  Save Changes │                        │    │
│  │  └──────────────┘                        │    │
│  │                                           │    │
│  └───────────────────────────────────────────┘    │
│                                                   │
│  ── Account Actions ──                            │
│  ┌─────────────────────────────────────────┐      │
│  │ Change Password                    [→] │      │
│  ├─────────────────────────────────────────┤      │
│  │ ⚠ Delete Account                  [→] │      │  ← danger
│  └─────────────────────────────────────────┘      │
│                                                   │
└───────────────────────────────────────────────────┘
```

### 1.2 Form Fields

| Field | Type | Editable | Validation | Notes |
|---|---|---|---|---|
| Email | text | Read-only | — | Lock icon, "Change Email" opens OTP flow |
| Phone | tel | ✅ | International format | Auto-format |
| Full Name | text | ✅ | Required, 2-100 chars | — |
| Date of Birth | datepicker | ✅ | Valid date, not future | Calendar popup |
| Language | select | ✅ | ja / en / vi | Changes UI language |

### 1.3 Avatar Upload

| Element | Spec |
|---|---|
| Display | `120x120px`, `border-radius: 50%`, `object-fit: cover` |
| Hover | Dark overlay (50%) + camera icon + "Edit" text, 200ms fade |
| Click | Opens file picker → client-side crop (1:1 ratio modal) → upload |
| Crop modal | `max-width: 480px`, circular crop area, zoom slider |
| File limits | Max 5MB, JPG/PNG only |
| Loading | Skeleton circle pulse during upload |
| Success | New avatar fades in, toast "Avatar updated" |
| Error | Toast: "File too large" / "Invalid format" |

### 1.4 Change Email Flow (inline)

```
┌─ Change Email Modal ──────────────────┐
│  Change Email Address            ✕    │
│                                       │
│  Current: tanaka@example.com          │
│                                       │
│  New Email *                          │
│  ┌───────────────────────────────┐    │
│  │ new@example.com               │    │
│  └───────────────────────────────┘    │
│                                       │
│  [Send Verification Code]            │
│                                       │
│  ─── then ───                        │
│                                       │
│  Enter the code sent to              │
│  new@example.com                      │
│                                       │
│  ┌──┐ ┌──┐ ┌──┐ ┌──┐ ┌──┐ ┌──┐     │
│  │  │ │  │ │  │ │  │ │  │ │  │     │  ← OTP cells
│  └──┘ └──┘ └──┘ └──┘ └──┘ └──┘     │
│                                       │
│  [Cancel]               [Confirm]    │
└───────────────────────────────────────┘
```

### 1.5 UI States

| State | Visual |
|---|---|
| Default | Form pre-filled with current data |
| Dirty | Save button enabled (was disabled), unsaved changes indicator |
| Saving | Button → spinner + "Saving..." |
| Success | Button → "✓ Saved" (green, 2s), toast "Profile updated" |
| Validation error | Red border on invalid fields, error text below |
| Mobile | Single column grid, avatar above form |

---

## Screen 2: Address List Page + Add/Edit Modal

**Route:** `/[locale]/account/addresses`  
**Auth:** Required

### 2.1 Address List Wireframe

```
┌───────────────────────────────────────────────────┐
│  Shipping Addresses (3/10)        [+ Add New]     │
│  Manage your shipping addresses                   │
│                                                   │
│  ┌─────────────────────────────────────────┐      │
│  │ [DEFAULT]                               │      │
│  │ Tanaka Hiroshi                          │      │
│  │ +81-90-1234-5678                        │      │
│  │ 150-0043 Tokyo, Shibuya-ku              │      │
│  │ Dogenzaka 1-2-3 NH Bldg 5F             │      │
│  │                                         │      │
│  │                        [Edit] [Delete]  │      │
│  └─────────────────────────────────────────┘      │
│                                                   │
│  ┌─────────────────────────────────────────┐      │
│  │ Yamamoto Keiko                          │      │
│  │ +81-80-5678-9012                        │      │
│  │ 106-0032 Tokyo, Minato-ku              │      │
│  │ Roppongi 4-5-6                          │      │
│  │                                         │      │
│  │      [Set Default]    [Edit] [Delete]  │      │
│  └─────────────────────────────────────────┘      │
│                                                   │
│  (max 10 addresses)                               │
└───────────────────────────────────────────────────┘
```

### 2.2 Add/Edit Address Modal

```
┌─ Add Address ───────────────────────────┐
│  Add Shipping Address              ✕    │
│                                         │
│  Full Name *            Phone *         │
│  ┌──────────────┐     ┌──────────────┐  │
│  │              │     │ +81-         │  │
│  └──────────────┘     └──────────────┘  │
│                                         │
│  Postal Code *          Country *       │
│  ┌──────────────┐     ┌──────────────┐  │
│  │ 150-0043     │     │ Japan     ▾  │  │
│  └──────────────┘     └──────────────┘  │
│  → Auto-fill from postal code           │
│                                         │
│  Prefecture *           City *          │
│  ┌──────────────┐     ┌──────────────┐  │
│  │ Tokyo        │     │ Shibuya-ku   │  │
│  └──────────────┘     └──────────────┘  │
│                                         │
│  Address Line *                         │
│  ┌─────────────────────────────────┐    │
│  │ Dogenzaka 1-2-3 NH Bldg 5F     │    │
│  └─────────────────────────────────┘    │
│                                         │
│  ☐ Set as default shipping address      │
│                                         │
│  [Cancel]               [Save Address]  │
└─────────────────────────────────────────┘
```

### 2.3 Delete Confirmation

```
┌─────────────────────────────────────┐
│  Delete Address                ✕    │
│                                     │
│  Are you sure you want to delete    │
│  this address?                      │
│                                     │
│  Tanaka Hiroshi                     │
│  150-0043 Tokyo, Shibuya-ku...      │
│                                     │
│  [Cancel]        [Delete]           │
│                   (danger)          │
└─────────────────────────────────────┘
```

### 2.4 UI States

| State | Visual |
|---|---|
| Empty | "No addresses yet" illustration + "Add your first address" CTA |
| Max reached | "+ Add New" button disabled, tooltip "Maximum 10 addresses" |
| Saving | Modal → button spinner |
| Delete | Confirmation dialog → item slides out |

---

## Screen 3: Wishlist Page

**Route:** `/[locale]/account/wishlist`  
**Auth:** Required

### 3.1 Wireframe

```
┌───────────────────────────────────────────────────┐
│  Wishlist (12 items)                              │
│                                                   │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ │
│  │ [Image]  │ │ [Image]  │ │ [Image]  │ │ [Image]  │ │
│  │ ♥ (filled)│ │ ♥        │ │ ♥        │ │ ♥        │ │
│  │ Brand    │ │ [OUT OF  │ │ Brand    │ │ Brand    │ │
│  │ Product  │ │  STOCK]  │ │ Product  │ │ Product  │ │
│  │ ¥1,280   │ │ ¥980     │ │ ¥2,500   │ │ ¥550     │ │
│  │ ★★★★☆   │ │ disabled │ │ ★★★☆☆   │ │ ★★★★☆   │ │
│  │[Add Cart]│ │[Remove]  │ │[Add Cart]│ │[Add Cart]│ │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘ │
│                                                   │
│  (more products...)                               │
│                                                   │
│  [Load More]                                      │
└───────────────────────────────────────────────────┘
```

### 3.2 Card Modifications vs Catalog Card

| Change | Detail |
|---|---|
| Heart icon | Filled red (since it's in wishlist) |
| Click heart | Confirmation toast: "Remove from wishlist?" → remove |
| "Add to Cart" | Small button below card, `height: 36px`, secondary style |
| Out of stock | Semi-transparent overlay + "Out of Stock" + Remove button only |
| Grid | 4 cols desktop, 3 tablet, 2 mobile |
| Empty state | Heart illustration + "Your wishlist is empty" + "Browse Products" CTA |
| Max items | Counter: "12/50 items" |

---

## Screen 4: Account Deletion

**Trigger:** "Delete Account" from profile page  
**Auth:** Required

### 4.1 Wireframe

```
┌─────────────────────────────────────────┐
│  Delete Account                    ✕    │
│─────────────────────────────────────────│
│                                         │
│  ⚠ Warning: This action cannot be      │
│  undone.                                │
│                                         │
│  When you delete your account:          │
│  • Your profile will be removed        │
│  • Active orders will NOT be cancelled │
│  • Order history will be retained      │
│  • Wishlist and addresses deleted      │
│  • You won't be able to sign in       │
│                                         │
│  To confirm, type "DELETE" below:       │
│  ┌───────────────────────────────┐      │
│  │                               │      │
│  └───────────────────────────────┘      │
│                                         │
│  Enter your password:                   │
│  ┌───────────────────────────────┐      │
│  │ ••••••••                      │      │
│  └───────────────────────────────┘      │
│                                         │
│  [Keep Account]    [Delete Account]     │
│   (secondary)       (danger, disabled   │
│                      until "DELETE"     │
│                      + password filled) │
└─────────────────────────────────────────┘
```

| Element | Spec |
|---|---|
| Warning box | `bg: #FEF2F2`, `border: 1px solid --color-error`, `border-radius: 8px`, `padding: 16px` |
| Bullet list | `font-size: 14px`, icon bullets |
| Confirm input | Must type exactly "DELETE" |
| Delete button | `bg: --color-error`, `color: white`, disabled until both fields valid |
| Loading | Button → spinner + "Deleting..." |
| Success | Modal closes → auto-logout → redirect to homepage → toast |

---

## Global: User Module Animations

| Interaction | Animation | Duration |
|---|---|---|
| Avatar hover | Overlay fade + camera icon | 200ms |
| Avatar upload | Skeleton pulse → new image fade | 300ms |
| Address card hover | Border color transition | 200ms |
| Add address modal | Slide up + backdrop | 300ms |
| Delete dialog | Scale 0.9→1 + fade | 200ms |
| Wishlist remove | Heart shrink + item slide out | 300ms |
| Profile save | Button → "✓ Saved" | 300ms |
| Tab change (mobile) | Content slide | 200ms |
