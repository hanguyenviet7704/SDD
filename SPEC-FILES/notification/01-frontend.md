# Notification Module — Frontend

> Module: `notification`  
> Version: v1.0

---

## 1. Pages & Components

### 1.1 Toast Notification Component (Global)

| Item | Detail |
|---|---|
| Component | `<ToastNotification />` |
| Location | Top-right corner, fixed position |
| Types | success (green), error (red), warning (yellow), info (blue) |
| Duration | 5 seconds auto-dismiss, or click to dismiss |
| Animation | Slide in from right + fade, dismiss: fade out + slide up |

**Trigger Events:**

| Event | Toast Message | Type |
|---|---|---|
| `cart.item.added` | "Added to cart" | success |
| `coupon.applied` | "Coupon applied: -¥{amount}" | success |
| `coupon.invalid` | "Invalid coupon code" | error |
| `order.placed` | "Order placed successfully!" | success |
| `order.cancelled` | "Order has been cancelled" | info |
| `wishlist.added` | "Added to wishlist" | success |
| `wishlist.removed` | "Removed from wishlist" | info |
| `review.submitted` | "Review submitted for moderation" | success |
| `error.network` | "Connection error. Please try again." | error |
| `error.server` | "Something went wrong. Please try again later." | error |

### 1.2 Admin Notification Bell (Admin Layout)

| Item | Detail |
|---|---|
| Component | `<AdminNotificationBell />` |
| Location | Admin header, right side |
| Badge | Unread count (red circle) |
| Dropdown | List of recent notifications, max 10 |
| Click | Navigate to relevant admin page |

**Admin Notification Types:**

| Type | Message | Link |
|---|---|---|
| `new_order` | "New order #{orderId} — ¥{total}" | → Order detail |
| `return_request` | "Return request for #{orderId}" | → Return review |
| `low_stock` | "{productName} — only {qty} left" | → Inventory |
| `payment_confirmed` | "Bank transfer confirmed — #{orderId}" | → Order detail |
| `review_flagged` | "Review flagged for moderation" | → Review queue |

### 1.3 Notification Preferences Page (User)

| Item | Detail |
|---|---|
| Page | `/account/notifications` |
| Auth | Required |

**User Preferences:**

| Preference | Default | Description |
|---|---|---|
| `order_updates` | ✓ On | Order status change emails |
| `shipping_updates` | ✓ On | Shipping & delivery emails |
| `promotional` | ✗ Off | NOT in scope (BRD Out-of-Scope) |

> Note: Transactional emails (OTP, password reset, order confirmation, refund) are ALWAYS sent and cannot be disabled.

---

## 2. Email Preview (Admin)

| Item | Detail |
|---|---|
| Page | `/admin/notifications/templates` |
| Auth | super_admin |

Admin can preview email templates with sample data for each locale (JP/EN/VI).

---

## 3. i18n Keys

| Key | ja | en |
|---|---|---|
| `notification.orderPlaced` | ご注文が完了しました | Order placed successfully |
| `notification.orderCancelled` | ご注文がキャンセルされました | Order has been cancelled |
| `notification.addedToCart` | カートに追加しました | Added to cart |
| `notification.couponApplied` | クーポンが適用されました | Coupon applied |
| `notification.reviewSubmitted` | レビューが送信されました | Review submitted for moderation |
