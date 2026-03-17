# Catalog Module — Database

> Module: `catalog`  
> Version: v1.0

---

## 1. Tables

### `products`

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `VARCHAR(26)` | NO | ULID | PK |
| `sku` | `VARCHAR(50)` | NO | — | SKU code (unique) |
| `slug` | `VARCHAR(255)` | NO | — | URL-friendly name (unique) |
| `name_jp` | `VARCHAR(255)` | NO | — | Product name in Japanese |
| `name_en` | `VARCHAR(255)` | NO | — | Product name in English |
| `name_vi` | `VARCHAR(255)` | YES | NULL | Product name in Vietnamese (optional) |
| `description_jp` | `TEXT` | YES | NULL | Full description JP |
| `description_en` | `TEXT` | YES | NULL | Full description EN |
| `description_vi` | `TEXT` | YES | NULL | Full description VI |
| `short_description_jp` | `VARCHAR(500)` | YES | NULL | Short description JP |
| `short_description_en` | `VARCHAR(500)` | YES | NULL | Short description EN |
| `price` | `DECIMAL(12,2)` | NO | — | Selling price |
| `compare_price` | `DECIMAL(12,2)` | YES | NULL | Original price (must be > price) |
| `currency` | `VARCHAR(3)` | NO | `'JPY'` | ISO 4217 |
| `category_id` | `VARCHAR(26)` | NO | — | FK → categories.id |
| `brand_id` | `VARCHAR(26)` | YES | NULL | FK → brands.id |
| `stock` | `INTEGER` | NO | `0` | Stock count (synced from SAP) |
| `ingredients` | `TEXT` | YES | NULL | Ingredients (required for food products) |
| `allergens` | `JSONB` | YES | `'[]'` | Allergen list |
| `expiry_date` | `DATE` | YES | NULL | Expiry date |
| `expiry_info` | `VARCHAR(255)` | YES | NULL | Expiry information text |
| `usage_instructions` | `TEXT` | YES | NULL | Usage instructions |
| `weight_kg` | `DECIMAL(5,2)` | YES | NULL | Product weight in kg (for shipping calc) |
| `dimensions` | `JSONB` | YES | NULL | `{ length, width, height }` in cm |
| `rating_avg` | `DECIMAL(2,1)` | NO | `0.0` | Average rating |
| `review_count` | `INTEGER` | NO | `0` | Total review count |
| `sort_order` | `INTEGER` | NO | `0` | Display order |
| `status` | `VARCHAR(20)` | NO | `'draft'` | draft / published / archived |
| `created_at` | `TIMESTAMPTZ` | NO | `NOW()` | — |
| `updated_at` | `TIMESTAMPTZ` | NO | `NOW()` | — |

### `categories`

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `VARCHAR(26)` | NO | ULID | PK |
| `slug` | `VARCHAR(100)` | NO | — | Unique |
| `name_jp` | `VARCHAR(100)` | NO | — | — |
| `name_en` | `VARCHAR(100)` | NO | — | — |
| `name_vi` | `VARCHAR(100)` | YES | NULL | — |
| `parent_id` | `VARCHAR(26)` | YES | NULL | Self-FK (NULL = root) |
| `level` | `SMALLINT` | NO | `1` | 1, 2, or 3 |
| `image_url` | `VARCHAR(500)` | YES | NULL | Category image |
| `sort_order` | `INTEGER` | NO | `0` | — |
| `is_active` | `BOOLEAN` | NO | `TRUE` | — |
| `created_at` | `TIMESTAMPTZ` | NO | `NOW()` | — |

### `brands`

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `VARCHAR(26)` | NO | ULID | PK |
| `slug` | `VARCHAR(100)` | NO | — | Unique |
| `name` | `VARCHAR(100)` | NO | — | Brand name |
| `description` | `TEXT` | YES | NULL | About the brand |
| `logo_url` | `VARCHAR(500)` | YES | NULL | Logo |
| `banner_url` | `VARCHAR(500)` | YES | NULL | Brand page banner |
| `is_official` | `BOOLEAN` | NO | `FALSE` | Official distributor |
| `is_active` | `BOOLEAN` | NO | `TRUE` | — |

### `product_images`

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `VARCHAR(26)` | NO | ULID | PK |
| `product_id` | `VARCHAR(26)` | NO | — | FK → products.id |
| `url` | `VARCHAR(500)` | NO | — | S3 URL |
| `alt_text` | `VARCHAR(255)` | YES | NULL | Alt text |
| `sort_order` | `INTEGER` | NO | `0` | — |
| `is_main` | `BOOLEAN` | NO | `FALSE` | Main image flag |

### `reviews`

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `VARCHAR(26)` | NO | ULID | PK |
| `product_id` | `VARCHAR(26)` | NO | — | FK → products.id |
| `user_id` | `VARCHAR(26)` | NO | — | FK → users.id |
| `order_id` | `VARCHAR(26)` | NO | — | FK → orders.id |
| `rating` | `SMALLINT` | NO | — | 1–5 |
| `title` | `VARCHAR(100)` | YES | NULL | Review title |
| `body` | `TEXT` | NO | — | Review content (50–1000 chars) |
| `images` | `JSONB` | YES | `'[]'` | Array of image URLs |
| `status` | `VARCHAR(20)` | NO | `'pending'` | pending / approved / rejected |
| `reply_body` | `TEXT` | YES | NULL | Admin reply (max 500 chars) |
| `reply_at` | `TIMESTAMPTZ` | YES | NULL | — |
| `report_count` | `INTEGER` | NO | `0` | Report count |
| `created_at` | `TIMESTAMPTZ` | NO | `NOW()` | — |

## 2. Indexes

| Table | Columns | Type | Description |
|---|---|---|---|
| `products` | `sku` | UNIQUE | — |
| `products` | `slug` | UNIQUE | — |
| `products` | `category_id` | INDEX | Filter by category |
| `products` | `brand_id` | INDEX | Filter by brand |
| `products` | `status, sort_order` | INDEX | Listing |
| `products` | `price` | INDEX | Price filter/sort |
| `categories` | `slug` | UNIQUE | — |
| `categories` | `parent_id` | INDEX | Tree query |
| `brands` | `slug` | UNIQUE | — |
| `reviews` | `product_id, status` | INDEX | Review listing |
| `reviews` | `user_id, product_id, order_id` | UNIQUE | 1 review/user/product/order |

## 3. Constraints

- `FK products.category_id → categories.id`
- `FK products.brand_id → brands.id`
- `FK categories.parent_id → categories.id`
- `FK product_images.product_id → products.id ON DELETE CASCADE`
- `FK reviews.product_id → products.id`
- `FK reviews.user_id → users.id`
- `FK reviews.order_id → orders.id`
- `CHECK (compare_price IS NULL OR compare_price > price)`
- `CHECK (rating BETWEEN 1 AND 5)`
- `CHECK (level BETWEEN 1 AND 3)`
