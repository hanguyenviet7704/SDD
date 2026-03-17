# Catalog Module — Backend

> Module: `catalog`  
> Version: v2.0 — API-01-01 Format  
> Inherits: API_COMMON_V2.4.MD

---

## 1. Service Layer

| Method | API ID | Description |
|---|---|---|
| `ListProducts` | API-02-01 | Filtered product listing |
| `GetProductBySlug` | API-02-02 | Product detail |
| `SearchProducts` | API-02-03 | Full-text search (ES) |
| `Autocomplete` | API-02-04 | Search suggestions |
| `GetCategoryTree` | API-02-05 | Nested category tree |
| `GetCategoryDetail` | API-02-06 | Category + products |
| `ListBrands` | API-02-07 | Brand listing |
| `GetBrandDetail` | API-02-08 | Brand + products |
| `ListReviews` | API-02-09 | Product reviews |
| `CreateReview` | API-02-10 | Write review |
| `ReplyReview` | API-02-11 | Admin reply |
| `ReportReview` | API-02-12 | Report review |
| `CreateProduct` | API-02-13 | Admin create |
| `UpdateProduct` | API-02-14 | Admin update |
| `DeleteProduct` | API-02-15 | Admin soft delete |
| `ImportProducts` | API-02-16 | Admin bulk import |

---

## 2. SQL Queries

### 2.1 Product Queries

```sql
-- sqlSelectProducts (with dynamic WHERE + ORDER BY)
SELECT p.id, p.slug, p.name_{locale} AS name, p.price, p.compare_price,
       p.currency, p.stock, p.rating_avg, p.review_count,
       b.id AS brand_id, b.name AS brand_name, b.slug AS brand_slug,
       (SELECT url FROM product_images pi WHERE pi.product_id = p.id AND pi.is_main = true LIMIT 1) AS image_url
FROM products p
LEFT JOIN brands b ON p.brand_id = b.id
LEFT JOIN categories c ON p.category_id = c.id
WHERE p.status = 'published'
  AND {dynamic_filters}
ORDER BY {dynamic_sort}
LIMIT $limit OFFSET $offset

-- sqlCountProducts
SELECT COUNT(*) FROM products p
LEFT JOIN categories c ON p.category_id = c.id
LEFT JOIN brands b ON p.brand_id = b.id
WHERE p.status = 'published' AND {dynamic_filters}

-- sqlSelectProductBySlug
SELECT p.*, b.id AS brand_id, b.name AS brand_name, b.slug AS brand_slug,
       b.is_official AS brand_official,
       c.id AS cat_id, c.name_{locale} AS cat_name, c.slug AS cat_slug, c.parent_id
FROM products p
LEFT JOIN brands b ON p.brand_id = b.id
LEFT JOIN categories c ON p.category_id = c.id
WHERE p.slug = $1 AND p.status = 'published'
LIMIT 1

-- sqlSelectProductImages
SELECT id, url, alt_text, sort_order, is_main
FROM product_images
WHERE product_id = $1
ORDER BY sort_order ASC

-- sqlSelectRelatedProducts
SELECT p.id, p.slug, p.name_{locale} AS name, p.price, p.compare_price,
       (SELECT url FROM product_images pi WHERE pi.product_id = p.id AND pi.is_main = true LIMIT 1) AS image_url
FROM products p
WHERE p.category_id = $1 AND p.id != $2 AND p.status = 'published'
ORDER BY p.rating_avg DESC
LIMIT 4

-- sqlSelectCategoryBreadcrumb (recursive CTE)
WITH RECURSIVE breadcrumb AS (
    SELECT id, name_{locale} AS name, slug, parent_id, 1 AS depth
    FROM categories WHERE id = $1
    UNION ALL
    SELECT c.id, c.name_{locale}, c.slug, c.parent_id, b.depth + 1
    FROM categories c
    JOIN breadcrumb b ON c.id = b.parent_id
)
SELECT name FROM breadcrumb ORDER BY depth DESC

-- sqlCreateProduct
INSERT INTO products (id, sku, slug, name_jp, name_en, name_vi,
    description_jp, description_en, price, compare_price, currency,
    category_id, brand_id, ingredients, allergens, weight_kg,
    dimensions, status, created_at, updated_at)
VALUES ($1..$n)
RETURNING id

-- sqlCheckSKUExists
SELECT COUNT(*) FROM products WHERE sku = $1

-- sqlSoftDeleteProduct
UPDATE products SET status = 'archived', updated_at = NOW() WHERE id = $1
```

