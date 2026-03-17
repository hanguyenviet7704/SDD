# Catalog Module — Design Specification

> Module: `catalog`  
> Version: v2.0 — Detailed Screen-by-Screen

---

## Screen 1: Homepage (Catalog Sections)

**Route:** `/[locale]`  
**Auth:** Public

### 1.1 Wireframe

```
┌──────────────────────────────────────────────────────────────────────┐
│  ┌──────┐  ┌────────────────────────────────┐  🔍  👤  🛒(3)       │
│  │Logo  │  │  Search products...             │                      │
│  └──────┘  └────────────────────────────────┘                      │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │                                                              │    │
│  │                    HERO BANNER                                │    │
│  │             "Japanese Quality, Worldwide."                    │    │
│  │                                                              │    │
│  │                       [Shop Now]                              │    │
│  │                                                              │    │
│  │  ● ○ ○ ○                                            ← →     │    │
│  └──────────────────────────────────────────────────────────────┘    │
│                                                                      │
│  ── Categories ──────────────────────────────────────────────────    │
│  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐        │
│  │  🍙    │  │  🧴    │  │  💊    │  │  🏠    │  │  🎎    │        │
│  │ Food   │  │ Beauty │  │ Health │  │ Home   │  │Culture │        │
│  │(245)   │  │(180)   │  │(120)   │  │(95)    │  │(67)    │        │
│  └────────┘  └────────┘  └────────┘  └────────┘  └────────┘        │
│                                                                      │
│  ── New Arrivals ──────────────────────────── [View All →]          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐            │
│  │ [Image]  │  │ [Image]  │  │ [Image]  │  │ [Image]  │            │
│  │ ♡   -20% │  │ ♡        │  │ ♡   -15% │  │ ♡        │            │
│  │ Brand    │  │ Brand    │  │ Brand    │  │ Brand    │            │
│  │ Product  │  │ Product  │  │ Product  │  │ Product  │            │
│  │ ¥1,200   │  │ ¥980     │  │ ¥2,500   │  │ ¥550     │            │
│  │ ★★★★☆(24)│  │ ★★★★★(8) │  │ ★★★☆☆(42)│  │ ★★★★☆(15)│            │
│  │ Only 3!  │  │          │  │          │  │          │            │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘            │
│                                                                      │
│  ── Best Sellers ─────────────────────────── [View All →]          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐            │
│  │ (same card layout as above)                         │            │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘            │
│                                                                      │
│  ── Featured Brands ────────────────────────────────────            │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐                    │
│  │  [Logo]    │  │  [Logo]    │  │  [Logo]    │                    │
│  │  Glico     │  │  Meiji     │  │  Calbee    │                    │
│  └────────────┘  └────────────┘  └────────────┘                    │
│                                                                      │
├──────────────────────────────────────────────────────────────────────┤
│  Footer: About · Contact · FAQ · Terms · Privacy · Language         │
└──────────────────────────────────────────────────────────────────────┘
```

### 1.2 Hero Banner Specs

| Element | Spec |
|---|---|
| Container | Full width, `height: 400px` (desktop), `280px` (mobile) |
| Image | `object-fit: cover`, lazy load |
| Overlay | `linear-gradient(rgba(0,0,0,0), rgba(0,0,0,0.4))` |
| Headline | `font-size: 36px`, `font-weight: 700`, `color: white` |
| CTA button | `height: 48px`, `padding: 0 32px`, `bg: --color-accent`, `color: white`, `border-radius: 24px` |
| Dots | `8px` circles, active: `--color-accent`, inactive: `rgba(255,255,255,0.5)` |
| Arrows | `40x40px` circular, `bg: rgba(255,255,255,0.8)`, hover: `bg: white` |
| Auto-slide | Every 5s, pause on hover |
| Transition | Crossfade, 500ms ease |
| Mobile | `height: 280px`, text smaller (`24px`), single line |

### 1.3 Category Grid Specs

