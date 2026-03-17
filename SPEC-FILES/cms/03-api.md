# CMS Module — API Specification

> Module: `cms`  
> Version: v2.1 — API-01-01 Format  
> Base URL: `/api/v1`  
> Inherits: API_COMMON_V2.4.MD

---

## Global Errors (Apply to ALL Endpoints)

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/expired/invalid JWT (admin endpoints only) | — |
| 403 | `FORBIDDEN` | User not admin/manager | — |
| 429 | `SYS_RATE_LIMIT` | Exceeded rate limit | `{ "retry_after": 60 }` |
| 500 | `INTERNAL_ERROR` | Unexpected server error | — |

---

## API-11-01: Get Page Content (Public)

| Item | Value |
|------|-------|
| **API ID** | API-11-01 |
| **Method** | GET |
| **Path** | `/api/v1/pages/:slug` |
| **DB Tables** | `pages` |
| **Auth** | None (public) |

### Request Contract

| Param | Location | Type | Required | Validation |
|-------|----------|------|:--------:|------------|
| `slug` | path | string | ✓ | Page slug |
| `locale` | query | string | | ja/en/vi, default from Accept-Language |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": {
    "id": "page_001",
    "slug": "about-us",
    "title": "About NihonMart",
    "content": "<p>NihonMart is a premium Japanese goods marketplace...</p>",
    "meta_description": "Learn about NihonMart...",
    "updated_at": "2025-03-01T..."
  }
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 404 | `NOT_FOUND` | Page slug not found or status ≠ 'published' | — |

---

## API-11-02: Get Active Banners (Public)

| Item | Value |
|------|-------|
| **API ID** | API-11-02 |
| **Method** | GET |
| **Path** | `/api/v1/banners` |
| **DB Tables** | `banners` |
| **Auth** | None (public) |

### Response — 200 OK

```json
{
  "data": [
    {
      "id": "ban_001",
      "title": "Spring Sale - Up to 30% Off",
      "image_url": "https://cdn.nihonmart.jp/banners/spring-sale.jpg",
      "link_url": "/categories/food?onSale=true",
      "sort_order": 1
    }
  ]
}
```

### Errors

_No endpoint-specific errors. Returns empty array if no active banners._

---

## API-11-03: Get Active Announcement (Public)

| Item | Value |
|------|-------|
| **API ID** | API-11-03 |
| **Method** | GET |
| **Path** | `/api/v1/announcement` |
| **Auth** | None (public) |

### Response — 200 OK

```json
{
  "data": {
    "text": "Free shipping on orders over ¥5,000!",
    "link_url": "/categories/food",
    "bg_color": "#E8D5B7",
    "text_color": "#1A1A2E",
    "is_active": true
  }
}
```

### Errors

_No endpoint-specific errors. Returns `is_active: false` if no announcement._

---

## API-11-04: List Pages (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-11-04 |
| **Method** | GET |
| **Path** | `/api/v1/admin/pages` |
| **Auth** | Bearer JWT (admin) |

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin | — |

---

## API-11-05: Create Page (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-11-05 |
| **Method** | POST |
| **Path** | `/api/v1/admin/pages` |
| **Auth** | Bearer JWT (admin) |

```go
type CreatePageDTO struct {
    Slug            string `json:"slug"             binding:"required,max=100"`
    TitleJP         string `json:"title_jp"         binding:"required,max=200"`
    TitleEN         string `json:"title_en"         binding:"required,max=200"`
    TitleVI         string `json:"title_vi"         binding:"omitempty,max=200"`
    ContentJP       string `json:"content_jp"       binding:"required"`
    ContentEN       string `json:"content_en"       binding:"required"`
    ContentVI       string `json:"content_vi"       binding:"omitempty"`
    MetaDescription string `json:"meta_description" binding:"omitempty,max=300"`
    Status          string `json:"status"           binding:"omitempty,oneof=draft published"`
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing slug, title_jp, title_en, content_jp, or content_en | `{ "field": "slug" }` |
| 400 | `VAL_TOO_LONG` | Slug > 100 or title > 200 or meta > 300 chars | `{ "field": "slug", "max": 100 }` |
| 400 | `VAL_INVALID_FORMAT` | Slug contains invalid chars (not kebab-case) | `{ "field": "slug" }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin | — |
| 409 | `PAGE_SLUG_DUPLICATE` | Slug already exists | `{ "slug": "about-us" }` |