### 2.2 Category Queries

```sql
-- sqlSelectCategories
SELECT id, slug, name_{locale} AS name, parent_id, level, image_url, sort_order
FROM categories
WHERE is_active = true
ORDER BY sort_order ASC

-- sqlSelectCategoryBySlug
SELECT id, slug, name_{locale} AS name, parent_id, level
FROM categories WHERE slug = $1 AND is_active = true
```

### 2.3 Brand Queries

```sql
-- sqlSelectBrands
SELECT id, slug, name, logo_url, is_official
FROM brands WHERE is_active = true ORDER BY name ASC

-- sqlSelectBrandBySlug
SELECT id, slug, name, description, logo_url, banner_url, is_official
FROM brands WHERE slug = $1 AND is_active = true
```

### 2.4 Review Queries

```sql
-- sqlSelectReviews (with dynamic filter/sort)
SELECT r.id, r.rating, r.title, r.body, r.images, r.reply_body, r.reply_at,
       r.created_at, u.full_name AS user_name, u.avatar_url
FROM reviews r
JOIN users u ON r.user_id = u.id
WHERE r.product_id = $1 AND r.status = 'approved'
  AND {rating_filter}
ORDER BY {dynamic_sort}
LIMIT $limit OFFSET $offset

-- sqlSelectReviewAggregate
SELECT COUNT(*) AS total,
       AVG(rating) AS average,
       SUM(CASE WHEN rating = 5 THEN 1 ELSE 0 END) AS star_5,
       SUM(CASE WHEN rating = 4 THEN 1 ELSE 0 END) AS star_4,
       SUM(CASE WHEN rating = 3 THEN 1 ELSE 0 END) AS star_3,
       SUM(CASE WHEN rating = 2 THEN 1 ELSE 0 END) AS star_2,
       SUM(CASE WHEN rating = 1 THEN 1 ELSE 0 END) AS star_1
FROM reviews
WHERE product_id = $1 AND status = 'approved'

-- sqlCreateReview
INSERT INTO reviews (id, product_id, user_id, order_id, rating, title, body, images, status, created_at)
VALUES ($1..$n)

-- sqlCheckReviewDuplicate
SELECT COUNT(*) FROM reviews
WHERE user_id = $1 AND product_id = $2 AND order_id = $3

-- sqlUpdateProductRating
UPDATE products SET
    rating_avg = (SELECT COALESCE(AVG(rating), 0) FROM reviews WHERE product_id = $1 AND status = 'approved'),
    review_count = (SELECT COUNT(*) FROM reviews WHERE product_id = $1 AND status = 'approved'),
    updated_at = NOW()
WHERE id = $1

-- sqlReplyReview
UPDATE reviews SET reply_body = $2, reply_at = NOW() WHERE id = $1

-- sqlIncrementReportCount
UPDATE reviews SET report_count = report_count + 1 WHERE id = $1
```

---

## 3. Filter → WHERE Mapping

| API Param | SQL WHERE |
|-----------|----------|
| `category=sweets` | `(c.slug = 'sweets' OR c.parent_id IN (SELECT id FROM categories WHERE slug = 'sweets'))` |
| `brand=glico` | `b.slug = 'glico'` |
| `minPrice=100` | `p.price >= 100` |
| `maxPrice=5000` | `p.price <= 5000` |
| `minRating=4` | `p.rating_avg >= 4` |
| `inStock=true` | `p.stock > 0` |
| `onSale=true` | `p.compare_price IS NOT NULL AND p.compare_price > p.price` |

## 4. Sortable Fields