| Element | Spec |
|---|---|
| Card | `width: 120px`, `padding: 20px 16px`, `text-align: center`, `border-radius: 12px` |
| Icon | `40px`, centered (emoji or custom icon) |
| Name | `font-size: 14px`, `font-weight: 500`, `margin-top: 8px` |
| Count | `font-size: 12px`, `color: --color-text-secondary` |
| Hover | `bg: --color-bg-warm`, `transform: translateY(-2px)`, 200ms |
| Grid | Horizontal scroll on mobile, flex wrap on desktop |
| Gap | `16px` |

### 1.4 Section Header Specs

| Element | Spec |
|---|---|
| Title | `font-size: 24px`, `font-weight: 700`, `color: --color-text-primary` |
| "View All" link | `font-size: 14px`, `color: --color-accent`, `font-weight: 500`, with → arrow |
| Margin | `margin-bottom: 20px`, `margin-top: 48px` |

### 1.5 Product Card — Full Spec

```
┌──────────────────────────┐
│  ┌──────────────────────┐│
│  │                      ││ ← aspect-ratio: 1/1
│  │    Product Image     ││   object-fit: cover
│  │                      ││   lazy load + blur-up
│  │  ♡              -20% ││ ← wishlist TL, badge BR
│  └──────────────────────┘│
│  padding: 12px           │
│  Brand Name              │ ← 12px, secondary
│  Product Title Max Two   │ ← 14px, weight 500
│  Lines of Text Here      │   line-clamp: 2
│                          │
│  ¥1,200  ¥1,500          │ ← 16px accent / 12px strikethrough
│  ★★★★☆ (24)              │ ← gold stars + count
│                          │
│  Only 3 left             │ ← 12px, warning (stock ≤ 10)
└──────────────────────────┘
```

| Element | Property | Value |
|---|---|---|
| **Card** | Border | `1px solid --color-border` |
| | Border radius | `8px` |
| | Background | `white` |
| | Overflow | `hidden` |
| | Cursor | `pointer` |
| | Hover | `translateY(-4px)`, `shadow-md`, 200ms |
| **Image** | Aspect ratio | `1/1` |
| | Background | `--color-bg-warm` (placeholder) |
| | Loading | Blur-up placeholder → sharp image |
| **Wishlist ♡** | Position | `absolute`, top `8px`, right `8px` |
| | Size | `36x36px` touch target, icon `20px` |
| | Default | Outline heart, `color: white`, `text-shadow` |
| | Active | Filled heart, `color: --color-accent` |
| | Animation | Scale 1.3 bounce + color fill, 200ms spring |
| **Discount badge** | Position | `absolute`, bottom `8px`, right `8px` |
| | Style | `bg: --color-accent`, `color: white`, `padding: 2px 8px`, `border-radius: 4px`, `font-size: 12px`, `font-weight: 600` |
| **Brand** | Font | `12px`, `color: --color-text-secondary` |
| **Name** | Font | `14px`, `font-weight: 500`, `color: --color-text-primary` |
| | Clamp | `line-clamp: 2`, `min-height: 40px` |
| **Sale price** | Font | `16px`, `font-weight: 700`, `color: --color-accent` |
| **Original** | Font | `12px`, `text-decoration: line-through`, `color: --color-text-secondary` |
| **Stars** | Color | `#F39C12` (gold), size `12px` |
| **Count** | Font | `12px`, `color: --color-text-secondary` |
| **Low stock** | Font | `12px`, `color: --color-warning` |
| | Visibility | Only when `stock <= 10 && stock > 0` |
| **Out of stock** | Overlay | Semi-transparent white `rgba(255,255,255,0.7)` |
| | Badge | "Out of Stock" center, `bg: #EF4444`, `color: white`, `border-radius: 4px` |

### 1.6 Mobile Layout

| Section | Mobile Change |
|---|---|
| Header | Search icon (tap to expand), hamburger menu |
| Hero | `height: 280px`, text `24px`, full-bleed |
| Categories | Horizontal scroll, `scroll-snap-type: x mandatory` |
| Product grids | 2 columns, `gap: 12px` |
| "View All" | Below grid, centered button style |
| Featured Brands | Horizontal scroll |

