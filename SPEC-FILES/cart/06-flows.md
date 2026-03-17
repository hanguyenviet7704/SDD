# Cart Module — Flows

> Module: `cart` | Version: v1.0

---

## 1. Add to Cart Flow

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant API as API Server
    participant DB as PostgreSQL
    participant Cache as Redis (Stock Cache)

    User->>FE: Click "Add to Cart" on product page
    FE->>API: POST /cart/items { productId, qty: 1 }
    API->>Cache: Check stock for productId
    alt In stock
        API->>DB: Upsert cart_item (increment if exists)
        API-->>FE: 200 Updated cart
        FE-->>User: Button check animation + badge bounce
    else Out of stock
        API-->>FE: 422 CART_ITEM_OUT_OF_STOCK
        FE-->>User: Toast error "Out of stock"
    end
```

## 2. Guest Cart Merge Flow

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant API as API Server
    participant DB as PostgreSQL

    Note over FE: Guest has items in localStorage
    User->>FE: Login successfully
    FE->>FE: Read localStorage cart items
    FE->>API: POST /cart/merge { items: [...] }
    API->>DB: Get server cart for user
    API->>API: Merge logic (keep higher qty, add new)
    API->>DB: Upsert merged cart items
    API-->>FE: 200 Merged cart
    FE->>FE: Clear localStorage cart
    FE-->>User: Cart shows merged items
```

## 3. Coupon Application Flow

```mermaid
flowchart TD
    A[User enters coupon code] --> B[POST /cart/coupon]
    B --> C{Code exists?}
    C -->|No| D[400 COUPON_INVALID]
    C -->|Yes| E{Still valid? Not expired?}
    E -->|Expired| F[422 COUPON_EXPIRED]
    E -->|Valid| G{Usage limit reached?}
    G -->|Yes| H[422 COUPON_ALREADY_USED]
    G -->|No| I{Min order value met?}
    I -->|No| J[422 COUPON_MIN_ORDER]
    I -->|Yes| K[Apply discount, return updated cart]
```
