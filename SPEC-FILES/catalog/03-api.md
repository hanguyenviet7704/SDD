# Catalog Module — API Specification

> Module: `catalog`  
> Version: v2.1 — API-01-01 Format  
> Base URL: `/api/v1`  
> Inherits: API_COMMON_V2.4.MD

---

## Global Errors (Apply to ALL Endpoints)

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/expired/invalid JWT (authenticated endpoints only) | — |
| 403 | `FORBIDDEN` | Insufficient role for admin endpoints | `{ "required": "admin" }` |
| 429 | `SYS_RATE_LIMIT` | Exceeded rate limit | `{ "retry_after": 60 }` |
| 500 | `INTERNAL_ERROR` | Unexpected server error | — |

---

## API-02-01: List Products

| Item | Value |
|------|-------|
| **API ID** | API-02-01 |
| **Method** | GET |
| **Path** | `/api/v1/products` |
| **DB Tables** | `products`, `categories`, `brands`, `product_images` |
| **Auth** | None (public) |

### Request Contract

```go
type ListProductsQuery struct {
    Category  string  `form:"category"  binding:"omitempty"`
    Brand     string  `form:"brand"     binding:"omitempty"`
    MinPrice  *int    `form:"minPrice"  binding:"omitempty,min=0"`
    MaxPrice  *int    `form:"maxPrice"  binding:"omitempty,min=0"`
    MinRating *int    `form:"minRating" binding:"omitempty,min=1,max=5"`
    InStock   *bool   `form:"inStock"   binding:"omitempty"`
    OnSale    *bool   `form:"onSale"    binding:"omitempty"`
    Sort      string  `form:"sort"      binding:"omitempty,oneof=price -price rating -rating createdAt -createdAt bestselling"`
    Page      int     `form:"page"      binding:"omitempty,min=1"`
    Limit     int     `form:"limit"     binding:"omitempty,min=1,max=50"`
}
```

| Param | Location | Type | Required | DB Column | Validation |
|-------|----------|------|:--------:|-----------|------------|
| `category` | query | string | | `categories.slug` | Category slug |
| `brand` | query | string | | `brands.slug` | Brand slug |
| `minPrice` | query | integer | | `products.price` | ≥ 0 |
| `maxPrice` | query | integer | | `products.price` | ≥ 0, ≥ minPrice |
| `minRating` | query | integer | | `products.rating_avg` | 1–5 |
| `inStock` | query | boolean | | `products.stock` | true → stock > 0 |
| `onSale` | query | boolean | | `products.compare_price` | true → compare_price IS NOT NULL |
| `sort` | query | string | | — | Default: `-createdAt` |
| `page` | query | integer | | — | Default: 1 |
| `limit` | query | integer | | — | Default: 20, max: 50 |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": [
    {
      "id": "prod_001",
      "slug": "pocky-chocolate-6pack",
      "name": "Pocky Chocolate 6-Pack",
      "brand": { "id": "brand_001", "name": "Glico", "slug": "glico" },
      "price": 1280,
      "compare_price": 1600,
      "currency": "JPY",
      "image_url": "https://cdn.nihonmart.jp/products/prod_001/main.jpg",
      "rating": 4.2,
      "review_count": 156,
      "stock": 8,
      "in_stock": true
    }
  ],
  "meta": { "page": 1, "limit": 20, "total": 156, "has_next": true }
}
```

**Response → DB Mapping:**

| Response Field | Table | Column | Transform |
|----------------|-------|--------|-----------|
| `id` | `products` | `id` | Direct |
| `slug` | `products` | `slug` | Direct |
| `name` | `products` | `name_{locale}` | Locale-based selection |
| `brand` | `brands` | `id, name, slug` | JOIN products.brand_id = brands.id |
| `price` | `products` | `price` | Direct |
| `compare_price` | `products` | `compare_price` | Direct (nullable) |
| `image_url` | `product_images` | `url` | WHERE is_main = true |
| `rating` | `products` | `rating_avg` | Direct |
| `review_count` | `products` | `review_count` | Direct |
| `stock` | `products` | `stock` | Direct |

### Filter → WHERE Mapping

| Param | WHERE Clause |
|-------|-------------|
| `category` | `c.slug = $category OR c.parent_id IN (SELECT id FROM categories WHERE slug = $category)` |
| `brand` | `b.slug = $brand` |
| `minPrice` | `p.price >= $minPrice` |
| `maxPrice` | `p.price <= $maxPrice` |
| `minRating` | `p.rating_avg >= $minRating` |
| `inStock` | `p.stock > 0` |
| `onSale` | `p.compare_price IS NOT NULL AND p.compare_price > p.price` |

### Sortable Fields

| Sort Value | ORDER BY |
|-----------|----------|
| `price` | `p.price ASC` |
| `-price` | `p.price DESC` |
| `rating` | `p.rating_avg ASC` |
| `-rating` | `p.rating_avg DESC` |
| `createdAt` | `p.created_at ASC` |
| `-createdAt` | `p.created_at DESC` (default) |
| `bestselling` | `p.sales_count DESC` |

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_INVALID_FORMAT` | Invalid sort value, minPrice > maxPrice, minRating not 1–5 | `{ "field": "sort", "message": "..." }` |
| 400 | `VAL_OUT_OF_RANGE` | page < 1 or limit > 50 | `{ "field": "limit", "max": 50 }` |

