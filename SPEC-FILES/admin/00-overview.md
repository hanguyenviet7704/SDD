# Admin Module — Overview
> Module: `admin` | Version: v1.0
---
## Description
Admin dashboard and management portal for NihonMart operations: dashboard analytics, user management, product management, order management, review moderation, and system settings.

## Scope
### In-Scope
- Dashboard with KPIs (revenue, orders, users, popular products)
- User management (list, view, suspend, role change)
- Product management (CRUD, import/export) — delegates to `catalog`
- Order management (status updates, shipment) — delegates to `order`
- Review moderation — delegates to `catalog`
- Coupon management — delegates to `promotion`
- CMS management — delegates to `cms`
- Inventory monitoring — delegates to `inventory`
- System settings (shipping fees, free threshold, maintenance mode)

### Out-of-Scope
- Advanced analytics / BI dashboards (use GA4)
- Customer support ticketing

## Access Control
| Role | Admin Access |
|---|---|
| Customer | No access |
| Staff | Read-only dashboard, manage orders & reviews |
| Manager | Full CRUD on products, orders, coupons, CMS |
| Super Admin | All + user management + system settings |
