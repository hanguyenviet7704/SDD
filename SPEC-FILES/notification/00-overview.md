# Notification Module — Overview

> Module: `notification`  
> Version: v1.0  
> Source: BRD-NM-2025-001 — BR-004, CR-005, §9.1, §10.1

---

## 1. Purpose

Centralized email and notification service for all user-facing and admin communications. Handles transactional emails, admin alerts, and scheduled report delivery.

## 2. Scope

- Transactional emails (order, auth, payment, shipping, return)
- Admin notification emails (low stock, new order, return request)
- Scheduled report emails (weekly revenue PDF — CR-005)
- In-app notifications (admin dashboard alerts)
- Locale-based email content (JP primary, EN, VI)

## 3. Dependencies

| Depends On | For |
|---|---|
| `auth` | Welcome email, OTP, password reset, account lock |
| `order` | Order confirmation, status change, cancel, return |
| `payment` | Payment confirmed, refund processed |
| `shipping` | Shipped notification, delivery confirmation |
| `inventory` | Low stock alert (admin) |
| `admin` | Weekly report recipient list |

## 4. External Services

| Service | Purpose |
|---|---|
| SendGrid / AWS SES | Email delivery |
| AWS S3 | PDF report storage |

## 5. Key Business Rules (from BRD)

- BR-004: ALL emails MUST be in Japanese (Kanji + Kana) for JP locale users
- CR-005: Auto-send weekly revenue report (PDF) at 8:00 Monday JST
- §9.1: Order confirmation email delivered within ≤ 2 minutes
- Email domain: `noreply@nihonmart.jp`
- SPF, DKIM, DMARC configured
- Bounce handling required
