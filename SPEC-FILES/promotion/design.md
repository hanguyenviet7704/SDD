# Promotion Module — Design Specification

> Module: `promotion`  
> Version: v2.0 — Detailed Screen-by-Screen

---

## Screen 1: Coupon Input (Storefront — Cart/Checkout)

**Location:** Cart summary card + Checkout step 4  
**Auth:** Optional (guest can use coupons)

### 1.1 Wireframe — Default

```
┌───────────────────────────────────────┐
│  Have a coupon code?                  │
│                                       │
│  ┌─────────────────────┐ ┌─────────┐ │
│  │ Enter coupon code   │ │  Apply  │ │
│  └─────────────────────┘ └─────────┘ │
└───────────────────────────────────────┘
```

### 1.2 Wireframe — Applied

```
┌───────────────────────────────────────┐
│  ┌─────────────────────────────────┐  │
│  │  ✓ WELCOME10              [✕]  │  │  ← green bg
│  │  10% off — You saved ¥324      │  │
│  └─────────────────────────────────┘  │
└───────────────────────────────────────┘
```

### 1.3 Wireframe — Error

```
┌───────────────────────────────────────┐
│  ┌─────────────────────┐ ┌─────────┐ │
│  │ INVALID123          │ │  Apply  │ │
│  └─────────────────────┘ └─────────┘ │
│  ✗ Invalid or expired coupon code    │  ← red text
└───────────────────────────────────────┘
```

### 1.4 Element Specs

| Element | Property | Value |
|---|---|---|
| **Container** | Margin | `16px 0`, within order summary |
| **"Have a coupon?"** | Font | `14px`, `color: --color-text-secondary` |
| | Interaction | Clickable to toggle input (collapse/expand) |
| **Input** | Height | `40px` |
| | Border | `1px solid --color-border` |
| | Radius | `8px 0 0 8px` |
| | Placeholder | "Enter coupon code" |
| | Text transform | `uppercase` |
| **Apply button** | Height | `40px` |
| | Style | Primary accent, `border-radius: 0 8px 8px 0` |
| | Width | `80px` |
| **Applied badge** | Background | `#F0FDF4` (success light) |
| | Border | `1px solid --color-success` |
| | Radius | `8px` |
| | Padding | `12px 16px` |
| | Code | `font-weight: 600`, monospace |
| | Savings | `color: --color-success`, `font-size: 14px` |
| | Remove ✕ | `16px`, right side, hover: `--color-error` |
| **Error text** | Font | `12px`, `color: --color-error`, with ✗ icon |
| | Margin top | `4px` |

### 1.5 Error Messages

| Condition | Message |
|---|---|
| Invalid code | "Invalid or expired coupon code" |
| Min order not met | "Minimum order of ¥X required for this coupon" |
| Already used | "This coupon has already been used" |
| Coupon depleted | "This coupon is no longer available" |
| Not applicable | "This coupon does not apply to items in your cart" |

### 1.6 Animations

| Interaction | Animation |
|---|---|
| Apply success | Input → applied badge, slide transition 200ms |
| Apply error | Input shake 300ms + red border |
| Remove coupon | Badge → input, reverse transition |
| Apply loading | Button text → spinner |

---

## Screen 2: Coupon Management List (Admin)

**Route:** `/admin/promotions`  
**Auth:** Admin only

### 2.1 Wireframe

```
┌────────────────────────────────────────────────────────────────────┐
│  Admin > Promotions & Coupons                    [+ Create Coupon]│
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ [All (15)] [Active (8)] [Scheduled (3)] [Expired (4)]       │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                    │
│  Search: [Code or description...]                                 │
│                                                                    │
│  ┌───────────────────────────────────────────────────────────────┐│
│  │ Code        │ Type    │ Value  │ Min    │ Usage   │ Valid     ││
│  │             │         │        │ Order  │         │ Until     ││
│  ├───────────────────────────────────────────────────────────────┤│
│  │ WELCOME10   │ Percent │ 10%    │ ¥1,000 │ 45/100  │ Dec 31   ││
│  │ [Active ●]  │ Cap:¥5k │        │        │         │ 2025     ││
│  │             │         │        │        │         │[⋮]       ││
│  ├───────────────────────────────────────────────────────────────┤│
│  │ SUMMER25    │ Fixed   │ ¥2,500 │ ¥10k   │ 12/50   │ Aug 31   ││
│  │ [Active ●]  │         │        │        │         │ 2025     ││
│  │             │         │        │        │         │[⋮]       ││
│  ├───────────────────────────────────────────────────────────────┤│
│  │ EXPIRED01   │ Percent │ 5%     │ —      │ 30/30   │ Jan 31   ││
│  │ [Expired ○] │         │        │        │ (full)  │ 2025     ││
│  │             │         │        │        │         │[⋮]       ││
│  └───────────────────────────────────────────────────────────────┘│
│                                                                    │
│  Showing 1-10 of 15                     [1] [2] [>]              │
└────────────────────────────────────────────────────────────────────┘
```

### 2.2 Table Specs

| Element | Spec |
|---|---|
| Table | Full width, sortable columns (click header), alternating row bg |
| Code column | `font-family: monospace`, `font-weight: 600` |
| Status badge | Active: green dot, Scheduled: blue dot, Expired: gray dot, Depleted: orange dot |
| Usage bar | Mini progress bar below usage fraction, `height: 4px`, `color: --color-accent` |
| Actions menu [⋮] | Dropdown: Edit, Duplicate, Deactivate, Delete |
| Hover row | `bg: --color-bg-warm` |
| Delete action | Confirmation dialog required |

