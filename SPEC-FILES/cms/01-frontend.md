# CMS Module — Frontend

> Module: `cms`  
> Version: v2.1 — Aligned with design.md and API-01-01 format

---

> **Visual Design**: [`design.md`](./design.md) | **API Contract**: [`03-api.md`](./03-api.md)

## 1. Button / Interaction → API → Event Mapping

### 1.1 Storefront — Hero Banner Carousel

| UI Element | Interaction | API Call | Frontend Side-Effect |
|---|---|---|---|
| **Page load** (homepage) | Auto | `GET API-11-02 /banners` | Render hero carousel with banners |
| **Banner image (slide)** | Click | — (navigate) | Navigate to `link_url` (e.g. `/categories/food`) |
| **"→" next arrow** | Click | — (local) | Slide to next banner |
| **"←" prev arrow** | Click | — (local) | Slide to previous banner |
| **Dot indicator** | Click | — (local) | Jump to specific slide |
| **Auto-slide** | Every 5s | — (timer) | Next slide with fade transition |
| **Hover on carousel** | Hover | — | Pause auto-slide |

### 1.2 Storefront — Announcement Bar

| UI Element | Interaction | API Call | Frontend Side-Effect |
|---|---|---|---|
| **Page load** | Auto | `GET API-11-03 /announcement` | Show/hide announcement bar |
| **Announcement text link** | Click | — (navigate) | Navigate to `link_url` |
| **"✕" dismiss button** | Click | — (sessionStorage) | Hide bar + `sessionStorage.setItem('announcement_dismissed', 'true')` |

### 1.3 Storefront — Static Page

| UI Element | Interaction | API Call | Frontend Side-Effect |
|---|---|---|---|
| **Page load** | Auto | `GET API-11-01 /pages/:slug` | Render HTML content with SEO meta tags |
| **404** | Auto | `404` response | Show static 404 page |

### 1.4 Admin — Banner Management (`/admin/banners`)

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **Page load** | Auto | `GET API-11-08 /admin/banners` | `200` → all banners | — | Render drag-reorder list with previews |
| **"+ Add Banner" button** | Click | — | — | — | Open modal: upload image + title + link |
| **Add modal "Upload Image"** | Click | — (file picker) | — | — | Preview image in modal |
| **Add modal "Save" button** | Click | `POST API-11-09 /admin/banners` multipart | `201` | `banner.updated` | Close modal → add to list → toast "Banner created" |
| **Drag banner row** | Drag & drop | — (local reorder) | — | — | Visual reorder in list |
| **"Save Order" button** | Click | `PATCH API-11-11 /admin/banners/reorder` `{ ids }` | `200` | `banner.updated` | Toast: "Banner order saved" |
| **Active toggle switch** | Toggle | `PUT API-11-10 /admin/banners/:id` `{ is_active }` | `200` | `banner.updated` | Toggle switch visual + toast |
| **"Edit" button** (on row) | Click | — | — | — | Open edit modal (pre-filled) |
| **Edit "Save" button** | Click | `PUT API-11-10 /admin/banners/:id` | `200` | `banner.updated` | Close modal → update row → toast |
| **"Delete" button** (on row) | Click | — | — | — | Confirm dialog |
| **Delete confirm** | Click | `DELETE API-11-10` or soft-delete | `204` | — | Remove from list → toast |

### 1.5 Admin — Page Editor (`/admin/pages`)

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **Page load** | Auto | `GET API-11-04 /admin/pages` | `200` → pages | — | Render table: slug, title, status, updated |
| **"+ Create Page" button** | Click | — (navigate) | — | — | Navigate to page editor (empty) |
| **Locale tabs** (JP/EN/VI) | Click tab | — (local) | — | — | Switch editor content per locale |
| **WYSIWYG editor** (TipTap) | Type/format | — (local) | — | — | Edit rich content |
| **"Save" / "Publish" button** | Click | `POST API-11-05` (create) or `PUT API-11-06` (update) | `201`/`200` | `page.updated` | Toast "Page saved" → back to list |
| **Table row "Edit" button** | Click | — (navigate) | — | — | Navigate to page editor (pre-filled) |
| **Table row "Delete" button** | Click | — | — | — | Confirm dialog |
| **Delete confirm "Yes"** | Click | `DELETE API-11-07 /admin/pages/:id` | `204` | `page.updated` | Remove from table → toast "Page deleted" |

### 1.6 Admin — Announcement (`/admin/announcement`)

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **Text input** | Type | — (local) | — | — | Live preview of announcement bar |
| **Color pickers** (bg, text) | Pick | — (local) | — | — | Live preview with selected colors |
| **Active toggle** | Toggle | — (local) | — | — | Preview show/hide |
| **"Save" button** | Click | `PUT API-11-12 /admin/announcement` | `200` | `announcement.updated` | Toast: "Announcement updated" |

---

## 2. Components

| Component | Description | API IDs |
|---|---|---|
| `HeroBanner` | Auto-sliding carousel with dots + arrows | API-11-02 |
| `AnnouncementBar` | Sticky top bar with text + dismiss + custom colors | API-11-03 |
| `StaticPageRenderer` | Styled HTML content renderer with SEO | API-11-01 |
| `BannerManager` | Admin drag-reorder list with preview thumbnails | API-11-08–11 |
| `PageEditor` | TipTap WYSIWYG + locale tabs + slug preview | API-11-04–07 |
| `AnnouncementEditor` | Admin form: text, colors, toggle, live preview | API-11-12 |

---

## 3. React Query Keys

| Key | API ID | Stale Time |
|---|---|---|
| `['pages', slug, locale]` | API-11-01 | 30 min |
| `['banners']` | API-11-02 | 10 min |
| `['announcement']` | API-11-03 | 10 min |
| `['admin', 'pages']` | API-11-04 | 1 min |
| `['admin', 'banners']` | API-11-08 | 1 min |

### Mutations

| Mutation | API | Invalidates |
|---|---|---|
| `createBanner` | `POST API-11-09` | `['admin', 'banners']`, `['banners']` |
| `updateBanner` | `PUT API-11-10` | `['admin', 'banners']`, `['banners']` |
| `reorderBanners` | `PATCH API-11-11` | `['admin', 'banners']`, `['banners']` |
| `createPage` | `POST API-11-05` | `['admin', 'pages']` |
| `updatePage` | `PUT API-11-06` | `['admin', 'pages']`, `['pages', slug]` |
| `deletePage` | `DELETE API-11-07` | `['admin', 'pages']` |
| `updateAnnouncement` | `PUT API-11-12` | `['announcement']` |

---

## 4. Error Handling

| API Error Code | HTTP | Trigger | Frontend Action |
|---|---|---|---|
| `NOT_FOUND` | 404 | Page load (public) | Static 404 page |
| `FORBIDDEN` | 403 | Admin action (non-admin) | Redirect to homepage |
| Network error | — | Any | Toast: "Connection error" |
