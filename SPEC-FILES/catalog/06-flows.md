# Catalog Module — Flows

> Module: `catalog`  
> Version: v1.0

---

## 1. Search & Product Display Flow

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant API as API Server
    participant ES as Elasticsearch
    participant Redis as Redis Cache
    participant SAP as SAP ERP

    User->>FE: Type "pocky" in search bar
    FE->>API: GET /search/autocomplete?q=poc
    API->>ES: Prefix query (kuromoji)
    ES-->>API: Suggestions
    API-->>FE: ["Pocky Chocolate", "Pocky Strawberry"]
    FE-->>User: Autocomplete dropdown

    User->>FE: Enter / Click suggestion
    FE->>API: GET /search?q=pocky&page=1
    API->>ES: Full-text query + filters
    ES-->>API: Product IDs + scores
    API->>Redis: Get stock cache for product IDs
    Redis-->>API: Stock data (SAP cached)
    API-->>FE: Products + stock + pagination
    FE-->>User: Product grid + filter sidebar
```

## 2. Product Review Flow

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant API as API Server
    participant DB as PostgreSQL
    participant S3 as AWS S3

    User->>FE: Open product detail → "Write a Review" tab
    FE->>API: Check eligibility (purchased + 24h-90d)
    API->>DB: Query orders for user+product
    API-->>FE: { eligible: true }
    
    User->>FE: Select 5★, enter title, content, upload images
    FE->>API: POST /products/:id/reviews (multipart)
    API->>API: Blacklist word check
    API->>S3: Upload review images
    API->>DB: Create review (status: pending)
    API-->>FE: 201 Review created
    FE-->>User: "Thank you for your review. It will appear after approval."

    Note over API: Admin flow
    API->>DB: Admin approves review
    API->>DB: Recalculate product rating_avg, review_count
```

## 3. Admin Add Product Flow

```mermaid
flowchart TD
    A[Admin opens CMS → Add Product] --> B[Enter info in 3 languages]
    B --> C[Upload images drag-drop, max 10]
    C --> D[Set price, original price, category, brand]
    D --> E[Enter ingredients, allergens if food product]
    E --> F{Preview}
    F -->|Edit| B
    F -->|OK| G{Publish or Draft?}
    G -->|Draft| H[Save draft, not visible to customers]
    G -->|Publish| I[Create product in DB]
    I --> J[Upload images to S3]
    J --> K[Index to Elasticsearch]
    K --> L[Product appears in search within 5 min]
```

## 4. Inventory Sync Flow (Cross-module)

```mermaid
sequenceDiagram
    participant SAP as SAP ERP
    participant Worker as Sync Worker
    participant DB as PostgreSQL
    participant Redis as Redis Cache
    participant ES as Elasticsearch

    loop Every 2 minutes
        Worker->>SAP: GET /inventory/sync
        SAP-->>Worker: Stock data (all products)
        Worker->>DB: Update products.stock (batch)
        Worker->>Redis: Update stock cache
        Worker->>ES: Update inStock field
    end

    Note over Worker: If SAP fails → use stale cache (fallback)
```
