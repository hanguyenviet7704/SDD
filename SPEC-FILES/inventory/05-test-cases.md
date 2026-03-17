# Inventory Module — Test Cases
> Module: `inventory` | Version: v1.0
---
| TC-ID | Scenario | Expected |
|---|---|---|
| INV-TC-001 | SAP sync updates stock correctly | DB + Redis updated |
| INV-TC-002 | Stock ≤ 10 → display "Only X left" | Warning shown |
| INV-TC-003 | Stock = 0 → display "Out of Stock" | Badge shown, cart disabled |
| INV-TC-004 | Hold 5 units for 10 min during payment | Stock decreased in display |
| INV-TC-005 | Payment timeout → hold released | Stock restored |
| INV-TC-006 | SAP API down → fallback to cache | Last known stock displayed |
| INV-TC-007 | Admin force sync | Stocks updated immediately |
| INV-TC-008 | Manual stock adjustment | inventory_log created |
