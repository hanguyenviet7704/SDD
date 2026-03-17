# User Module — Frontend

> Module: `user`  
> Version: v2.1 — Aligned with design.md and API-01-01 format

---

> **Visual Design**: [`design.md`](./design.md) | **API Contract**: [`03-api.md`](./03-api.md)

## 1. Pages

### 1.1 Profile — `/[locale]/account/profile`

| Item | Detail |
|---|---|
| Auth | Authenticated only |
| API | `API-04-01` GET, `API-04-02` PUT, `API-04-03` POST avatar |
| Layout | AccountSidebar + content area |

### 1.2 Addresses — `/[locale]/account/addresses`

| Item | Detail |
|---|---|
| Auth | Authenticated only |
| API | `API-04-06` GET, `API-04-07` POST, `API-04-08` PUT, `API-04-09` DELETE, `API-04-10` PATCH |

### 1.3 Wishlist — `/[locale]/account/wishlist`

| Item | Detail |
|---|---|
| Auth | Authenticated only |
| API | `API-04-11` GET, `API-04-13` DELETE |

### 1.4 Delete Account — `/[locale]/account/delete`

| Item | Detail |
|---|---|
| Auth | Authenticated only |
| API | `API-04-05` DELETE |

---

## 2. Button / Interaction → API → Event Mapping

### 2.1 Profile Page

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **Page load** | Auto | `GET API-04-01 /users/me` | `200` → user | — | Populate ProfileForm fields |
| **"Save" button** | Click | `PUT API-04-02 /users/me` `{ full_name, phone, ... }` | `200` → updated | `user.profile.updated` | Toast: "Profile updated" |
| **Avatar click / "Change" button** | Click | — (file picker) | — | — | Open file dialog (JPG/PNG, max 5MB) |
| **Avatar file selected** | Auto | — (preview) | — | — | Show crop dialog with preview |
| **Avatar crop "Save" button** | Click | `POST API-04-03 /users/me/avatar` multipart | `200` → `{ avatar_url }` | `user.avatar.uploaded` | Update avatar in nav + profile |
| **"Change Email" button** | Click | — | — | — | Open ChangeEmailModal |
| **ChangeEmailModal: "Send OTP"** | Click | `POST API-01-04 /auth/resend-otp` `{ email: newEmail }` | `200` | — | Show OTP input in modal |
| **ChangeEmailModal: "Verify"** | Click | `POST API-04-04 /users/me/change-email` `{ new_email, otp }` | `200` | `user.email.changed` | Close modal → toast "Email changed" → refresh |
| **Locale dropdown** | Select | `PUT API-04-02` `{ locale }` | `200` | — | Update locale → reload page in new locale |

### 2.2 Addresses Page

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **Page load** | Auto | `GET API-04-06 /users/me/addresses` | `200` → addresses | — | Render address cards, default first |
| **"+ Add Address" button** | Click | — | — | — | Open AddressForm modal (empty) |
| **AddressForm "Save" button** | Click | `POST API-04-07 /users/me/addresses` | `201` → new address | — | Close modal → add card to list → toast |
| **"✏ Edit" button** (on card) | Click | — | — | — | Open AddressForm modal (pre-filled) |
| **EditForm "Save" button** | Click | `PUT API-04-08 /users/me/addresses/:id` | `200` → updated | — | Close modal → update card → toast |
| **"🗑 Delete" button** (on card) | Click | — | — | — | Open confirm dialog |
| **Delete confirm "Yes"** | Click | `DELETE API-04-09 /users/me/addresses/:id` | `204` | — | Remove card with fade animation → toast |
| **"Set as Default" link** | Click | `PATCH API-04-10 /users/me/addresses/:id/default` | `200` | — | Move "Default" badge to this card |

### 2.3 Wishlist Page

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **Page load** | Auto | `GET API-04-11 /users/me/wishlist` | `200` → items | — | Render product grid |
| **"✕ Remove" button** (on card) | Click | `DELETE API-04-13 /users/me/wishlist/:productId` | `204` | — | Card fade-out animation |
| **"Add to Cart" button** (on card) | Click | `POST API-03-02 /cart/items` `{ product_id, quantity: 1 }` | `200` | `cart.item.added` | Button → ✓ checkmark flash, cart badge +1 |
| **"Add to Cart"** (OOS card) | — | — (disabled) | — | — | Button disabled, "Out of Stock" badge |
| **Product image/name** | Click | — (navigate) | — | — | Navigate to product detail |
| **"Browse Products" CTA** (empty) | Click | — (navigate) | — | — | Navigate to `/categories` |

