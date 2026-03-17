# Cart Module — Design Specification

> Module: `cart`  
> Version: v2.0 — Detailed Screen-by-Screen

---

## Screen 1: Cart Page

**Route:** `/[locale]/cart`  
**Auth:** Optional (guest cart stored in localStorage, merged on login)

### 1.1 Wireframe

```
┌────────────────────────────────────────────────────────────────────┐
│  Header (cart icon badge shows item count)                         │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  Shopping Cart (3 items)                                           │
│                                                                    │
│  ┌────────────────────────────────────────┐  ┌──────────────────┐  │
│  │                                        │  │  Order Summary   │  │
│  │  ┌─────────────────────────────────┐   │  │                  │  │
│  │  │ ☐  ┌──┐  Pocky Chocolate       │   │  │  Items (2)       │  │
│  │  │    │img│  6-Pack                │   │  │   ¥1,280         │  │
│  │  │    │80 │  Glico · SKU: GLI-001 │   │  │   ¥1,960         │  │
│  │  │    │x80│                        │   │  │                  │  │
│  │  │    └──┘  ¥1,280                 │   │  │  ──────────────  │  │
│  │  │          (was ¥1,600)  -20%     │   │  │  Subtotal        │  │
│  │  │                                 │   │  │  ¥3,240          │  │
│  │  │          Qty: [- 1 +]           │   │  │                  │  │
│  │  │                                 │   │  │  Coupon Code     │  │
│  │  │          Line total: ¥1,280     │   │  │  ┌─────────┐    │  │
│  │  │          [♡ Save] [🗑 Remove]    │   │  │  │code    │[→]│  │
│  │  └─────────────────────────────────┘   │  │  └─────────┘    │  │
│  │                                        │  │  ✓ WELCOME10    │  │
│  │  ┌─────────────────────────────────┐   │  │  -¥324 applied  │  │
│  │  │ ☐  ┌──┐  Matcha Kit Kat        │   │  │                  │  │
│  │  │    │img│  10-Piece Bag          │   │  │  ──────────────  │  │
│  │  │    │80 │  Nestle · SKU: NST-042│   │  │  Shipping        │  │
│  │  │    │x80│                        │   │  │  Calculated at   │  │
│  │  │    └──┘  ¥980                   │   │  │  checkout        │  │
│  │  │                                 │   │  │                  │  │
│  │  │          Qty: [- 2 +]           │   │  │  ──────────────  │  │
│  │  │                                 │   │  │  Estimated       │  │
│  │  │          Line total: ¥1,960     │   │  │  Total           │  │
│  │  │          [♡ Save] [🗑 Remove]    │   │  │  ¥2,916          │  │
│  │  └─────────────────────────────────┘   │  │  (tax included)  │  │
│  │                                        │  │                  │  │
│  │  ┌─────────────────────────────────┐   │  │  ┌────────────┐  │  │
│  │  │ ☐  ┌──┐  OUT OF STOCK          │   │  │  │ Proceed to │  │  │
│  │  │    │img│  ░░░░░░░░░░░░░░░      │   │  │  │ Checkout   │  │  │
│  │  │    │80 │  Sushi Kit Premium    │   │  │  │  (primary)  │  │  │
│  │  │    │x80│  ¥2,500               │   │  │  └────────────┘  │  │
│  │  │    └──┘  [🗑 Remove]            │   │  │                  │  │
│  │  └─────────────────────────────────┘   │  │  🔒 Secure       │  │
│  │                                        │  │  checkout        │  │
│  │  ──────────────────────────────────   │  │                  │  │
│  │  ☐ Select all    [Clear selected]     │  └──────────────────┘  │
│  └────────────────────────────────────────┘                        │
│                                                                    │
│  ── You May Also Like ──                                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐          │
│  │ Product  │  │ Product  │  │ Product  │  │ Product  │          │
│  │ Cards    │  │ Cards    │  │ Cards    │  │ Cards    │          │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘          │
└────────────────────────────────────────────────────────────────────┘
```

