# Notification Module — Flows

> Module: `notification`  
> Version: v1.0

---

## 1. Transactional Email Flow

```mermaid
sequenceDiagram
    participant Service as Any Module Service
    participant Bus as Event Bus (Redis)
    participant NtfSvc as Notification Service
    participant DB as email_logs
    participant SG as SendGrid
    participant SES as AWS SES

    Service->>Bus: Emit event (e.g., order.created)
    Bus->>NtfSvc: Event received
    NtfSvc->>NtfSvc: Resolve recipient locale
    NtfSvc->>NtfSvc: Load template + render
    NtfSvc->>DB: INSERT email_log (status=queued)
    NtfSvc->>SG: POST /mail/send
    alt SendGrid success
        SG-->>NtfSvc: 202 Accepted
        NtfSvc->>DB: UPDATE status=sent
    else SendGrid failure
        SG-->>NtfSvc: 5xx Error
        NtfSvc->>SES: Fallback send
        alt SES success
            SES-->>NtfSvc: Success
            NtfSvc->>DB: UPDATE status=sent, provider=ses
        else SES failure
            NtfSvc->>DB: UPDATE status=failed, retry_count++
            Note over NtfSvc: Retry job picks up later
        end
    end
```

## 2. Admin Notification Flow

```mermaid
sequenceDiagram
    participant Service as Module Service
    participant Bus as Event Bus
    participant NtfSvc as Notification Service
    participant DB as admin_notifications
    participant Redis as Redis Cache

    Service->>Bus: Emit event (e.g., order.created)
    Bus->>NtfSvc: Event received
    NtfSvc->>NtfSvc: Determine target admin users
    NtfSvc->>DB: INSERT admin_notification for each admin
    NtfSvc->>Redis: INCR admin:notifications:{userId}:unread
    Note over Redis: Admin bell component polls unread count
```

## 3. Weekly Report Flow

```mermaid
sequenceDiagram
    participant Cron as Cron Scheduler
    participant NtfSvc as Notification Service
    participant PG as PostgreSQL
    participant PDF as PDF Generator
    participant S3 as AWS S3
    participant SG as SendGrid

    Cron->>NtfSvc: Trigger (Monday 08:00 JST)
    NtfSvc->>PG: Query week's revenue, orders, products
    PG-->>NtfSvc: Aggregated data
    NtfSvc->>PDF: Generate report PDF
    PDF-->>NtfSvc: PDF buffer
    NtfSvc->>S3: Upload PDF
    S3-->>NtfSvc: PDF URL
    NtfSvc->>PG: Get report recipients from admin_settings
    NtfSvc->>SG: Send email with PDF attachment
    SG-->>NtfSvc: 202 Accepted
    NtfSvc->>PG: Log in email_logs
```

## 4. Bounce Handling Flow

```mermaid
sequenceDiagram
    participant SG as SendGrid
    participant API as Webhook Endpoint
    participant DB as email_logs
    participant NtfSvc as Notification Service

    SG->>API: POST /notifications/sendgrid/webhook
    API->>API: Verify signature
    API->>DB: UPDATE email_log (bounced/delivered/opened)
    alt Hard Bounce
        API->>NtfSvc: Flag email address
        NtfSvc->>DB: INSERT admin_notification (bounced email alert)
    end
    API-->>SG: 200 OK
```
