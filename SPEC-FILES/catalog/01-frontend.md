# Catalog Module — Frontend

> Module: `catalog`  
> Version: v2.1 — Aligned with design.md and API-01-01 format

---

> **Visual Design**: Wireframes, layouts, animations in [`design.md`](./design.md)  
> **API Contract**: DTOs, responses, errors in [`03-api.md`](./03-api.md)

## 1. Pages

### 1.1 Category Page — `/[locale]/categories/[slug]`

| Item | Detail |
|---|---|
| Route | `/ja/categories/food/sweets` |
| Auth | None (public) |
| API | `API-02-06` GET `/categories/:slug` + `API-02-01` GET `/products` |
| Layout | Breadcrumb + Filter sidebar (desktop) + Product grid |

**API Calls:**

```typescript
// Initial load
const category = await api.get(`/categories/${slug}`);
const products = await api.get('/products', { params: { category: slug, page: 1, limit: 20, sort } });

// Filter change (URL params sync)
const filtered = await api.get('/products', { params: { category, brand, minPrice, maxPrice, minRating, inStock, sort, page } });
```

**UI States → API Mapping:**

| State | API Response | Frontend Action |
|---|---|---|
| Loading | — | Skeleton grid (8 product cards) |
| Loaded | `200` → products | Render ProductGrid + FilterSidebar |
| Empty | `200` → `data: []` | "No products in this category" + Browse CTA |
| Filter change | — | Fade out → API call → fade in, URL params updated |
| Pagination | — | "Load more" button or infinite scroll (20/batch) |
| Category 404 | `404` | Full 404 page |

### 1.2 Search Page — `/[locale]/search?q=xxx`

| Item | Detail |
|---|---|
| Route | `/ja/search?q=pocky&brand=glico&sort=-rating` |
| Auth | None (public) |
| API | `API-02-03` GET `/search` + `API-02-04` GET `/search/autocomplete` |

**UI States → API Mapping:**

| State | API Response | Frontend Action |
|---|---|---|
| Typing (≥2 chars) | `API-02-04` → suggestions | Dropdown with max 8 suggestions |
| Search submitted | `API-02-03` → products + facets | Product grid + filter sidebar + "156 results for 'Pocky'" |
| No results | `200` → `total: 0` | "No results found" + spelling suggestions + popular products |
| Facets | `200` → `facets` | Auto-populate filter sidebar with brand/category counts |

### 1.3 Product Detail — `/[locale]/products/[slug]`

| Item | Detail |
|---|---|
| Route | `/ja/products/pocky-chocolate-6pack` |
| Auth | None (public) |
| API | `API-02-02` GET `/products/:slug` + `API-02-09` GET `/products/:id/reviews` |
| SEO | SSR, meta desc from short_description, OG image |

**API Calls:**

```typescript
const product = await api.get(`/products/${slug}`);       // SSR
const reviews = await api.get(`/products/${product.id}/reviews`, { params: { page: 1, limit: 10 } }); // client
```

**UI States → API Mapping:**

| State | API Response | Frontend Action |
|---|---|---|
| Loading | — | Skeleton 2-column layout |
| Loaded | `200` → product | Full product detail with gallery, tabs, reviews |
| 404 | `404 NOT_FOUND` | Full 404 page with "Go Home" CTA |

### 1.4 Brand Page — `/[locale]/brands/[slug]`

| Item | Detail |
|---|---|
| Route | `/ja/brands/glico` |
| Auth | None (public) |
| API | `API-02-08` GET `/brands/:slug` |

**UI States → API Mapping:**

| State | API Response | Frontend Action |
|---|---|---|
| Loading | — | Skeleton banner + grid |
| Loaded | `200` | Brand banner + about + product grid |
| 404 | `404` | Full 404 page |

---

## 2. Button / Interaction → API → Event Mapping

### 2.1 Product Detail Page

