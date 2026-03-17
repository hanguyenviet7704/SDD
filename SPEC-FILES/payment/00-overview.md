# Payment Module — Overview
> Module: `payment` | Version: v1.0 | Source: BRD UC-PAY01 → UC-PAY04
---
## 1. Description
Handles payment processing via PayPay, Stripe (credit/debit cards), and bank transfer. Also manages refunds.

## 2. Payment Methods
| Method | Provider | Flow | Timeout |
|---|---|---|---|
| PayPay | PayPay Merchant API v2 | QR code / App redirect + webhook | 10 min |
| Card (Visa/MC/JCB/Amex) | Stripe Payment Intents | Stripe Elements + 3D Secure + webhook | — |
| Bank Transfer | Manual | Display bank info + manual admin confirmation | 72 hours |

## 3. Business Rules
| # | Rule |
|---|---|
| BR-P01 | 3D Secure mandatory for all card payments |
| BR-P02 | Never store card numbers on NihonMart servers (PCI-DSS) |
| BR-P03 | Idempotency key per transaction (prevent double charge) |
| BR-P04 | Bank transfer: hold stock 72h, auto-cancel if unpaid |
| BR-P05 | PayPay refund: instant. Stripe refund: 5-10 business days. Bank: 3-5 days |
| BR-P06 | Webhook signature validation mandatory |
| BR-P07 | Credentials in AWS Secrets Manager, never in code |
