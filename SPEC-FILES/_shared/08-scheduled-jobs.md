# NihonMart — Scheduled Jobs Registry

> Document: SDD-NM-2025-SHARED-08  
> Version: v1.0  
> Source: BRD-NM-2025-001 — UC-PAY03, CR-005, §10.1

---

## 1. Overview

All scheduled/cron jobs running in the system. Managed via `node-cron` or Bull queue with Redis backend.

## 2. Job Registry

### 2.1 Payment & Order Jobs

| Job ID | Schedule | Module | Description | Source |
|---|---|---|---|---|
| `auto-cancel-unpaid` | Every 5 min | `order` | Cancel `pending_payment` bank transfer orders > 72 hours. Restore inventory, mark cancelled, email customer. | UC-PAY03 |
| `auto-complete-orders` | Daily 00:00 JST | `order` | Move `delivered` → `completed` after 7 days with no return request. | BRD §6.5 |

### 2.2 Inventory Jobs

| Job ID | Schedule | Module | Description | Source |
|---|---|---|---|---|
| `sap-inventory-sync` | Every 2 min | `inventory` | Poll SAP ERP for stock changes. Update products.stock. Emit `inventory.low_stock` if below threshold. | BRD §10.1, BR-002 |
| `sap-inventory-fallback` | On SAP timeout | `inventory` | Use cached stock values when SAP is unresponsive > 2 min. Alert admin. | R-001 |

### 2.3 Shipping Jobs

| Job ID | Schedule | Module | Description | Source |
|---|---|---|---|---|
| `carrier-tracking-poll` | Every 2 hours | `shipping` | Poll Yamato/Japan Post tracking API for active shipments. Update shipment status. Emit `order.delivered` on delivery. | UC-ORD02 |

### 2.4 Notification Jobs

| Job ID | Schedule | Module | Description | Source |
|---|---|---|---|---|
| `weekly-revenue-report` | Monday 08:00 JST | `notification` | Generate weekly revenue PDF, email to configured admins. | CR-005, BR-008 |
| `email-retry` | Every 5 min | `notification` | Retry failed email sends (retry_count < 3, within 24h). | — |
| `cleanup-old-notifications` | Daily 02:00 JST | `notification` | Delete admin_notifications older than 90 days. | — |

### 2.5 Catalog Jobs

| Job ID | Schedule | Module | Description | Source |
|---|---|---|---|---|
| `auto-unpublish-expired` | Daily 01:00 JST | `catalog` | Unpublish products where expiry_date < TODAY. Alert admin. | BR-005 |
| `elasticsearch-reindex` | On demand / Daily 03:00 JST | `catalog` | Full reindex of products to Elasticsearch. Backup for missed incremental updates. | — |

### 2.6 Currency Jobs

| Job ID | Schedule | Module | Description | Source |
|---|---|---|---|---|
| `exchange-rate-update` | Daily 06:00 JST | `shared` | Fetch latest rates from Open Exchange Rates API. Cache in Redis + store in DB. | BRD §12.2 |

---

## 3. Job Configuration

```json
{
  "jobs": {
    "auto-cancel-unpaid": {
      "cron": "*/5 * * * *",
      "timeout_ms": 30000,
      "max_concurrent": 1,
      "retry_on_failure": true,
      "alert_on_failure": true
    },
    "sap-inventory-sync": {
      "cron": "*/2 * * * *",
      "timeout_ms": 60000,
      "max_concurrent": 1,
      "retry_on_failure": true,
      "alert_on_failure": true
    },
    "weekly-revenue-report": {
      "cron": "0 23 * * 0",
      "timezone": "Asia/Tokyo",
      "note": "Sunday 23:00 UTC = Monday 08:00 JST",
      "timeout_ms": 120000,
      "alert_on_failure": true
    }
  }
}
```

## 4. Monitoring

| Metric | Alert Threshold | Action |
|---|---|---|
| Job execution time | > 2× average | Warning log |
| Job failure | Any failure | Email to DevOps + admin dashboard alert |
| Consecutive failures | ≥ 3 | PagerDuty alert |
| SAP sync latency | > 5 min delay | Alert admin (R-001) |

## 5. Job Status Table

```sql
CREATE TABLE job_executions (
    id VARCHAR(26) PRIMARY KEY,
    job_id VARCHAR(100) NOT NULL,
    status VARCHAR(20) NOT NULL, -- running, completed, failed
    started_at TIMESTAMPTZ NOT NULL,
    completed_at TIMESTAMPTZ,
    duration_ms INTEGER,
    result JSONB,
    error_message TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_job_exec_job_status ON job_executions (job_id, status, started_at DESC);
```
