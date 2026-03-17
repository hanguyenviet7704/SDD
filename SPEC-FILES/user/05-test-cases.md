# User Module — Test Cases

> Module: `user`  
> Version: v1.0

---

## 1. Profile

| TC-ID | Scenario | Expected |
|---|---|---|
| USR-TC-001 | View profile successfully | 200, full user info |
| USR-TC-002 | Update name and phone successfully | 200, updated user |
| USR-TC-003 | Upload JPG avatar ≤5MB | 200, new avatarUrl |
| USR-TC-010 | Upload avatar >5MB | 400, size error |
| USR-TC-011 | Upload GIF avatar (wrong format) | 400, format error |
| USR-TC-012 | Change email → correct OTP | 200, email updated |
| USR-TC-013 | Change email → duplicate email | 409, EMAIL_TAKEN |
| USR-TC-020 | Delete account → correct password | 204, soft deleted |
| USR-TC-021 | Delete account → wrong password | 401, denied |

## 2. Address

| TC-ID | Scenario | Expected |
|---|---|---|
| USR-TC-030 | Add address successfully | 201, address created |
| USR-TC-031 | Set default address | 200, isDefault updated |
| USR-TC-032 | Edit address | 200, updated |
| USR-TC-033 | Delete address | 204, deleted |
| USR-TC-040 | Add 11th address | 422, max limit |
| USR-TC-041 | Edit another user's address | 404, not found |

## 3. Wishlist

| TC-ID | Scenario | Expected |
|---|---|---|
| USR-TC-050 | Add product to wishlist | 201, added |
| USR-TC-051 | Remove product from wishlist | 204, removed |
| USR-TC-052 | View wishlist → shows current price & stock | 200, current price/stock |
| USR-TC-060 | Add duplicate product | 409, duplicate |
| USR-TC-061 | Add 51st product | 422, max limit |
| USR-TC-062 | Product deleted → wishlist auto-updates | Item removed from list |

## 4. UAT

| TC-ID | End-to-End Scenario | Expected Result |
|---|---|---|
| USR-UAT-001 | Update profile + upload avatar → verify display | Avatar shows correctly in header + profile |
| USR-UAT-002 | Add 3 addresses → set default → checkout | Default appears first at checkout |
| USR-UAT-003 | Add product to wishlist → product goes out of stock → check wishlist | "Out of stock" badge, add to cart disabled |
