# Admin Module — Test Cases
> Module: `admin` | Version: v1.0
---
| TC-ID | Scenario | Expected |
|---|---|---|
| ADM-TC-001 | Dashboard loads KPIs for 7-day period | Revenue, orders, users, avg order shown |
| ADM-TC-002 | Revenue chart renders for 30 days | Line chart with correct data |
| ADM-TC-003 | Super Admin changes user role | Role updated, audit log created |
| ADM-TC-004 | Manager tries to access Settings | 403, forbidden |
| ADM-TC-005 | Staff tries to delete product | 403, forbidden |
| ADM-TC-006 | Super Admin suspends user | User status=suspended, tokens revoked |
| ADM-TC-007 | Update system settings | Settings saved, audit logged |
| ADM-TC-008 | Customer tries /admin routes | Redirect to 403 page |
| ADM-TC-009 | Audit log records all admin actions | Log entries with who, what, when |
| ADM-TC-010 | Admin searches for "tanaka@" in users | Results filtered by email |
