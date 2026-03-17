# Admin Module — Frontend

> Module: `admin`  
> Version: v2.1 — Aligned with design.md and API-01-01 format

---

> **Visual Design**: [`design.md`](./design.md) | **API Contract**: [`03-api.md`](./03-api.md)

## 1. Pages

### 1.1 Dashboard — `/admin/dashboard`

| Item | Detail |
|---|---|
| Auth | Admin/Manager |
| API | `API-10-01` KPIs, `API-10-02` Revenue chart, `API-10-03` Top products |
| Layout | Dark sidebar + KPI cards (4) + charts + alerts |

### 1.2 User Management — `/admin/users`

| Item | Detail |
|---|---|
| Auth | Super Admin only |
| API | `API-10-04` List, `API-10-05` Role, `API-10-06` Suspend, `API-10-07` Reactivate |

### 1.3 Settings — `/admin/settings`

| Item | Detail |
|---|---|
| Auth | Super Admin only |
| API | `API-10-08` GET, `API-10-09` PUT |

---

## 2. Button / Interaction → API → Event Mapping

### 2.1 Dashboard

| UI Element | Interaction | API Call | Success | Frontend Side-Effect |
|---|---|---|---|---|
| **Page load** | Auto | `GET API-10-01`, `GET API-10-02`, `GET API-10-03` (parallel) | `200` × 3 | Render KPI cards + chart + top products |
| **Period tab** (1d/7d/30d/90d) | Click | Re-fetch `API-10-01`, `API-10-02`, `API-10-03` with `period=X` | `200` × 3 | Update all dashboard sections |
| **KPI card** | Hover | — | — | Show sparkline tooltip |
| **Revenue chart** | Hover data point | — | — | Tooltip: date + revenue + orders |
| **Chart granularity** (day/week/month) | Select | `GET API-10-02` with `granularity=X` | `200` | Update chart |
| **Alert card: "Low Stock"** | Click | — (navigate) | — | Navigate to `/admin/inventory?filter=low_stock` |
| **Alert card: "Pending Returns"** | Click | — (navigate) | — | Navigate to `/admin/orders?filter=return_requested` |
| **"Export Report" button** | Click | `GET API-06-09 /admin/orders/export` | CSV/XLSX blob | Download file |

### 2.2 User Management

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **Page load** | Auto | `GET API-10-04 /admin/users` | `200` → users | — | Render DataTable |
| **Search input** | Type (debounce 300ms) | `GET API-10-04` with `search=X` | `200` → filtered | — | Re-render table |
| **Role filter dropdown** | Select | `GET API-10-04` with `role=X` | `200` → filtered | — | Re-render table |
| **Status filter dropdown** | Select | `GET API-10-04` with `status=X` | `200` → filtered | — | Re-render table |
| **User row** | Click | — | — | — | Open UserDetailDrawer |
| **Role dropdown** (in drawer) | Select new role | — | — | — | Open confirm dialog: "Change role to Manager?" |
| **Role change confirm** | Click | `PUT API-10-05 /admin/users/:id/role` `{ role }` | `200` | `user.role.changed` | Close dialog → toast "Role updated" → refresh row |
| **"Suspend" button** (red) | Click | — | — | — | Open reason dialog |
| **Suspend reason "Confirm"** | Click | `PUT API-10-06 /admin/users/:id/suspend` `{ reason }` | `200` | `user.suspended` | Close dialog → toast "User suspended" → row status badge → red |
| **"Reactivate" button** (green) | Click | — | — | — | Open confirm dialog |
| **Reactivate confirm** | Click | `PUT API-10-07 /admin/users/:id/reactivate` | `200` | `user.reactivated` | Close dialog → toast "User reactivated" → row status → green |
| **Pagination** | Click page | `GET API-10-04` with `page=N` | `200` | — | Re-render table |

### 2.3 Settings

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **Page load** | Auto | `GET API-10-08 /admin/settings` | `200` → config | — | Render tabbed settings form |
| **"Save Settings" button** | Click | `PUT API-10-09 /admin/settings` `{ partial update }` | `200` | `settings.updated` | Toast: "Settings saved" |
| **"Reset to Defaults" button** | Click | — | — | — | Confirm dialog → reset form values |

---

## 3. Components

| Component | Description | API IDs |
|---|---|---|
| `AdminLayout` | Dark sidebar + top bar + breadcrumb + content area | — |
| `AdminSidebar` | Nav: Dashboard, Products, Orders, Coupons, Users, CMS, Inventory, Settings | — |
| `KPICard` | Value + label + sparkline + comparison (↑12.5% green / ↓2.1% red) | API-10-01 |
| `RevenueChart` | Recharts line/bar, period + granularity selectors | API-10-02 |
| `TopProductsTable` | DataTable: rank, name, qty sold, revenue | API-10-03 |
| `AdminUserTable` | Searchable DataTable: email, name, role, status, orders, spend | API-10-04 |
| `UserDetailDrawer` | Slide-in: full profile, order history, role selector, suspend/reactivate | API-10-04–07 |
| `RoleSelector` | Dropdown: customer, staff, manager, super_admin (with confirm) | API-10-05 |
| `SettingsForm` | Tabbed form: General, Shipping, Notifications, Maintenance | API-10-08, 09 |
| `AlertBadge` | Red dot with count in sidebar nav items | API-10-01 |

---

## 4. State Management

### React Query Keys

| Key | API ID | Stale Time |
|---|---|---|
| `['admin', 'dashboard', period]` | API-10-01 | 1 min |
| `['admin', 'revenue', period, granularity]` | API-10-02 | 5 min |
| `['admin', 'top-products', period]` | API-10-03 | 5 min |
| `['admin', 'users', filters]` | API-10-04 | 30 sec |
| `['admin', 'settings']` | API-10-08 | 10 min |

### Mutations

| Mutation | API | Invalidates |
|---|---|---|
| `changeUserRole` | `PUT API-10-05` | `['admin', 'users', filters]` |
| `suspendUser` | `PUT API-10-06` | `['admin', 'users', filters]` |
| `reactivateUser` | `PUT API-10-07` | `['admin', 'users', filters]` |
| `updateSettings` | `PUT API-10-09` | `['admin', 'settings']` |

---

## 5. Error Handling

| API Error Code | HTTP | Trigger | Frontend Action |
|---|---|---|---|
| `FORBIDDEN` | 403 | Any admin action (non-admin) | Redirect to homepage |
| `NOT_FOUND` | 404 | User detail / settings | Toast: "Not found" |
| Network error | — | Any action | Toast: "Connection error" |
