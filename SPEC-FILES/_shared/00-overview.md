# NihonMart — System Overview

> Document: SDD-NM-2025-SHARED-00  
> Version: v1.0  
> Date: 17/03/2025  
> Source: BRD-NM-2025-001 v2.0 FINAL

---

## 1. Project Introduction

**NihonMart** is a B2C e-commerce platform specializing in authentic Japanese products, serving Japan (primary market), Vietnam, USA, and Australia (overseas Japanese communities).

| Item | Detail |
|---|---|
| Project Type | Greenfield — B2C Web Application |
| Platform | Responsive website (Desktop, Tablet, Mobile) |
| Tech Stack | React + Node.js + PostgreSQL on AWS |
| Markets | Japan, Vietnam, USA, Australia |
| Languages | JP (primary), EN, VI |
| Currencies | JPY, USD, VND |

## 2. System Scope

### ✅ In-Scope

- B2C responsive e-commerce website (Desktop + Mobile Web)
- Registration, login, customer account management
- 3-level hierarchical product catalog, Japanese full-text search
- Shopping cart, checkout, coupon codes
- Payment: PayPay, Stripe (Visa/Master/JCB), bank transfer
- Order management, status tracking, returns/refunds
- Shipping integration: Yamato Transport API, Japan Post
- Product reviews & ratings system
- Multi-language JP/EN/VI, multi-currency JPY/USD/VND
- Admin CMS: product management, orders, reports
- SAP ERP integration (inventory, orders)

### ❌ Out-of-Scope

- Native iOS / Android apps
- Advanced CRM module (email marketing, automation)
- AI recommendation engine, chatbot
- Loyalty points program
- Physical warehouse management (WMS)
- Livestream selling
- Social media integration (Facebook Login, TikTok sharing)
- Auction, flash group buy features
- Vendor Portal (supplier management)
- Accounting integration outside SAP
- B2B wholesale module

## 3. Module List

| # | Module | Description | Related |
|---|---|---|---|
| 1 | `auth` | Authentication, registration, login, OAuth, OTP | user |
| 2 | `user` | Profile, address book, wishlist, history | auth, order |
| 3 | `catalog` | Products, categories, brands, search | inventory, cart |
| 4 | `cart` | Shopping cart, item management, sync | catalog, checkout |
| 5 | `checkout` | Order placement flow, confirmation, Buy Now | cart, payment, shipping |
| 6 | `order` | Order management, status, returns | payment, shipping, inventory |
| 7 | `payment` | PayPay, Stripe, bank transfer, refunds | order |
| 8 | `inventory` | Stock management, SAP sync, alerts | catalog, order |
| 9 | `shipping` | Yamato, Japan Post, tracking | order |
| 10 | `promotion` | Coupon codes, discount rules | cart, checkout |
| 11 | `cms` | Content management, static pages, banners | admin |
| 12 | `admin` | Dashboard, reports, role-based access control | all modules |
| 13 | `notification` | Email (SendGrid/SES), admin alerts, weekly reports | all modules |

## 4. External System Integrations

| System | Purpose | Method |
|---|---|---|
| SAP ERP | Inventory, orders | REST API, polling every 2 min + webhook |
| PayPay Merchant API v2 | E-wallet payment | REST API + QR Code + webhook |
| Stripe API v2024 | International card payment | Stripe Elements + Payment Intents + webhook |
| Yamato Transport | Shipping, tracking | B2B API + webhook |
| Japan Post | Shipping tracking | e-Tracking API (read-only) |
| Elasticsearch 8.x | Product search | AWS OpenSearch, custom Japanese analyzer |
| SendGrid / AWS SES | Email notifications | API + HTML templates |
| Google Analytics 4 | Behavior analytics | GA4 SDK + GTM |

## 5. Non-Functional Requirements Overview

| Category | Target |
|---|---|
| LCP | ≤ 2.5s (4G) |
| API Latency (p95) | ≤ 200ms @ 500 CCU |
| Scalability | ≥ 5,000 CCU |
| Uptime SLA | ≥ 99.9% |
| Security | OWASP Top 10, HTTPS TLS 1.3, AES-256 |
| Payment | PCI-DSS Level 1 compliance |
| Personal Data | APPI (Japan) compliance |
| SEO | SSR, Core Web Vitals "Good" |
| Accessibility | WCAG 2.1 Level AA |
| RTO / RPO | ≤ 4 hours / ≤ 1 hour |
