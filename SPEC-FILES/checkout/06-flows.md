# Checkout Module — Flows

> Module: `checkout` | Version: v1.0

---

## 1. End-to-End Checkout Flow

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant API as API Server
    participant DB as PostgreSQL
    participant Redis as Redis
    participant SAP as SAP ERP
    participant Gateway as Payment Gateway

    User->>FE: Click "Checkout" from cart
    FE->>API: GET /cart (verify items)
    API-->>FE: Cart with current stock status

    User->>FE: Select shipping address
    FE->>API: POST /checkout/shipping { addressId }
    API->>API: Call Yamato/Japan Post API
    API-->>FE: { fee, estimatedDelivery, slots }

    User->>FE: Select payment method
    User->>FE: Click "Place Order"
    FE->>API: POST /checkout/place-order
    API->>Redis: Lock inventory (10min hold)
    API->>DB: Create Order (pending_payment)
    API->>DB: Create OrderItems (price snapshot)
    API->>DB: Create Payment (pending)
    API->>Gateway: Create payment intent
    API-->>FE: { orderId, paymentRedirectUrl }

    alt PayPay
        FE->>Gateway: Redirect to PayPay
        User->>Gateway: Confirm on PayPay app
        Gateway-->>API: Webhook: payment success
    else Stripe
        FE->>Gateway: Stripe Elements 3D Secure
        Gateway-->>API: Webhook: payment success
    else Bank Transfer
        Note over API: No redirect, show bank details
    end

    API->>DB: Update Payment → confirmed
    API->>DB: Update Order → payment_confirmed
    API->>SAP: Deduct inventory
    API->>Redis: Release inventory hold
    API->>DB: Delete cart items
    API->>API: Queue confirmation email
    FE-->>User: Success page with order details
```

## 2. Payment Failure Flow

```mermaid
flowchart TD
    A[Payment attempt] --> B{Success?}
    B -->|Yes| C[Order confirmed, stock deducted]
    B -->|No| D{Retry count < 3?}
    D -->|Yes| E[Show error, keep cart]
    E --> F[User can retry in 30min]
    F --> A
    D -->|No| G[Release inventory hold]
    G --> H[Cancel order, restore cart]
    H --> I[Show failure page with support link]
```
