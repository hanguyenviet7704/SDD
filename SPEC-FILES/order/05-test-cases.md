# Order Module — Test Cases
> Module: `order` | Version: v1.0
---
| TC-ID | Scenario | Expected |
|---|---|---|
| ORD-TC-001 | View order list with status filter | Filtered correctly, 10/page |
| ORD-TC-002 | View order detail | All info: items, address, payment, timeline |
| ORD-TC-003 | Cancel order within 30 min (confirmed status) | Cancelled, stock restored, refund triggered |
| ORD-TC-004 | Cancel order after 30 min | 422, ORDER_CANCEL_TIMEOUT |
| ORD-TC-005 | Cancel shipped order | 422, ORDER_CANCEL_NOT_ALLOWED |
| ORD-TC-006 | Request return (delivered, within 14 days, with photos) | Return request created |
| ORD-TC-007 | Request return after 14 days | 422, ORDER_RETURN_EXPIRED |
| ORD-TC-008 | Admin approve return → refund triggered | Refund processed, email sent |
| ORD-TC-009 | Admin update status → email sent | Status log created, customer emailed |
| ORD-TC-010 | Download invoice PDF | Valid PDF with correct order data |
| ORD-TC-011 | Auto-cancel unpaid bank transfer after 72h | Order cancelled, stock restored |

### UAT
| TC-ID | E2E | Expected |
|---|---|---|
| ORD-UAT-001 | Place order → track status → receive delivery → write review | Full lifecycle |
| ORD-UAT-002 | Place order → cancel within 30 min → refund received | Cancel + refund flow |
| ORD-UAT-003 | Receive order → request return (defective) → admin approves → refund | Return flow |
