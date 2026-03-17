# NihonMart — Tax Rules

> Document: SDD-NM-2025-SHARED-11  
> Version: v1.0  
> Source: BRD-NM-2025-001 — UC-C05, §8.1 Order entity (taxAmount)

---

## 1. Overview

Japan Consumption Tax (消費税) applied to all domestic orders. International orders follow destination-based rules.

## 2. Japan Domestic Tax

### Tax Rates

| Rate | Applied To | Since |
|---|---|---|
| **10%** (Standard) | General merchandise, cosmetics, household goods | Oct 2019 |
| **8%** (Reduced) | Food & beverages (except alcohol & dining-in) | Oct 2019 |

### Category → Tax Rate Mapping

| Product Category | Tax Rate | Logic |
|---|---|---|
| Food & Beverages | 8% | `category.tax_rate = 'reduced'` |
| Snacks & Sweets | 8% | `category.tax_rate = 'reduced'` |
| Tea & Coffee | 8% | `category.tax_rate = 'reduced'` |
| Alcohol / Sake | 10% | `category.tax_rate = 'standard'` |
| Cosmetics & Beauty | 10% | `category.tax_rate = 'standard'` |
| Household Goods | 10% | `category.tax_rate = 'standard'` |
| Stationery | 10% | `category.tax_rate = 'standard'` |

### Database Change

```sql
ALTER TABLE categories ADD COLUMN tax_rate VARCHAR(20) DEFAULT 'standard';
-- Values: 'standard' (10%), 'reduced' (8%), 'exempt' (0%)
```

## 3. Tax Calculation

### For Domestic (JP) Orders

```
CalculateTax(order):
  For each order_item:
    → Get category.tax_rate from product → category
    → If 'reduced': tax = unit_price × 0.08 × quantity
    → If 'standard': tax = unit_price × 0.10 × quantity
    → If 'exempt': tax = 0
  
  order.tax_amount = SUM(all item taxes)
  
  Note: Japan uses Tax-Inclusive pricing (内税 uchizei)
  → Displayed price ALREADY includes tax
  → tax_amount is informational (breakdown for invoice)
  → Formula: tax_portion = price × rate / (1 + rate)
    → ¥1,080 food item: tax = 1080 × 0.08 / 1.08 = ¥80
    → ¥1,100 goods item: tax = 1100 × 0.10 / 1.10 = ¥100
```

### For International Orders (US, VN, AU)

```
International orders:
  → Tax exempt (0%) at NihonMart side
  → Buyer responsible for import duties / local tax
  → Display notice: "Import duties may apply at destination"
```

## 4. Display Rules

### Product Page

```
Price displayed: ¥1,080 (税込) — "tax included"
Breakdown (tooltip): 本体価格 ¥1,000 + 消費税 ¥80
```

### Cart & Checkout Summary

```
小計 (Subtotal):     ¥3,240
  うち消費税 (Tax):    ¥240 (8%)
                      ¥100 (10%)
送料 (Shipping):      ¥500
割引 (Discount):     -¥256
─────────────────────
合計 (Total):         ¥3,484
```

### Invoice (PDF)

Must show tax breakdown by rate:
- 8% tax items total: ¥X, tax: ¥Y
- 10% tax items total: ¥X, tax: ¥Y
- Total tax: ¥Z

Required for Japanese tax compliance (区分記載請求書).

## 5. i18n Tax Labels

| Key | ja | en | vi |
|---|---|---|---|
| `tax.included` | 税込 | Tax included | Đã bao gồm thuế |
| `tax.breakdown` | 消費税内訳 | Tax breakdown | Chi tiết thuế |
| `tax.standard` | 消費税 10% | Consumption Tax 10% | Thuế tiêu dùng 10% |
| `tax.reduced` | 軽減税率 8% | Reduced Tax 8% | Thuế ưu đãi 8% |
| `tax.import_notice` | — | Import duties may apply | Có thể phát sinh thuế nhập khẩu |

## 6. API Changes Required

### Checkout: Place Order Response

Add `tax_breakdown` to the order response:

```json
{
  "subtotal": 3240,
  "tax_breakdown": [
    { "rate": "reduced", "rate_pct": 8, "taxable_amount": 2160, "tax_amount": 160 },
    { "rate": "standard", "rate_pct": 10, "taxable_amount": 1100, "tax_amount": 100 }
  ],
  "tax_total": 260,
  "shipping_fee": 500,
  "discount": 256,
  "total": 3484
}
```

### Order Detail Response

Same `tax_breakdown` in order detail for invoice generation.