---

## API-02-02: Get Product Detail

| Item | Value |
|------|-------|
| **API ID** | API-02-02 |
| **Method** | GET |
| **Path** | `/api/v1/products/:slug` |
| **DB Tables** | `products`, `categories`, `brands`, `product_images`, `reviews` |
| **Auth** | None (public) |

### Request Contract

| Param | Location | Type | Required | Validation |
|-------|----------|------|:--------:|------------|
| `slug` | path | string | ✓ | Product slug |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": {
    "id": "prod_001",
    "sku": "GLICO-POCKY-CHOCO-6",
    "slug": "pocky-chocolate-6pack",
    "name": { "ja": "ポッキー チョコレート 6箱入り", "en": "Pocky Chocolate 6-Pack", "vi": "Pocky Socola 6 hop" },
    "description": { "ja": "...", "en": "...", "vi": "..." },
    "brand": { "id": "brand_001", "name": "Glico", "slug": "glico", "is_official": true },
    "category": { "id": "cat_003", "name": "Sweets", "breadcrumb": ["Food", "Sweets"] },
    "price": 1280,
    "compare_price": 1600,
    "currency": "JPY",
    "images": [
      { "url": "https://cdn.nihonmart.jp/...", "alt": "Pocky front", "is_main": true }
    ],
    "stock": 8,
    "in_stock": true,
    "allergens": ["wheat", "milk", "soy"],
    "ingredients": "Sugar, wheat flour, cacao mass...",
    "expiry_info": "12 months from manufacture date",
    "usage_instructions": "Enjoy as is",
    "weight_kg": 0.35,
    "dimensions": { "length": 20, "width": 12, "height": 8 },
    "rating": 4.2,
    "review_count": 156,
    "related_products": [{ "id": "...", "slug": "...", "name": "...", "price": 980 }],
    "created_at": "2025-01-10T03:00:00Z"
  }
}
```

**Response → DB Mapping:**

| Response Field | Table | Column | Transform |
|----------------|-------|--------|-----------|
| `name` | `products` | `name_jp, name_en, name_vi` | Merge into locale object |
| `description` | `products` | `description_jp, description_en, description_vi` | Merge into locale object |
| `brand` | `brands` | `*` | JOIN |
| `category` | `categories` | `*` | JOIN + recursive parent for breadcrumb |
| `images` | `product_images` | `*` | WHERE product_id = $id ORDER BY sort_order |
| `related_products` | `products` | `*` | Same category, excluding self, LIMIT 4 |

### Handler Flow

```
Step 1: Parse slug from URL params
Step 2: Query → sqlSelectProductBySlug (single query with brand + category + images)
        → Not found or status != 'published': NOT_FOUND (404)
