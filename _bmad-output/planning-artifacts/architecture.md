---
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8]
lastStep: 8
status: 'complete'
completedAt: '2026-06-02'
inputDocuments:
  - _bmad-output/planning-artifacts/prds/prd-iot-management-app-2026-06-01/prd.md
  - _bmad-output/planning-artifacts/ux-designs/ux-iot-management-app-2026-06-01/DESIGN.md
  - _bmad-output/planning-artifacts/ux-designs/ux-iot-management-app-2026-06-01/EXPERIENCE.md
  - _bmad-output/project-context.md
  - docs/project-overview.md
  - docs/index.md
  - docs/integration-architecture.md
  - docs/data-models-api.md
  - docs/api-contracts-api.md
  - docs/source-tree-analysis.md
  - docs/development-guide.md
workflowType: 'architecture'
project_name: 'iot-management-app'
user_name: 'Admin'
date: '2026-06-02'
---

# Architecture Decision Document

_This document builds collaboratively through step-by-step discovery. Sections are appended as we work through each architectural decision together._

## Project Context Analysis

### Requirements Overview

**Functional Requirements:**
The system manages the full lifecycle of IoT hardware for Yoma Fleet's fleet/leasing products
(Car Share, PLUS+, Better, Easy Lease, InnoSights): inventory tracking (Stocks/Device Types),
deployment management (Units/Sites), service contracts (Packages), access control
(Users/Permissions), and audit trails (Event Logs). Eight core domain modules identified.
Domain model boundaries require validation against actual fleet/leasing business context —
what a "Unit," "Stock," and "Package" mean in business terms is not yet confirmed.

**Non-Functional Requirements:**
- Security: Cognito JWT on all API requests; AWS Secrets Manager/KMS for secrets and encryption;
  custom Lambda for encrypted notification delivery; potential Vietnam data-residency requirements
  (Vietnam Cybersecurity Law 2018) to confirm with Legal
- Data integrity: Clean Architecture (Handler → UseCase → Repository) is a hard constraint
- Timezone: Backend hardcoded to Asia/Yangon (UTC+6:30); Vietnam office is UTC+7 — business
  rules involving Vietnam-side reporting, SLA windows, or lease dates require clarification
- Type safety: TypeScript strict mode; no `any` on API response types
- Observability: EventLog audit trail; RTO/RPO targets and module criticality not yet defined
- Multi-tenancy: Shape undefined — single tenant, row-level isolation, or schema-per-office
  requires a decision before repository layer is designed

**Scale & Complexity:**
- Primary domain: Full-stack web (Next.js + Go REST API + AWS), two-office deployment
- Complexity level: Medium (structured brownfield), potential for medium-high if multi-tenancy
  or Vietnam data residency requirements apply
- Estimated architectural components: 8 domain modules

### Technical Constraints & Dependencies

- Go 1.24.0 — must match Lambda and CodeBuild environments exactly
- Next.js 13.5.6 App Router — `'use client'` boundary placement strategy needed per module;
  Cognito token refresh path must be defined (Server Components cannot refresh like Client Components)
- PostgreSQL via GORM/pgx v5 — migration tooling strategy undefined (golang-migrate/goose/Atlas);
  soft delete vs hard delete decision needed per module before repository layer is written
- AWS SDK v2 — credential provider chain only; local dev auth story (profiles vs LocalStack) undocumented
- Deployment topology not yet confirmed (ECS Fargate? EC2? App Runner?) — directly affects
  pgx connection pool sizing and cold start considerations
- No real-time/WebSocket requirements identified in current scope

### Open Questions Requiring Answers Before Architecture is Locked

1. What is the deployment topology? (ECS Fargate / EC2 / App Runner)
2. What is the multi-tenancy model? (single tenant / row-level isolation / schema-per-office)
3. Does Vietnam require data residency separate from Myanmar? (Legal/Data Protection)
4. What does a "Unit" represent in Yoma Fleet context — a device, a vehicle, an installation?
5. Does EventLog feed any financial or SLA workflows (Easy Lease, PLUS+), or is it audit-only?
6. Are there external integrations — device vendor APIs, InnoSights data push, telematics?

### Cross-Cutting Concerns Identified

