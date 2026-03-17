# NihonMart — Currency & Exchange Rate

> Document: SDD-NM-2025-SHARED-09  
> Version: v1.0  
> Source: BRD-NM-2025-001 — §6.7, §12.2

---

## 1. Supported Currencies

| Currency | Code | Symbol | Decimals | Market |
|---|---|---|---|---|
| Japanese Yen | JPY | ¥ | 0 | Japan (primary) |
| US Dollar | USD | $ | 2 | USA, Australia |
| Vietnamese Dong | VND | ₫ | 0 | Vietnam |

## 2. Base Currency

**JPY** is the base currency. All product prices are stored in JPY in the database. Other currencies are displayed by converting from JPY at checkout/display time.

## 3. Exchange Rate Source

| Item | Value |
|---|---|
| Provider | Open Exchange Rates API |
| Plan | Enterprise (paid by Nihon Digital) |
| Base currency | JPY |
| Update frequency | 1× / day (06:00 JST) |
| Endpoint | `https://openexchangerates.org/api/latest.json?base=JPY` |
| API Key | ENV: `EXCHANGE_RATE_API_KEY` (AWS Secrets Manager) |

## 4. Rate Storage

### Redis Cache

```
Key:       exchange_rates:latest
TTL:       86400 (24 hours)
Value:     { "JPY": 1, "USD": 0.0067, "VND": 167.5, "updated_at": "2025-03-17T06:00:00Z" }
```

### Database (Historical)

```sql
CREATE TABLE exchange_rates (
    id VARCHAR(26) PRIMARY KEY,
    base_currency VARCHAR(3) NOT NULL DEFAULT 'JPY',
    target_currency VARCHAR(3) NOT NULL,
    rate DECIMAL(20, 10) NOT NULL,
    fetched_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_exchange_rates_target_date ON exchange_rates (target_currency, fetched_at DESC);
```

## 5. Conversion Logic

```
ConvertPrice(amount_jpy, target_currency):
  Step 1: Get rate from Redis cache
         → Miss: fallback to DB (latest record)
         → DB miss: fail with SYS_RATE_UNAVAILABLE
  Step 2: converted = amount_jpy × rate
  Step 3: Round:
         → USD: 2 decimal places (Math.round to nearest cent)
         → VND: 0 decimal places (round to nearest 1000)
         → JPY: 0 decimal places (no conversion)
  Step 4: Return { amount, currency, rate, rate_date }
```

## 6. Where Conversion Happens

| Context | Currency Used | Note |
|---|---|---|
| Product listing | User's selected currency | Converted at display time |
| Product detail | User's selected currency | Converted at display time |
| Cart | User's selected currency | Converted at display time |
| Checkout / Place order | **JPY only** | All payments processed in JPY |
| Order history | JPY (original) + user currency | Show both |
| Admin dashboard/reports | JPY only | Internal always in JPY |
| Refund | JPY (original payment currency) | — |

> **IMPORTANT:** Payment is ALWAYS in JPY. Currency conversion is for display purposes only. The actual charge to PayPay/Stripe is in JPY. This avoids exchange rate fluctuation issues.

## 7. Frontend Currency Selector

User selects currency via:
- Header dropdown: 🇯🇵 ¥ JPY | 🇺🇸 $ USD | 🇻🇳 ₫ VND
- Stored in cookie `preferred_currency` (30 days)
- Default: JPY for ja locale, USD for en locale, VND for vi locale

## 8. Number Formatting

| Locale | Example (¥150,000 JPY) |
|---|---|
| ja-JP | ¥150,000 |
| en-US | $1,005.00 |
| vi-VN | 25.087.500 ₫ |

Use `Intl.NumberFormat` in frontend for locale-aware formatting.

## 9. Error Handling

| Scenario | Action |
|---|---|
| Exchange rate API down | Use cached rate (up to 48h stale) |
| No rate available | Show JPY only, hide currency selector |
| Rate > 48h stale | Alert admin, continue with stale rate |

## 10. Scheduled Job

See `08-scheduled-jobs.md` → `exchange-rate-update` (Daily 06:00 JST).
