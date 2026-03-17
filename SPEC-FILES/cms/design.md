# CMS Module — Design Specification

> Module: `cms`  
> Version: v2.0 — Detailed Screen-by-Screen

---

## Screen 1: Banner Management (Admin)

**Route:** `/admin/cms/banners`  
**Auth:** Admin only

### 1.1 Wireframe

```
┌────────────────────────────────────────────────────────────────┐
│  Admin > CMS > Banner Management               [+ Add Banner] │
│                                                                │
│  Active banners are displayed on the homepage carousel.        │
│  Drag to reorder. Maximum 8 active banners.                   │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ ≡ │ Preview        │ Title          │ Dates       │ Act │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │ ≡ │ ┌────────────┐ │ Summer Sale    │ Jun 1-Aug31 │ ●ON │  │
│  │   │ │ [thumb]    │ │ "Big Summer   │ 2025        │     │  │
│  │   │ │ 160x80     │ │  Savings"     │             │[⋮]  │  │
│  │   │ └────────────┘ │               │             │     │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │ ≡ │ ┌────────────┐ │ New Arrivals  │ Always      │ ●ON │  │
│  │   │ │ [thumb]    │ │ "Fresh from  │             │     │  │
│  │   │ │            │ │  Japan"      │             │[⋮]  │  │
│  │   │ └────────────┘ │               │             │     │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │ ≡ │ ┌────────────┐ │ Welcome       │ Always      │ ○OFF│  │
│  │   │ │ [thumb]    │ │ "Discover    │             │     │  │
│  │   │ │            │ │  Japanese"   │             │[⋮]  │  │
│  │   │ └────────────┘ │               │             │     │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  Active: 2/8 banners                                          │
└────────────────────────────────────────────────────────────────┘
```

### 1.2 Add/Edit Banner Modal

```
┌─ Add Banner ──────────────────────────────────┐
│  Add Homepage Banner                     ✕    │
│                                               │
│  Banner Image *  (Recommended: 1440x400px)    │
│  ┌──────────────────────────────────────┐     │
│  │                                      │     │
│  │     📷 Drop image here or            │     │  ← drag-drop zone
│  │        click to upload               │     │
│  │                                      │     │
│  │     JPG/PNG, max 2MB                 │     │
│  └──────────────────────────────────────┘     │
│                                               │
│  Title (overlay text) *                       │
│  ┌──────────────────────────────────────┐     │
│  │ Summer Sale — Up to 30% Off         │     │
│  └──────────────────────────────────────┘     │
│                                               │
│  Subtitle (overlay text)                      │
│  ┌──────────────────────────────────────┐     │
│  │ Shop our biggest sale of the year   │     │
│  └──────────────────────────────────────┘     │
│                                               │
│  CTA Button Text       CTA Link              │
│  ┌────────────────┐   ┌────────────────┐      │
│  │ Shop Now        │   │ /categories/sale│     │
│  └────────────────┘   └────────────────┘      │
│                                               │
│  Schedule                                     │
│  ● Always active  ○ Set date range           │
│  ┌──────────────┐   ┌──────────────┐          │
│  │ 📅 Start     │   │ 📅 End       │          │
│  └──────────────┘   └──────────────┘          │
│                                               │
│  ── Preview ──                                │
│  ┌──────────────────────────────────────┐     │
│  │  [Image preview with overlay text]   │     │
│  │  "Summer Sale — Up to 30% Off"      │     │
│  │  "Shop our biggest..."               │     │
│  │             [Shop Now]               │     │
│  └──────────────────────────────────────┘     │
│                                               │
│  [Cancel]                    [Save Banner]    │
└───────────────────────────────────────────────┘
```

### 1.3 Table & Interaction Specs

| Element | Spec |
|---|---|
| Drag handle ≡ | `cursor: grab`, `color: --color-text-secondary`, drag-and-drop reorder |
| Thumbnail | `160x80px`, `border-radius: 4px`, object-fit cover |
| Active toggle | Switch, `width: 40px`, `height: 20px`, green when on |
| Actions [⋮] | Edit, Duplicate, Deactivate, Delete |
| Drag animation | Item lifts with `shadow-xl`, semi-transparent rows below shift |
| Delete | Confirmation dialog |
| Upload | Drag-drop zone with dashed border, `border-radius: 8px` |
| Preview | Real-time preview in modal, matches homepage banner styling |

---

## Screen 2: Static Page Editor (Admin)

**Route:** `/admin/cms/pages/:slug/edit`  
**Auth:** Admin only

### 2.1 Wireframe