- Authentication & Authorization (Cognito JWT + Permission model — AuthZ model shape: RBAC/ABAC unclear)
- Audit logging (EventLog — write failure handling strategy undefined; may be load-bearing for financials)
- Error handling (canonical error envelope contract not yet defined — blocks API boundary TypeScript types)
- Pagination/filtering (query parameter convention not yet defined — all 8 modules have list endpoints)
- Timezone normalization (Asia/Yangon throughout — clock abstraction needed for testable time logic)
- Database connection pooling (pgx/v5 — pool sizing dependent on deployment topology decision)
- Schema migrations (tooling not chosen — AutoMigrate is not acceptable for production)

## Starter Template Evaluation

### Primary Technology Domain

Full-stack web application — brownfield project with established stack. No new starter
template required. Existing codebase establishes the architectural baseline.

### Existing Stack as Architectural Baseline

**Rationale:** The project is an active brownfield codebase. All foundational tooling decisions
have been made and are in production. This section documents those decisions for architectural
consistency rather than evaluating new starters.

**Frontend (iot-management-admin):**
- Framework: Next.js 13.5.6 with App Router
- Language: TypeScript 5.x (strict mode)
- UI: MUI v6 + Emotion
- State/Data: TanStack React Query v5
- Forms: React Hook Form v7 + Yup validation
- Auth client: amazon-cognito-identity-js 6.3.15
- Animation: Framer Motion
- Testing: Vitest + React Testing Library (E2E planned)

**Backend (iot-management-api):**
- Language: Go 1.24.0
- Framework: Echo v4.12.0
- ORM: GORM v1.25.12 (pgx/v5 driver)
- AWS SDK: v2 (modular)
- Testing: standard `testing` package + testify

**Infrastructure:**
- Database: PostgreSQL
- Auth: Amazon Cognito
- Secrets: AWS Secrets Manager + KMS
- CI/CD: AWS CodeBuild (buildspec.yml)
- Lambda: Go 1.24.0 (Cognito custom message sender)

**Architectural Decisions Established by Existing Stack:**

- Code organization: Feature-based (`src/device`, `src/user`) on frontend;
  `internal/usecase`, `internal/repository` on backend
- API pattern: RESTful JSON over HTTPS, JWT Bearer token auth
- Component model: Server Components default, `'use client'` for interactive/MUI elements
- DI pattern: Manual, explicit DI in `main.go` — no magic containers
- Repository pattern: Interface-based in `internal/repository/` — decoupled from GORM
- Middleware: Auth, CORS, Logging registered in `main.go` via `middlewares` package

**Note:** New feature development extends this baseline. No re-initialization required.
The first implementation stories should address the open questions from the Project Context
Analysis (deployment topology, multi-tenancy model, migration tooling) before new domain
modules are added.

## Core Architectural Decisions

### Decision Priority Analysis

**Critical Decisions (Block Implementation):**
- Schema migration tooling: golang-migrate
- Soft/hard delete strategy: soft delete on all business entities
- Authorization model: Hybrid RBAC + resource-scoped UseCase checks
- API error envelope contract: structured `{code, message, details}`
- Multi-tenancy model: row-level tenancy via `office_id`
- Backend deployment topology: ECS Fargate
- `use client` boundary: feature-shell pattern

**Important Decisions (Shape Architecture):**
- Pagination convention: offset-based `page`/`limit`
- Caching: TanStack Query client-side only (defer Redis)
- Cognito token refresh: client-side Axios interceptor
- API versioning: URL path (`/api/v1/`)
- External integration pattern: synchronous HTTP with adapter interface
- Frontend error strategy: route-level `error.tsx` + TanStack Query `onError` -> ToastMessage
- Database hosting: Amazon RDS PostgreSQL
- Environment config: Secrets Manager (secrets) + ECS Task Definition (non-sensitive config)
- Observability: CloudWatch Logs + Metrics (X-Ray deferred)

**Deferred Decisions (Post-MVP):**
- Redis caching: defer until DB read bottlenecks are profiled
- Zustand: add only if cross-component UI state need emerges
- X-Ray distributed tracing: add when multi-service tracing is warranted
- Separate RDS per country: revisit if Vietnam data residency regulations require it
- Rate limiting: defer to API Gateway level pending topology confirmation;
  fallback to Echo middleware if deploying via ALB

### Data Architecture

- **Migration tooling:** golang-migrate — file-based SQL migrations, full SQL control,
  no lock-in. AutoMigrate is prohibited in production environments.
- **Soft delete strategy:** `gorm.Model` (with `DeletedAt`) on all business entities:
  Stock, Unit, User, Package, EventLog. Hard delete permitted only on pure config
  entities (DeviceType, Permission) that carry no audit trail dependency.
