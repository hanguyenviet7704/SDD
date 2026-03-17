# Inventory Module — Flows
> Module: `inventory` | Version: v1.0
---
## SAP Sync Flow
```mermaid
sequenceDiagram
    participant Cron as Cron Worker
    participant SAP as SAP ERP
    participant DB as PostgreSQL
    participant Redis as Redis
    participant ES as Elasticsearch

    loop Every 2 minutes
        Cron->>SAP: GET /inventory/all
        alt SAP OK
            SAP-->>Cron: { items: [{ sku, stock }] }
            Cron->>DB: Batch update products.stock
            Cron->>Redis: Update stock:{productId} cache
            Cron->>ES: Update inStock field
            Cron->>DB: Create inventory_log entries
        else SAP Error
            Cron->>Cron: Log error, increment failure count
            alt 3+ consecutive failures
                Cron->>Cron: Alert ops team (Slack/email)
            end
            Note over Cron: Keep using cached stock values
        end
    end
```
