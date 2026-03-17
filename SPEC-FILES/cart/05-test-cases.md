# Cart Module — Test Cases

> Module: `cart` | Version: v1.0

---

| TC-ID | Scenario | Expected |
|---|---|---|
| CART-TC-001 | Add product to cart (in stock) | 201, cart updated, badge count + 1 |
| CART-TC-002 | Add same product again | Quantity incremented (not duplicate row) |
| CART-TC-003 | Update quantity to 5 | 200, lineTotal recalculated |
| CART-TC-004 | Remove item | 204, item removed |
| CART-TC-005 | Clear cart | 204, all items removed |
| CART-TC-006 | Apply valid coupon | 200, discount applied |
| CART-TC-007 | Remove coupon | 200, discount removed |
| CART-TC-010 | Add out-of-stock product | 422, CART_ITEM_OUT_OF_STOCK |
| CART-TC-011 | Set qty > available stock | 422, CART_QUANTITY_EXCEEDED |
| CART-TC-012 | Apply invalid coupon | 400, COUPON_INVALID |
| CART-TC-013 | Apply expired coupon | 422, COUPON_EXPIRED |
| CART-TC-014 | Apply 2nd coupon | 422, only 1 allowed |
| CART-TC-015 | Checkout with empty cart | 422, CART_EMPTY |
| CART-TC-020 | Guest login → cart merge | Guest items merged, no duplicates |
| CART-TC-021 | Product goes out of stock after adding | Item flagged red, blocked from checkout |

### UAT
| TC-ID | E2E Scenario | Expected |
|---|---|---|
| CART-UAT-001 | Add 3 items → apply coupon → checkout → payment → order | Full flow success |
| CART-UAT-002 | Guest adds items → login → items appear in auth cart | Merge works, quantities correct |