- **Pagination convention:** Offset-based `?page=1&limit=20` across all list endpoints.
  Applied consistently in all 8 domain modules. No cursor-based pagination unless a
  specific module demonstrates performance need.
- **Filtering convention:** Query parameters use snake_case field names matching the
  entity model (e.g., `?office_id=1&status=active`). Filtering logic lives in the
  repository layer, not the UseCase.
- **Caching strategy:** TanStack Query client-side stale-while-revalidate is the
  primary caching mechanism. No server-side cache (Redis) until DB read profiling
  demonstrates a bottleneck.
- **Multi-tenancy:** Row-level tenancy. An `offices` table is added; all business
  entities (Stock, Unit, User, Package, EventLog) carry an `office_id` foreign key.
  Repository layer enforces office scoping on all queries. UseCases receive
  `office_id` from the authenticated request context.

### Authentication & Security

- **AuthN:** Amazon Cognito. JWT Bearer token validated on every API request via
  JWKS public key set. No custom auth middleware.
- **AuthZ model:** Hybrid RBAC + resource-scoped checks. Users have roles (e.g.,
  Admin, Manager, Viewer) that gate coarse access. Fine-grained resource checks
  (e.g., office-scoped access) are enforced in specific UseCases, not at the
  middleware layer.
- **Token refresh (frontend):** Client-side only via Axios interceptor using
  `amazon-cognito-identity-js`. Server Components receive pre-validated tokens
  from the client context. No server-side token refresh.
- **Secrets management:** All secrets (DB credentials, Cognito client secret,
  KMS keys) stored in AWS Secrets Manager. ECS Task Definitions reference
  Secrets Manager ARNs — secrets are never inlined in task definitions or
  environment files.
- **Local dev AWS auth:** AWS CLI profiles (`~/.aws/credentials`) for backend
  development. LocalStack is optional for CI integration tests targeting AWS
  services. No hardcoded credentials under any circumstances.

### API & Communication Patterns

- **Versioning:** URL path versioning. All endpoints prefixed `/api/v1/`.
  Enables parallel v1/v2 operation during future migrations.
- **Error envelope:** Structured JSON — `{"code": "DOMAIN_ERROR_CODE",
  "message": "human readable string", "details": [...]}`. Machine-readable
  `code` values enable frontend i18n and stable TypeScript error type definitions.
  HTTP status codes follow REST conventions (400/401/403/404/422/500).
- **API documentation:** swaggo annotations on Echo handlers generate OpenAPI spec
  + Swagger UI. Spec is generated as part of the build process.
- **External integration pattern:** Synchronous HTTP calls wrapped behind an
  `ExternalServiceAdapter` interface in `internal/`. Adapter is injected via
  manual DI in `main.go`. Allows swapping to async (SQS) per integration without
  UseCase changes.
- **Rate limiting:** Deferred pending deployment topology confirmation. API Gateway
  rate limiting preferred if traffic routes through API Gateway; Echo middleware
  fallback if deploying via ALB directly.

### Frontend Architecture

- **`use client` boundary:** Feature-shell pattern. Each feature module has one
  top-level `*Client.tsx` shell component that owns MUI/forms/interactivity.
  Server Components fetch data and pass it as props to the shell. No `'use client'`
  inside shared `src/components/` unless the component is inherently interactive.
- **Client-side state:** `useState`/`useContext` for local UI state. No Zustand
  added preemptively — introduce only when a genuine cross-component UI state
  need is identified.
- **Error handling:** Route-level `error.tsx` catches rendering errors per route
  segment. API errors caught by TanStack Query `onError` callbacks and surfaced
  via the existing `ToastMessage` component. `ForbiddenMessage` for 403 responses.
- **Bundle optimization:** Default Next.js App Router code splitting. `@next/bundle-analyzer`
  added to `next.config.js` for development visibility. `next/dynamic` applied
  only to demonstrably heavy components (e.g., charting libraries).

### Infrastructure & Deployment

- **Backend hosting:** ECS Fargate. Long-running Go process with persistent pgx
  connection pool. No cold starts. Horizontal scaling via ECS service auto-scaling.
- **Database:** Amazon RDS PostgreSQL. Multi-AZ for production. Compatible with
  existing GORM/pgx v5 setup. Aurora considered only if read scaling is needed.
- **Environment config:** AWS Secrets Manager for all secrets (DB password, Cognito
  client secret, KMS key ARNs). Non-sensitive config (DB host, region, Cognito pool
  ID) injected as ECS Task Definition environment variables.
