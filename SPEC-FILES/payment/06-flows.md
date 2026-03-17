# Payment Module — Flows
> Module: `payment` | Version: v1.0
---
## 1. PayPay Payment Flow
```mermaid
sequenceDiagram
    participant FE as Frontend
    participant API as API Server
    participant PayPay as PayPay API

    FE->>API: POST /checkout/place-order (method: paypay)
    API->>PayPay: Create QR Code Payment
    PayPay-->>API: { qrCodeUrl, deepLink }
    API-->>FE: { paymentRedirectUrl }
    FE-->>FE: Show QR code / redirect to PayPay
    
    Note over PayPay: User confirms in PayPay app
    PayPay->>API: Webhook: payment COMPLETED
    API->>API: Verify signature, update records
    API->>FE: (polling or websocket) payment confirmed
```

## 2. Stripe Payment Flow
```mermaid
sequenceDiagram
    participant FE as Frontend
    participant Stripe as Stripe.js
    participant API as API Server
    participant StripeAPI as Stripe API

    FE->>API: POST /checkout/place-order (method: stripe)
    API->>StripeAPI: Create PaymentIntent (idempotency_key)
    StripeAPI-->>API: { clientSecret }
    API-->>FE: { clientSecret }
    FE->>Stripe: confirmCardPayment(clientSecret) → 3D Secure
    Stripe-->>FE: Payment result
    StripeAPI->>API: Webhook: payment_intent.succeeded
    API->>API: Verify sig, update records
```

## 3. Refund Flow
```mermaid
flowchart TD
    A[Admin approves return] --> B{Payment method?}
    B -->|PayPay| C[Call PayPay Refund API → instant]
    B -->|Stripe| D[Call Stripe Refund API → 5-10 days]
    B -->|Bank Transfer| E[Manual bank transfer → 3-5 days]
    C --> F[Update payment status → refunded]
    D --> F
    E --> F
    F --> G[Email customer with refund timeline]
```
