# Catalog Module — Overview

> Module: `catalog`  
> Version: v1.0  
> Source: BRD-NM-2025-001 — UC-P01 → UC-P05

---

## 1. Description
The **Catalog** module manages products, 3-level hierarchical categories, brands, Japanese full-text search, and product reviews.

## 2. Scope
### ✅ In-Scope
- 3-level hierarchical categories (Group → Category → Product)
- Full-text search: Kanji, Kana, Romaji, fuzzy search
- Filter & sort: price, brand, origin, rating, in stock
- Product detail: image gallery, 3-language descriptions, allergen info
- Brand page: dedicated landing page per brand
- Reviews & ratings: 1-5 stars, images, moderation

### ❌ Out-of-Scope
- AI recommendation engine
- Auction products, flash sale

## 3. Related Modules
| Module | Relationship |
|---|---|
| `inventory` | Realtime stock from SAP |
| `cart` | Add to cart from catalog |
| `user` | Wishlist, review (requires login & purchase) |
| `promotion` | Promotion price, discount badge |
| `admin` | CRUD for products, categories, brands |

## 4. Business Rules
| # | Rule | Source |
|---|---|---|
| BR-C01 | Max 3 category levels, only level 3 contains products | UC-P01 |
| BR-C02 | Search ≤ 500ms, suggestions from 2 characters | UC-P02 |
| BR-C03 | Food products MUST have: ingredients, expiry, allergen warnings | BR-005 |
| BR-C04 | Show "Only X left" when stock ≤ 10 | CR-002 |
| BR-C05 | Max 10 product images + 1 video | UC-P04 |
| BR-C06 | Reviews only for purchasers, 24h–90 days after delivery | BRD 6.6 |
| BR-C07 | Review reported ≥ 3 times → auto queue for moderation | BRD 6.6 |
| BR-C08 | comparePrice > price if present (show % discount) | BRD 8.1 |