---

## Screen 2: Category / Listing Page

**Route:** `/[locale]/categories/[slug]`  
**Auth:** Public

### 2.1 Wireframe

```
┌───────────────────────────────────────────────────────────────┐
│  Header + Search                                              │
├───────────────────────────────────────────────────────────────┤
│  Breadcrumb: Home > Food > Sweets                            │
│                                                               │
│  Sweets (156 products)                     Sort: [Newest ▾]  │
│                                                               │
│  ┌──────────────┐  ┌──────────────────────────────────────┐  │
│  │ FILTERS      │  │                                      │  │
│  │              │  │  ┌────────┐ ┌────────┐ ┌────────┐   │  │
│  │ Price Range  │  │  │Product │ │Product │ │Product │   │  │
│  │ ¥[__]-¥[__] │  │  │ Card 1 │ │ Card 2 │ │ Card 3 │   │  │
│  │ ──────●──── │  │  │        │ │        │ │        │   │  │
│  │              │  │  └────────┘ └────────┘ └────────┘   │  │
│  │ Brand        │  │  ┌────────┐ ┌────────┐ ┌────────┐   │  │
│  │ ☑ Glico (24)│  │  │Product │ │Product │ │Product │   │  │
│  │ ☐ Meiji (18)│  │  │ Card 4 │ │ Card 5 │ │ Card 6 │   │  │
│  │ ☐ Calbee(12)│  │  │        │ │        │ │        │   │  │
│  │ [+3 more]   │  │  └────────┘ └────────┘ └────────┘   │  │
│  │              │  │                                      │  │
│  │ Rating       │  │  ┌────────┐ ┌────────┐ ┌────────┐   │  │
│  │ ○ ★★★★★ up  │  │  │ Card 7 │ │ Card 8 │ │ Card 9 │   │  │
│  │ ● ★★★★☆ up  │  │  └────────┘ └────────┘ └────────┘   │  │
│  │ ○ ★★★☆☆ up  │  │                                      │  │
│  │              │  │  ┌────────────────────────────────┐   │  │
│  │ ☑ In stock  │  │  │       Load More (20/156)       │   │  │
│  │ ☐ On sale   │  │  └────────────────────────────────┘   │  │
│  │              │  │                                      │  │
│  │ [Clear All] │  └──────────────────────────────────────┘  │
│  └──────────────┘                                            │
└───────────────────────────────────────────────────────────────┘
```

### 2.2 Filter Sidebar Specs

| Element | Spec |
|---|---|
| **Sidebar** | `width: 260px`, `position: sticky`, `top: 80px` |
| **Section title** | `14px`, `font-weight: 600`, `margin-bottom: 12px` |
| **Price range** | Dual-thumb slider, `accent` color track, `height: 4px` |
| | Text inputs: `width: 80px`, `height: 36px`, prefix "¥" |
| **Checkbox item** | `14px`, count in `--color-text-secondary` |
| | Checkbox: `18x18px`, checked: `bg: --color-accent` |
| **Show more** | Link, `14px`, `--color-accent` |
| **Radio (rating)** | Radio + star icons, gold filled |
| **Clear all** | Link, `14px`, `--color-text-secondary`, centered |
| **Mobile** | Bottom sheet drawer (slide up), full-width, `max-height: 80vh`, `border-radius: 16px 16px 0 0` |
| | Trigger: floating "Filter" button bottom-left |

### 2.3 Sort Dropdown

| Element | Spec |
|---|---|
| Trigger | `height: 40px`, `border: 1px solid --color-border`, `border-radius: 8px`, `padding: 0 12px` |
| Options | Newest, Best Selling, Price (Low→High), Price (High→Low), Highest Rated |
| Dropdown | `shadow-lg`, `border-radius: 8px`, `min-width: 200px` |

### 2.4 Pagination ("Load More")

