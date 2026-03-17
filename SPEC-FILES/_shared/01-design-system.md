# NihonMart — Design System

> Document: SDD-NM-2025-SHARED-01  
> Version: v1.0  
> Source: BRD-NM-2025-001 — Section 10.2

---

## 1. Design Principles

Japanese-inspired design philosophy:

- **Omotenashi (おもてなし)** — Spirit of wholehearted hospitality
- **Minimalism** — Clean, uncluttered interface
- **Ma (間)** — Effective use of white space, letting content breathe

## 2. Color Palette

| Token | Hex | Purpose |
|---|---|---|
| `--color-bg-primary` | `#FFFFFF` | Primary white background |
| `--color-bg-warm` | `#F7F3EE` | Warm beige background (secondary sections) |
| `--color-accent` | `#C0392B` | Japanese Vermilion — CTA, highlights |
| `--color-accent-hover` | `#A93226` | Accent hover state |
| `--color-text-primary` | `#1B2A4A` | Navy — primary text |
| `--color-text-secondary` | `#5A6B8A` | Secondary text, descriptions |
| `--color-border` | `#E0E0E0` | Borders, separators |
| `--color-success` | `#27AE60` | Success state |
| `--color-warning` | `#F39C12` | Warning state |
| `--color-error` | `#E74C3C` | Error state |
| `--color-info` | `#3498DB` | Info state |

## 3. Typography

| Token | Font Family | Context |
|---|---|---|
| `--font-jp` | `Noto Sans JP` | Japanese content (Google Fonts) |
| `--font-latin` | `Inter, Noto Sans` | Latin content (EN, VI) |
| `--font-mono` | `JetBrains Mono` | Code, order numbers |

### Font Sizes

| Token | Size | Line Height | Usage |
|---|---|---|---|
| `--text-xs` | 12px | 16px | Caption, small label |
| `--text-sm` | 14px | 20px | Secondary body, meta |
| `--text-base` | 16px | 24px | Primary body |
| `--text-lg` | 18px | 28px | Subtitle |
| `--text-xl` | 20px | 28px | Small heading |
| `--text-2xl` | 24px | 32px | Section heading |
| `--text-3xl` | 30px | 36px | Page heading |
| `--text-4xl` | 36px | 40px | Hero heading |

## 4. Spacing & Layout

### Spacing Scale

| Token | Value |
|---|---|
| `--space-1` | 4px |
| `--space-2` | 8px |
| `--space-3` | 12px |
| `--space-4` | 16px |
| `--space-5` | 20px |
| `--space-6` | 24px |
| `--space-8` | 32px |
| `--space-10` | 40px |
| `--space-12` | 48px |
| `--space-16` | 64px |

### Responsive Breakpoints

| Token | Width | Layout |
|---|---|---|
| `--bp-mobile` | < 768px | 1 column |
| `--bp-tablet` | 768px – 1024px | 2 columns |
| `--bp-desktop` | > 1024px | 3–4 product columns |

### Container

| Token | Width |
|---|---|
| `--container-sm` | 640px |
| `--container-md` | 768px |
| `--container-lg` | 1024px |
| `--container-xl` | 1280px |

## 5. Border Radius

| Token | Value | Usage |
|---|---|---|
| `--radius-sm` | 4px | Input, badge |
| `--radius-md` | 8px | Card, button |
| `--radius-lg` | 12px | Modal, dropdown |
| `--radius-xl` | 16px | Banner |
| `--radius-full` | 9999px | Avatar, pill |

## 6. Shadow

| Token | Value | Usage |
|---|---|---|
| `--shadow-sm` | `0 1px 2px rgba(0,0,0,0.05)` | Subtle elevation |
| `--shadow-md` | `0 4px 6px rgba(0,0,0,0.07)` | Card hover |
| `--shadow-lg` | `0 10px 15px rgba(0,0,0,0.1)` | Dropdown, modal |
| `--shadow-xl` | `0 20px 25px rgba(0,0,0,0.15)` | Dialog overlay |

## 7. Component Tokens

### Button

| Variant | Background | Text | Border | Hover |
|---|---|---|---|---|
| Primary | `--color-accent` | `#FFFFFF` | none | `--color-accent-hover` |
| Secondary | transparent | `--color-accent` | `--color-accent` | `--color-bg-warm` |
| Ghost | transparent | `--color-text-primary` | none | `--color-bg-warm` |
| Danger | `--color-error` | `#FFFFFF` | none | darken 10% |
| Disabled | `#E0E0E0` | `#9E9E9E` | none | — |

### Input

| State | Border | Background |
|---|---|---|
| Default | `--color-border` | `#FFFFFF` |
| Focus | `--color-accent` | `#FFFFFF` |
| Error | `--color-error` | `#FFF5F5` |
| Disabled | `--color-border` | `#F5F5F5` |

## 8. Micro-interactions

| Interaction | Description | Duration |
|---|---|---|
| Card hover | Scale 1.02 + shadow-md | 200ms ease |
| Button press | Scale 0.98 | 100ms ease |
| Add to cart | Icon bounce + badge count animation | 300ms spring |
| Toast appear | Slide in from top-right + fade | 300ms ease-out |
| Toast dismiss | Fade out + slide up | 200ms ease-in |
| Page transition | Fade in content | 200ms ease |
| Skeleton loader | Shimmer animation on placeholder | 1.5s infinite |
| Image load | Blur placeholder → sharp image | 300ms ease |

## 9. Locale Formatting

| Locale | Currency | Numbers | Date |
|---|---|---|---|
| `ja-JP` | `¥1,000,000` (no decimals) | `1,000,000` | `2025年3月15日` |
| `en-US` | `$8,000.00` (2 decimals) | `8,000.00` | `March 15, 2025` |
| `vi-VN` | `1.000.000 ₫` (no decimals) | `1.000.000` | `15/03/2025` |

## 10. Icon System

- Use **Lucide Icons** or **Heroicons** (outline style)
- Standard sizes: 16px (inline), 20px (button), 24px (navigation)
- Stroke width: 1.5px
- Color: inherits from parent text color