- **Observability:** CloudWatch Logs for all ECS tasks and Lambda. CloudWatch Metrics
  for ECS service health, RDS performance, and Lambda invocations. AWS X-Ray deferred
  until multi-service tracing is warranted.
- **CI/CD:** AWS CodeBuild with existing `buildspec.yml`. Go 1.24.0 build environment
  must match Lambda runtime exactly.

### Decision Impact Analysis

**Implementation Sequence (order matters):**
1. Add `offices` table and `office_id` FK migration (row-level tenancy foundation)
2. Choose and configure golang-migrate, write first migration
3. Define and document error envelope — generate frontend TypeScript error types
4. Define pagination interface in repository layer
5. Implement feature-shell `use client` pattern in first new frontend module
6. Configure swaggo on existing handlers, establish annotation convention
7. Add `@next/bundle-analyzer` to next.config.js

**Cross-Component Dependencies:**
- `office_id` on entities -> required by AuthZ UseCase checks -> required by
  repository query interfaces -> must precede any new domain module development
- Error envelope contract -> required by frontend TypeScript error types ->
  must precede story work that touches API boundaries
- golang-migrate setup -> required before any schema-changing story is written
- ECS Fargate topology confirmation -> unblocks pgx connection pool sizing decision

## Implementation Patterns & Consistency Rules

### Pattern Categories Defined

**13 conflict points identified** across naming, structure, format, and process categories.

### Naming Patterns

**Database (Go/GORM):**
- Tables: `snake_case` plural — `stocks`, `units`, `device_types`, `offices`
- Columns: `snake_case` — `office_id`, `created_at`, `deleted_at`
- Foreign keys: `{entity}_id` — `office_id`, `unit_id`, `stock_id`
- Indexes: `idx_{table}_{column(s)}` — `idx_stocks_office_id`
- Migration files: `{sequence}_{description}.up.sql` / `.down.sql` — `001_create_offices.up.sql`

**API Endpoints:**
- Resources: plural `snake_case` — `/api/v1/stocks`, `/api/v1/device_types`
- Route params: `:id` (Echo convention) — `/api/v1/stocks/:id`
- Query params: `snake_case` — `?office_id=1&page=1&limit=20`
- Custom headers: `X-` prefix — `X-Office-ID`

**Go (Backend):**
- Files: `snake_case` — `stock_handler.go`, `stock_usecase.go`, `stock_repository.go`
- Exported symbols: `PascalCase` — `StockHandler`, `StockUseCase`
- Interfaces: noun, no `I` prefix — `StockRepository`, `StockUseCase`
- Test files: same package, `_test.go` suffix — `stock_usecase_test.go`

**TypeScript (Frontend):**
- Component files: `PascalCase.tsx` — `StockListClient.tsx`, `StockForm.tsx`
- Non-component files: `camelCase.ts` — `stockApi.ts`, `useStockList.ts`
- Interfaces/types: `PascalCase` — `Stock`, `StockListResponse`
- Variables/functions: `camelCase` — `officeId`, `fetchStocks`
- Import alias: `@/*` for all internal imports — never relative paths crossing feature boundaries

### Structure Patterns

**Backend (`iot-management-api`):**
```
internal/
  handler/{module}/     # Echo handlers — HTTP only, no business logic
  usecase/{module}/     # Business logic — no HTTP, no GORM
  repository/{module}/  # GORM queries — no business logic
  repository/models/    # GORM model structs
  repository/migration/ # golang-migrate SQL files
  middleware/           # Cross-cutting Echo middleware
pkg/                    # Shared utilities (no domain logic)
cmd/                    # main.go entrypoint
```

**Frontend (`iot-management-admin`):**
```
src/
  {feature}/            # e.g., src/stock/, src/unit/
    {Feature}Client.tsx # Top-level 'use client' shell
    components/         # Feature-specific components
    hooks/              # Feature-specific TanStack Query hooks
    api.ts              # Axios calls for this feature
    types.ts            # TypeScript interfaces for this feature
  components/           # Truly shared components only
  libs/
    models/             # Global API response types — no `any`
    react-query.ts      # TanStack Query client config
  utils/                # Stateless pure utility functions
```

**Tests:**
- Backend: co-located, same package — `stock_usecase_test.go` alongside `stock_usecase.go`
- Frontend: co-located — `StockForm.test.tsx` alongside `StockForm.tsx`