| Element | Spec |
|---|---|
| Button | `width: 100%`, `height: 48px`, secondary style, `border-radius: 8px` |
| Text | "Load More (showing 20 of 156)" |
| Loading | Button text → spinner |
| Alternative | Infinite scroll (as the grid approaches bottom, auto-load next page) |

### 2.5 Active Filter Tags

```
Applied: [Glico ✕] [★★★★+ ✕] [¥500-¥2000 ✕]    [Clear All]
```

| Element | Spec |
|---|---|
| Tag | `padding: 4px 12px`, `bg: --color-bg-warm`, `border-radius: 16px`, `font-size: 13px` |
| Remove ✕ | `12px`, `margin-left: 6px`, hover: `--color-error` |

### 2.6 UI States

| State | Visual |
|---|---|
| **Loading** | Skeleton grid: 9 card placeholders (pulse animation) |
| **Empty** | Centered: illustration + "No products match your filters" + "Clear Filters" button |
| **Error** | Centered: retry button + error message |
| **Filter applied** | Active filter tags above grid, products fade out/in, 200ms |

### 2.7 Mobile Layout

| Element | Change |
|---|---|
| Filter sidebar | Hidden → floating "Filter" FAB (bottom-left) → opens bottom sheet |
| Sort | Inline dropdown stays |
| Grid | 2 columns, `gap: 12px` |
| Breadcrumb | Truncated with "..." for deep paths |

---

## Screen 3: Search Results + Autocomplete

**Route:** `/[locale]/search?q=xxx`  
**Auth:** Public

### 3.1 Autocomplete Dropdown

```
┌─────────────────────────────────────────┐
│  🔍 │ poc█                              │  ← Search bar (header)
└─────┼───────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────┐
│  ┌──┐ Pocky Chocolate 6-Pack           │  ← Product suggestion
│  │img│ Glico · ¥1,280                   │
│  └──┘                                   │
│  ───────────────────────────────────── │
│  ┌──┐ Pocky Strawberry                 │
│  │img│ Glico · ¥1,180                   │
│  └──┘                                   │
│  ───────────────────────────────────── │
│  ┌──┐ Pocky Matcha 4-Pack              │
│  │img│ Glico · ¥980                     │
│  └──┘                                   │
│  ───────────────────────────────────── │
│  🔍 See all results for "poc" (24)     │  ← Footer link
└─────────────────────────────────────────┘
```

| Element | Spec |
|---|---|
| **Trigger** | After 2 characters typed, debounce 300ms |
| **Dropdown** | `max-height: 420px`, `shadow-xl`, `border-radius: 12px`, `bg: white` |
| **Product row** | `padding: 12px 16px`, thumbnail `40x40px`, name `14px`, brand+price `12px secondary` |
| **Hover** | `bg: --color-bg-warm` |
| **Keyboard** | Arrow keys navigate, Enter selects, Escape closes |
| **Footer** | `padding: 12px 16px`, `bg: --color-bg-warm`, `font-size: 14px`, `color: --color-accent` |
| **No results** | "No suggestions for "xxx"" with recent searches below |
| **Animation** | Slide down + fade in, 150ms |

### 3.2 Search Results Page

Same layout as Category/Listing page with:
- Header: `"Search results for "pocky" (24 results)"`
- If no results: special empty state with spelling suggestions

### 3.3 No Results State

```
┌───────────────────────────────────┐
│                                   │
│    🔍 (large icon, 64px)          │
│                                   │
│    No results for "xyzabc"        │  ← text-xl
│                                   │
│    Try checking your spelling     │  ← text-sm, secondary
│    or search for something else   │
│                                   │
│    Suggestions:                   │
│    • Pocky  • Matcha  • Mochi     │  ← clickable tags
│                                   │
│    ── Popular Products ──         │
│    (4 product cards)              │
│                                   │
└───────────────────────────────────┘
```

---

## Screen 4: Product Detail Page

**Route:** `/[locale]/products/[slug]`  
**Auth:** Public (review requires login)