### 1.2 Cart Item Row Specs

| Element | Property | Value |
|---|---|---|
| **Row** | Padding | `16px` |
| | Border | `border-bottom: 1px solid --color-border` |
| | Hover | `bg: #FAFAFA` |
| **Checkbox** | Size | `20x20px`, `border-radius: 4px` |
| | Checked | `bg: --color-accent`, white checkmark |
| **Product image** | Size | `80x80px` |
| | Border radius | `8px` |
| | Click | Link to product detail |
| **Product name** | Font | `16px`, `font-weight: 500` |
| | Click | Link to product detail |
| | Max | `line-clamp: 2` |
| **Brand + SKU** | Font | `12px`, `color: --color-text-secondary` |
| **Price** | Font | `16px`, `font-weight: 600`, `color: --color-text-primary` |
| **Original price** | Font | `12px`, `text-decoration: line-through`, `color: --color-text-secondary` |
| **Discount badge** | Same as product card badge, inline next to price |
| **Quantity selector** | Inline, `height: 36px`, `-/+` buttons `28x36px`, `border-radius: 6px` |
| | Min: 1, Max: 10 or stock (whichever lower) |
| **Line total** | Font | `16px`, `font-weight: 600`, right-aligned |
| **Save to wishlist** | Icon + text, `13px`, `color: --color-text-secondary`, hover: `--color-accent` |
| **Remove** | Icon + text, `13px`, `color: --color-text-secondary`, hover: `--color-error` |

### 1.3 Out-of-Stock Item

| Element | Spec |
|---|---|
| Overlay | `opacity: 0.5` on entire row |
| Badge | "Out of Stock" — `bg: --color-error`, `color: white`, `border-radius: 4px`, `padding: 2px 8px`, `font-size: 12px` |
| Quantity | Hidden |
| Checkbox | Disabled |
| Actions | Only "Remove" visible |

### 1.4 Order Summary Card Specs

| Element | Property | Value |
|---|---|---|
| **Card** | Width | `340px` (fixed on desktop) |
| | Position | `sticky`, `top: 80px` |
| | Padding | `24px` |
| | Background | `white` |
| | Border | `1px solid --color-border` |
| | Border radius | `12px` |
| **Section title** | Font | `18px`, `font-weight: 700` |
| **Item lines** | Font | `14px`, justified between name and price |
| **Subtotal** | Font | `16px`, `font-weight: 600` |
| **Coupon input** | `height: 40px`, `border-radius: 8px`, + apply button inline |
| **Coupon applied** | Green text, `✓ CODE`, discount amount in `--color-success` |
| **Remove coupon** | Small ✕ next to applied coupon |
| **Invalid coupon** | Red text below input: "Invalid or expired coupon code" |
| **Shipping** | "Calculated at checkout" in `--color-text-secondary` |
| **Divider** | `1px solid --color-border`, `margin: 12px 0` |
| **Total** | Font | `20px`, `font-weight: 700` |
| **Tax note** | `12px`, `color: --color-text-secondary` |
| **Checkout button** | `height: 52px`, `width: 100%`, primary accent, `border-radius: 8px`, `font-size: 16px`, `font-weight: 600` |
| **Lock icon** | `14px`, `color: --color-text-secondary`, below button |

### 1.5 Bulk Actions

| Element | Spec |
|---|---|
| Select all | Checkbox + "Select all (3 items)" label |
| Clear selected | `color: --color-error`, `font-size: 14px`, disabled if none selected |
| Position | Bottom of cart items list |

### 1.6 UI States

| State | Visual |
|---|---|
| **Loading** | Skeleton: 3 item rows + summary card |
| **Empty** | → Screen 3 (Empty Cart) |
| **Quantity change** | Debounce 500ms, optimistic update, line total recalculates |
| **Remove item** | Confirmation: "Remove from cart?" → item slides out left, 300ms |
| **Coupon applying** | Apply button → spinner |
| **Coupon success** | Green checkmark + discount row appears |
| **Coupon error** | Red text + shake animation |
| **Stock changed** | Warning banner: "Some items in your cart have changed:" + details |
| **Checkout disabled** | Button disabled + tooltip when: no items selected, out-of-stock items checked |

