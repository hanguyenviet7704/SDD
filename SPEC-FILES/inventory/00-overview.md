# Inventory Module — Overview
> Module: `inventory` | Version: v1.0
---
## Description
Manages stock synchronization with SAP ERP, low-stock alerts, and real-time availability.

## Business Rules
| # | Rule |
|---|---|
| BR-I01 | SAP sync every 2 minutes via scheduled worker |
| BR-I02 | Fallback to Redis cache if SAP API unavailable |
| BR-I03 | Display "Only X left" when stock ≤ 10 |
| BR-I04 | Out-of-stock: hide from search results, show badge on product page |
| BR-I05 | Inventory hold: 10 min during payment (Redis TTL) |
| BR-I06 | Stock deduction: only after payment confirmed |