### 4.1 Wireframe

```
┌────────────────────────────────────────────────────────────────────┐
│  Breadcrumb: Home > Food > Sweets > Pocky Chocolate                │
├──────────────────────────┬─────────────────────────────────────────┤
│                          │                                         │
│  ┌──────────────────┐   │  Brand: Glico                ← 14px    │
│  │                  │   │  link to brand page                     │
│  │                  │   │                                         │
│  │   MAIN IMAGE     │   │  Pocky Chocolate              ← 30px   │
│  │                  │   │  6-Pack                        bold     │
│  │  (zoom on hover) │   │                                         │
│  │                  │   │  ★★★★☆ 4.2 (156 reviews)     ← gold    │
│  │                  │   │       link to reviews section           │
│  └──────────────────┘   │                                         │
│                          │  ┌────────────────────────────┐         │
│  ┌──┐ ┌──┐ ┌──┐ ┌──┐   │  │ ¥1,280         -20%       │         │
│  │t1│ │t2│ │t3│ │▶v│   │  │ text-3xl       badge       │         │
│  └──┘ └──┘ └──┘ └──┘   │  │ ¥1,600                     │         │
│   ↑active               │  │ strikethrough              │         │
│                          │  └────────────────────────────┘         │
│                          │                                         │
│                          │  ⚠ Only 8 left in stock      ← warning │
│                          │                                         │
│                          │  Quantity                               │
│                          │  ┌──┐ ┌──────┐ ┌──┐                    │
│                          │  │ - │ │  1   │ │ + │                   │
│                          │  └──┘ └──────┘ └──┘                    │
│                          │  Max: 10 per order                      │
│                          │                                         │
│                          │  ┌─────────────┐ ┌─────────────┐       │
│                          │  │ Add to Cart  │ │  Buy Now    │       │
│                          │  │ (secondary)  │ │  (primary)  │       │
│                          │  └─────────────┘ └─────────────┘       │
│                          │                                         │
│                          │  ♡ Add to Wishlist                      │
│                          │  🔗 Copy Link       📤 Share            │
├──────────────────────────┴─────────────────────────────────────────┤
│                                                                     │
│  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐          │
│  │Description│ │Ingredients│ │How to Use │ │ Allergens │          │
│  └─────┬─────┘ └───────────┘ └───────────┘ └───────────┘          │
│        ▼                                                            │
│  ┌─────────────────────────────────────────────────────────┐       │
│  │  A classic chocolate-coated biscuit stick snack from    │       │
│  │  Glico, Japan's most beloved snack brand since 1966.   │       │
│  │  This 6-pack bundle is perfect for sharing...           │       │
│  │                                                         │       │
│  │  • Net Weight: 350g (6 x 58g)                          │       │
│  │  • Origin: Japan                                        │       │
│  │  • Shelf Life: 12 months                               │       │
│  └─────────────────────────────────────────────────────────┘       │
│                                                                     │
├── Customer Reviews (156) ──────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────────┐  ┌──────────────────────────────────┐    │
│  │  4.2 / 5.0          │  │ ████████████████████ 5★ (89)     │    │
│  │  ★★★★☆ (156)        │  │ ███████████         4★ (42)     │    │
│  │                     │  │ ██████              3★ (18)     │    │
│  │  [Write a Review]   │  │ ███                 2★ (5)      │    │
│  └─────────────────────┘  │ ██                  1★ (2)      │    │
│                            └──────────────────────────────────┘    │
│                                                                     │
│  Sort: [Most Recent ▾]    Filter: [All Stars ▾]                    │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────┐      │
│  │  ★★★★★  "Delicious!"                       Mar 15, 2025 │      │
│  │  Tanaka H. · Verified Purchase                           │      │
│  │  Haven't had these in a while. Great value with 6-pack.  │      │
│  │  ┌──┐ ┌──┐                                               │      │
│  │  │img│ │img│  ← review photos                            │      │
│  │  └──┘ └──┘                                               │      │
│  │  👍 12  │  Report                                        │      │
│  │                                                          │      │
│  │  ↳ Shop reply: Thank you for your kind words! — Admin    │      │
│  └──────────────────────────────────────────────────────────┘      │
│                                                                     │
│  (more review items...)                                             │
│                                                                     │
│  [Load More Reviews]                                               │
│                                                                     │
├── Related Products ────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐          │
│  │ Product  │  │ Product  │  │ Product  │  │ Product  │          │
│  │ Cards    │  │ Cards    │  │ Cards    │  │ Cards    │          │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘          │
└────────────────────────────────────────────────────────────────────┘
```