### Format Patterns

**API Response envelope:**
```json
// Success (list)
{ "data": [...], "page": 1, "limit": 20, "total": 150 }

// Success (single)
{ "data": { ... } }

// Error
{ "code": "STOCK_NOT_FOUND", "message": "Stock with ID 42 not found", "details": [] }
```

**JSON field naming:** `snake_case` in all API payloads (matches Go struct tags, GORM columns).
Frontend maps via TypeScript interfaces. Do not use `camelCase` in API responses.

**Date/time format:** ISO 8601 UTC strings in all API responses — `"2026-06-02T08:30:00Z"`.
Frontend formats for display. Never send epoch timestamps or pre-formatted strings from the API.

**Null handling:** Use JSON `null` for absent optional fields. Never omit optional fields —
absence vs null must be distinguishable.

**Boolean:** `true`/`false` only. Never `1`/`0` or `"yes"`/`"no"`.

### Process Patterns

**Error handling (backend):**
```go
// UseCase returns domain errors — never HTTP status codes
type DomainError struct {
    Code    string
    Message string
    Details []string
}
// Handler is the ONLY layer that maps DomainError to HTTP response
```

**Error handling (frontend):**
- API errors: caught by TanStack Query `onError` -> `ToastMessage`
- 403 responses: render `ForbiddenMessage` component
- Route-level crashes: `error.tsx` per route segment
- Never swallow errors silently

**Loading states:**
- Use TanStack Query `isLoading`/`isFetching` — do not manage loading state manually
- Global transitions: `GlobalLoader` or `CenterCircularProgress` (existing components)
- Never show stale data without a loading indicator during refetch

**Timezone handling:**
```go
// Always store and return UTC from the API
// Convert to Asia/Yangon only for display/business-rule calculations
// Use a Clock interface for testability — never call time.Now() directly in business logic
type Clock interface {
    Now() time.Time
}
```

**EventLog writes:**
- EventLog insert must be in the same database transaction as the parent operation
- If EventLog insert fails, the parent transaction rolls back — never swallow EventLog errors
- UseCases are responsible for calling EventLog — Handlers never write to EventLog directly

**`office_id` scoping:**
- Extract `office_id` from authenticated JWT claims in middleware
- Pass as part of request context — never accept `office_id` as a user-supplied query parameter
- All repository list/get methods accept `officeID` as a required parameter
- No office-unscoped queries permitted on business entities

### Enforcement Guidelines

**All AI agents MUST:**
- Follow Handler -> UseCase -> Repository chain — no layer bypassing
- Use `@/*` import alias — no relative cross-feature imports
- Return `snake_case` JSON from all API endpoints
- Accept `officeID` in all repository methods for business entities
- Wrap EventLog writes in the parent transaction
- Use the `Clock` interface for any time-sensitive logic
- Run `go fmt` + `go vet` (backend) and `next lint` (frontend) before marking any story done

**Anti-patterns (never do these):**
- Handler calling a Repository directly
- UseCase importing `echo` or any HTTP package
- Frontend `any` type on API response shapes
- `time.Now()` called directly in a UseCase or Repository
- Hardcoded `office_id` values in queries
- `gorm.AutoMigrate()` called anywhere in production code

## Project Structure & Boundaries

### Complete Project Directory Structure

