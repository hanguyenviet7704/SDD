# Promotion Module — Overview
> Module: `promotion` | Version: v1.0
---
## Description
Manages coupon codes, promotional campaigns, and discount logic.

## Business Rules
| # | Rule |
|---|---|
| BR-PR01 | 1 coupon per order |
| BR-PR02 | Coupon types: percent (%) or fixed amount |
| BR-PR03 | Coupon can have: min order value, max discount cap, usage limit, expiry date |
| BR-PR04 | Coupon case-insensitive |
| BR-PR05 | Product-level promotions: comparePrice > price shows % off badge |
| BR-PR06 | Campaign scheduling: start/end date auto-activation |
