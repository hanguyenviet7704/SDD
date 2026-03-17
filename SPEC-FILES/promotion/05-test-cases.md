# Promotion Module — Test Cases
> Module: `promotion` | Version: v1.0
---
| TC-ID | Scenario | Expected |
|---|---|---|
| PROMO-TC-001 | Apply valid 10% coupon | Discount calculated correctly |
| PROMO-TC-002 | Apply fixed $25 coupon | $25 discount applied |
| PROMO-TC-003 | Percent coupon with max cap | Discount capped at max |
| PROMO-TC-004 | Invalid coupon code | 400, COUPON_INVALID |
| PROMO-TC-005 | Expired coupon | 422, COUPON_EXPIRED |
| PROMO-TC-006 | Coupon usage limit reached | 422, COUPON_DEPLETED |
| PROMO-TC-007 | Cart below min order value | 422, COUPON_MIN_ORDER |
| PROMO-TC-008 | Case-insensitive (welcome10 = WELCOME10) | Same coupon applied |
| PROMO-TC-009 | Admin creates coupon | Created successfully |
| PROMO-TC-010 | Admin deactivates coupon | Cannot be used anymore |
