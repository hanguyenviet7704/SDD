# Cart Module — Overview

> Module: `cart` | Version: v1.0  
> Source: BRD-NM-2025-001 — UC-C01, UC-C02, UC-C03

---

## 1. Description
Module **Cart** manages shopping cart operations: add/remove items, quantity changes, coupon application, and cart sync between guest (localStorage) and authenticated (server-side) states.

## 2. Scope
### In-Scope
- Add product to cart (with stock check)
- View & edit cart (quantity, remove)
- Guest cart (localStorage, 30 days) → sync to server on login
- Apply coupon code (1 per order)
- "Buy Now" shortcut (skip cart page)

### Out-of-Scope
- Save for later, multiple wishlists
- Cart sharing

## 3. Related Modules
| Module | Relationship |
|---|---|
| `catalog` | Product info, stock check |
| `checkout` | Cart → checkout transition |
| `promotion` | Coupon validation |
| `inventory` | Real-time stock verification |

## 4. Business Rules
| # | Rule | Source |
|---|---|---|
| BR-CT01 | Guest cart: localStorage, max 30 days | UC-C01 |
| BR-CT02 | Auth cart: server-side, multi-device sync | UC-C01 |
| BR-CT03 | Stock check before adding to cart | UC-C01 |
| BR-CT04 | Out-of-stock items marked red, blocked from checkout | UC-C02 |
| BR-CT05 | 1 coupon per order, case-insensitive | UC-C03 |
| BR-CT06 | No stacking multiple coupons | UC-C03 |
| BR-CT07 | Quantity update without page reload | UC-C02 |