```
iot-management-app/
├── docs/                                   # AI-optimized project documentation
├── _bmad-output/                           # BMad workflow artifacts
│
├── iot-management-admin/                   # Frontend (Next.js 13.5 App Router)
│   ├── .env.example
│   ├── next.config.js                      # @next/bundle-analyzer configured here
│   ├── tsconfig.json                       # strict: true
│   ├── vitest.config.ts
│   ├── public/
│   └── src/
│       ├── app/
│       │   ├── layout.tsx                  # Emotion cache, GlobalLoader
│       │   ├── (auth)/                     # Unauthenticated routes
│       │   │   └── login/
│       │   │       └── page.tsx
│       │   └── (root)/                     # Authenticated routes
│       │       ├── layout.tsx              # Sidebar + auth guard
│       │       ├── error.tsx               # Route-level error boundary
│       │       ├── loading.tsx
│       │       ├── dashboard/page.tsx
│       │       ├── stocks/
│       │       │   ├── page.tsx            # Server Component (data fetch)
│       │       │   └── error.tsx
│       │       ├── units/
│       │       ├── device-types/
│       │       ├── packages/
│       │       ├── permissions/
│       │       └── users/
│       ├── stock/                          # Stock feature module
│       │   ├── StockListClient.tsx         # 'use client' shell
│       │   ├── components/
│       │   │   ├── StockForm.tsx
│       │   │   ├── StockForm.test.tsx
│       │   │   └── StockTable.tsx
│       │   ├── hooks/
│       │   │   └── useStockList.ts         # TanStack Query hooks
│       │   ├── api.ts                      # Axios calls
│       │   └── types.ts                    # Stock TypeScript interfaces
│       ├── unit/                           # Unit feature module (same shape)
│       ├── device-type/
│       ├── package/
│       ├── permission/
│       ├── user/
│       ├── components/                     # Truly shared components only
│       │   ├── CustomButton.tsx
│       │   ├── CustomTextField.tsx
│       │   ├── ReactTable.tsx
│       │   ├── GlobalLoader.tsx
│       │   ├── ToastMessage.tsx
│       │   └── ForbiddenMessage.tsx
│       ├── context/                        # React Context providers
│       ├── hooks/                          # Truly global hooks
│       ├── libs/
│       │   ├── models/                     # Global API response types (no `any`)
│       │   │   ├── stock.ts
│       │   │   ├── unit.ts
│       │   │   └── errors.ts               # Error envelope type
│       │   ├── react-query.ts              # TanStack Query client config
│       │   └── axios.ts                    # Axios instance + interceptors (token refresh)
│       ├── theme/
│       │   ├── theme.ts
│       │   └── styles.ts
│       └── utils/                          # Stateless pure utilities
│
├── iot-management-api/                     # Backend (Go 1.24 / Echo v4)
│   ├── .env.example
│   ├── docker-compose.yaml                 # Local PostgreSQL
│   ├── buildspec.yml                       # AWS CodeBuild
│   ├── main.go                             # DI wiring, middleware registration
│   ├── api/
│   │   └── middlewares/                    # Echo middleware (auth, CORS, logging)
│   │       └── auth.go                     # JWT validation + office_id extraction
│   ├── internal/
│   │   ├── handler/
│   │   │   ├── stock/
│   │   │   │   ├── handler.go              # Echo handlers (HTTP only)
│   │   │   │   └── handler_test.go
│   │   │   ├── unit/
│   │   │   ├── device_type/
│   │   │   ├── package/
│   │   │   ├── permission/
│   │   │   └── user/
│   │   ├── usecase/
│   │   │   ├── stock/
│   │   │   │   ├── usecase.go              # Business logic (no HTTP, no GORM)
│   │   │   │   └── usecase_test.go
│   │   │   ├── unit/
│   │   │   ├── device_type/
│   │   │   ├── package/
│   │   │   ├── permission/
│   │   │   └── user/
│   │   ├── repository/
│   │   │   ├── models/                     # GORM model structs
│   │   │   │   ├── stock.go
│   │   │   │   ├── unit.go
│   │   │   │   ├── device_type.go
│   │   │   │   ├── package.go
│   │   │   │   ├── permission.go
│   │   │   │   ├── user.go
│   │   │   │   ├── event_log.go
│   │   │   │   └── office.go               # NEW: row-level tenancy
│   │   │   ├── migration/                  # golang-migrate SQL files
│   │   │   │   ├── 001_create_offices.up.sql
│   │   │   │   ├── 001_create_offices.down.sql
│   │   │   │   └── ...
│   │   │   ├── stock/
│   │   │   │   ├── repository.go           # GORM queries (officeID required)
│   │   │   │   └── repository_test.go
│   │   │   ├── unit/
│   │   │   ├── device_type/
│   │   │   ├── package/
│   │   │   ├── permission/
│   │   │   ├── user/
│   │   │   ├── event_log/
│   │   │   └── office/
│   │   └── routes/                         # Echo route registration
│   └── pkg/
│       ├── cognito/                        # Cognito JWT validation (JWKS)
│       ├── aws/                            # AWS SDK v2 helpers
│       ├── clock/                          # Clock interface + real/test impl
│       │   └── clock.go
│       └── errors/                         # DomainError type + error codes
│           └── errors.go
│
└── iot-management-cognito-custom-message-sender/   # AWS Lambda (Go 1.24)
    ├── buildspec.yml
    └── cmd/
        └── functions/
            └── main.go
```

### Architectural Boundaries

**API Boundary:**
- All external traffic enters via `/api/v1/` prefix
- Auth middleware runs before all authenticated routes — extracts JWT, validates via
  Cognito JWKS, injects `office_id` into Echo context