Step 3: Build category breadcrumb → recursive CTE on categories.parent_id
Step 4: Fetch related products → same category_id, status='published', LIMIT 4
Step 5: Transform response (merge locale fields into objects)
Step 6: Return 200
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 404 | `NOT_FOUND` | Product not found or status != 'published' | — |

### Acceptance Criteria

| # | Test Case | Expected |
|---|-----------|----------|
| AC1 | Valid slug | 200 with full product detail |
| AC2 | Non-existent slug | 404 `NOT_FOUND` |
| AC3 | Draft product | 404 (not visible to public) |
| AC4 | Breadcrumb correct | Category → parent chain |
| AC5 | Related products | Max 4, same category, excludes self |

---

## API-02-03: Search Products

| Item | Value |
|------|-------|
| **API ID** | API-02-03 |
| **Method** | GET |
| **Path** | `/api/v1/search` |
| **DB Tables** | — (Elasticsearch) |
| **Auth** | None (public) |

### Request Contract

```go
type SearchQuery struct {
    Q     string `form:"q"     binding:"required,min=1,max=200"`
    Page  int    `form:"page"  binding:"omitempty,min=1"`
    Limit int    `form:"limit" binding:"omitempty,min=1,max=50"`
    Sort  string `form:"sort"  binding:"omitempty"`
}
```

### Handler Flow

```
Step 1: Sanitize query string (trim, escape special chars)
Step 2: Elasticsearch multi_match on name_jp (kuromoji), name_en, name_vi
        → fuzzy: AUTO, operator: OR
Step 3: Apply filters (same as API-02-01)
Step 4: Return paginated results + total + facets
```

### Response — 200 OK

Same format as API-02-01, with additional `facets` field:
```json
{
  "meta": { "page": 1, "total": 24 },
  "facets": {
    "brands": [{ "slug": "glico", "name": "Glico", "count": 8 }],
    "categories": [{ "slug": "sweets", "name": "Sweets", "count": 12 }],
    "price_range": { "min": 100, "max": 5000 }
  }
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing `q` parameter | `{ "field": "q" }` |
| 400 | `VAL_TOO_SHORT` | `q` is empty string | `{ "field": "q", "min": 1 }` |
| 400 | `VAL_TOO_LONG` | `q` exceeds 200 chars | `{ "field": "q", "max": 200 }` |
| 503 | `SYS_ES_UNAVAILABLE` | Elasticsearch down/timeout | — |

---

## API-02-04: Search Autocomplete

| Item | Value |
|------|-------|
| **API ID** | API-02-04 |
| **Method** | GET |
| **Path** | `/api/v1/search/autocomplete` |
| **Auth** | None (public) |

### Request Contract

```go
type AutocompleteQuery struct {
    Q     string `form:"q"     binding:"required,min=2,max=200"`
    Limit int    `form:"limit" binding:"omitempty,min=1,max=8"`
}
```

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": ["Pocky Chocolate", "Pocky Strawberry", "Pocky Matcha"]
}
```

### Handler Flow

```
Step 1: Elasticsearch prefix/completion suggester
Step 2: Return max 8 suggestions, ≤ 200ms target
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing `q` parameter | `{ "field": "q" }` |
| 400 | `VAL_TOO_SHORT` | `q` less than 2 chars | `{ "field": "q", "min": 2 }` |
| 503 | `SYS_ES_UNAVAILABLE` | Elasticsearch down/timeout | — |

---

## API-02-05: Get Category Tree

| Item | Value |
|------|-------|
| **API ID** | API-02-05 |
| **Method** | GET |
| **Path** | `/api/v1/categories` |
| **DB Tables** | `categories` |
| **Auth** | None (public) |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": [
    {
      "id": "cat_001", "slug": "food", "name": "Food",
      "image_url": "...",
      "children": [
        { "id": "cat_003", "slug": "sweets", "name": "Sweets", "children": [] }
      ]
    }
  ]
}
```

