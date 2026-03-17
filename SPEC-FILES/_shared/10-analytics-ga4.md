# NihonMart — Google Analytics 4 (GA4)

> Document: SDD-NM-2025-SHARED-10  
> Version: v1.0  
> Source: BRD-NM-2025-001 — §10.1

---

## 1. Overview

Google Analytics 4 with Enhanced Ecommerce tracking via Google Tag Manager (GTM). Tracks user behavior, product interactions, and purchase funnel.

## 2. Setup

| Item | Value |
|---|---|
| GA4 Property | `G-XXXXXXXXXX` (ENV: `GA4_MEASUREMENT_ID`) |
| GTM Container | `GTM-YYYYYYYY` |
| Data Stream | Web |
| Domain | nihonmart.jp |
| PII Policy | **NEVER** send PII to GA4 (no email, name, phone, address) |

## 3. Enhanced Ecommerce Events

### 3.1 Product Discovery

| Event | Trigger | Parameters |
|---|---|---|
| `view_item_list` | Category/search page loads | `item_list_name`, `items[]` |
| `select_item` | Click product from list | `item_list_name`, `items[0]` |
| `view_item` | Product detail page loads | `items[0]` with full detail |
| `view_promotion` | Banner visible in viewport | `promotion_id`, `promotion_name` |
| `select_promotion` | Click banner | `promotion_id`, `promotion_name` |

### 3.2 Shopping Funnel

| Event | Trigger | Parameters |
|---|---|---|
| `add_to_cart` | Add item to cart | `currency`, `value`, `items[]` |
| `remove_from_cart` | Remove item from cart | `currency`, `value`, `items[]` |
| `view_cart` | Cart page loads | `currency`, `value`, `items[]` |
| `begin_checkout` | Enter checkout flow | `currency`, `value`, `items[]`, `coupon` |
| `add_shipping_info` | Select shipping method | `currency`, `value`, `shipping_tier` |
| `add_payment_info` | Select payment method | `currency`, `value`, `payment_type` |
| `purchase` | Order confirmed (after payment success) | `transaction_id`, `value`, `tax`, `shipping`, `currency`, `coupon`, `items[]` |

### 3.3 Post-Purchase

| Event | Trigger | Parameters |
|---|---|---|
| `refund` | Refund processed | `transaction_id`, `value`, `items[]` |

### 3.4 User Events

| Event | Trigger | Parameters |
|---|---|---|
| `login` | User logs in | `method` (email/google) |
| `sign_up` | User registers | `method` (email/google) |
| `search` | Search submitted | `search_term` |

## 4. Item Object Schema

```json
{
  "item_id": "prod_001",
  "item_name": "Pocky Chocolate 6-Pack",
  "item_brand": "Glico",
  "item_category": "Snacks",
  "item_category2": "Chocolate",
  "item_variant": "6-pack",
  "price": 1280,
  "currency": "JPY",
  "quantity": 2,
  "index": 0,
  "item_list_name": "Search Results"
}
```

> **PII Note:** `item_id` is product ID, NOT user ID. No user-identifiable data in GA4 events.

## 5. DataLayer Push Implementation

```javascript
// Example: Add to Cart
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  event: 'add_to_cart',
  ecommerce: {
    currency: 'JPY',
    value: 2560,
    items: [{
      item_id: 'prod_001',
      item_name: 'Pocky Chocolate 6-Pack',
      item_brand: 'Glico',
      item_category: 'Snacks',
      price: 1280,
      quantity: 2
    }]
  }
});

// Example: Purchase
window.dataLayer.push({
  event: 'purchase',
  ecommerce: {
    transaction_id: 'ord_001',
    value: 3586,
    tax: 0,
    shipping: 500,
    currency: 'JPY',
    coupon: 'WELCOME10',
    items: [/* ... */]
  }
});
```

## 6. Custom Dimensions

| Dimension | Scope | Value | Purpose |
|---|---|---|---|
| `user_locale` | User | ja / en / vi | Language preference |
| `user_currency` | User | JPY / USD / VND | Currency preference |
| `product_origin` | Item | "Japan" | Product origin country |

## 7. Conversion Goals

| Goal | Event | Condition |
|---|---|---|
| Purchase | `purchase` | Any purchase |
| Registration | `sign_up` | New account created |
| Add to Cart | `add_to_cart` | Product added |
| Search | `search` | Any search |

## 8. GTM Tag Configuration

| Tag | Trigger | Type |
|---|---|---|
| GA4 Config | All Pages | GA4 Configuration |
| GA4 — view_item | Product Detail Page | GA4 Event |
| GA4 — add_to_cart | dataLayer event = add_to_cart | GA4 Event |
| GA4 — begin_checkout | Checkout Page | GA4 Event |
| GA4 — purchase | Order Confirmation Page | GA4 Event |

## 9. Testing

- Use GTM Preview mode to verify dataLayer pushes
- Use GA4 DebugView for real-time event validation
- Use Tag Assistant for GTM container health
- All events tested in staging before production