- No handler may call a repository directly — must go through a UseCase interface

**Component Boundaries (Frontend):**
- `src/{feature}/` owns all UI logic for that domain — no cross-feature component imports
- `src/components/` is for shared primitives only — if a component references domain
  types, it belongs in the feature folder
- `src/libs/models/` is the single source of truth for API response TypeScript types

**Data Boundaries:**
- All DB writes to business entities must include `office_id`
- EventLog writes are transactional — co-committed with the parent operation
- Migrations are the only mechanism for schema changes — no GORM AutoMigrate in production
- All timestamps stored as UTC; `pkg/clock/` provides the `Clock` interface for time injection

### Domain to Structure Mapping

| Domain | Backend handler | Backend usecase | Backend repo | Frontend module |
|---|---|---|---|---|
| Stock | `internal/handler/stock/` | `internal/usecase/stock/` | `internal/repository/stock/` | `src/stock/` |
| Unit | `internal/handler/unit/` | `internal/usecase/unit/` | `internal/repository/unit/` | `src/unit/` |
| Device Type | `internal/handler/device_type/` | `internal/usecase/device_type/` | `internal/repository/device_type/` | `src/device-type/` |
| Package | `internal/handler/package/` | `internal/usecase/package/` | `internal/repository/package/` | `src/package/` |
| Permission | `internal/handler/permission/` | `internal/usecase/permission/` | `internal/repository/permission/` | `src/permission/` |
| User | `internal/handler/user/` | `internal/usecase/user/` | `internal/repository/user/` | `src/user/` |
| EventLog | — | (called from all UseCases) | `internal/repository/event_log/` | — |
| Auth | `api/middlewares/auth.go` | — | — | `src/app/(auth)/` |
| Office (new) | — | (injected via context) | `internal/repository/office/` | — |

### Integration Points

**Internal data flow:**
```
Browser -> Next.js Server Component (fetch) -> Axios -> /api/v1/*
  -> Echo router -> auth middleware (JWT + office_id)
  -> Handler -> UseCase -> Repository -> PostgreSQL (RDS)
                        -> EventLog (same tx)
```

**External integrations:**
- Cognito: JWT issuance (frontend) + JWKS validation (backend `pkg/cognito/`)
- Secrets Manager: DB credentials + KMS key ARNs (resolved at ECS task startup)
- Lambda: Cognito custom message sender — triggered by Cognito events, not by the API
- CodeBuild: CI/CD for both services via separate `buildspec.yml` files
- RDS PostgreSQL: sole persistent store, accessed only by `iot-management-api`

## Architecture Validation Results

### Coherence Validation

**Decision Compatibility:** All technology choices are mutually compatible. Go 1.24 + Echo v4
+ GORM/pgx v5 + PostgreSQL is a proven stack with no version conflicts. Next.js 13.5 App
Router + MUI v6 + TanStack Query v5 + React Hook Form v7 are compatible and already in
production. The `office_id` row-level tenancy model is compatible with GORM soft delete
(`DeletedAt`) — both use struct embedding without conflict.

**Pattern Consistency:** The feature-shell `'use client'` pattern aligns with MUI v6
requirements. The `Clock` interface pattern is consistent with `testify/mock`. The
`DomainError` struct aligns with the structured error envelope. Handler-only HTTP mapping
rule is consistent with Clean Architecture.

**Structure Alignment:** Directory structure directly reflects Handler/UseCase/Repository
layers. `pkg/clock/` and `pkg/errors/` are correctly placed as shared utilities.
`internal/repository/migration/` is correct for golang-migrate.

**Coherence note:** Existing source tree shows `internal/handlers/` (plural) but patterns
specify `internal/handler/` (singular). Confirm actual codebase convention before writing
new modules.

### Requirements Coverage Validation

**Functional Requirements Coverage:**

| Domain | Handler | UseCase | Repository | Frontend | Status |
|---|---|---|---|---|---|
| Stock | defined | defined | defined | defined | covered |
| Unit | defined | defined | defined | defined | covered |
| Device Type | defined | defined | defined | defined | covered |
| Package | defined | defined | defined | defined | covered |
| Permission | defined | defined | defined | defined | covered |
| User | defined | defined | defined | defined | covered |
| EventLog | write-only | all UseCases | defined | — | covered |
| Auth | middleware | — | — | (auth) route | covered |
| Office (new) | via context | — | defined | — | covered |