### 2.4 Delete Account Page

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **"DELETE" input** | Type | — (validation) | — | — | Enable password field when text = "DELETE" |
| **Password input** | Type | — | — | — | Enable "Delete Account" button |
| **"Delete Account" button** | Click | `DELETE API-04-05 /users/me` `{ password, confirmation: "DELETE" }` | `204` | `user.deleted` | Clear auth → redirect to homepage → toast "Account deleted" |

---

## 3. Components

| Component | Description | API IDs |
|---|---|---|
| `AccountSidebar` | Nav menu: Profile, Addresses, Wishlist, Orders, Delete | — |
| `ProfileForm` | Editable fields: name, phone, DOB, locale | API-04-01, 02 |
| `AvatarUpload` | Click-to-upload + crop modal | API-04-03 |
| `ChangeEmailModal` | New email input → OTP step → verify | API-04-04 |
| `AddressCard` | Address display with edit/delete/set-default actions | API-04-06 |
| `AddressForm` | Add/edit address modal with all fields | API-04-07, 08 |
| `WishlistItem` | Product card with remove + add-to-cart buttons | API-04-11, 13, API-03-02 |
| `DeleteAccountDialog` | 2-step confirmation: type "DELETE" + enter password | API-04-05 |

---

## 4. State Management

### React Query Keys

| Key | Endpoint | API ID | Stale Time |
|---|---|---|---|
| `['user', 'profile']` | `GET /users/me` | API-04-01 | 5 min |
| `['user', 'addresses']` | `GET /users/me/addresses` | API-04-06 | 5 min |
| `['user', 'wishlist']` | `GET /users/me/wishlist` | API-04-11 | 2 min |

### Mutations

| Mutation | API | Invalidates |
|---|---|---|
| `updateProfile` | `PUT API-04-02` | `['user', 'profile']` |
| `uploadAvatar` | `POST API-04-03` | `['user', 'profile']` |
| `changeEmail` | `POST API-04-04` | `['user', 'profile']` |
| `createAddress` | `POST API-04-07` | `['user', 'addresses']` |
| `updateAddress` | `PUT API-04-08` | `['user', 'addresses']` |
| `deleteAddress` | `DELETE API-04-09` | `['user', 'addresses']` |
| `setDefaultAddress` | `PATCH API-04-10` | `['user', 'addresses']` |
| `removeFromWishlist` | `DELETE API-04-13` | `['user', 'wishlist']` |

---

## 5. Error Handling

| API Error Code | HTTP | Trigger (Button) | Frontend Action |
|---|---|---|---|
| `VAL_FILE_TOO_LARGE` | 400 | Avatar upload | Toast: "File must be under 5MB" |
| `VAL_FILE_TYPE` | 400 | Avatar upload | Toast: "Only JPG/PNG allowed" |
| `AUTH_OTP_INVALID` | 400 | Change Email verify | Inline error in OTP field |
| `AUTH_EMAIL_TAKEN` | 409 | Change Email verify | Inline: "Email already registered" |
| `ADDRESS_LIMIT` | 422 | Add Address save | Toast: "Maximum 10 addresses" |
| `WISHLIST_LIMIT` | 422 | Add to Wishlist | Toast: "Maximum 50 wishlist items" |
| `WISHLIST_DUPLICATE` | 409 | Add to Wishlist | Toast: "Already in wishlist" |
| `AUTH_INVALID_CREDENTIALS` | 401 | Delete Account confirm | Inline: "Incorrect password" |
| Network error | — | Any action | Toast: "Connection error" |

---

## 6. Loading & Empty States

| Page | Loading | Empty |
|---|---|---|
| Profile | Skeleton form fields | — |
| Addresses | Skeleton cards (3) | "No addresses yet" + "Add" button |
| Wishlist | Skeleton grid (8 cards) | "Wishlist empty" + "Browse Products" CTA |
