# Shipping Module — Test Cases
> Module: `shipping` | Version: v1.0
---
| TC-ID | Scenario | Expected |
|---|---|---|
| SHP-TC-001 | Calculate domestic Japan shipping | Yamato selected, fee + delivery estimate |
| SHP-TC-002 | Calculate international shipping (VN) | Japan Post selected |
| SHP-TC-003 | Order > ¥5000 → free shipping | fee = 0 |
| SHP-TC-004 | Get tracking events | Timeline displayed correctly |
| SHP-TC-005 | Carrier webhook: delivered | Order status updated, email sent |
| SHP-TC-006 | Carrier API down | Fallback to flat-rate pricing |
