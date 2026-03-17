# Shipping Module — Overview
> Module: `shipping` | Version: v1.0
---
## Description
Integrates with Yamato Transport and Japan Post for shipping rate calculation, tracking, and delivery management.

## Carriers
| Carrier | API | Use Case |
|---|---|---|
| Yamato Transport | Kuroneko Web Service API | Domestic Japan (primary), fast delivery |
| Japan Post | Japan Post API | International shipping, small parcels |

## Business Rules
| # | Rule |
|---|---|
| BR-S01 | Shipping fee calculated based on weight, dimensions, destination |
| BR-S02 | Free shipping for orders over threshold (configurable, e.g. ¥5,000) |
| BR-S03 | Delivery time slots: morning (9-12), afternoon (14-16), evening (18-21) |
| BR-S04 | Tracking URL provided after shipment |
| BR-S05 | Delivery estimate: domestic 1-3 days, international 7-14 days |
| BR-S06 | Carrier auto-selected based on destination country |