### 1.7 Mobile Layout

```
┌──────────────────────────┐
│  Shopping Cart (3)       │
├──────────────────────────┤
│                          │
│  Summary (collapsible)   │
│  ┌────────────────────┐  │
│  │ Total: ¥2,916   ▾  │  │  ← tap to expand
│  └────────────────────┘  │
│                          │
│  ┌─ Item 1 ───────────┐  │
│  │ ┌──┐ Product Name  │  │
│  │ │img│ Brand         │  │
│  │ └──┘ ¥1,280        │  │
│  │      Qty: [- 1 +]  │  │
│  │      [♡] [🗑]       │  │
│  └─────────────────────┘  │
│                          │
│  ┌─ Item 2 ───────────┐  │
│  │ ...                  │  │
│  └─────────────────────┘  │
│                          │
│  ┌────────────────────┐  │
│  │ Coupon: [code  ][→]│  │
│  └────────────────────┘  │
│                          │
├──────────────────────────┤
│  ¥2,916   [Checkout →]  │  ← sticky bottom bar
└──────────────────────────┘
```

| Change | Detail |
|---|---|
| Layout | Single column |
| Summary | Collapsible, shows total only by default |
| Bottom bar | Sticky: total left + checkout button right, `height: 64px` |
| Image | `64x64px` |
| Checkboxes | Hidden on mobile (all items selected by default) |

### 1.8 Animations

| Interaction | Animation | Duration |
|---|---|---|
| Remove item | Slide left + fade out | 300ms |
| Quantity change | Price counter animation (number roll) | 200ms |
| Coupon apply | Input border → green | 200ms |
| Coupon error | Input shake | 300ms |
| Summary update | Total number fade transition | 200ms |
| Add recommendation | Item slides in at top of cart | 300ms |

---

## Screen 2: Mini Cart (Header Dropdown)

**Trigger:** Hover or click on cart icon in header  
**Auth:** Any

### 2.1 Wireframe

```
                                    ┌─ Cart Icon ─┐
                                    │  🛒 (3)      │
                                    └──────┬───────┘
                                           │
                                           ▼
┌───────────────────────────────────────────────┐
│  Shopping Cart (3)                             │
│                                               │
│  ┌──┐  Pocky Chocolate 6-Pack       ¥1,280   │
│  │img│  Qty: 1                                │
│  │48 │                                        │
│  └──┘                                        │
│  ─────────────────────────────────────────── │
│  ┌──┐  Matcha Kit Kat 10-Pack       ¥1,960   │
│  │img│  Qty: 2                                │
│  │48 │                                        │
│  └──┘                                        │
│  ─────────────────────────────────────────── │
│  ┌──┐  Sushi Kit Premium            ¥2,500   │
│  │img│  Qty: 1                                │
│  │48 │                                        │
│  └──┘                                        │
│                                               │
│  ─────────────────────────────────────────── │
│  Subtotal (3 items):               ¥5,740    │
│                                               │
│  ┌───────────────┐  ┌───────────────┐        │
│  │   View Cart   │  │   Checkout    │        │
│  │  (secondary)  │  │   (primary)   │        │
│  └───────────────┘  └───────────────┘        │
└───────────────────────────────────────────────┘
```

### 2.2 Element Specs

