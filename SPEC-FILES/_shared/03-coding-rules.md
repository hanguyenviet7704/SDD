# NihonMart — Coding Rules & Conventions

> Document: SDD-NM-2025-SHARED-03  
> Version: v1.0

---

## 1. Language & Tooling

| Item | Rule |
|---|---|
| Language | TypeScript strict mode for both frontend and backend |
| Linting | ESLint (Airbnb base) + Prettier |
| Formatting | Prettier (printWidth: 100, singleQuote: true, trailingComma: 'all') |
| Git Hooks | Husky + lint-staged (pre-commit: lint + format) |
| Commits | Conventional Commits: `feat:`, `fix:`, `chore:`, `docs:` |

## 2. Directory Structure

### Frontend (Next.js)

```
src/
├── app/                    # App Router (Next.js 14)
│   ├── [locale]/           # i18n routing (ja, en, vi)
│   │   ├── layout.tsx
│   │   ├── page.tsx        # Homepage
│   │   ├── products/
│   │   ├── cart/
│   │   ├── checkout/
│   │   ├── orders/
│   │   └── account/
│   └── admin/              # Admin CMS
├── components/
│   ├── ui/                 # Design system components
│   ├── layout/             # Header, Footer, Sidebar
│   └── [module]/           # Module-specific components
├── hooks/                  # Custom React hooks
├── lib/                    # Utilities, API client
├── stores/                 # Zustand stores
├── types/                  # TypeScript type definitions
├── messages/               # i18n translation files
│   ├── ja.json
│   ├── en.json
│   └── vi.json
└── styles/                 # Global CSS, design tokens
```

### Backend (Node.js)

```
src/
├── modules/
│   ├── auth/
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   ├── auth.repository.ts
│   │   ├── auth.validator.ts
│   │   ├── auth.routes.ts
│   │   └── dto/
│   ├── user/
│   ├── catalog/
│   ├── cart/
│   ├── checkout/
│   ├── order/
│   ├── payment/
│   ├── inventory/
│   ├── shipping/
│   ├── promotion/
│   ├── cms/
│   └── admin/
├── common/
│   ├── middleware/         # Auth, error handler, rate limit
│   ├── guards/             # Role-based access guards
│   ├── interceptors/       # Logging, transform
│   ├── exceptions/         # Custom error classes
│   ├── utils/              # Helper functions
│   └── types/              # Shared types
├── config/                 # App config, env validation
├── database/
│   ├── prisma/
│   │   ├── schema.prisma
│   │   └── migrations/
│   └── seeds/
├── jobs/                   # BullMQ job processors
├── integrations/           # External API clients
│   ├── sap/
│   ├── paypay/
│   ├── stripe/
│   ├── yamato/
│   └── email/
└── app.ts                  # Entry point
```

## 3. Naming Conventions

### Files & Directories

| Type | Convention | Example |
|---|---|---|
| Component | PascalCase | `ProductCard.tsx` |
| Hook | camelCase, prefix `use` | `useCart.ts` |
| Service | camelCase | `auth.service.ts` |
| Controller | camelCase | `auth.controller.ts` |
| Type/Interface | PascalCase | `User.ts`, `OrderStatus.ts` |
| Constant | UPPER_SNAKE_CASE | `MAX_CART_ITEMS` |
| Migration | timestamp prefix | `20250301120000_create_users.sql` |
| Test | suffix `.test.ts` / `.spec.ts` | `auth.service.test.ts` |

### Code

| Type | Convention | Example |
|---|---|---|
| Variable | camelCase | `orderTotal`, `cartItems` |
| Function | camelCase, verb prefix | `getUser()`, `createOrder()` |
| Class | PascalCase | `OrderService`, `AuthGuard` |
| Interface | PascalCase, prefix `I` (optional) | `IUserRepository` |
| Enum | PascalCase + UPPER values | `OrderStatus.PENDING` |
| DB Table | snake_case (plural) | `users`, `order_items` |
| DB Column | snake_case | `created_at`, `full_name` |
| API endpoint | kebab-case | `/api/v1/order-items` |
| Env variable | UPPER_SNAKE_CASE | `DATABASE_URL`, `JWT_SECRET` |

## 4. Code Rules

### General

- Each function ≤ 50 lines. If longer → extract function
- Each file ≤ 300 lines. If longer → split into modules
- Never use `any` in TypeScript (use `unknown` if type is uncertain)
- Always handle errors — never swallow exceptions
- Comments only for complex logic, don't comment obvious code
- Use early return instead of nested if-else

### Frontend

- Components split into **presentational** (UI) and **container** (logic)
- Use **React Query** for server state, **Zustand** for client state
- All forms must have **client-side validation** before submit
- Loading state: always show **skeleton loader** when fetching
- Error state: always show **error message** when request fails
- Images: lazy loading + blur placeholder required
- Accessibility: all interactive elements must have `aria-label`

### Backend

- Controllers only handle HTTP (parse request, send response)
- Business logic goes in **Service layer**
- Data access via **Repository pattern**
- Validation uses **Zod schema** at controller layer
- Every endpoint must have **rate limiting**
- Every database write must use **transaction** when consistency is needed
- Log structured JSON: `{ level, message, context, traceId, timestamp }`

## 5. Git Workflow

```
main ──────────────────────────────────────────►
  │                                    ▲
  └── staging ──────────────────────────┤
        │                        ▲     │
        └── develop ─────────────┤     │
              │             ▲    │     │
              ├── feat/xyz ─┘    │     │
              ├── fix/abc  ──────┘     │
              └── hotfix/def ──────────┘
```

- **Feature branch** → PR to `develop`
- **develop** → auto-deploy to Dev
- **staging** → UAT testing
- **main** → Production release

### PR Rules

- All PRs require ≥ 1 reviewer approval
- CI must pass (lint + test + build)
- PR description must link to ticket/task
- Squash merge when merging to develop
