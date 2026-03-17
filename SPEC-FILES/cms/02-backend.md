# CMS Module — Backend

> Module: `cms`  
> Version: v2.0 — API-01-01 Format

---

## 1. Service Layer

| Method | API ID | Description |
|---|---|---|
| `GetPageBySlug` | API-11-01 | Get page content |
| `GetActiveBanners` | API-11-02 | Storefront banners |
| `GetAnnouncement` | API-11-03 | Active announcement |
| `AdminListPages` | API-11-04 | All pages |
| `AdminCreatePage` | API-11-05 | Create page |
| `AdminUpdatePage` | API-11-06 | Update page |
| `AdminDeletePage` | API-11-07 | Delete page |
| `AdminListBanners` | API-11-08 | All banners + stats |
| `AdminCreateBanner` | API-11-09 | Create with image |
| `AdminUpdateBanner` | API-11-10 | Update banner |
| `AdminReorderBanners` | API-11-11 | Drag-reorder |
| `AdminUpdateAnnouncement` | API-11-12 | Set announcement |

---

## 2. SQL Queries

```sql
-- sqlSelectPageBySlug
SELECT id, slug, title_{locale} AS title, content_{locale} AS content,
       meta_description, updated_at
FROM pages WHERE slug = $1 AND status = 'published'

-- sqlSelectActiveBanners
SELECT id, title, image_url, link_url, sort_order
FROM banners WHERE is_active = true
ORDER BY sort_order ASC

-- sqlSelectAnnouncement
SELECT text, link_url, bg_color, text_color, is_active
FROM announcements WHERE is_active = true LIMIT 1

-- sqlAdminListPages
SELECT * FROM pages ORDER BY updated_at DESC

-- sqlCreatePage
INSERT INTO pages (id, slug, title_jp, title_en, title_vi, content_jp, content_en, content_vi,
    meta_description, status, created_at, updated_at)
VALUES ($1..$n) RETURNING *

-- sqlUpdatePage
UPDATE pages SET title_jp=$2, title_en=$3, content_jp=$4, content_en=$5,
    status=$6, meta_description=$7, updated_at=NOW()
WHERE id = $1 RETURNING *

-- sqlDeletePage
DELETE FROM pages WHERE id = $1

-- sqlCreateBanner
INSERT INTO banners (id, title, image_url, link_url, is_active, sort_order, created_at)
VALUES ($1, $2, $3, $4, $5, (SELECT COALESCE(MAX(sort_order),0)+1 FROM banners), NOW())

-- sqlReorderBanners
UPDATE banners SET sort_order = $2 WHERE id = $1

-- sqlUpdateAnnouncement
INSERT INTO announcements (id, text, link_url, bg_color, text_color, is_active, updated_at)
VALUES ($1..$n)
ON CONFLICT (id) DO UPDATE SET text=$2, link_url=$3, bg_color=$4, text_color=$5, is_active=$6, updated_at=NOW()
```

---

## 3. Cache Strategy (Redis)

| Key | TTL | Purpose | Invalidation |
|---|---|---|---|
| `page:{slug}:{locale}` | 3600s | Page content | page.updated |
| `banners:active` | 600s | Storefront banners | banner.updated |
| `announcement:active` | 600s | Announcement bar | announcement.updated |

---

## 4. Event Emission

| Event | Trigger | Payload | Listeners |
|---|---|---|---|
| `page.updated` | API-11-05,06,07 | `{ pageId, slug }` | Cache invalidate |
| `banner.updated` | API-11-09,10,11 | `{ bannerId }` | Cache invalidate |
| `announcement.updated` | API-11-12 | `{ text }` | Cache invalidate |

---

## 5. i18n Keys

| Key | en | ja |
|---|---|---|
| `i18n.PageNotFound` | Page not found. | ページが見つかりません。 |
| `i18n.PageCreated` | Page created. | ページが作成されました。 |
| `i18n.BannerCreated` | Banner created. | バナーが作成されました。 |
| `i18n.AnnouncementUpdated` | Announcement updated. | お知らせが更新されました。 |
