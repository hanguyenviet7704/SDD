# Order Module — Overview
> Module: `order` | Version: v1.0 | Source: BRD UC-ORD01 → UC-ORD05
---
## 1. Description
Manages order lifecycle: listing, status tracking, cancellation, returns/refunds, and admin order management.

## 2. Order Status Lifecycle
```
pending_payment → payment_confirmed → processing → shipped → delivered → completed
Cancel branch: (pending_payment | payment_confirmed | processing) → cancelled
Return branch: (delivered | completed) → return_requested → return_approved → refunded
```

## 3. Business Rules
| # | Rule | Source |
|---|---|---|
| BR-O01 | Cancel within 30 min of placing (pending or confirmed status only) | UC-ORD03 |
| BR-O02 | Return within 14 days of delivery | UC-ORD04 |
| BR-O03 | Return for defect: seller pays shipping. Change of mind: buyer pays. | UC-ORD04 |
| BR-O04 | Every status change logged (who, when, reason) | UC-ORD05 |
| BR-O05 | Auto email on every status change | UC-ORD05 |
| BR-O06 | Order data retained minimum 3 years | UC-U06 |
| BR-O07 | Snapshot prices & address at order time (immutable) | BRD 8.1 |
