# Order Module — Flows
> Module: `order` | Version: v1.0
---
## 1. Order Status Lifecycle
```mermaid
stateDiagram-v2
    [*] --> pending_payment
    pending_payment --> payment_confirmed: Payment success
    pending_payment --> cancelled: Cancel / Timeout 72h
    payment_confirmed --> processing: Admin confirms
    payment_confirmed --> cancelled: Cancel within 30min
    processing --> shipped: Admin adds tracking number
    processing --> cancelled: Admin cancels
    shipped --> delivered: Carrier confirms delivery
    delivered --> completed: Auto after 7 days
    delivered --> return_requested: Customer requests return
    completed --> return_requested: Within 14 days
    return_requested --> return_approved: Admin approves
    return_requested --> completed: Admin rejects
    return_approved --> refunded: Refund processed
```

## 2. Return/Refund Flow
```mermaid
sequenceDiagram
    actor Customer
    participant FE as Frontend
    participant API as API Server
    participant Admin as Admin
    participant Gateway as Payment Gateway

    Customer->>FE: Click "Request Return"
    FE->>API: POST /orders/:id/return (reason, photos)
    API-->>FE: Return request created
    API->>Admin: Notification: new return request

    Admin->>API: PUT /admin/orders/:id/return { action: "approve" }
    API->>API: Send return shipping instructions to customer
    Note over Customer: Customer ships item back
    Admin->>API: Confirm item received
    API->>Gateway: Trigger refund via original payment method
    Gateway-->>API: Refund confirmed
    API->>Customer: Email: refund confirmation + timeline
```