```
┌────────────────────────────────────────────────────────────────┐
│  Admin > CMS > Pages > Edit: About Us       [Preview] [Save]  │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Page Details                                            │  │
│  │                                                          │  │
│  │  Slug: /about-us  (read-only for existing pages)         │  │
│  │                                                          │  │
│  │  Language: [🇯🇵 JA] [🇬🇧 EN] [🇻🇳 VI]                      │  │
│  │  (tab switcher — each tab has own title + content)       │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Title (English)                                         │  │
│  │  ┌──────────────────────────────────────────────────┐    │  │
│  │  │ About NihonMart                                  │    │  │
│  │  └──────────────────────────────────────────────────┘    │  │
│  │                                                          │  │
│  │  Content (English)                                       │  │
│  │  ┌──────────────────────────────────────────────────┐    │  │
│  │  │ [B] [I] [U] │ H1 H2 H3 │ [•] [1.] │ [img] [🔗] │   │  │
│  │  ├──────────────────────────────────────────────────┤    │  │
│  │  │                                                  │    │  │
│  │  │  Rich text content area...                       │    │  │  ← WYSIWYG
│  │  │  Supports headings, lists, images, links,        │    │  │
│  │  │  tables, code blocks.                            │    │  │
│  │  │                                                  │    │  │
│  │  │  Min height: 400px                               │    │  │
│  │  │                                                  │    │  │
│  │  └──────────────────────────────────────────────────┘    │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  SEO Settings                                            │  │
│  │                                                          │  │
│  │  Meta Title                                              │  │
│  │  ┌──────────────────────────────────────────────────┐    │  │
│  │  │ About NihonMart — Japanese Products Online       │    │  │
│  │  └──────────────────────────────────────────────────┘    │  │
│  │  56/60 characters                                        │  │
│  │                                                          │  │
│  │  Meta Description                                        │  │
│  │  ┌──────────────────────────────────────────────────┐    │  │
│  │  │ Discover the story behind NihonMart. We bring    │    │  │
│  │  │ authentic Japanese products directly to...       │    │  │
│  │  └──────────────────────────────────────────────────┘    │  │
│  │  120/160 characters                                      │  │
│  │                                                          │  │
│  │  OG Image                                                │  │
│  │  ┌──────────────────┐                                    │  │
│  │  │ [thumbnail]      │  [Upload] [Remove]                │  │
│  │  └──────────────────┘                                    │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  Status: ● Published  ○ Draft                                 │
│                                                                │
│  Last saved: Mar 17, 2025 10:30    [Auto-save: ON]            │
│                                                                │
│  [Delete Page]              [Save as Draft] [Publish]         │
│    (danger)                  (secondary)     (primary)        │
└────────────────────────────────────────────────────────────────┘
```

### 2.2 WYSIWYG Editor Specs

| Element | Spec |
|---|---|
| Editor | TipTap or Quill.js based |
| Toolbar | Sticky top, `height: 44px`, `border-bottom: 1px solid --color-border` |
| Tools | Bold, Italic, Underline, H1-H3, Bullet list, Number list, Image upload, Link, Table, Code block |
| Min height | `400px` |
| Image upload | Within editor: drag-drop or click to insert, auto-uploads to CDN |
| Auto-save | Every 30s if dirty, indicator in footer |

### 2.3 Language Tab Interaction

| Element | Spec |
|---|---|
| Tab bar | Flag icon + language code, `gap: 4px` |
| Active | `bg: --color-accent`, `color: white`, `border-radius: 6px` |
| Switching | Content fades between languages, 200ms |
| Missing translation | Warning badge on tab: "⚠ No content" |

---

## Screen 3: Static Page Display (Storefront)

**Route:** `/[locale]/pages/:slug`  
**Auth:** Public

### 3.1 Wireframe

```
┌────────────────────────────────────────────────────────────┐
│  Header                                                    │
├────────────────────────────────────────────────────────────┤
│  Breadcrumb: Home > About Us                              │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                                                      │  │
│  │  About NihonMart                        ← h1, 36px  │  │
│  │                                                      │  │
│  │  ──────────────────────────────────────              │  │
│  │                                                      │  │
│  │  Rich HTML content rendered here.                    │  │
│  │  Supports all formatting from the editor:            │  │
│  │  headings, paragraphs, lists, images, tables, etc.   │  │
│  │                                                      │  │
│  │  Images are responsive (max-width: 100%)             │  │
│  │  Tables are overflow-x: auto on mobile               │  │
│  │                                                      │  │
│  │  max-width: 800px, centered                          │  │
│  │  padding: 48px 0                                     │  │
│  │                                                      │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                            │
├────────────────────────────────────────────────────────────┤
│  Footer                                                    │
└────────────────────────────────────────────────────────────┘
```

### 3.2 Content Rendering Specs

| Element | Spec |
|---|---|
| Container | `max-width: 800px`, centered, `padding: 48px 24px` |
| H1 | `36px`, `font-weight: 700`, `margin-bottom: 24px` |
| H2 | `28px`, `font-weight: 600`, `margin: 32px 0 16px` |
| H3 | `22px`, `font-weight: 600`, `margin: 24px 0 12px` |
| Paragraph | `16px`, `line-height: 1.8`, `color: --color-text-primary` |
| Lists | `padding-left: 24px`, `margin: 16px 0` |
| Images | `max-width: 100%`, `border-radius: 8px`, `margin: 24px 0` |
| Tables | Responsive scroll wrapper, styled headers |
| Links | `color: --color-accent`, underline on hover |
| 404 | "Page not found" with "Go Home" CTA |

---

## Shared: Announcement Bar (Storefront)

```
┌────────────────────────────────────────────────────────────────┐
│ 🎉 Free shipping on orders over ¥5,000!              [✕]     │
└────────────────────────────────────────────────────────────────┘
│  Header below...                                               │
```

| Element | Spec |
|---|---|
| Height | `40px` |
| Background | `--color-accent` |
| Text | `14px`, `color: white`, centered |
| Icon | Emoji or SVG, `16px`, left of text |
| Dismiss | ✕ button, right side, `color: rgba(255,255,255,0.7)`, hover: white |
| Persistence | `sessionStorage` — dismissed for current session only |
| Animation | Slide up on dismiss, 200ms |
| Position | Fixed above header, pushes content down |