### 4.2 Image Gallery Specs

| Element | Spec |
|---|---|
| Main image | `max-width: 500px`, `aspect-ratio: 1/1`, `border-radius: 8px` |
| Zoom | On hover: 2x zoom, lens follows cursor, cursor: crosshair |
| Thumbnails | `60x60px`, `border-radius: 4px`, `gap: 8px` |
| Active thumb | `border: 2px solid --color-accent` |
| Video thumb | Play icon overlay ▶ |
| Navigation | Click thumbnail to switch, auto-slide disabled |
| Animation | Main image crossfade, 200ms |
| Mobile | Full-width swipeable carousel, dots indicator |

### 4.3 Price Block Specs

| Element | Spec |
|---|---|
| Sale price | `30px`, `font-weight: 700`, `color: --color-accent` |
| Original price | `16px`, `text-decoration: line-through`, `color: --color-text-secondary` |
| Discount badge | Inline, `bg: --color-accent`, `color: white`, `padding: 2px 8px`, `border-radius: 4px`, `font-size: 14px` |
| Currency | Prefix "¥", no decimal for JPY |

### 4.4 Quantity Selector

| Element | Spec |
|---|---|
| Container | `height: 44px`, `border: 1px solid --color-border`, `border-radius: 8px`, inline-flex |
| -/+ buttons | `44x44px`, `font-size: 18px`, hover: `bg: --color-bg-warm` |
| Input | `width: 60px`, center-aligned, `font-size: 16px`, `font-weight: 600` |
| Min | 1 (- button disabled at 1) |
| Max | 10 per order, or stock count (whichever is lower) |
| Disabled | `opacity: 0.5` at limits |

### 4.5 Action Buttons

| Button | Style | Hover | Click |
|---|---|---|---|
| Add to Cart | secondary, `48px`, `flex: 1`, `border: 1px solid --color-accent`, `color: --color-accent` | `bg: rgba(192,57,43,0.05)` | icon → checkmark (300ms) + cart badge bounce |
| Buy Now | primary, `48px`, `flex: 1`, `bg: --color-accent`, `color: white` | `bg: --color-accent-hover` | redirect to checkout |

### 4.6 Product Tabs

| Element | Spec |
|---|---|
| Tab bar | `border-bottom: 2px solid --color-border` |
| Tab item | `padding: 12px 24px`, `font-size: 16px`, `font-weight: 500` |
| Active tab | `color: --color-accent`, `border-bottom: 2px solid --color-accent` |
| Inactive tab | `color: --color-text-secondary` |
| Animation | Underline slides to active tab, content fades, 200ms |
| Food tabs | Description, Ingredients, How to Use, Allergens |
| Non-food | Description, Details, How to Use |

### 4.7 Allergen Tab (food products)

```
┌──────────────────────────────────────────┐
│  ⚠ Allergen Information                  │
│                                          │
│  This product contains:                  │
│  ┌──────┐ ┌──────┐ ┌──────┐             │
│  │🌾    │ │🥛    │ │🫘    │             │
│  │Wheat │ │Milk  │ │Soy   │             │
│  └──────┘ └──────┘ └──────┘             │
│                                          │
│  May also contain traces of:             │
│  Peanuts, Tree nuts                      │
│                                          │
│  ⚠ If you have allergies, please         │
│  consult a medical professional.         │
└──────────────────────────────────────────┘
```

