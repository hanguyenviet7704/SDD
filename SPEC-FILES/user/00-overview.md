# User Module — Overview

> Module: `user`  
> Version: v1.0  
> Source: BRD-NM-2025-001 — UC-U04, UC-U05, UC-U06, UC-U07

---

## 1. Module Description

The **User** module manages personal profiles, address books, wishlists, and order history for registered users.

## 2. Scope

### ✅ In-Scope
- Update personal profile (name, phone, date of birth, avatar)
- Change email (requires OTP verification)
- Manage address book (CRUD, max 10 addresses)
- Wishlist (max 50 products)
- View order history
- Delete account (soft delete)

### ❌ Out-of-Scope
- Advanced CRM, email marketing automation
- Social profile integration (LINE, Facebook)

## 3. Related Modules

| Module | Relationship |
|---|---|
| `auth` | Creates user on registration, authentication |
| `order` | Order history |
| `catalog` | Wishlist → Product reference |
| `checkout` | Address book → selected at checkout |

## 4. Business Rules

| # | Rule | Source |
|---|---|---|
| BR-U01 | Avatar: max 5MB, JPG/PNG, auto crop 1:1 | UC-U04 |
| BR-U02 | Email change requires OTP verification on new email | UC-U04 |
| BR-U03 | Max 10 addresses per account | UC-U05 |
| BR-U04 | Wishlist max 50 products, requires login | UC-U07 |
| BR-U05 | Order history retained for minimum 3 years | UC-U06 |
| BR-U06 | Account deletion → soft delete, order history retained | BRD 8.1 |
| BR-U07 | Paginate 10 orders/page for history | UC-U06 |