**NFR Coverage:**
- Security: Cognito JWT + JWKS, Secrets Manager ARN refs, no hardcoded credentials — covered
- Data integrity: Clean Architecture enforced by pattern rules — covered
- Timezone: `Clock` interface + UTC storage + Asia/Yangon display rule — covered
- Type safety: strict TS, `src/libs/models/` single source of truth, no `any` — covered
- Observability: CloudWatch Logs + EventLog audit trail — covered
- Multi-tenancy: `office_id` FK + repository-layer enforcement — covered

**Open Questions remaining from Step 2:**
- Q1 (deployment topology): answered — ECS Fargate
- Q2 (multi-tenancy model): answered — row-level tenancy via `office_id`
- Q3 (Vietnam data residency): open — check with Legal/Data Protection
- Q4 (Unit business definition): open — validate with fleet operations lead
- Q5 (EventLog financial use): partially answered — audit-only for now; revisit if Easy Lease/PLUS+ consume it
- Q6 (external integrations): open — revisit when InnoSights scope is confirmed

### Implementation Readiness Validation

**Decision completeness:** All 19 decisions (7 critical, 12 important) documented with
rationale. 5 decisions explicitly deferred with conditions for revisiting. No blocking
unknowns remain for starting implementation.

**Structure completeness:** Complete directory tree defined for all three sub-projects.
All 9 domain modules mapped to specific paths. Integration data flow documented end-to-end.

**Pattern completeness:** 13 conflict points addressed. Naming, structure, format, process,
and enforcement rules specified. Anti-patterns explicitly listed.

### Gap Analysis

**Important Gaps:**
- `internal/handler/` vs `internal/handlers/` — singular vs plural needs confirmation
  against actual codebase before new modules are written
- `pkg/clock/` and `pkg/errors/` packages do not yet exist — must be created as the
  first infrastructure story
- golang-migrate not yet installed/configured — first schema-changing story blocked until done

**Nice-to-Have Gaps:**
- swaggo OpenAPI annotation convention not yet demonstrated with an example handler
- Vietnam data residency and InnoSights integration remain open questions for future
  architectural review

### Architecture Completeness Checklist

**Requirements Analysis**
- [x] Project context thoroughly analyzed
- [x] Scale and complexity assessed
- [x] Technical constraints identified
- [x] Cross-cutting concerns mapped

**Architectural Decisions**
- [x] Critical decisions documented with versions
- [x] Technology stack fully specified
- [x] Integration patterns defined
- [x] Performance considerations addressed

**Implementation Patterns**
- [x] Naming conventions established
- [x] Structure patterns defined
- [x] Communication patterns specified
- [x] Process patterns documented

**Project Structure**
- [x] Complete directory structure defined
- [x] Component boundaries established
- [x] Integration points mapped
- [x] Requirements to structure mapping complete

### Architecture Readiness Assessment

**Overall Status:** READY FOR IMPLEMENTATION

**Confidence Level:** High — brownfield project with existing proven stack; architecture
documents and formalizes what is already in production, plus targeted new decisions
(row-level tenancy, migration tooling, error envelope, office_id scoping).

**Key Strengths:**
- All architectural decisions grounded in the existing working codebase
- Clean Architecture layering already enforced — no greenfield risk
- Row-level tenancy via `office_id` is a minimal, low-risk addition to the existing schema
- All 13 AI agent conflict points explicitly addressed with rules and anti-patterns

**Areas for Future Enhancement:**
- Vietnam data residency: revisit if legal requirements mandate separate RDS instance
- InnoSights integration: requires architectural addendum when integration scope is confirmed
- `handler/` vs `handlers/` directory naming: confirm and align before new modules are written
- EventLog financial use: revisit NFR classification if EventLog feeds Easy Lease or PLUS+ workflows

### Implementation Handoff

**AI Agent Guidelines:**
- Read this document before implementing any story
- Follow Handler -> UseCase -> Repository — no exceptions
- All new business entities require `office_id` FK
- Use `pkg/clock/` for time, `pkg/errors/` for domain errors — create these packages first
- Run `go fmt`, `go vet`, `next lint` before marking any story done

**First Implementation Priority:**
1. Create `pkg/clock/` and `pkg/errors/` packages
2. Install and configure golang-migrate; write `001_create_offices.up.sql`
3. Define error envelope TypeScript types in `src/libs/models/errors.ts`
4. Add `office_id` FK to all existing business entity tables via migration