---

## Screen 3: Create / Edit Coupon Form (Admin)

**Route:** `/admin/promotions/create` or `/admin/promotions/:id/edit`  
**Auth:** Admin only

### 3.1 Wireframe

```
┌────────────────────────────────────────────────────────────────┐
│  Admin > Promotions > Create Coupon                           │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Coupon Details                                          │  │
│  │                                                          │  │
│  │  Coupon Code *                                           │  │
│  │  ┌──────────────────────────────┐ [🔄 Auto-generate]     │  │
│  │  │ SUMMER2025                   │                        │  │
│  │  └──────────────────────────────┘                        │  │
│  │  Uppercase letters, numbers, hyphens only                │  │
│  │                                                          │  │
│  │  Description (internal)                                  │  │
│  │  ┌──────────────────────────────────────────────────┐    │  │
│  │  │ Summer sale promotion for returning customers    │    │  │
│  │  └──────────────────────────────────────────────────┘    │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Discount                                                │  │
│  │                                                          │  │
│  │  Type *                                                  │  │
│  │  ┌──────────────────┐  ┌──────────────────┐              │  │
│  │  │ ● Percentage     │  │ ○ Fixed Amount   │              │  │
│  │  └──────────────────┘  └──────────────────┘              │  │
│  │                                                          │  │
│  │  Value *                 Max Discount Cap               │  │
│  │  ┌──────────────┐       ┌──────────────┐                │  │
│  │  │ 25       %   │       │ ¥5,000       │                │  │
│  │  └──────────────┘       └──────────────┘                │  │
│  │  (Cap: applicable for percentage type only)             │  │
│  │                                                          │  │
│  │  Minimum Order Value                                     │  │
│  │  ┌──────────────┐                                        │  │
│  │  │ ¥10,000      │                                        │  │
│  │  └──────────────┘                                        │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Limits & Validity                                       │  │
│  │                                                          │  │
│  │  Usage Limit (total) *    Per Customer Limit             │  │
│  │  ┌──────────────┐        ┌──────────────┐               │  │
│  │  │ 100          │        │ 1            │               │  │
│  │  └──────────────┘        └──────────────┘               │  │
│  │                                                          │  │
│  │  Valid From *               Valid Until *                │  │
│  │  ┌──────────────┐          ┌──────────────┐             │  │
│  │  │ 📅 2025-06-01│          │ 📅 2025-08-31│             │  │
│  │  └──────────────┘          └──────────────┘             │  │
│  │                                                          │  │
│  │  Applicable Categories (optional)                        │  │
│  │  ┌──────────────────────────────────────────────────┐    │  │
│  │  │ All categories              ▾                     │    │  │
│  │  └──────────────────────────────────────────────────┘    │  │
│  │  Or select specific: ☐ Food  ☐ Beauty  ☐ Health  ...   │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Preview                                                 │  │
│  │  ┌────────────────────────────────────────────────────┐  │  │
│  │  │ SUMMER2025: 25% off (max ¥5,000)                  │  │  │
│  │  │ On orders ≥ ¥10,000 · Valid Jun 1 – Aug 31, 2025 │  │  │
│  │  │ 0/100 used                                         │  │  │
│  │  └────────────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  [Cancel]                                  [Create Coupon]    │
│                                             (Save Changes      │
│                                              for edit mode)    │
└────────────────────────────────────────────────────────────────┘
```

### 3.2 Form Fields

| Field | Type | Validation | Error |
|---|---|---|---|
| Code | text, uppercase | Required, unique, 3-20 chars, alphanumeric + hyphens | "Code already exists" / "Invalid characters" |
| Description | text | Optional, max 200 | — |
| Type | radio | Required | — |
| Value | number | Required, 1-100 for %, or > 0 for fixed | "Must be between 1 and 100%" |
| Max Discount Cap | currency | Optional (% type only) | — |
| Min Order Value | currency | Optional | — |
| Usage Limit | integer | Required, > 0 | — |
| Per Customer | integer | Optional, default 1 | — |
| Valid From | date | Required, not past | "Start date cannot be in the past" |
| Valid Until | date | Required, after From | "End date must be after start date" |
| Categories | multi-select | Optional, default: all | — |

### 3.3 Auto-Generate Code

| Element | Spec |
|---|---|
| Button | Ghost style, 🔄 icon, `14px` |
| Generated format | 8 chars uppercase alphanumeric (e.g., "A7KM2X9P") |
| Animation | Code input fade transition when generated |

### 3.4 Live Preview Card

| Element | Spec |
|---|---|
| Card | `bg: --color-bg-warm`, `border-radius: 8px`, `padding: 16px` |
| Updates in real-time as form fields change |
| Shows: code, discount summary, conditions, usage counter |

---

## Global: Promotion Accessibility

| Item | Requirement |
|---|---|
| Coupon input | `aria-label="Enter coupon code"` |
| Apply button | `aria-label="Apply coupon"` |
| Success state | `aria-live="polite"` announces savings |
| Error state | `aria-live="assertive"` for invalid code |
| Admin table | Sortable headers with `aria-sort` |
| Form validation | Error messages linked via `aria-describedby` |