### 4.8 Review Section Specs

| Element | Spec |
|---|---|
| Rating summary | Left: big number + stars + count. Right: bar chart |
| Bar chart | `height: 8px`, filled `--color-accent`, unfilled `--color-border`, `border-radius: 4px` |
| Review card | `padding: 16px`, `border-bottom: 1px solid --color-border` |
| Stars | Gold, `16px` |
| Username | `14px`, `font-weight: 500` |
| "Verified" badge | `12px`, `color: --color-success` |
| Review photos | `60x60px`, `border-radius: 4px`, click to view full |
| Reply | Indented `20px`, `bg: --color-bg-warm`, `border-radius: 8px`, `padding: 12px` |
| Helpful | 👍 count, `14px`, clickable |

### 4.9 UI States

| State | Visual |
|---|---|
| **Loading** | Skeleton: image placeholder + text lines |
| **Out of stock** | Both buttons disabled: "Out of Stock", quantity selector hidden |
| **Low stock** | Warning icon + "Only X left" in `--color-warning` |
| **Add to cart success** | Button text → "✓ Added!" (green, 2s), cart icon bounces |
| **Not found** | 404 page: "Product not found" + "Browse Products" CTA |
| **Review eligible** | "Write a Review" button visible (purchased + 24h-90d) |
| **Review ineligible** | "Write a Review" button hidden or disabled with tooltip |

### 4.10 Mobile Layout

| Element | Change |
|---|---|
| Layout | Single column: gallery → info → tabs → reviews → related |
| Gallery | Full-width swipeable carousel with dots |
| Price + buttons | Sticky bottom bar: price left + "Add to Cart" right |
| Tabs | Horizontal scroll |

---

## Screen 5: Brand Page

**Route:** `/[locale]/brands/[slug]`  
**Auth:** Public

### 5.1 Wireframe

```
┌────────────────────────────────────────────────────────────┐
│  ┌──────────────────────────────────────────────────────┐  │
│  │                BRAND BANNER                          │  │
│  │  ┌────┐                                              │  │
│  │  │Logo│  Glico                                       │  │
│  │  └────┘  "Creating smiles since 1922"                │  │
│  │          245 products                                │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                            │
│  About Glico                                              │
│  Glico is a Japanese food manufacturer known for the       │
│  iconic Glico Running Man sign in Osaka...  [Read More]   │
│                                                            │
│  ── Products by Glico ──────────── Sort: [Newest ▾]       │
│  (Product grid — same as category page, no filter sidebar) │
│                                                            │
│  [Load More]                                              │
└────────────────────────────────────────────────────────────┘
```

| Element | Spec |
|---|---|
| Banner | `height: 240px`, `bg: brand color or gradient`, `border-radius: 0` |
| Logo | `80x80px`, `border-radius: 12px`, `border: 3px solid white`, `shadow-md` |
| Brand name | `30px`, `font-weight: 700`, `color: white` |
| Description | `14px`, `color: rgba(255,255,255,0.9)` |
| About section | `max-width: 800px`, expandable with "Read More" link |

---

## Screen 6: Write Review Modal

**Trigger:** Click "Write a Review" on product detail  
**Auth:** Required + must have purchased

### 6.1 Wireframe

