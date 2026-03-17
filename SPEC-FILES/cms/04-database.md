# CMS Module — Database
> Module: `cms` | Version: v1.0
---
### `pages`
| Column | Type | Description |
|---|---|---|
| `id` | `VARCHAR(26)` | PK |
| `slug` | `VARCHAR(100)` | Unique |
| `title_jp` | `VARCHAR(255)` | — |
| `title_en` | `VARCHAR(255)` | — |
| `title_vi` | `VARCHAR(255)` | — |
| `content_jp` | `TEXT` | Rich HTML |
| `content_en` | `TEXT` | — |
| `content_vi` | `TEXT` | — |
| `meta_title` | `VARCHAR(255)` | SEO title |
| `meta_description` | `VARCHAR(500)` | SEO description |
| `og_image_url` | `VARCHAR(500)` | OG image |
| `status` | `VARCHAR(20)` | draft / published |
| `created_at` | `TIMESTAMPTZ` | — |
| `updated_at` | `TIMESTAMPTZ` | — |

### `banners`
| Column | Type | Description |
|---|---|---|
| `id` | `VARCHAR(26)` | PK |
| `title` | `VARCHAR(255)` | — |
| `image_url` | `VARCHAR(500)` | S3 URL |
| `image_url_mobile` | `VARCHAR(500)` | Mobile variant |
| `link_url` | `VARCHAR(500)` | CTA destination |
| `cta_text` | `VARCHAR(50)` | Button label |
| `sort_order` | `INTEGER` | Display order |
| `is_active` | `BOOLEAN` | — |
| `start_date` | `TIMESTAMPTZ` | Scheduled start |
| `end_date` | `TIMESTAMPTZ` | Scheduled end |
| `created_at` | `TIMESTAMPTZ` | — |

### `announcements`
| Column | Type | Description |
|---|---|---|
| `id` | `VARCHAR(26)` | PK |
| `text_jp` | `VARCHAR(255)` | — |
| `text_en` | `VARCHAR(255)` | — |
| `text_vi` | `VARCHAR(255)` | — |
| `link_url` | `VARCHAR(500)` | Optional link |
| `is_active` | `BOOLEAN` | Only 1 active at a time |
| `created_at` | `TIMESTAMPTZ` | — |
