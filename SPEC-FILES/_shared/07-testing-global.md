# NihonMart — Testing Strategy (Global)

> Document: SDD-NM-2025-SHARED-07  
> Version: v1.0  
> Source: BRD-NM-2025-001 — Sections 7, 11

---

## 1. Test Pyramid

```
        ╱  E2E Tests  ╲         ← Fewest, slowest
       ╱  (Cypress/PW)  ╲
      ╱─────────────────────╲
     ╱  Integration Tests    ╲    ← Moderate
    ╱  (Supertest + TestDB)   ╲
   ╱───────────────────────────╲
  ╱     Unit Tests              ╲  ← Most, fastest
 ╱   (Jest / Vitest)             ╲
╱─────────────────────────────────╲
```

## 2. Test Types & Tools

| Type | Tool | Target | Coverage |
|---|---|---|---|
| Unit Test | Jest / Vitest | Service, Utility, Component | ≥ 80% |
| Integration Test | Supertest + PostgreSQL test DB | API endpoints | ≥ 70% |
| E2E Test | Playwright / Cypress | User flows | Critical paths |
| Performance Test | k6 | API latency, CCU | NFR targets |
| Security Test | OWASP ZAP, Burp Suite | Vulnerability scan | Zero P1 |
| Accessibility Test | axe-core, WAVE | WCAG 2.1 AA | All pages |
| Visual Regression | Chromatic / Percy | UI consistency | Key pages |

## 3. Test Environments

| Env | Database | External APIs | Purpose |
|---|---|---|---|
| Local | SQLite / Docker PG | Mock | Dev testing |
| CI | Docker PG (ephemeral) | Mock | PR gate |
| Staging | Staging PG (copy of prod) | Sandbox (SAP, PayPay, Stripe) | Integration + UAT |
| Production | — | — | Smoke test after deploy |

## 4. Coverage Requirements

| Module | Unit | Integration | E2E |
|---|---|---|---|
| Auth | ≥ 90% | ≥ 80% | Login, Register, Forgot PW |
| Payment | ≥ 85% | ≥ 80% | PayPay, Stripe, Bank Transfer |
| Order | ≥ 85% | ≥ 80% | Full order flow, Cancel, Return |
| Cart | ≥ 80% | ≥ 70% | Add, Remove, Coupon |
| Catalog | ≥ 80% | ≥ 70% | Search, Filter, Detail |
| Others | ≥ 75% | ≥ 60% | Key paths |

## 5. Test Data Strategy

- **Fixtures**: JSON seed files for basic test data (users, products, categories)
- **Factories**: Functions to generate dynamic test data (faker.js)
- **Isolation**: Each test suite creates its own data, cleans up after run
- **Production data**: NEVER use real production data in tests

## 6. CI/CD Test Pipeline

```
PR Created
  │
  ├── 1. Lint (ESLint + Prettier check)          ← ≤ 1 min
  ├── 2. Type Check (tsc --noEmit)                ← ≤ 1 min
  ├── 3. Unit Tests (Jest --parallel)             ← ≤ 3 min
  ├── 4. Integration Tests (Supertest)            ← ≤ 5 min
  ├── 5. Build check (next build / tsc)           ← ≤ 3 min
  │
  └── All pass → PR ready for review
  
Merge to develop
  │
  ├── Deploy to Dev
  └── E2E Tests (Playwright)                      ← ≤ 15 min

Merge to staging
  │
  ├── Deploy to Staging
  ├── E2E Tests
  ├── Performance Tests (k6)                      ← ≤ 30 min
  └── Security Scan (OWASP ZAP)                   ← ≤ 20 min
```

## 7. Performance Test Targets

| Test | Metric | Target | Source |
|---|---|---|---|
| API Latency (p95) | Response time | ≤ 200ms @ 500 CCU | NFR-02 |
| Search Latency | Elasticsearch query | ≤ 500ms | UC-P02 |
| Concurrent Users | Simultaneous sessions | ≥ 5,000 | NFR-03 |
| Error Rate | 5xx responses | < 0.1% | NFR-02 |
| LCP | Page load | ≤ 2.5s (4G) | NFR-01 |
| Email delivery | Transactional email | ≤ 2 minutes | BRD 9.1 |

## 8. UAT Process

1. **Preparation**: Deploy to staging, seed test data, create UAT accounts
2. **Execution**: 10+ real end users run test case scenarios (TC-001 → TC-010)
3. **Criteria**: Task completion rate ≥ 90%
4. **Bug tracking**: Jira — classify as P1 (Critical), P2 (Major), P3 (Minor)
5. **Exit criteria**: Zero P1, Zero P2, P3 has fix plan
6. **Sign-off**: PO (Tanaka Hiroshi) signs acceptance

## 9. Test Writing Rules

- Test names must clearly describe the **scenario** and **expected result**
  - ✅ `should return 401 when token is expired`
  - ❌ `test auth`
- Each test case tests **1 behavior** only
- Use **AAA pattern**: Arrange → Act → Assert
- Mock external dependencies (SAP, PayPay, Stripe, Yamato)
- Don't test implementation details, only test behavior
- Test files placed alongside source: `auth.service.ts` → `auth.service.test.ts`
