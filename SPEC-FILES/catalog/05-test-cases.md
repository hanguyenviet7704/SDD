# Catalog Module — Test Cases

> Module: `catalog`  
> Version: v1.0

---

## 1. Product Listing & Search

| TC-ID | Scenario | Expected |
|---|---|---|
| CAT-TC-001 | Browse category level 1 → level 2 → level 3 → products | Correct breadcrumb, products displayed |
| CAT-TC-002 | Search "コーヒー" (Kanji) | Results ≤ 500ms, correct matches |
| CAT-TC-003 | Search "koohii" (Romaji) | Fuzzy match → coffee results shown |
| CAT-TC-004 | Autocomplete typing "ポッ" | ≥ 1 suggestion, ≤ 200ms |
| CAT-TC-005 | Filter price ¥500–¥2000 + brand Glico | Only matching products shown, AJAX no reload |
| CAT-TC-006 | Sort by price descending | Correct order |
| CAT-TC-010 | Search empty string | Show all products or trending |
| CAT-TC-011 | Search non-matching string | "No results found" + suggestions |

## 2. Product Detail

| TC-ID | Scenario | Expected |
|---|---|---|
| CAT-TC-020 | View product with full images, 3 languages | Gallery 10 images, 3 tabs, complete info |
| CAT-TC-021 | Food product → allergen tab shown | Allergens, ingredients displayed clearly |
| CAT-TC-022 | Product with stock ≤ 10 | Show "Only 8 left" in warning color |
| CAT-TC-023 | Out of stock product (stock = 0) | "Add to Cart" disabled, "Out of Stock" label |
| CAT-TC-024 | Desktop image zoom | 2x zoom following cursor |

## 3. Review

| TC-ID | Scenario | Expected |
|---|---|---|
| CAT-TC-030 | Purchaser writes 5★ review + images | 201, review pending moderation |
| CAT-TC-031 | Admin approves review | Review displayed, rating_avg updated |
| CAT-TC-032 | Admin replies to review | Reply shown below review |
| CAT-TC-040 | Non-purchaser writes review | 403, "You can review after purchase" |
| CAT-TC-041 | Review with profanity | Auto flag → pending moderation |
| CAT-TC-042 | Review reported 3 times | Auto requeue for moderation |
| CAT-TC-043 | User writes 2nd review for same product/order | 409, duplicate |

## 4. UAT

| TC-ID | E2E Scenario | Expected |
|---|---|---|
| CAT-UAT-001 | Search "coffee" → detail → add to cart → order → write review | Full flow succeeds |
| CAT-UAT-002 | Admin adds new 3-language product → user finds it within 5 min | ES reindex succeeds |
| CAT-UAT-003 | Switch language JP → EN → VI on product page | Content changes correctly per locale |
