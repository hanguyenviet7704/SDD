# NihonMart — Permission Model

> Document: SDD-NM-2025-SHARED-06  
> Version: v1.0  
> Source: BRD-NM-2025-001 — Section 6.8

---

## 1. Roles

| Role | Code | Description |
|---|---|---|
| Customer | `customer` | Registered customer, can purchase |
| Staff | `staff` | Employee — handles orders only |
| Manager | `manager` | Manager — view reports + manage orders |
| Super Admin | `super_admin` | Full system access |

## 2. Permission Matrix

### User & Auth

| Action | Guest | Customer | Staff | Manager | Super Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| Register / Login | ✅ | ✅ | ✅ | ✅ | ✅ |
| View / Edit profile | ❌ | ✅ (own) | ✅ (own) | ✅ (own) | ✅ (all) |
| Manage address book | ❌ | ✅ (own) | ❌ | ❌ | ✅ (all) |
| View order history | ❌ | ✅ (own) | ❌ | ❌ | ✅ (all) |
| Manage wishlist | ❌ | ✅ (own) | ❌ | ❌ | ❌ |
| Delete account | ❌ | ✅ (own) | ❌ | ❌ | ✅ (all) |

### Catalog & Product

| Action | Guest | Customer | Staff | Manager | Super Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| View categories / products | ✅ | ✅ | ✅ | ✅ | ✅ |
| Search products | ✅ | ✅ | ✅ | ✅ | ✅ |
| Create / Edit product | ❌ | ❌ | ❌ | ✅ | ✅ |
| Delete product | ❌ | ❌ | ❌ | ❌ | ✅ |
| Bulk import products | ❌ | ❌ | ❌ | ✅ | ✅ |
| Manage categories | ❌ | ❌ | ❌ | ✅ | ✅ |
| Manage brands | ❌ | ❌ | ❌ | ✅ | ✅ |

### Cart & Checkout

| Action | Guest | Customer | Staff | Manager | Super Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| View / Edit cart | ✅ (local) | ✅ (server) | ❌ | ❌ | ❌ |
| Checkout / Place order | ❌ | ✅ | ❌ | ❌ | ❌ |
| Apply coupon code | ❌ | ✅ | ❌ | ❌ | ❌ |

### Order Management

| Action | Guest | Customer | Staff | Manager | Super Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| View orders (own) | ❌ | ✅ | ❌ | ❌ | ❌ |
| Cancel order (own) | ❌ | ✅ | ❌ | ❌ | ❌ |
| Request return (own) | ❌ | ✅ | ❌ | ❌ | ❌ |
| View all orders | ❌ | ❌ | ✅ | ✅ | ✅ |
| Update order status | ❌ | ❌ | ✅ | ✅ | ✅ |
| Enter tracking number | ❌ | ❌ | ✅ | ✅ | ✅ |
| Approve returns | ❌ | ❌ | ❌ | ✅ | ✅ |
| Print shipping label | ❌ | ❌ | ✅ | ✅ | ✅ |
| Export orders CSV/Excel | ❌ | ❌ | ❌ | ✅ | ✅ |

### Payment & Refund

| Action | Guest | Customer | Staff | Manager | Super Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| Make payment | ❌ | ✅ | ❌ | ❌ | ❌ |
| View payment history | ❌ | ✅ (own) | ❌ | ✅ (all) | ✅ (all) |
| Confirm bank transfer | ❌ | ❌ | ✅ | ✅ | ✅ |
| Process refund | ❌ | ❌ | ❌ | ✅ | ✅ |

### Review

| Action | Guest | Customer | Staff | Manager | Super Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| View reviews | ✅ | ✅ | ✅ | ✅ | ✅ |
| Write review | ❌ | ✅ (purchased) | ❌ | ❌ | ❌ |
| Reply to review | ❌ | ❌ | ❌ | ✅ | ✅ |
| Moderate reviews | ❌ | ❌ | ❌ | ✅ | ✅ |
| Delete review | ❌ | ❌ | ❌ | ❌ | ✅ |

### Promotion & Coupon

| Action | Guest | Customer | Staff | Manager | Super Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| Create / Edit coupon | ❌ | ❌ | ❌ | ✅ | ✅ |
| Delete coupon | ❌ | ❌ | ❌ | ❌ | ✅ |
| View coupon reports | ❌ | ❌ | ❌ | ✅ | ✅ |

### CMS & Content

| Action | Guest | Customer | Staff | Manager | Super Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| View static pages | ✅ | ✅ | ✅ | ✅ | ✅ |
| Manage banners | ❌ | ❌ | ❌ | ✅ | ✅ |
| Manage static pages | ❌ | ❌ | ❌ | ✅ | ✅ |

### Admin & Reports

| Action | Guest | Customer | Staff | Manager | Super Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| View dashboard | ❌ | ❌ | ❌ | ✅ | ✅ |
| View revenue reports | ❌ | ❌ | ❌ | ✅ | ✅ |
| Export PDF/CSV | ❌ | ❌ | ❌ | ✅ | ✅ |
| Manage users | ❌ | ❌ | ❌ | ❌ | ✅ |
| Manage permissions | ❌ | ❌ | ❌ | ❌ | ✅ |
| System configuration | ❌ | ❌ | ❌ | ❌ | ✅ |

## 3. Authorization Rules

- Authorization checks performed at **middleware layer** (Role Guard)
- Uses **RBAC** (Role-Based Access Control)
- **Own resource**: Users can only access resources belonging to them (`userId` match)
- If unauthorized → return `403 Forbidden` with error code `AUTH_FORBIDDEN`
- All permission changes must be recorded in **audit log**
