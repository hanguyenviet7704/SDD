# Shipping Module — Flows
> Module: `shipping` | Version: v1.0
---
## Shipping & Delivery Flow
```mermaid
sequenceDiagram
    participant Admin as Admin
    participant API as API Server
    participant Carrier as Yamato / Japan Post
    participant Customer as Customer

    Admin->>API: POST /admin/shipping/:orderId/ship (trackingNumber)
    API->>Carrier: Create shipment request
    Carrier-->>API: Label URL + confirmation
    API->>API: Update order status → shipped
    API->>Customer: Email with tracking number + link

    loop Tracking updates
        Carrier->>API: Webhook: in_transit / delivered
        API->>API: Update shipment status
        API->>Customer: Email status update
    end

    Note over Customer: Customer can also track via order detail page
```
