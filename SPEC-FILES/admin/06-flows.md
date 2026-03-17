# Admin Module — Flows
> Module: `admin` | Version: v1.0
---
## Admin Authorization Flow
```mermaid
flowchart TD
    A[Request to /admin/*] --> B{User authenticated?}
    B -->|No| C[Redirect to /login]
    B -->|Yes| D{role in staff/manager/super_admin?}
    D -->|No| E[403 Forbidden page]
    D -->|Yes| F{Route requires specific role?}
    F -->|No| G[Allow access]
    F -->|Yes, e.g. super_admin| H{User has required role?}
    H -->|No| E
    H -->|Yes| G
    G --> I[Render admin page]
    I --> J[All actions audit-logged]
```

## Admin Daily Operations Flow
```mermaid
sequenceDiagram
    actor Admin
    participant FE as Admin Panel
    participant API as API Server

    Admin->>FE: Open Dashboard
    FE->>API: GET /admin/dashboard
    API-->>FE: KPIs, alerts

    Note over Admin: Check alerts
    Admin->>FE: Click "Pending Reviews (5)"
    FE->>API: GET /admin/reviews?status=pending
    Admin->>FE: Approve/Reject reviews
    FE->>API: PUT /admin/reviews/:id

    Note over Admin: Process orders
    Admin->>FE: Click "Orders"
    FE->>API: GET /admin/orders?status=payment_confirmed
    Admin->>FE: Update to "processing", add tracking
    FE->>API: PUT /admin/orders/:id/status

    Note over Admin: Check inventory
    Admin->>FE: Click "Inventory"
    FE->>API: GET /admin/inventory?filter=low_stock
    Admin->>FE: Force SAP sync if needed
    FE->>API: POST /admin/inventory/sync
```
