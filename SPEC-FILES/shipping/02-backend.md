# Shipping Module — Backend

> Module: `shipping`  
> Version: v2.0 — API-01-01 Format

---

## 1. Service Layer

| Method | API ID | Description |
|---|---|---|
| `CalculateRate` | API-08-01 | Get shipping fee per carrier |
| `GetTracking` | API-08-02 | Live tracking status |
| `ShipOrder` | API-08-03 | Admin marks shipped |
| `HandleCarrierWebhook` | API-08-04 | Carrier delivery callback |

---

## 2. SQL Queries

```sql
-- sqlCreateShipment
INSERT INTO shipments (id, order_id, carrier, tracking_number, tracking_url, shipped_at, created_at)
VALUES ($1, $2, $3, $4, $5, NOW(), NOW())

-- sqlGetShipmentByTracking
SELECT s.*, o.user_id FROM shipments s
JOIN orders o ON s.order_id = o.id
WHERE s.tracking_number = $1

-- sqlUpdateShipmentDelivered
UPDATE shipments SET status = 'delivered', delivered_at = NOW() WHERE id = $1

-- sqlUpdateOrderDelivered
UPDATE orders SET status = 'delivered', delivered_at = NOW(), updated_at = NOW() WHERE id = $1
```

---

## 3. Carrier Integration

| Carrier | API | Rate Calc | Tracking |
|---|---|---|---|
| Yamato Transport | Yamato Business API v3 | Weight × zone matrix | Real-time tracking events |
| Japan Post | JP Post API | Weight bracket pricing | Status polling (5 min) |

**Zone Mapping (Japan):**

| Zone | Prefectures | Yamato Base Fee |
|---|---|---|
| Kanto | Tokyo, Kanagawa, Saitama, Chiba | ¥500 |
| Kansai | Osaka, Kyoto, Hyogo | ¥600 |
| Other Honshu | Others on Honshu | ¥700 |
| Hokkaido / Okinawa | Hokkaido, Okinawa | ¥1000 |

---

## 4. Event Emission

| Event | Trigger | Payload | Listeners |
|---|---|---|---|
| `order.shipped` | API-08-03 | `{ orderId, carrier, trackingNumber }` | Email with tracking link |
| `order.delivered` | API-08-04 | `{ orderId }` | Email, enable review, auto-complete timer |

---

## 5. i18n Keys

| Key | en | ja |
|---|---|---|
| `i18n.OrderShipped` | Your order has been shipped! | ご注文が発送されました！ |
| `i18n.OrderDelivered` | Your order has been delivered. | ご注文が配達されました。 |