### Handler Flow

```
Step 1: SELECT * FROM categories WHERE is_active=true ORDER BY sort_order
Step 2: Build tree structure (parent_id → children nesting, max 3 levels)
Step 3: Cache result → Redis TTL=600s, key=categories:{locale}
Step 4: Return 200
```

### Errors

_No endpoint-specific errors. Only global errors apply._

---

## API-02-06: Get Category Detail

| Item | Value |
|------|-------|
| **API ID** | API-02-06 |
| **Method** | GET |
| **Path** | `/api/v1/categories/:slug` |
| **DB Tables** | `categories`, `products` |
| **Auth** | None (public) |

### Response — 200 OK

Category info + products (same as API-02-01 with category filter pre-applied).

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 404 | `NOT_FOUND` | Category slug not found or inactive | — |

---

## API-02-07: List Brands

| Item | Value |
|------|-------|
| **API ID** | API-02-07 |
| **Method** | GET |
| **Path** | `/api/v1/brands` |
| **DB Tables** | `brands` |
| **Auth** | None (public) |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": [
    { "id": "brand_001", "slug": "glico", "name": "Glico", "logo_url": "...", "is_official": true }
  ]
}
```

### Errors

_No endpoint-specific errors. Only global errors apply._

---

## API-02-08: Get Brand Detail

| Item | Value |
|------|-------|
| **API ID** | API-02-08 |
| **Method** | GET |
| **Path** | `/api/v1/brands/:slug` |
| **DB Tables** | `brands`, `products` |
| **Auth** | None (public) |

### Response — 200 OK

Brand info + products (same as API-02-01 with brand filter pre-applied).

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 404 | `NOT_FOUND` | Brand slug not found | — |

---

## API-02-09: List Product Reviews

| Item | Value |
|------|-------|
| **API ID** | API-02-09 |
| **Method** | GET |
| **Path** | `/api/v1/products/:productId/reviews` |
| **DB Tables** | `reviews`, `users` |
| **Auth** | None (public) |

### Request Contract

```go
type ListReviewsQuery struct {
    Rating *int   `form:"rating" binding:"omitempty,min=1,max=5"`
    Sort   string `form:"sort"   binding:"omitempty,oneof=createdAt -createdAt rating -rating"`
    Page   int    `form:"page"   binding:"omitempty,min=1"`
    Limit  int    `form:"limit"  binding:"omitempty,min=1,max=20"`
}
```

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": {
    "aggregate": {
      "average": 4.2,
      "total": 156,
      "distribution": { "5": 89, "4": 42, "3": 18, "2": 5, "1": 2 }
    },
    "items": [
      {
        "id": "rev_001",
        "user": { "name": "Tanaka H.", "avatar_url": "..." },
        "rating": 5,
        "title": "Delicious!",
        "body": "Great value with the 6-pack...",
        "images": ["https://cdn.nihonmart.jp/reviews/..."],
        "reply": { "body": "Thank you!", "replied_at": "2025-03-15T..." },
        "created_at": "2025-03-10T..."
      }
    ],
    "meta": { "page": 1, "limit": 10, "total": 156 }
  }
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 404 | `NOT_FOUND` | Product not found | — |
| 400 | `VAL_INVALID_FORMAT` | Invalid rating filter (not 1–5) or invalid sort value | `{ "field": "rating" }` |

---

## API-02-10: Create Review

| Item | Value |
|------|-------|
| **API ID** | API-02-10 |
| **Method** | POST |
| **Path** | `/api/v1/products/:productId/reviews` |
| **DB Tables** | `reviews`, `orders`, `order_items`, `products` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type CreateReviewDTO struct {
    OrderID string `json:"order_id" binding:"required"`
    Rating  int    `json:"rating"   binding:"required,min=1,max=5"`
    Title   string `json:"title"    binding:"omitempty,max=100"`
    Body    string `json:"body"     binding:"required,min=50,max=1000"`
}
```