| API Sort | SQL ORDER BY |
|----------|-------------|
| `price` / `-price` | `p.price ASC` / `DESC` |
| `rating` / `-rating` | `p.rating_avg ASC` / `DESC` |
| `createdAt` / `-createdAt` | `p.created_at ASC` / `DESC` |
| `bestselling` | `p.sales_count DESC` |
| Default | `p.created_at DESC` |

---

## 5. Indexes

| Index | Table | Columns | Purpose | API |
|-------|-------|---------|---------|----|
| `products_sku_unique` | `products` | `sku` | SKU uniqueness | API-02-13 |
| `products_slug_unique` | `products` | `slug` | URL lookup | API-02-02 |
| `idx_products_category` | `products` | `category_id` | Category filter | API-02-01,06 |
| `idx_products_brand` | `products` | `brand_id` | Brand filter | API-02-01,08 |
| `idx_products_status_sort` | `products` | `status, sort_order` | Listing | API-02-01 |
| `idx_products_price` | `products` | `price` | Price filter/sort | API-02-01 |
| `categories_slug_unique` | `categories` | `slug` | URL lookup | API-02-06 |
| `idx_categories_parent` | `categories` | `parent_id` | Tree query | API-02-05 |
| `brands_slug_unique` | `brands` | `slug` | URL lookup | API-02-08 |
| `idx_reviews_product_status` | `reviews` | `product_id, status` | Review listing | API-02-09 |
| `idx_reviews_unique_user` | `reviews` | `user_id, product_id, order_id` | Duplicate check | API-02-10 |

---

## 6. Elasticsearch

### Index: `products`

```json
{
  "settings": {
    "analysis": {
      "analyzer": {
        "ja_analyzer": { "type": "custom", "tokenizer": "kuromoji_tokenizer", "filter": ["kuromoji_baseform", "lowercase"] },
        "romaji_analyzer": { "type": "custom", "tokenizer": "standard", "filter": ["lowercase", "asciifolding"] }
      }
    }
  },
  "mappings": {
    "properties": {
      "name_jp": { "type": "text", "analyzer": "ja_analyzer" },
      "name_en": { "type": "text", "analyzer": "standard" },
      "name_vi": { "type": "text", "analyzer": "standard" },
      "description_jp": { "type": "text", "analyzer": "ja_analyzer" },
      "brand": { "type": "keyword" },
      "category_id": { "type": "keyword" },
      "price": { "type": "float" },
      "rating": { "type": "float" },
      "in_stock": { "type": "boolean" },
      "created_at": { "type": "date" }
    }
  }
}
```

---

## 7. Cache Strategy (Redis)

| Key Pattern | TTL | Purpose | Invalidation |
|---|---|---|---|
| `categories:{locale}` | 600s | Category tree | product.created, category.updated |
| `brands:list` | 600s | Brand listing | brand.updated |
| `product:{slug}` | 300s | Product detail | product.updated |

---

## 8. Event Emission

| Event | Trigger | Payload | Listeners |
|---|---|---|---|
| `product.created` | API-02-13 | `{ productId }` | ES reindex, CDN warm |
| `product.updated` | API-02-14 | `{ productId, changes }` | ES reindex, cache invalidate |
| `product.deleted` | API-02-15 | `{ productId }` | ES remove, CDN purge |
| `review.created` | API-02-10 | `{ reviewId, productId }` | Recalculate rating |
| `review.moderated` | Admin action | `{ reviewId, action }` | Recalculate rating |

---

## 9. i18n Keys

| Key | en | ja |
|---|---|---|
| `i18n.ProductNotFound` | Product not found. | 商品が見つかりません。 |
| `i18n.ReviewCreated` | Review submitted for moderation. | レビューが送信されました。 |
| `i18n.ReviewDuplicate` | You have already reviewed this product. | この商品のレビューは既に投稿済みです。 |
| `i18n.ReviewTooEarly` | Please wait 24 hours after delivery. | 配達後24時間経ってからレビューしてください。 |
| `i18n.ReviewTooLate` | Review window has expired (90 days). | レビュー期限が過ぎました（90日間）。 |
| `i18n.SKUDuplicate` | This SKU already exists. | このSKUは既に存在します。 |