---

## API-11-06: Update Page (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-11-06 |
| **Method** | PUT |
| **Path** | `/api/v1/admin/pages/:id` |
| **Auth** | Bearer JWT (admin) |

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_INVALID_FORMAT` | Validation errors | `{ "field": "..." }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin | — |
| 404 | `NOT_FOUND` | Page not found | — |
| 409 | `PAGE_SLUG_DUPLICATE` | Changed slug conflicts with existing | — |

---

## API-11-07: Delete Page (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-11-07 |
| **Method** | DELETE |
| **Path** | `/api/v1/admin/pages/:id` |
| **Auth** | Bearer JWT (admin) |

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin | — |
| 404 | `NOT_FOUND` | Page not found | — |

---

## API-11-08: List All Banners (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-11-08 |
| **Method** | GET |
| **Path** | `/api/v1/admin/banners` |
| **Auth** | Bearer JWT (admin) |

Includes inactive banners. Response: all banners with stats (clicks, impressions).

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin | — |

---

## API-11-09: Create Banner (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-11-09 |
| **Method** | POST |
| **Path** | `/api/v1/admin/banners` |
| **Auth** | Bearer JWT (admin) |

```go
type CreateBannerDTO struct {
    Title    string `json:"title"    binding:"required,max=200"`
    LinkURL  string `json:"link_url" binding:"omitempty,url,max=500"`
    IsActive bool   `json:"is_active" binding:"omitempty"`
}
// + image file via multipart/form-data
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing title or image file | `{ "field": "title" }` |
| 400 | `VAL_TOO_LONG` | Title > 200 or link_url > 500 chars | `{ "field": "title", "max": 200 }` |
| 400 | `VAL_INVALID_FORMAT` | link_url not valid URL | `{ "field": "link_url" }` |
| 400 | `VAL_FILE_TOO_LARGE` | Image > 5MB | `{ "max_mb": 5 }` |
| 400 | `VAL_FILE_TYPE` | Image not JPG/PNG/WebP | `{ "allowed": ["image/jpeg", "image/png", "image/webp"] }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin | — |
| 422 | `BANNER_LIMIT` | Maximum 10 banners | `{ "max": 10 }` |

---

## API-11-10: Update Banner (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-11-10 |
| **Method** | PUT |
| **Path** | `/api/v1/admin/banners/:id` |
| **Auth** | Bearer JWT (admin) |

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_INVALID_FORMAT` | Validation errors | `{ "field": "..." }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin | — |
| 404 | `NOT_FOUND` | Banner not found | — |

---

## API-11-11: Reorder Banners (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-11-11 |
| **Method** | PATCH |
| **Path** | `/api/v1/admin/banners/reorder` |
| **Auth** | Bearer JWT (admin) |

Request: `{ "ids": ["ban_002", "ban_001", "ban_003"] }`  
Handler: Update sort_order based on array index.

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing ids array | `{ "field": "ids" }` |
| 400 | `VAL_INVALID_FORMAT` | ids array empty or contains invalid IDs | — |
| 400 | `BANNER_IDS_MISMATCH` | ids array doesn't contain all banner IDs | `{ "missing": ["ban_004"] }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin | — |

---

## API-11-12: Update Announcement (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-11-12 |
| **Method** | PUT |
| **Path** | `/api/v1/admin/announcement` |
| **Auth** | Bearer JWT (admin) |

Request: `{ "text": "...", "link_url": "...", "bg_color": "#...", "text_color": "#...", "is_active": true }`

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_INVALID_FORMAT` | Invalid color format (not hex) or invalid URL | `{ "field": "bg_color" }` |
| 400 | `VAL_TOO_LONG` | Text > 500 chars | `{ "field": "text", "max": 500 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin | — |

---

## Rate Limits

| Endpoint | Limit | Window |
|---|---|---|
| `GET /pages/:slug` | 60 requests | 1 min / IP |
| `GET /banners` | 60 requests | 1 min / IP |
| `POST /admin/pages` | 10 requests | 1 min / user |
| `POST /admin/banners` | 10 requests | 1 min / user |