| UI Element | Interaction | API Call | Success Response | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **"Add to Cart" button** | Click | `POST API-03-02 /cart/items` `{ product_id, quantity }` | `200` → updated cart | `cart.item.added` | Button → ✓ checkmark (1.5s), cart badge count +1 with bounce animation |
| **"Add to Cart" button** (OOS) | — | — (disabled) | — | — | Button grayed + disabled, shows "Out of Stock" badge |
| **"Buy Now" button** | Click | `POST API-03-02` → then navigate | `200` | `cart.item.added` | Add to cart → redirect to `/checkout` |
| **♡ Wishlist icon** (not in list) | Click | `POST API-04-12 /users/me/wishlist` `{ product_id }` | `200` | — | Heart fill animation (empty → red filled) |
| **♥ Wishlist icon** (in list) | Click | `DELETE API-04-13 /users/me/wishlist/:productId` | `204` | — | Heart unfill animation (red → empty) |
| **♡ Wishlist** (guest) | Click | — | — | — | Redirect to `/login?returnUrl=current` |
| **Quantity "+"** | Click | — (local state) | — | — | Increment qty (max = stock), update "Add to Cart" |
| **Quantity "-"** | Click | — (local state) | — | — | Decrement qty (min = 1) |
| **Star filter** (reviews) | Click star | `GET API-02-09 /reviews` `{ rating: N }` | `200` → filtered | — | Filter reviews by selected star |
| **"Load More Reviews"** | Click | `GET API-02-09` `{ page: next }` | `200` → append | — | Append reviews below existing |
| **"Write a Review" button** | Click | — | — | — | Open ReviewForm modal (auth required) |
| **ReviewForm "Submit"** | Click | `POST API-02-10 /products/:id/reviews` multipart | `201` | `review.created` | Close modal → toast "Review submitted" → refetch reviews |
| **"Report" link** (on review) | Click | `POST API-02-12 /reviews/:id/report` `{ reason }` | `201` | — | Link → "Reported" text |
| **Image thumbnail** | Click | — (local) | — | — | Switch main image, zoom cursor |
| **Main image** | Hover/Click | — (local) | — | — | Zoom lens (desktop) / full-screen modal (mobile) |
| **Tab: Description/Ingredients/etc.** | Click | — (local) | — | — | Switch tab content, update URL hash |
| **Breadcrumb link** | Click | Navigate | — | — | Navigate to category page |
| **Related product card** | Click | Navigate | — | — | Navigate to product detail |
| **Share button** | Click | — | — | — | Copy URL to clipboard / native share API |

### 2.2 Category / Search Page

| UI Element | Interaction | API Call | Success Response | Frontend Side-Effect |
|---|---|---|---|---|
| **Filter: Brand checkbox** | Toggle | `GET API-02-01` with `brand=x` | `200` → filtered | Update grid + URL params |
| **Filter: Price slider** | Drag release | `GET API-02-01` with `minPrice, maxPrice` | `200` → filtered | Update grid + URL params |
| **Filter: Rating star** | Click | `GET API-02-01` with `minRating=N` | `200` → filtered | Update grid |
| **Filter: "In Stock" toggle** | Toggle | `GET API-02-01` with `inStock=true` | `200` → filtered | Update grid |
| **Filter: "On Sale" toggle** | Toggle | `GET API-02-01` with `onSale=true` | `200` → filtered | Update grid |
| **Sort dropdown** | Select | `GET API-02-01` with `sort=X` | `200` → sorted | Update grid + URL params |
| **"Clear Filters" button** | Click | `GET API-02-01` (no filters) | `200` | Reset all filters, clear URL params |
| **"Load More" / infinite scroll** | Click/scroll | `GET API-02-01` `{ page: next }` | `200` → append | Append products to grid |
| **Product card "Add to Cart"** | Click | `POST API-03-02` | `200` | Cart badge +1, mini toast |
| **Product card "♡"** | Click | `POST API-04-12` | `200` | Heart fill animation |
| **Product card image/name** | Click | Navigate | — | Navigate to product detail |

### 2.3 Search Bar (Global)

| UI Element | Interaction | API Call | Frontend Side-Effect |
|---|---|---|---|
| **Search input** | Type (≥2 chars, debounce 300ms) | `GET API-02-04 /search/autocomplete` `{ q }` | Show dropdown suggestions |
| **Suggestion item** | Click | Navigate to `/search?q=xxx` | Close dropdown, navigate |
| **Search input** | Press Enter | Navigate to `/search?q=xxx` | Close dropdown, navigate |
| **"✕" clear button** | Click | — | Clear input, close dropdown |

