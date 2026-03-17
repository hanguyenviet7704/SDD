# Checkout Module — Overview

> Module: `checkout` | Version: v1.0  
> Source: BRD-NM-2025-001 — UC-C04, UC-C05

---

## 1. Description
Module **Checkout** handles the multi-step order placement process: address selection, shipping calculation, order summary, and payment initiation.

## 2. Scope
- Select/enter shipping address
- Calculate shipping fee + estimated delivery (Yamato/Japan Post API)
- Order summary (items, coupon, tax, shipping, total)
- Confirm & initiate payment
- Inventory hold (10 min lock during payment)
- Double-submission prevention

## 3. Related Modules
| Module | Relationship |
|---|---|
| `cart` | Cart items → checkout |
| `payment` | Payment processing after confirmation |
| `shipping` | Shipping fee calculation & delivery estimate |
| `inventory` | Stock hold during payment |
| `user` | Address book |

## 4. Business Rules
| # | Rule | Source |
|---|---|---|
| BR-CK01 | Show tax (VAT) if applicable | UC-C05 |
| BR-CK02 | Update shipping fee realtime when address changes | UC-C04 |
| BR-CK03 | Show estimated delivery date | UC-C04 |
| BR-CK04 | "Place Order" disabled after click (prevent double submit) | UC-C05 |
| BR-CK05 | Inventory hold 10 min during payment processing | BRD 9.1 |
| BR-CK06 | Payment failure → release hold, keep cart, allow retry (max 3) | BRD 9.1 |
