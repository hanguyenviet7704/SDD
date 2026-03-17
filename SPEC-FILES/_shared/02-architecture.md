# NihonMart — System Architecture

> Document: SDD-NM-2025-SHARED-02  
> Version: v1.0  
> Source: BRD-NM-2025-001 — Sections 1, 7, 10

---

## 1. Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                   CLIENT LAYER                       │
│  React SPA (SSR via Next.js) + Responsive Web        │
│  Noto Sans JP / Inter · i18n (JP/EN/VI)              │
└──────────────────────┬──────────────────────────────┘
                       │ HTTPS (TLS 1.3)
                       ▼
┌─────────────────────────────────────────────────────┐
│                  API GATEWAY / BFF                    │
│  Node.js (Express/Fastify) · JWT Auth · Rate Limit   │
└──────┬──────┬──────┬──────┬──────┬──────┬───────────┘
       │      │      │      │      │      │
       ▼      ▼      ▼      ▼      ▼      ▼
┌──────┐┌──────┐┌──────┐┌──────┐┌──────┐┌──────┐
│ Auth ││Catalog││ Cart ││Order ││Pay-  ││Ship- │
│ Svc  ││ Svc  ││ Svc  ││ Svc  ││ment  ││ping  │
└──┬───┘└──┬───┘└──┬───┘└──┬───┘└──┬───┘└──┬───┘
   │       │       │       │       │       │
   ▼       ▼       ▼       ▼       ▼       ▼
┌─────────────────────────────────────────────────────┐
│              DATA LAYER                              │
│  PostgreSQL (Primary) · Redis (Cache/Session)        │
│  Elasticsearch (Search) · S3 (Media)                 │
└─────────────────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│           EXTERNAL INTEGRATIONS                      │
│  SAP ERP · PayPay · Stripe · Yamato · Japan Post     │
│  SendGrid/SES · Google Analytics 4                   │
└─────────────────────────────────────────────────────┘
```

## 2. Tech Stack

### Frontend

| Technology | Version | Role |
|---|---|---|
| React | 18.x | UI Library |
| Next.js | 14.x | SSR, routing, i18n |
| TypeScript | 5.x | Type safety |
| React Query | 5.x | Server state management |
| Zustand | 4.x | Client state management |
| Stripe Elements | latest | PCI-compliant card input |
| next-intl | latest | i18n (JP/EN/VI) |
| Noto Sans JP / Inter | — | Typography (Google Fonts) |

### Backend

| Technology | Version | Role |
|---|---|---|
| Node.js | 20.x LTS | Runtime |
| Express / Fastify | latest | HTTP framework |
| TypeScript | 5.x | Type safety |
| Prisma | 5.x | ORM |
| Joi / Zod | latest | Request validation |
| jsonwebtoken | latest | JWT generation/verification |
| Bull / BullMQ | latest | Job queue (email, sync) |
| Winston / Pino | latest | Structured logging |

### Database & Storage

| Technology | Role | Hosting |
|---|---|---|
| PostgreSQL 15 | Primary database | AWS RDS (Multi-AZ) |
| Redis 7 | Cache, session, rate limit | AWS ElastiCache |
| Elasticsearch 8.x | Japanese full-text search | AWS OpenSearch |
| AWS S3 | Media storage (images, PDF) | S3 + CloudFront CDN |

### Infrastructure (AWS)

| Service | Role |
|---|---|
| AWS ECS Fargate | Container orchestration (auto-scaling) |
| AWS ALB | Load balancer |
| AWS CloudFront | CDN (static assets, images) |
| AWS RDS | Managed PostgreSQL |
| AWS ElastiCache | Managed Redis |
| AWS S3 | Object storage |
| AWS SES / SendGrid | Transactional email |
| AWS Secrets Manager | Credential management |
| AWS CloudWatch | Monitoring, alerting |
| AWS Backup | Automated backup (every 1 hour) |

## 3. Patterns & Principles

### 3.1 Overall Architecture

- **Modular Monolith** — Organized by module, deployed as monolith but ready to split into microservices
- **BFF Pattern** — Backend for Frontend to optimize responses for web client
- **Repository Pattern** — Separates data access from business logic
- **Service Layer** — Each module has its own service containing business logic

### 3.2 API Design

- **RESTful API** — JSON over HTTPS
- **Versioning** — URL prefix `/api/v1/`
- **Pagination** — Offset-based (`?page=1&limit=20`), `meta: { page, limit, total, hasNext }`
- **Filtering** — Query params: `?status=active&brand=glico&minPrice=100`
- **Sorting** — `?sort=-createdAt,name`

### 3.3 Authentication

- **JWT Access Token** — Expires in 1 hour, contains userId, role
- **Refresh Token** — Expires in 30 days, stored in database, HTTPOnly cookie
- **Google OAuth 2.0** — Social login
- **OTP** — 6 digits, expires in 10 minutes, delivered via email/SMS

### 3.4 Caching Strategy

| Layer | Tool | TTL | Content |
|---|---|---|---|
| Browser | Cache-Control | 1 year | Static assets (hashed) |
| CDN | CloudFront | 24h | Images, JS, CSS |
| API | Redis | 5–15 min | Product list, category tree |
| DB | Redis | 2 min | SAP inventory cache (fallback) |

### 3.5 Events & Queue

- **BullMQ** for async jobs: send email, sync SAP, generate report
- **Webhook ingestion** for PayPay, Stripe, Yamato
- **Retry policy**: 3 attempts, exponential backoff

## 4. Deployment

### Environments

| Environment | URL Pattern | Database | Purpose |
|---|---|---|---|
| Development | `dev.nihonmart.jp` | Isolated DB | Dev & testing |
| Staging | `staging.nihonmart.jp` | Copy of prod data | UAT, integration test |
| Production | `nihonmart.jp` | Production DB | Live |

### CI/CD

- **Git Flow** — `main` → `staging` → `develop` → feature branches
- **GitHub Actions** — Build, lint, test, deploy
- **Docker** — Containerized deployment
- **Blue-Green Deployment** — Zero-downtime releases

## 5. Monitoring & Observability

| Category | Tool | Target |
|---|---|---|
| APM | Datadog / AWS X-Ray | Trace requests across services |
| Logs | CloudWatch Logs + Pino | Structured JSON logging |
| Metrics | Datadog / CloudWatch | Latency, error rate, throughput |
| Alerting | PagerDuty / SNS | P1: 5 min, P2: 30 min |
| Uptime | Datadog Synthetics | SLA ≥ 99.9% |

## 6. Security Architecture

- **HTTPS everywhere** — TLS 1.3, HSTS enabled
- **CORS** — Whitelist domains only
- **Rate Limiting** — Redis-based, per IP + per user
- **SQL Injection** — Parameterized queries via Prisma ORM
- **XSS** — React auto-escaping + CSP headers
- **CSRF** — SameSite cookie + CSRF token
- **Secrets** — AWS Secrets Manager, never in code
- **Encryption at rest** — AES-256 for sensitive data
- **Audit Log** — Record all significant changes (who, when, what)
