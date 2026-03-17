# Promotion Module — Flows
> Module: `promotion` | Version: v1.0
---
## Coupon Validation Flow
```mermaid
flowchart TD
    A[User enters coupon code] --> B{Code exists?}
    B -->|No| C[400 COUPON_INVALID]
    B -->|Yes| D{is_active = true?}
    D -->|No| E[400 COUPON_INVALID]
    D -->|Yes| F{valid_from <= now <= valid_until?}
    F -->|No| G[422 COUPON_EXPIRED]
    F -->|Yes| H{usage_count < usage_limit?}
    H -->|No| I[422 COUPON_DEPLETED]
    H -->|Yes| J{cart_total >= min_order_value?}
    J -->|No| K[422 COUPON_MIN_ORDER]
    J -->|Yes| L{Type?}
    L -->|Percent| M[discount = total * value / 100]
    M --> N{discount > max_discount?}
    N -->|Yes| O[discount = max_discount]
    N -->|No| P[Keep discount]
    L -->|Fixed| Q[discount = value]
    O --> R[Return success + discount amount]
    P --> R
    Q --> R
```