| Element | Spec |
|---|---|
| **Trigger** | Cart icon in header, badge: red circle `18px`, `font-size: 11px`, white text |
| | Badge animation: bounce on count change |
| **Dropdown** | `width: 380px`, `max-height: 480px`, `shadow-xl`, `border-radius: 12px`, `bg: white` |
| | Position: right-aligned under cart icon |
| **Header** | `padding: 16px`, `font-size: 16px`, `font-weight: 600`, `border-bottom: 1px solid --color-border` |
| **Item row** | `padding: 12px 16px` |
| **Thumbnail** | `48x48px`, `border-radius: 4px` |
| **Product name** | `14px`, `font-weight: 500`, `line-clamp: 1` |
| **Quantity** | `12px`, `color: --color-text-secondary` |
| **Price** | `14px`, `font-weight: 600`, right-aligned |
| **Item list** | `max-height: 300px`, `overflow-y: auto` (scrollable if >4 items) |
| **Footer** | `padding: 16px`, `border-top: 1px solid --color-border` |
| **Subtotal** | `font-size: 16px`, `font-weight: 700` |
| **Buttons** | Side by side, `height: 40px`, `flex: 1`, `gap: 8px` |
| **View Cart** | Secondary style |
| **Checkout** | Primary accent style |

### 2.3 Behavior

| Action | Behavior |
|---|---|
| Desktop | Hover to open (300ms delay), click to open on touch |
| Close | Mouse leave (300ms delay) or click outside |
| Mobile | Not shown — cart icon navigates directly to full cart page |
| Empty | "Your cart is empty" + "Browse Products" link |
| Max items shown | 4 items visible, scroll for more |

### 2.4 Animations

| Interaction | Animation |
|---|---|
| Open | Slide down + fade in, 200ms |
| Close | Fade out, 150ms |
| New item added | Item highlights briefly (flash `--color-bg-warm` 1s) |
| Badge | Bounce when count changes |

---

## Screen 3: Empty Cart

**Route:** `/[locale]/cart` (when cart has 0 items)

### 3.1 Wireframe

```
┌────────────────────────────────────────────┐
│  Header                                    │
├────────────────────────────────────────────┤
│                                            │
│                                            │
│              ┌─────────────┐               │
│              │  🛍️          │               │  ← large icon, 80px
│              │  (bag icon)  │               │     color: secondary
│              └─────────────┘               │
│                                            │
│         Your cart is empty                 │  ← text-2xl, bold
│                                            │
│    Browse our products and find            │  ← text-base, secondary
│    something you love!                     │
│                                            │
│         ┌─────────────────┐                │
│         │ Continue Shopping │                │  ← Primary button
│         └─────────────────┘                │     → homepage
│                                            │
│                                            │
│  ── Popular Products ──                    │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │ Product  │ │ Product  │ │ Product  │   │  ← suggestion grid
│  │ Cards    │ │ Cards    │ │ Cards    │   │
│  └──────────┘ └──────────┘ └──────────┘   │
│                                            │
└────────────────────────────────────────────┘
```

### 3.2 Element Specs

| Element | Spec |
|---|---|
| Icon | Shopping bag SVG, `80x80px`, `color: --color-text-secondary`, `opacity: 0.5` |
| Heading | `24px`, `font-weight: 700`, `color: --color-text-primary` |
| Subtext | `16px`, `color: --color-text-secondary`, `max-width: 400px`, centered |
| Button | `height: 48px`, `padding: 0 32px`, primary style, `border-radius: 8px` |
| Container | `text-align: center`, `padding: 80px 0` |
| Suggestions | Product card grid (4 items desktop, 2 mobile), "Popular Products" section |

### 3.3 Animations

| Interaction | Animation |
|---|---|
| Page enter | Icon fade in + bounce, text slide up | 300ms |
| Hover button | Standard primary hover |

---

## Global: Cart Accessibility

| Item | Requirement |
|---|---|
| Cart icon | `aria-label="Shopping cart, 3 items"` |
| Quantity | `-` button: `aria-label="Decrease quantity"`, `+`: `aria-label="Increase quantity"` |
| Remove | `aria-label="Remove Pocky Chocolate from cart"` |
| Mini cart | `role="dialog"`, `aria-label="Shopping cart preview"` |
| Price updates | `aria-live="polite"` for total changes |
| Checkout button | `aria-disabled="true"` when disabled, with tooltip reason |