---

## 3. Components

| Component | Description | API IDs Used |
|---|---|---|
| `ProductCard` | Product card (grid, related, wishlist) — image, name, price, rating, "Add to Cart", "♡" | API-02-01, API-03-02, API-04-12 |
| `ProductGrid` | Responsive grid (2/3/4 cols) | API-02-01 |
| `ProductGallery` | Main image + thumbnails, zoom on hover | API-02-02 |
| `ProductTabs` | Tabs: description, ingredients, instructions, allergens | API-02-02 |
| `SearchBar` | Input + autocomplete dropdown | API-02-04 |
| `FilterSidebar` | Filters: price, brand, rating, stock, on-sale | API-02-01 query params |
| `SortDropdown` | Sort: newest, price, rating, bestselling | API-02-01 sort param |
| `ReviewList` | Reviews + star distribution chart + filter | API-02-09 |
| `ReviewForm` | Write review (modal): stars, text, images upload | API-02-10 |
| `BreadcrumbNav` | Category breadcrumb navigation | API-02-02 (breadcrumb) |
| `CategoryGrid` | Category icon grid (homepage) | API-02-05 |
| `QuantitySelector` | -/+ quantity buttons with stock limit | — |

---

## 4. State Management

### React Query Keys

| Key | Endpoint | API ID | Stale Time |
|---|---|---|---|
| `['products', filters]` | `GET /products` | API-02-01 | 2 min |
| `['products', slug]` | `GET /products/:slug` | API-02-02 | 5 min |
| `['categories']` | `GET /categories` | API-02-05 | 10 min |
| `['brands']` | `GET /brands` | API-02-07 | 10 min |
| `['search', query]` | `GET /search` | API-02-03 | 1 min |
| `['autocomplete', query]` | `GET /search/autocomplete` | API-02-04 | 30 sec |
| `['reviews', productId, page]` | `GET /products/:id/reviews` | API-02-09 | 2 min |

### Mutations

| Mutation | API | Invalidates |
|---|---|---|
| `addToCart` | `POST API-03-02` | `['cart']` |
| `addToWishlist` | `POST API-04-12` | `['user', 'wishlist']` |
| `removeFromWishlist` | `DELETE API-04-13` | `['user', 'wishlist']` |
| `submitReview` | `POST API-02-10` | `['reviews', productId]`, `['products', slug]` |
| `reportReview` | `POST API-02-12` | — |

---

## 5. Error Handling (Frontend → API Code Mapping)

| API Error Code | HTTP | Frontend Action |
|---|---|---|
| `NOT_FOUND` | 404 | Full 404 page with illustration |
| `REVIEW_ORDER_NOT_DELIVERED` | 400 | Modal alert: "Order must be delivered before reviewing" |
| `REVIEW_TOO_EARLY` | 400 | Modal alert: "Please wait 24 hours after delivery" |
| `REVIEW_TOO_LATE` | 400 | Modal alert: "Review window has expired (90 days)" |
| `REVIEW_DUPLICATE` | 409 | Modal alert: "You've already reviewed this product for this order" |
| `FORBIDDEN` | 403 | Modal alert: "You can only review products you purchased" |
| `CART_ITEM_OUT_OF_STOCK` | 422 | Toast: "Only X available" with available count |
| `PRODUCT_NOT_FOUND` | 404 | Toast: "Product no longer available" |
| `WISHLIST_LIMIT` | 422 | Toast: "Maximum 50 wishlist items" |
| `WISHLIST_DUPLICATE` | 409 | Toast: "Already in wishlist" |
| `SYS_RATE_LIMIT` | 429 | Toast: "Too many requests. Please try again later." |
| Network error | — | Toast: "Connection error. Please retry." |

---

## 6. Loading & Empty States

| Page | Loading | Empty |
|---|---|---|
| Category | Skeleton grid (8 cards) | "No products in this category" + "Browse All" CTA |
| Search | Skeleton grid (8 cards) | "No results found" + suggestions |
| Product Detail | Skeleton 2-column (image + info) | 404 page |
| Reviews | Skeleton list (3 items) | "No reviews yet. Be the first!" CTA |
| Brand | Skeleton banner + grid | 404 page |