| Param | Location | Type | Required | DB Column | Validation |
|-------|----------|------|:--------:|-----------|------------|
| `productId` | path | string | ✓ | `reviews.product_id` | Valid product ID |
| `order_id` | body | string | ✓ | `reviews.order_id` | Must contain productId |
| `rating` | body | integer | ✓ | `reviews.rating` | 1–5 |
| `title` | body | string | | `reviews.title` | Max 100 chars |
| `body` | body | string | ✓ | `reviews.body` | 50–1000 chars |
| `images` | body | file[] | | `reviews.images` | Max 5, each ≤ 5MB, JPG/PNG |

### Handler Flow

```
Step 1: Parse & Bind (multipart/form-data)
Step 2: Verify order ownership → order.user_id = JWT.sub
        → Not owner: FORBIDDEN (403)
Step 3: Verify order delivered + timing:
        → Order status != 'delivered': REVIEW_ORDER_NOT_DELIVERED (400)
        → Delivered < 24h ago: REVIEW_TOO_EARLY (400)
        → Delivered > 90 days ago: REVIEW_TOO_LATE (400)
Step 4: Check duplicate → UNIQUE(user_id, product_id, order_id)
        → EXISTS: REVIEW_DUPLICATE (409)
Step 5: Upload images → S3/CDN
Step 6: INSERT INTO reviews (...)
Step 7: Recalculate product rating → UPDATE products SET
        rating_avg = (SELECT AVG(rating) FROM reviews WHERE product_id=$1 AND status='approved'),
        review_count = (SELECT COUNT(*) FROM reviews WHERE product_id=$1 AND status='approved')
Step 8: Emit event 'review.created'
Step 9: Return 201
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing order_id, rating, or body | `{ "field": "body" }` |
| 400 | `VAL_TOO_SHORT` | Body < 50 chars | `{ "field": "body", "min": 50 }` |
| 400 | `VAL_TOO_LONG` | Body > 1000 chars or title > 100 chars | `{ "field": "body", "max": 1000 }` |
| 400 | `VAL_OUT_OF_RANGE` | Rating not 1–5 | `{ "field": "rating", "min": 1, "max": 5 }` |
| 400 | `VAL_FILE_TOO_LARGE` | Image > 5MB | — |
| 400 | `VAL_FILE_TYPE` | Image not JPG/PNG | — |
| 400 | `VAL_FILE_COUNT` | More than 5 images | `{ "max": 5 }` |
| 400 | `REVIEW_ORDER_NOT_DELIVERED` | Order not in 'delivered' status | — |
| 400 | `REVIEW_TOO_EARLY` | Delivered less than 24h ago | `{ "wait_hours": 24 }` |
| 400 | `REVIEW_TOO_LATE` | Delivered more than 90 days ago | `{ "max_days": 90 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | Order doesn't belong to user | — |
| 404 | `NOT_FOUND` | Product or order not found | — |
| 409 | `REVIEW_DUPLICATE` | Already reviewed this product for this order | — |
| 429 | `SYS_RATE_LIMIT` | > 5 reviews/hour from user | — |

### Acceptance Criteria

| # | Test Case | Expected |
|---|-----------|----------|
| AC1 | Valid review, delivered 2 days ago | 201 + review created with status='pending' |
| AC2 | Order not delivered | 400 `REVIEW_ORDER_NOT_DELIVERED` |
| AC3 | Duplicate review | 409 `REVIEW_DUPLICATE` |
| AC4 | Rating aggregate recalculated | products.rating_avg updated |
| AC5 | Images uploaded | URL array in review record |
| AC6 | Missing body | 400 `REQUIRED_FIELD` |
| AC7 | Body < 50 chars | 400 `VAL_TOO_SHORT` |
| AC8 | Non-owner order | 403 `FORBIDDEN` |

---

## API-02-11: Reply to Review (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-02-11 |
| **Method** | POST |
| **Path** | `/api/v1/reviews/:reviewId/reply` |
| **DB Tables** | `reviews` |
| **Auth** | Bearer JWT (admin/manager) |

### Request Contract

```go
type ReplyReviewDTO struct {
    Body string `json:"body" binding:"required,min=1,max=500"`
}
```

### Handler Flow

```
Step 1: Verify role = 'admin' or 'manager' → FORBIDDEN (403)
Step 2: Check review exists → NOT_FOUND (404)
Step 3: Check reply_body IS NULL → REVIEW_ALREADY_REPLIED (409)
Step 4: UPDATE reviews SET reply_body=$body, reply_at=NOW() WHERE id=$reviewId
Step 5: Return 200
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing body | `{ "field": "body" }` |
| 400 | `VAL_TOO_LONG` | Body > 500 chars | `{ "field": "body", "max": 500 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User is not admin/manager | — |
| 404 | `NOT_FOUND` | Review not found | — |
| 409 | `REVIEW_ALREADY_REPLIED` | Review already has a reply | — |

---

## API-02-12: Report Review

| Item | Value |
|------|-------|
| **API ID** | API-02-12 |
| **Method** | POST |
| **Path** | `/api/v1/reviews/:reviewId/report` |
| **DB Tables** | `reviews`, `review_reports` |
| **Auth** | Bearer JWT |

### Request Contract

```go
type ReportReviewDTO struct {
    Reason string `json:"reason" binding:"required,oneof=spam offensive misleading other"`
}
```

### Handler Flow

```
Step 1: Check user hasn't already reported this review → REPORT_DUPLICATE (409)
Step 2: INSERT report + INCREMENT reviews.report_count
Step 3: If report_count >= 3 → auto-queue for moderation
Step 4: Return 201
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing reason | — |
| 400 | `VAL_INVALID_FORMAT` | Reason not one of: spam, offensive, misleading, other | `{ "field": "reason" }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 404 | `NOT_FOUND` | Review not found | — |
| 409 | `REPORT_DUPLICATE` | User already reported this review | — |

---

## API-02-13: Create Product (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-02-13 |
| **Method** | POST |
| **Path** | `/api/v1/admin/products` |
| **DB Tables** | `products`, `product_images` |
| **Auth** | Bearer JWT (admin/manager) |

### Request Contract

```go
type CreateProductDTO struct {
    SKU              string   `json:"sku"              binding:"required,max=50"`
    NameJP           string   `json:"name_jp"          binding:"required,max=255"`
    NameEN           string   `json:"name_en"          binding:"required,max=255"`
    NameVI           string   `json:"name_vi"          binding:"omitempty,max=255"`
    DescriptionJP    string   `json:"description_jp"   binding:"omitempty"`
    DescriptionEN    string   `json:"description_en"   binding:"omitempty"`
    Price            float64  `json:"price"            binding:"required,gt=0"`
    ComparePrice     *float64 `json:"compare_price"    binding:"omitempty,gtefield=Price"`
    CategoryID       string   `json:"category_id"      binding:"required"`
    BrandID          string   `json:"brand_id"         binding:"omitempty"`
    Ingredients      string   `json:"ingredients"      binding:"omitempty"`
    Allergens        []string `json:"allergens"        binding:"omitempty"`
    WeightKg         *float64 `json:"weight_kg"        binding:"omitempty,gt=0"`
    Status           string   `json:"status"           binding:"omitempty,oneof=draft published"`
}
```

### Handler Flow

```
Step 1: Validate admin role → FORBIDDEN (403)
Step 2: Check SKU unique → sqlCheckSKUExists
        → Exists: PRODUCT_SKU_DUPLICATE (409)
Step 3: Validate category_id exists → NOT_FOUND (404)
Step 4: Generate slug from name_en (kebab-case, unique)
Step 5: INSERT INTO products (...)
Step 6: Upload images (if provided) → INSERT INTO product_images
Step 7: Index in Elasticsearch
Step 8: Emit 'product.created'
Step 9: Return 201
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing sku, name_jp, name_en, price, or category_id | `{ "field": "sku" }` |
| 400 | `VAL_INVALID_FORMAT` | Price ≤ 0 or compare_price < price | `{ "field": "price" }` |
| 400 | `VAL_TOO_LONG` | SKU > 50 or name > 255 chars | `{ "field": "sku", "max": 50 }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager | — |
| 404 | `NOT_FOUND` | category_id or brand_id not found | `{ "field": "category_id" }` |
| 409 | `PRODUCT_SKU_DUPLICATE` | SKU already exists | `{ "sku": "GLICO-001" }` |

---

## API-02-14: Update Product (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-02-14 |
| **Method** | PUT |
| **Path** | `/api/v1/admin/products/:id` |
| **Auth** | Bearer JWT (admin/manager) |

### Handler Flow

```
Step 1: Validate admin role → FORBIDDEN (403)
Step 2: Find product → NOT_FOUND (404)
Step 3: Update fields → partial update allowed
Step 4: Reindex in Elasticsearch
Step 5: Invalidate cache
Step 6: Emit 'product.updated'
Step 7: Return 200
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_INVALID_FORMAT` | Validation errors on fields | `{ "field": "..." }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager | — |
| 404 | `NOT_FOUND` | Product not found | — |
| 409 | `PRODUCT_SKU_DUPLICATE` | Changed SKU conflicts with existing | — |

---

## API-02-15: Delete Product (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-02-15 |
| **Method** | DELETE |
| **Path** | `/api/v1/admin/products/:id` |
| **Auth** | Bearer JWT (admin/manager) |

### Handler Flow

```
Step 1: Validate admin role → FORBIDDEN (403)
Step 2: Find product → NOT_FOUND (404)
Step 3: Check no active orders with this product → PRODUCT_IN_USE (422)
Step 4: Soft delete → UPDATE products SET status='archived'
Step 5: Remove from Elasticsearch
Step 6: Emit 'product.deleted'
Step 7: Return 204
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager | — |
| 404 | `NOT_FOUND` | Product not found | — |
| 422 | `PRODUCT_IN_USE` | Active orders reference this product | `{ "active_orders": 3 }` |

---

## API-02-16: Import Products (Admin)

| Item | Value |
|------|-------|
| **API ID** | API-02-16 |
| **Method** | POST |
| **Path** | `/api/v1/admin/products/import` |
| **Auth** | Bearer JWT (admin/manager) |

### Request Contract

Content-Type: `multipart/form-data`

| Param | Type | Required | Validation |
|-------|------|:--------:|------------|
| `file` | Excel (.xlsx) | ✓ | Max 10MB, template format |

### Response — 200 OK

```json
{
  "status": "success",
  "code": 200,
  "data": {
    "imported": 45,
    "skipped": 3,
    "errors": [
      { "row": 12, "field": "sku", "message": "SKU already exists: GLI-001" }
    ]
  }
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `VAL_FILE_TOO_LARGE` | File > 10MB | `{ "max_mb": 10 }` |
| 400 | `VAL_FILE_TYPE` | Not .xlsx format | — |
| 400 | `VAL_IMPORT_FORMAT` | File doesn't match template format | `{ "message": "..." }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager | — |

---

## API-02-17: Admin List Pending Reviews (Moderation Queue)

> Source: BRD §6.6 — "Admin duyệt trong 24h"

| Item | Value |
|------|-------|
| **API ID** | API-02-17 |
| **Method** | GET |
| **Path** | `/api/v1/admin/reviews/pending` |
| **DB Tables** | `reviews`, `products`, `users` |
| **Auth** | Bearer JWT (admin/manager) |

### Request Contract

```go
type PendingReviewsQuery struct {
    Reason string `form:"reason" binding:"omitempty,oneof=new flagged"`
    Page   int    `form:"page"   binding:"omitempty,min=1"`
    Limit  int    `form:"limit"  binding:"omitempty,min=1,max=50"`
}
```

### Response — 200 OK

```json
{
  "data": [
    {
      "id": "rev_001",
      "product_id": "prod_001",
      "product_name": "Pocky Chocolate",
      "user_name": "Tanaka H.",
      "rating": 4,
      "title": "Great taste",
      "body": "Loved this product...",
      "images": ["https://cdn..."],
      "report_count": 0,
      "status": "pending",
      "created_at": "2025-03-17T10:00:00Z"
    }
  ],
  "meta": { "page": 1, "total": 12, "pending_count": 8, "flagged_count": 4 }
}
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager | — |

---

## API-02-18: Admin Moderate Review

> Source: BRD §6.6 — blacklist keywords, approve/reject, auto-flag ≥3 reports

| Item | Value |
|------|-------|
| **API ID** | API-02-18 |
| **Method** | POST |
| **Path** | `/api/v1/admin/reviews/:reviewId/moderate` |
| **Auth** | Bearer JWT (admin/manager) |

### Request Contract

```go
type ModerateReviewDTO struct {
    Action string `json:"action" binding:"required,oneof=approve reject"`
    Reason string `json:"reason" binding:"omitempty,max=500"`
}
```

### Handler Flow

```
Step 1: Verify admin role
Step 2: Find review → must be status='pending'
        → Already moderated: REVIEW_ALREADY_MODERATED (422)
Step 3: If approve: SET status='approved'
        → Recalculate product rating_avg, review_count
Step 4: If reject: SET status='rejected'
        → reason stored in moderation_reason column
Step 5: Emit 'review.moderated'
Step 6: Return 200
```

### Errors

| HTTP | Code | Trigger | Data |
|------|------|---------|------|
| 400 | `REQUIRED_FIELD` | Missing action | `{ "field": "action" }` |
| 400 | `VAL_INVALID_FORMAT` | Action not approve/reject | `{ "field": "action" }` |
| 401 | `UNAUTHORIZED` | Missing/invalid JWT | — |
| 403 | `FORBIDDEN` | User not admin/manager | — |
| 404 | `NOT_FOUND` | Review not found | — |
| 422 | `REVIEW_ALREADY_MODERATED` | Review not in pending status | `{ "status": "approved" }` |

---

## Product Expiry Handling (BR-005)

> Source: BRD BR-005 — Food products must show expiry date. Auto-unpublish expired products.

Products with `expiry_date` field set are processed by the `auto-unpublish-expired` scheduled job (see `_shared/08-scheduled-jobs.md`):
- Daily at 01:00 JST: `UPDATE products SET status='archived' WHERE expiry_date < CURRENT_DATE AND status='published'`
- Admin alert: "X products auto-unpublished due to expiry"
- Frontend displays expiry date on product detail page for food/pharmaceutical categories
- Products within 30 days of expiry show a warning badge

### API Changes

- `GET /products/:slug` response includes `expiry_date` (if set)
- `POST /admin/products` request accepts `expiry_date` field (optional, YYYY-MM-DD)
- Admin product list shows expiry warning for products expiring within 30 days

---

## Rate Limits

| Endpoint | Limit | Window |
|---|---|---|
| `GET /products` | 60 requests | 1 min / IP |
| `GET /search` | 30 requests | 1 min / IP |
| `GET /search/autocomplete` | 60 requests | 1 min / IP |
| `POST /reviews` | 5 requests | 1 hour / user |
| `GET /admin/reviews/pending` | 30 requests | 1 min / user |
| `POST /admin/reviews/:id/moderate` | 30 requests | 1 min / user |
| `POST /admin/products` | 30 requests | 1 min / user |
| `POST /admin/products/import` | 5 requests | 1 hour / user |