```
┌─────────────────────────────────────────────┐
│  Write a Review                     ✕       │  ← modal title + close
│─────────────────────────────────────────────│
│                                             │
│  ┌──┐ Pocky Chocolate 6-Pack               │  ← product reference
│  │img│ Glico · ¥1,280                       │
│  └──┘                                       │
│                                             │
│  Your Rating *                              │
│  ☆ ☆ ☆ ☆ ☆                                 │  ← clickable stars
│  Tap to rate                                │
│                                             │
│  Title                                      │
│  ┌─────────────────────────────────┐        │
│  │ Summarize your experience       │        │
│  └─────────────────────────────────┘        │
│                                             │
│  Review *                                   │
│  ┌─────────────────────────────────┐        │
│  │                                 │        │
│  │ Tell us what you think about    │        │  ← textarea
│  │ this product...                 │        │     min 50, max 1000
│  │                                 │        │
│  └─────────────────────────────────┘        │
│  23/1000 characters                         │
│                                             │
│  Photos (optional)                          │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐       │
│  │  +   │ │ img1 │ │ img2 │ │      │       │  ← max 5 images
│  │ Add  │ │  ✕   │ │  ✕   │ │      │       │
│  └──────┘ └──────┘ └──────┘ └──────┘       │
│                                             │
│  ┌──────────────────────┐                   │
│  │   Submit Review      │                   │  ← Primary button
│  └──────────────────────┘                   │
│                                             │
│  By submitting, you agree to our review     │
│  guidelines. Reviews are subject to         │
│  moderation.                                │
│                                             │
└─────────────────────────────────────────────┘
```

### 6.2 Form Fields

| Field | Type | Validation | Error |
|---|---|---|---|
| Rating | Stars (1-5) | Required | "Please select a rating" |
| Title | text | Optional, max 100 chars | "Title too long" |
| Body | textarea | Required, 50-1000 chars | "Review must be at least 50 characters" |
| Photos | file[] | Optional, max 5, each ≤5MB, JPG/PNG | "Image too large" / "Max 5 photos" |

### 6.3 Star Rating Interaction

| Action | Visual |
|---|---|
| Hover | Stars fill gold up to hovered star |
| Click | Stars lock at clicked position |
| Labels | 1: "Poor", 2: "Fair", 3: "Average", 4: "Good", 5: "Excellent" |

### 6.4 UI States

| State | Visual |
|---|---|
| **Default** | Empty form, stars unselected |
| **Submitting** | Button → spinner + "Submitting...", form disabled |
| **Success** | Modal fades → success toast: "Thank you! Your review will appear after moderation." |
| **Error: Profanity** | Inline error: "Your review contains inappropriate language" |
| **Error: Duplicate** | Inline error: "You've already reviewed this product" |

### 6.5 Modal Specs

| Element | Spec |
|---|---|
| Overlay | `bg: rgba(0,0,0,0.5)`, click to close |
| Modal | `max-width: 560px`, `max-height: 90vh`, `overflow-y: auto`, `border-radius: 12px` |
| Mobile | Full-screen bottom sheet, slide up, `border-radius: 16px 16px 0 0` |
| Animation | Fade in + scale from 0.95, 200ms |
| Close | ✕ button top-right + Escape key + overlay click |

---

## Global: Animations Summary

| Interaction | Animation | Duration |
|---|---|---|
| Product card hover | translateY(-4px) + shadow-md | 200ms |
| Add to cart | Button → checkmark + cart badge bounce | 300ms |
| Image gallery switch | Crossfade | 200ms |
| Image zoom (desktop) | 2x scale at cursor, instant | — |
| Filter apply | Grid fade out → fade in | 200ms |
| Wishlist toggle | Heart scale 1.3 + color fill | 200ms spring |
| Autocomplete dropdown | Slide down + fade in | 150ms |
| Tab switch | Content fade + underline slide | 200ms |
| Load more | Skeleton cards → populated cards | 300ms |
| Modal open | Overlay fade + modal scale 0.95→1 | 200ms |
| Bottom sheet (mobile) | Slide up from bottom | 300ms |

## Global: Accessibility

| Item | Requirement |
|---|---|
| Images | All product images have `alt` text |
| Search | `role="search"`, `aria-label="Product search"` |
| Autocomplete | `role="listbox"`, `aria-activedescendant` for keyboard nav |
| Stars | `role="radiogroup"`, each star `role="radio"` with `aria-label` |
| Modals | Focus trap, Escape to close, `aria-modal="true"` |
| Tabs | `role="tablist"`, `role="tab"`, `role="tabpanel"` |
| Filter | `aria-expanded` on collapsible sections |
| Color contrast | All text WCAG AA 4.5:1 minimum |
