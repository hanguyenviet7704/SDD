# Cart Module — Frontend

> Module: `cart`  
> Version: v2.1 — Aligned with design.md and API-01-01 format

---

> **Visual Design**: Wireframes, layouts in [`design.md`](./design.md)  
> **API Contract**: DTOs, responses, errors in [`03-api.md`](./03-api.md)

## 1. Pages

### 1.1 Cart Page — `/[locale]/cart`

| Item | Detail |
|---|---|
| Route | `/ja/cart`, `/en/cart` |
| Auth | Guest & Authenticated (guest uses localStorage) |
| API | `API-03-01` GET `/cart` |
| Layout | 2-column desktop (items + summary), 1-column mobile |

**API Calls:**

```typescript
// Authenticated
const cart = await api.get('/cart');

// Guest: read from localStorage
const guestCart = JSON.parse(localStorage.getItem('nihonmart_cart') || '[]');

// On login: merge guest → server
await api.post('/cart/merge', { items: guestItems });
localStorage.removeItem('nihonmart_cart');
```

**UI States → API Mapping:**

| State | API Response | Frontend Action |
|---|---|---|
| Loading | — | Skeleton (3 item rows + summary card) |
| Loaded | `200` → cart | Render CartItemRow list + CartSummary |
| Empty cart | `200` → `items: []` | EmptyCart illustration + "Browse Products" CTA |
| Stock warning | `items[].max_stock < quantity` | Warning: "Only X available", auto-adjust button |
| OOS item | `items[].in_stock = false` | Red badge, row grayed out, "Remove" prompt |

---

## 2. Button / Interaction → API → Event Mapping

### 2.1 Cart Page

| UI Element | Interaction | API Call | Success | Backend Event | Frontend Side-Effect |
|---|---|---|---|---|---|
| **Qty "+" button** | Click | `PUT API-03-03 /cart/items/:id` `{ quantity: current+1 }` | `200` → updated cart | — | Optimistic increment → confirm, recalculate totals |
| **Qty "-" button** | Click | `PUT API-03-03` `{ quantity: current-1 }` | `200` | — | Decrement (if qty=1, show confirm remove) |
| **Qty "-" at qty=1** | Click | — | — | — | Show confirm dialog: "Remove this item?" |
| **Qty input field** | Type + blur | `PUT API-03-03` `{ quantity: newValue }` | `200` | — | Validate 1-10, clamp to stock |
| **"🗑 Remove" button** | Click | `DELETE API-03-04 /cart/items/:id` | `200` → updated cart | `cart.item.removed` | Slide-out animation, recalculate totals |
| **"Clear Cart" link** | Click | `DELETE API-03-05 /cart` | `204` | `cart.cleared` | Confirm dialog → EmptyCart state |
| **Coupon "Apply" button** | Click | `POST API-03-06 /cart/coupon` `{ code }` | `200` → cart with discount | `cart.coupon.applied` | Green ✓ icon, discount line in summary |
| **Coupon "✕" remove** | Click | `DELETE API-03-07 /cart/coupon` | `200` → cart without discount | — | Remove discount line, recalculate |
| **"Proceed to Checkout" button** | Click | — (navigate) | — | — | Navigate to `/checkout` (auth required) |
| **"Proceed to Checkout"** (guest) | Click | — | — | — | Redirect to `/login?returnUrl=/checkout` |
| **"Browse Products" CTA** (empty) | Click | — (navigate) | — | — | Navigate to `/categories` |
| **Product name/image** (in row) | Click | — (navigate) | — | — | Navigate to product detail page |
| **"Only X left" adjust button** | Click | `PUT API-03-03` `{ quantity: max_stock }` | `200` | — | Auto-adjust qty to available stock |

### 2.2 Mini Cart (Header Dropdown)

| UI Element | Interaction | API Call | Frontend Side-Effect |
|---|---|---|---|
| **Cart icon** (header) | Click / Hover | — (toggle dropdown) | Show/hide MiniCart dropdown |
| **Cart badge** (count) | — | — | Shows `itemCount` from store |
| **"View Cart" button** | Click | — | Navigate to `/cart` |
| **"Checkout" button** | Click | — | Navigate to `/checkout` |
| **Item "✕" remove** (mini) | Click | `DELETE API-03-04` | Remove + update dropdown |

---

## 3. Components

| Component | Description | API IDs |
|---|---|---|
| `CartPage` | Full cart with item list + summary | API-03-01 |
| `CartItemRow` | Item row: image, name, qty selector, price, remove | API-03-03, 04 |
| `QuantitySelector` | Inline -/+ buttons with stock limit + input | API-03-03 |
| `CouponInput` | Input + "Apply" button + inline error + applied badge | API-03-06, 07 |
| `CartSummary` | Subtotal, discount, shipping estimate, total, checkout CTA | API-03-01 |
| `MiniCart` | Header dropdown with recent items + total + actions | API-03-01 |
| `EmptyCart` | Shopping bag illustration + "Browse Products" CTA | — |

---

## 4. State Management

### Zustand Store: `useCartStore`

```typescript
interface CartState {
  items: CartItem[];
  coupon: AppliedCoupon | null;
  subtotal: number;
  discount: number;
  total: number;
  itemCount: number;
  isLoading: boolean;

  // API-mapped actions
  fetchCart: () => Promise<void>;               // API-03-01
  addItem: (productId: string, qty: number) => Promise<void>;  // API-03-02
  updateQuantity: (itemId: string, qty: number) => Promise<void>; // API-03-03
  removeItem: (itemId: string) => Promise<void>;  // API-03-04
  clearCart: () => Promise<void>;                // API-03-05
  applyCoupon: (code: string) => Promise<void>;   // API-03-06
  removeCoupon: () => Promise<void>;             // API-03-07
  mergeGuestCart: () => Promise<void>;           // API-03-08
}
```

### Guest vs Authenticated

| Behavior | Guest | Authenticated |
|---|---|---|
| Storage | `localStorage ('nihonmart_cart')` | Server DB via API |
| TTL | 30 days (browser) | Persistent |
| Multi-device | No | Yes (synced) |
| On login | `POST API-03-08` merge → clear localStorage | — |
| Coupon | Client-side format validation only | Full server validation |
| Stock check | On page load (fetch product API) | Real-time from server |

---

## 5. Error Handling

| API Error Code | HTTP | Trigger (UI Element) | Frontend Action |
|---|---|---|---|
| `PRODUCT_NOT_FOUND` | 404 | Add to Cart button | Toast: "Product no longer available" |
| `CART_ITEM_OUT_OF_STOCK` | 422 | Add / Update qty | Warning: "Only X available" + auto-adjust option |
| `COUPON_INVALID` | 400 | Apply coupon button | Inline error: "Invalid coupon code" |
| `COUPON_EXPIRED` | 400 | Apply coupon button | Inline error: "Coupon has expired" |
| `COUPON_MAX_USES` | 400 | Apply coupon button | Inline error: "Coupon usage limit reached" |
| `COUPON_ALREADY_USED` | 400 | Apply coupon button | Inline error: "You have already used this coupon" |
| `COUPON_MIN_ORDER` | 400 | Apply coupon button | Inline error: "Minimum order ¥X required" |
| Network error | — | Any action | Toast: "Connection error. Please retry." |

---

## 6. Loading & Empty States

| View | Loading | Empty |
|---|---|---|
| Cart page | Skeleton: 3 item rows + summary | EmptyCart illustration + CTA |
| Mini cart | Spinner in dropdown | "Cart is empty" text |
