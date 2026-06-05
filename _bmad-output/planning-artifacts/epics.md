---
stepsCompleted: [1, 2, 3, 4]
status: 'complete'
completedAt: '2026-06-02'
inputDocuments:
  - _bmad-output/planning-artifacts/architecture.md
  - _bmad-output/planning-artifacts/ux-designs/ux-iot-management-app-2026-06-01/DESIGN.md
  - _bmad-output/planning-artifacts/ux-designs/ux-iot-management-app-2026-06-01/EXPERIENCE.md
  - _bmad-output/project-context.md
  - docs/project-overview.md
  - docs/data-models-api.md
  - docs/api-contracts-api.md
  - docs/integration-architecture.md
---

# iot-management-app - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for iot-management-app, decomposing the requirements from the Architecture, UX Design, and project knowledge into implementable stories.

## Requirements Inventory

### Functional Requirements

FR1: The system must manage IoT hardware inventory (Stocks) — create, read, update, soft-delete stock records scoped by office.
FR2: The system must track IoT device types (DeviceType) — create, read, update, hard-delete device type records.
FR3: The system must manage deployment units/sites (Units) — create, read, update, soft-delete unit records scoped by office.
FR4: The system must manage service packages and contracts (Packages) — create, read, update, soft-delete package records scoped by office.
FR5: The system must manage users and their access (Users) — create, read, update, soft-delete user records scoped by office, integrated with Amazon Cognito.
FR6: The system must enforce granular access control (Permissions) — define and assign role-based permissions per user, hard-delete permitted.
FR7: The system must record an audit trail for all business entity operations (EventLog) — insert EventLog records transactionally with every create/update/delete on Stock, Unit, Package, User.
FR8: The system must authenticate users via Amazon Cognito — validate JWT Bearer tokens on all API requests, extract office_id from token claims.
FR9: The system must scope all business data by office — all queries on Stock, Unit, User, Package, EventLog must be filtered by office_id derived from the authenticated user's JWT.
FR10: The system must provide paginated, filterable list views for all 8 domain modules using offset-based pagination (?page=1&limit=20).
FR11: The system must send customized, encrypted notification messages via AWS Lambda triggered by Cognito events (e.g., user invitation emails).
FR12: The system must provide a Dashboard with high-level analytics and status summaries.
FR13: The system must provide an authenticated sidebar-driven navigation layout with route-level loading and error states.

### NonFunctional Requirements

NFR1: Security — all API endpoints require Cognito JWT validation; secrets stored in AWS Secrets Manager; no hardcoded credentials anywhere.
NFR2: Data integrity — Clean Architecture (Handler → UseCase → Repository) must be enforced with no layer bypassing; business logic only in UseCases.
NFR3: Timezone — all timestamps stored as UTC in the database; Asia/Yangon (UTC+6:30) conversion applied only at display/business-rule layer; Clock interface used for testable time logic.
NFR4: Type safety — TypeScript strict mode enforced; no `any` type on API response shapes; all API response types defined in `src/libs/models/`.
NFR5: Observability — CloudWatch Logs for all ECS tasks and Lambda; EventLog audit trail for all business entity mutations.
NFR6: Multi-tenancy — row-level tenancy via `office_id` FK on all business entities; repository layer enforces office scoping; office_id never accepted as a user-supplied query parameter.
NFR7: Error handling — structured error envelope `{code, message, details}` on all API error responses; frontend surfaces via ToastMessage (API errors) and error.tsx (render errors).
NFR8: Pagination — offset-based `?page=1&limit=20` convention across all list endpoints; response envelope `{data, page, limit, total}`.
NFR9: API versioning — all endpoints prefixed `/api/v1/`; snake_case JSON field naming in all API responses.
NFR10: Code quality — `go fmt` + `go vet` required before any backend story is marked done; `next lint` required before any frontend story is marked done.

### Additional Requirements

From Architecture — Infrastructure Setup (must be completed before domain feature work):
- Install and configure golang-migrate as the sole schema migration mechanism; GORM AutoMigrate is prohibited in production.
- Create `pkg/clock/` package with `Clock` interface and real/mock implementations before any time-sensitive business logic is written.
- Create `pkg/errors/` package with `DomainError` struct and domain error codes before any API handler is written.
- Create `src/libs/models/errors.ts` with TypeScript error envelope type before any frontend API integration is written.
- Add `offices` table and `office_id` FK migrations for all existing business entity tables (stocks, units, users, packages, event_logs) as the first schema story.
- Configure `@next/bundle-analyzer` in `next.config.js` for frontend bundle visibility.
- Configure swaggo on Echo handlers to generate OpenAPI spec + Swagger UI as part of the build process.
- Auth middleware must extract `office_id` from Cognito JWT claims and inject into Echo context before passing to handlers.
- Cognito token refresh handled client-side via Axios interceptor in `src/libs/axios.ts`.
- ECS Fargate deployment; Amazon RDS PostgreSQL Multi-AZ; AWS Secrets Manager for all secrets.
- Confirm `internal/handler/` vs `internal/handlers/` directory naming convention against actual codebase before writing new modules.

From Architecture — Feature-shell pattern:
- Each frontend feature module must have one top-level `*Client.tsx` shell component (e.g., `StockListClient.tsx`) that owns `'use client'` and MUI/forms/interactivity; Server Components above it fetch data and pass as props.

### UX Design Requirements

UX-DR1: Implement dual-theme color system — primary blue `#283C87` (light mode) and alert orange `#F18221` (dark mode) applied consistently via MUI theme tokens; no hardcoded hex values in components.
UX-DR2: Standardize form layout — all management forms use 380px fixed width with 32px (4-unit) vertical rhythm between form groups; inputs use outlined variant with `paper.main` background.
UX-DR3: Implement `CustomButton` component — contained, primary color, width:auto, with 14% opacity hover overlay; used as the standard action button across all modules.
UX-DR4: Implement `CustomTextField` component — outlined variant, floating MUI labels, `paper.main` background on tertiary surfaces; used across all form inputs.
UX-DR5: Implement `ReactTable` component — clean minimal borders, bottom-aligned primary-color pagination buttons; support global filter and per-column filters in headers; action cell pattern (Edit/Delete/View) standardized per row.
UX-DR6: Implement sidebar-driven navigation layout — persistent sidebar with Dashboard, Inventory/Stocks, Units/Sites, Users/Permissions sections; authenticated route layout in `src/app/(root)/layout.tsx`.
UX-DR7: Implement `GlobalLoader` / `CenterCircularProgress` — used during async route transitions and data fetching; integrated with Next.js `loading.tsx` at route level.
UX-DR8: Implement `ToastMessage` component — transient feedback on API success/error; `ForbiddenMessage` for 403 unauthorized access responses.
UX-DR9: Implement Framer Motion entry animations — smooth element entry transitions on list/table views; applied consistently across feature modules.
UX-DR10: Implement route-level `error.tsx` boundaries — per route segment in `src/app/(root)/`; distinct from API error handling (ToastMessage).

### FR Coverage Map

```
FR1  → Epic 5 — Stock CRUD + audit
FR2  → Epic 4 — DeviceType reference data CRUD
FR3  → Epic 6 — Unit/site CRUD + audit
FR4  → Epic 7 — Package/contract CRUD + audit
FR5  → Epic 8a — User CRUD + Cognito integration + audit
FR6  → Epic 8b — RBAC permission assignment + enforcement
FR7  → Epics 5, 6, 7, 8a — EventLog per domain
FR8  → Epic 1 (middleware) + Epic 2 (auth flow) + Epic 8b (AuthZ enforcement)
FR9  → Epic 1 (offices table + office_id FK migrations)
FR10 → Epic 3 (ReactTable) + Epics 4–8a (per-module list views)
FR11 → Epic 8a — Cognito Lambda custom message sender
FR12 → Epic 2 — Dashboard shell
FR13 → Epic 2 — Sidebar layout + route states

NFR1–NFR10   → Epic 1 (foundational) + enforced across Epics 2–8b
UX-DR1       → Epic 2 — dual-theme color system
UX-DR2–DR5   → Epic 3 — shared component library
UX-DR6–DR10  → Epic 2 — navigation layout
Additional Arch Requirements → Epic 1
```

## Epic List

### Epic 1: Foundation Infrastructure
All shared packages, migration tooling, office tenancy scaffolding, auth middleware, and API contracts are in place — every subsequent epic builds on this without rework.
**FRs covered:** FR8 (partial — auth middleware + office_id extraction), FR9 (offices table + office_id FK migrations), NFR1–NFR10, all Additional Architecture Requirements
**Note:** Developer tooling stories (swaggo, bundle analyzer) are lower-priority within this epic — core infrastructure (migrations, pkg/, auth middleware, office_id FK) must ship first.

### Epic 2: Authenticated Navigation & Layout
Fleet staff can sign in via Cognito, land on a sidebar-driven layout, and navigate between sections with proper loading, error, and permission-gated nav states.
**FRs covered:** FR8 (full Cognito auth flow + token refresh), FR12 (Dashboard shell), FR13 (sidebar layout + route states)
**UX-DRs covered:** UX-DR1 (dual-theme color system), UX-DR6 (sidebar), UX-DR7 (GlobalLoader), UX-DR8 (ToastMessage/ForbiddenMessage), UX-DR9 (Framer Motion), UX-DR10 (error.tsx boundaries)

### Epic 3: Shared UI Component Library
Fleet staff interact with a consistent, branded interface — ReactTable, CustomButton, CustomTextField with stable exported TypeScript contracts consumed by all domain feature modules.
**FRs covered:** FR10 (ReactTable with pagination/filtering as reusable component)
**UX-DRs covered:** UX-DR2 (form layout), UX-DR3 (CustomButton), UX-DR4 (CustomTextField), UX-DR5 (ReactTable)
**Gate:** Epic 3 AC must include exported types for ReactTable, CustomButton, CustomTextField before Epic 4 starts.

### Epic 4: Device Type Management
Fleet administrators can manage the hardware device type catalogue — the reference data that classifies all IoT equipment.
**FRs covered:** FR2 (DeviceType CRUD)
**Note:** No office scoping, hard delete. Simplest module — validates handler/usecase/repository/frontend pattern before Epics 5–7.

### Epic 5: Stock/Inventory Management
Fleet operations staff can track and manage IoT hardware inventory within their office — with full audit trail.
**FRs covered:** FR1 (Stock CRUD), FR7 (EventLog for Stock), FR10 (paginated/filtered list)
**Dependency:** Epic 4 migration applied and DeviceType repository interface importable (FK constraint).

### Epic 6: Unit/Site Management
Fleet operations staff can manage deployment units and sites, scoped to their office — with full audit trail.
**FRs covered:** FR3 (Unit CRUD), FR7 (EventLog for Unit), FR10 (paginated/filtered list)
**Dependency:** Verify ERD for Stock→Unit FK before sequencing.

### Epic 7: Package & Contract Management
Fleet operations staff can manage service packages and contracts, scoped to their office — with full audit trail.
**FRs covered:** FR4 (Package CRUD), FR7 (EventLog for Package), FR10 (paginated/filtered list)

### Epic 8a: User Management & Cognito Invitation
Fleet administrators can manage system users, invite new staff via Cognito email, and soft-delete users — all scoped by office.
**FRs covered:** FR5 (User CRUD), FR7 (EventLog for User), FR10 (paginated/filtered list), FR11 (Cognito custom message sender — invitation email)

### Epic 8b: RBAC & Permission Enforcement
Fleet administrators can assign roles and permissions per user; the system enforces access control across all domain modules via retroactive middleware guards on Epics 4–7 handlers.
**FRs covered:** FR6 (Permission RBAC assignment), FR8 (AuthZ — role enforcement), FR9 (office-scoped permission checks)
**Note:** Includes a retroactive pass to add RequirePermission middleware to all handlers from Epics 4–7. Budget this pass explicitly in story estimation.

---

## Epic 1: Foundation Infrastructure

All shared packages, migration tooling, office tenancy scaffolding, auth middleware, and API contracts are in place — every subsequent epic builds on this without rework.

### Story 1.1: Backend Shared Packages (Clock, Errors, Migration Tooling)

As a **backend developer**,
I want the `pkg/clock/` and `pkg/errors/` packages created and golang-migrate installed and configured,
So that all subsequent backend stories have testable time logic, a consistent domain error type, and a safe migration workflow.

**Acceptance Criteria:**

**Given** the iot-management-api project
**When** Story 1.1 is complete
**Then** `pkg/clock/clock.go` exports a `Clock` interface with `Now() time.Time`, a `RealClock` implementation, and a `MockClock` for tests
**And** `pkg/errors/errors.go` exports a `DomainError` struct with `Code string`, `Message string`, `Details []string` fields
**And** golang-migrate is added as a dependency in `go.mod` and a `Makefile` target exists for running migrations up/down
**And** `internal/repository/migration/` directory exists with a `README` documenting the migration naming convention (`{sequence}_{description}.up.sql`)
**And** `go fmt` and `go vet` pass with zero errors

### Story 1.2: Offices Table & office_id Migrations

As a **system administrator**,
I want all business entities scoped by office,
So that Myanmar and Vietnam office data is correctly isolated from the start.

**Acceptance Criteria:**

**Given** golang-migrate is configured (Story 1.1 complete)
**When** migrations are run
**Then** an `offices` table exists with `id`, `name`, `country`, `created_at`, `updated_at`, `deleted_at`
**And** `office_id` FK columns are added to `stocks`, `units`, `users`, `packages`, `event_logs` tables
**And** each FK has a corresponding index `idx_{table}_office_id`
**And** `.down.sql` files correctly reverse each migration
**And** `internal/repository/models/office.go` GORM model struct exists with `gorm.Model` embedded

### Story 1.3: Auth Middleware — JWT Validation & office_id Extraction

As a **fleet staff member**,
I want every API request to verify my identity and office membership,
So that I can only access data belonging to my office.

**Acceptance Criteria:**

**Given** a request arrives at any `/api/v1/` route
**When** the JWT Bearer token is missing or invalid
**Then** the API returns `401` with error envelope `{"code": "UNAUTHORIZED", "message": "...", "details": []}`
**And** given a valid Cognito JWT
**When** the token contains an `office_id` claim
**Then** the claim is extracted and injected into the Echo request context as `officeID`
**And** given a valid token with no `office_id` claim
**Then** the API returns `403` with `{"code": "FORBIDDEN", "message": "...", "details": []}`
**And** `go fmt` and `go vet` pass

### Story 1.4: API Error Envelope & Frontend TypeScript Types

As a **frontend developer**,
I want a stable, typed error contract between the API and the UI,
So that every feature module can handle API errors consistently without ad-hoc parsing.

**Acceptance Criteria:**

**Given** the error envelope spec `{"code": "...", "message": "...", "details": [...]}`
**When** Story 1.4 is complete
**Then** `src/libs/models/errors.ts` exports an `ApiError` interface matching the envelope
**And** `src/libs/axios.ts` exports an Axios instance configured with the Cognito token refresh interceptor — on 401, it attempts one token refresh via `amazon-cognito-identity-js` before rejecting
**And** `next lint` passes with zero errors
**And** `src/libs/models/pagination.ts` exports `PaginatedResponse<T>` matching `{data: T[], page: number, limit: number, total: number}`

### Story 1.5: Developer Tooling (swaggo + Bundle Analyzer)

As a **developer**,
I want OpenAPI documentation auto-generated from handler annotations and bundle size visibility in the frontend build,
So that API contracts stay in sync with code and frontend performance regressions are caught early.

**Acceptance Criteria:**

**Given** the iot-management-api project
**When** the build runs
**Then** swaggo is configured and `swag init` generates `docs/swagger.json` and serves Swagger UI at `/swagger/index.html`
**And** given the iot-management-admin project
**When** `ANALYZE=true next build` is run
**Then** `@next/bundle-analyzer` generates a bundle report without build errors
**And** `next.config.js` conditionally enables the analyzer only when `ANALYZE=true`

---

## Epic 2: Authenticated Navigation & Layout

Fleet staff can sign in via Cognito, land on a sidebar-driven layout, and navigate between sections with proper loading, error, and permission-aware nav states.

### Story 2.1: MUI Theme & Dual-Color System

As a **fleet staff member**,
I want the application to display a consistent branded color system in both light and dark mode,
So that the UI projects reliability and is visually appropriate for both office and field use.

**Acceptance Criteria:**

**Given** the iot-management-admin project
**When** Story 2.1 is complete
**Then** `src/theme/theme.ts` defines an MUI theme with primary blue `#283C87` (light) and alert orange `#F18221` (dark) using MUI theme tokens — no hardcoded hex values in any component
**And** `src/theme/styles.ts` exports shared global style utilities
**And** the theme is provided at the root layout via MUI's `ThemeProvider` with Emotion cache configured in `src/app/layout.tsx` for SSR compatibility
**And** `next lint` passes

### Story 2.2: Login Page & Cognito Authentication Flow

As a **fleet staff member**,
I want to sign in with my Cognito credentials on a branded login page,
So that I can access the management system securely.

**Acceptance Criteria:**

**Given** I navigate to the app unauthenticated
**When** I land on `/login`
**Then** a login form renders with email and password fields using `CustomTextField` (from Story 2.1 theme baseline) and a submit button
**And** given valid credentials
**When** I submit the form
**Then** Cognito authenticates me, a JWT is stored client-side, and I am redirected to `/dashboard`
**And** given invalid credentials
**When** I submit the form
**Then** a `ToastMessage` displays the error — login page remains
**And** `next lint` passes

### Story 2.3: Authenticated Layout — Sidebar Navigation & Route Guards

As a **fleet staff member**,
I want a persistent sidebar with navigation links and an auth guard protecting all management routes,
So that I can navigate the system and unauthenticated users are redirected to login.

**Acceptance Criteria:**

**Given** I am authenticated and visit any `(root)` route
**When** the page loads
**Then** `src/app/(root)/layout.tsx` renders a persistent sidebar with links to Dashboard, Stocks, Units, Device Types, Packages, Users/Permissions
**And** given I am not authenticated
**When** I visit any `(root)` route
**Then** I am redirected to `/login`
**And** the layout includes `src/app/(root)/loading.tsx` (renders `GlobalLoader`) and `src/app/(root)/error.tsx` (renders a route-level error boundary)
**And** `next lint` passes

### Story 2.4: Global Loading, Error & Forbidden States

As a **fleet staff member**,
I want clear feedback during page loads, unexpected errors, and unauthorized access attempts,
So that I always know what the system is doing and why access was denied.

**Acceptance Criteria:**

**Given** an async route transition is in progress
**When** Next.js triggers `loading.tsx`
**Then** `GlobalLoader` or `CenterCircularProgress` renders centrally
**And** given a rendering error occurs in a route segment
**When** Next.js triggers `error.tsx`
**Then** a user-friendly error message renders with a retry option
**And** given an API call returns `403`
**When** TanStack Query `onError` fires
**Then** `ForbiddenMessage` component renders in place of the content
**And** given any API call returns a non-403 error
**When** TanStack Query `onError` fires
**Then** `ToastMessage` displays the `ApiError.message` from the error envelope
**And** `next lint` passes

### Story 2.5: Dashboard Shell

As a **fleet staff member**,
I want a dashboard landing page after login,
So that I have a home screen to return to after navigating the system.

**Acceptance Criteria:**

**Given** I am authenticated and navigate to `/dashboard`
**When** the page loads
**Then** `src/app/(root)/dashboard/page.tsx` renders as a Server Component with a placeholder dashboard layout (heading, summary cards — static content acceptable at this stage)
**And** Framer Motion entry animation is applied to the dashboard content container
**And** `next lint` passes

---

## Epic 3: Shared UI Component Library

Fleet staff interact with a consistent, branded interface — ReactTable, CustomButton, CustomTextField with stable exported TypeScript contracts consumed by all domain feature modules.

### Story 3.1: CustomButton & CustomTextField Components

As a **fleet staff member**,
I want consistent, branded form controls across every management screen,
So that the application feels cohesive and interactions are predictable.

**Acceptance Criteria:**

**Given** Story 3.1 is complete
**When** `CustomButton` is rendered
**Then** it renders as an MUI contained button with primary theme color, auto width, and a 14% opacity hover overlay using theme tokens — no hardcoded hex values
**And** when `CustomTextField` is rendered
**Then** it renders as an MUI outlined text field with `paper.main` background, floating label, and 56px input height
**And** both components are exported from `src/components/CustomButton.tsx` and `src/components/CustomTextField.tsx` with TypeScript props interfaces
**And** `next lint` passes

### Story 3.2: ReactTable Component with Pagination, Filtering & Action Cells

As a **fleet staff member**,
I want a reusable data table with pagination, filtering, and standardized row actions,
So that every management list view works consistently and I can quickly find and act on records.

**Acceptance Criteria:**

**Given** `ReactTable` is rendered with a data array and column definitions
**When** the table loads
**Then** it renders rows with clean minimal borders and bottom-aligned primary-color pagination controls
**And** it accepts and renders a global filter input above the table
**And** it accepts per-column filter configuration in the column definitions
**And** it accepts an `actions` column configuration that renders Edit, Delete, and View icon buttons per row
**And** pagination is offset-based — accepts `page`, `limit`, `total` props and emits `onPageChange` and `onLimitChange` callbacks
**And** the component is exported from `src/components/ReactTable.tsx` with full TypeScript generic support (`ReactTable<T>`)
**And** `PaginatedResponse<T>` from `src/libs/models/pagination.ts` (Story 1.4) is used as the data prop type
**And** `next lint` passes

### Story 3.3: Form Layout Standards & Framer Motion Entry Animations

As a **fleet staff member**,
I want management forms to have consistent width and spacing, and list views to have smooth entry animations,
So that the interface feels polished and professional across all modules.

**Acceptance Criteria:**

**Given** Story 3.3 is complete
**When** a management form is rendered using the standard layout
**Then** the form container is 380px wide with 32px (4-unit) vertical rhythm between form groups — implemented as a reusable `FormLayout` wrapper in `src/components/FormLayout.tsx`
**And** when a list view or data table is rendered
**Then** the content container has a Framer Motion entry animation (fade-in + slight upward translate) via a reusable `AnimatedContainer` in `src/components/AnimatedContainer.tsx`
**And** both components export TypeScript props interfaces
**And** `next lint` passes

---

## Epic 4: Device Type Management

Fleet administrators can manage the hardware device type catalogue — the reference data that classifies all IoT equipment.

### Story 4.1: Device Type Backend — Model, Migration, Repository & UseCase

As a **fleet administrator**,
I want the backend to store and manage device type records,
So that hardware inventory can be categorized by device type.

**Acceptance Criteria:**

**Given** Story 4.1 is complete
**When** migrations are run
**Then** a `device_types` table exists with `id`, `name`, `description`, `created_at`, `updated_at` — no `deleted_at` (hard delete)
**And** `internal/repository/models/device_type.go` exports a `DeviceType` GORM struct (no soft delete)
**And** `internal/repository/device_type/repository.go` exports a `DeviceTypeRepository` interface with `List`, `GetByID`, `Create`, `Update`, `Delete` — all accept `ctx context.Context`
**And** `internal/usecase/device_type/usecase.go` exports a `DeviceTypeUseCase` interface and implementation — no GORM imports, no Echo imports
**And** `usecase_test.go` covers all five methods with `testify/mock`
**And** `go fmt` and `go vet` pass

### Story 4.2: Device Type API — Handler, Routes & swaggo Annotations

As a **fleet administrator**,
I want REST endpoints for device type management,
So that the frontend can create, read, update, and delete device types.

**Acceptance Criteria:**

**Given** Story 4.2 is complete
**When** the API is running
**Then** `GET /api/v1/device_types?page=1&limit=20` returns `PaginatedResponse<DeviceType>`
**And** `GET /api/v1/device_types/:id`, `POST /api/v1/device_types`, `PUT /api/v1/device_types/:id`, `DELETE /api/v1/device_types/:id` all function correctly
**And** all endpoints require valid JWT; error responses use the structured envelope
**And** all handlers have swaggo annotations; routes registered in `main.go`
**And** `handler_test.go` covers success and error cases
**And** `go fmt` and `go vet` pass

### Story 4.3: Device Type Frontend — List View

As a **fleet administrator**,
I want to view a paginated, filterable list of device types,
So that I can see all hardware categories at a glance.

**Acceptance Criteria:**

**Given** I navigate to `/device-types`
**When** the page loads
**Then** `DeviceTypeListClient.tsx` renders a `ReactTable` with columns: Name, Description, Actions (Edit, Delete)
**And** global filter and offset pagination work correctly
**And** `src/device-type/types.ts` defines `DeviceType` interface — no `any`
**And** loading uses TanStack Query `isLoading`; API errors surface via `ToastMessage`
**And** `next lint` passes

### Story 4.4: Device Type Frontend — Create & Edit Forms

As a **fleet administrator**,
I want to create new device types and edit existing ones via a standardized form,
So that I can keep the hardware catalogue up to date.

**Acceptance Criteria:**

**Given** I click "Create" or "Edit" on the device type list
**When** the form opens
**Then** `DeviceTypeForm` renders inside `FormLayout` with Name (required) and Description (optional) fields using `CustomTextField`
**And** React Hook Form + Yup validates on submit; successful create/update invalidates list cache and shows `ToastMessage`
**And** Edit pre-fills existing values; `DeviceTypeForm.test.tsx` exists
**And** `next lint` passes

### Story 4.5: Device Type Frontend — Delete Confirmation

As a **fleet administrator**,
I want to delete device types with a confirmation step,
So that I don't accidentally remove reference data.

**Acceptance Criteria:**

**Given** I click Delete on a device type row
**When** the confirmation dialog appears and I confirm
**Then** the API deletes the record, list cache is invalidated, and `ToastMessage` confirms
**And** given an API error
**Then** `ToastMessage` displays the error message
**And** given I cancel, no API call is made
**And** `next lint` passes

---

## Epic 5: Stock/Inventory Management

Fleet operations staff can track and manage IoT hardware inventory within their office — with full audit trail.

### Story 5.1: Stock Backend — Model, Migration, Repository & UseCase

As a **fleet operations staff member**,
I want the backend to store and manage stock records scoped by office,
So that inventory data is correctly isolated per office.

**Acceptance Criteria:**

**Given** Story 5.1 is complete and Epic 4 migrations have run
**When** migrations are run
**Then** a `stocks` table exists with `id`, `name`, `description`, `device_type_id` (FK), `office_id` (FK), `status`, `created_at`, `updated_at`, `deleted_at` (soft delete)
**And** `internal/repository/models/stock.go` exports a `Stock` GORM struct with `gorm.Model` embedded
**And** `internal/repository/stock/repository.go` exports a `StockRepository` interface — all list/get methods require `officeID` parameter
**And** `internal/usecase/stock/usecase.go` exports a `StockUseCase` interface and implementation — receives `officeID` from context, writes EventLog in the same transaction on create/update/delete
**And** `usecase_test.go` covers all methods with `testify/mock`; EventLog write is verified in mutation tests
**And** `go fmt` and `go vet` pass

### Story 5.2: Stock API — Handler, Routes & swaggo Annotations

As a **fleet operations staff member**,
I want REST endpoints for stock management,
So that the frontend can create, read, update, and soft-delete stock records.

**Acceptance Criteria:**

**Given** Story 5.2 is complete
**When** the API is running
**Then** `GET /api/v1/stocks?page=1&limit=20&office_id={from_context}` returns `PaginatedResponse<Stock>` filtered by the authenticated user's `officeID`
**And** `GET /api/v1/stocks/:id`, `POST /api/v1/stocks`, `PUT /api/v1/stocks/:id`, `DELETE /api/v1/stocks/:id` all function correctly with office scoping
**And** `office_id` is never accepted as a query parameter — always derived from JWT context
**And** all handlers have swaggo annotations; routes registered in `main.go`
**And** `handler_test.go` covers success, error, and office-scoping cases
**And** `go fmt` and `go vet` pass

### Story 5.3: Stock Frontend — List View

As a **fleet operations staff member**,
I want to view a paginated, filterable list of stock items for my office,
So that I can see my office's hardware inventory at a glance.

**Acceptance Criteria:**

**Given** I navigate to `/stocks`
**When** the page loads
**Then** `StockListClient.tsx` renders a `ReactTable` with columns: Name, Device Type, Status, Actions (Edit, Delete)
**And** global filter and offset pagination work correctly; only my office's records are shown
**And** `src/stock/types.ts` defines `Stock` interface — no `any`
**And** loading uses TanStack Query `isLoading`; API errors surface via `ToastMessage`
**And** `next lint` passes

### Story 5.4: Stock Frontend — Create & Edit Forms

As a **fleet operations staff member**,
I want to create and edit stock records via a standardized form,
So that I can keep my office's hardware inventory current.

**Acceptance Criteria:**

**Given** I click "Create" or "Edit" on the stock list
**When** the form opens
**Then** `StockForm` renders inside `FormLayout` with Name, Description, Status, and Device Type (dropdown populated from device types API) fields
**And** React Hook Form + Yup validates required fields; successful create/update invalidates list cache and shows `ToastMessage`
**And** Edit pre-fills existing values; `StockForm.test.tsx` exists
**And** `next lint` passes

### Story 5.5: Stock Frontend — Soft Delete

As a **fleet operations staff member**,
I want to retire stock records with a confirmation step,
So that historical inventory data is preserved in the audit trail.

**Acceptance Criteria:**

**Given** I click Delete on a stock row
**When** the confirmation dialog appears and I confirm
**Then** the API soft-deletes the record (`deleted_at` is set), list cache is invalidated, and `ToastMessage` confirms
**And** the deleted record no longer appears in the active list
**And** given I cancel, no API call is made
**And** `next lint` passes

---

## Epic 6: Unit/Site Management

Fleet operations staff can manage deployment units and sites, scoped to their office — with full audit trail.

### Story 6.1: Unit Backend — Model, Migration, Repository & UseCase

As a **fleet operations staff member**,
I want the backend to store and manage unit records scoped by office,
So that deployment site data is correctly isolated per office.

**Acceptance Criteria:**

**Given** Story 6.1 is complete
**When** migrations are run
**Then** a `units` table exists with `id`, `name`, `description`, `office_id` (FK), `status`, `created_at`, `updated_at`, `deleted_at`
**And** `internal/repository/models/unit.go` exports a `Unit` GORM struct with `gorm.Model`
**And** `internal/repository/unit/repository.go` exports `UnitRepository` interface — all list/get methods require `officeID`
**And** `internal/usecase/unit/usecase.go` writes EventLog in the same transaction on create/update/delete
**And** `usecase_test.go` covers all methods; EventLog write verified in mutation tests
**And** `go fmt` and `go vet` pass

### Story 6.2: Unit API — Handler, Routes & swaggo Annotations

As a **fleet operations staff member**,
I want REST endpoints for unit management,
So that the frontend can create, read, update, and soft-delete unit records.

**Acceptance Criteria:**

**Given** Story 6.2 is complete
**When** the API is running
**Then** `GET /api/v1/units?page=1&limit=20` returns office-scoped `PaginatedResponse<Unit>`
**And** `GET /api/v1/units/:id`, `POST /api/v1/units`, `PUT /api/v1/units/:id`, `DELETE /api/v1/units/:id` all function with office scoping
**And** all handlers have swaggo annotations; routes registered in `main.go`
**And** `handler_test.go` covers success, error, and office-scoping cases
**And** `go fmt` and `go vet` pass

### Story 6.3: Unit Frontend — List View, Create, Edit & Delete

As a **fleet operations staff member**,
I want to view, create, edit, and soft-delete unit records for my office,
So that I can manage deployment sites from a single screen.

**Acceptance Criteria:**

**Given** I navigate to `/units`
**When** the page loads
**Then** `UnitListClient.tsx` renders a `ReactTable` with columns: Name, Description, Status, Actions (Edit, Delete)
**And** global filter and offset pagination work; only my office's records are shown
**And** Create/Edit form uses `FormLayout` + `CustomTextField` with React Hook Form + Yup validation
**And** Delete shows confirmation dialog; soft-delete preserves the record
**And** `src/unit/types.ts` defines `Unit` interface — no `any`
**And** all state uses TanStack Query; errors surface via `ToastMessage`
**And** `next lint` passes

---

## Epic 7: Package & Contract Management

Fleet operations staff can manage service packages and contracts, scoped to their office — with full audit trail.

### Story 7.1: Package Backend — Model, Migration, Repository & UseCase

As a **fleet operations staff member**,
I want the backend to store and manage package records scoped by office,
So that service contract data is correctly isolated per office.

**Acceptance Criteria:**

**Given** Story 7.1 is complete
**When** migrations are run
**Then** a `packages` table exists with `id`, `name`, `description`, `office_id` (FK), `status`, `created_at`, `updated_at`, `deleted_at`
**And** `internal/repository/models/package.go` exports a `Package` GORM struct with `gorm.Model`
**And** `internal/repository/package/repository.go` exports `PackageRepository` interface — all list/get methods require `officeID`
**And** `internal/usecase/package/usecase.go` writes EventLog in the same transaction on create/update/delete
**And** `usecase_test.go` covers all methods; EventLog write verified in mutation tests
**And** `go fmt` and `go vet` pass

### Story 7.2: Package API — Handler, Routes & swaggo Annotations

As a **fleet operations staff member**,
I want REST endpoints for package management,
So that the frontend can create, read, update, and soft-delete package records.

**Acceptance Criteria:**

**Given** Story 7.2 is complete
**When** the API is running
**Then** `GET /api/v1/packages?page=1&limit=20` returns office-scoped `PaginatedResponse<Package>`
**And** `GET /api/v1/packages/:id`, `POST /api/v1/packages`, `PUT /api/v1/packages/:id`, `DELETE /api/v1/packages/:id` all function with office scoping
**And** all handlers have swaggo annotations; routes registered in `main.go`
**And** `handler_test.go` covers success, error, and office-scoping cases
**And** `go fmt` and `go vet` pass

### Story 7.3: Package Frontend — List View, Create, Edit & Delete

As a **fleet operations staff member**,
I want to view, create, edit, and soft-delete package records for my office,
So that I can manage service contracts from a single screen.

**Acceptance Criteria:**

**Given** I navigate to `/packages`
**When** the page loads
**Then** `PackageListClient.tsx` renders a `ReactTable` with columns: Name, Description, Status, Actions (Edit, Delete)
**And** global filter and offset pagination work; only my office's records are shown
**And** Create/Edit form uses `FormLayout` + `CustomTextField` with React Hook Form + Yup validation
**And** Delete shows confirmation dialog; soft-delete preserves the record
**And** `src/package/types.ts` defines `Package` interface — no `any`
**And** all state uses TanStack Query; errors surface via `ToastMessage`
**And** `next lint` passes

---

## Epic 8a: User Management & Cognito Invitation

Fleet administrators can manage system users, invite new staff via Cognito email, and soft-delete users — all scoped by office.

### Story 8a.1: User Backend — Model, Migration, Repository & UseCase

As a **fleet administrator**,
I want the backend to store and manage user records scoped by office,
So that staff access is correctly isolated per office.

**Acceptance Criteria:**

**Given** Story 8a.1 is complete
**When** migrations are run
**Then** a `users` table exists with `id`, `cognito_sub`, `email`, `name`, `office_id` (FK), `created_at`, `updated_at`, `deleted_at`
**And** `internal/repository/models/user.go` exports a `User` GORM struct with `gorm.Model`
**And** `internal/repository/user/repository.go` exports `UserRepository` interface — all list/get methods require `officeID`
**And** `internal/usecase/user/usecase.go` writes EventLog in the same transaction on create/update/delete
**And** `usecase_test.go` covers all methods; EventLog write verified
**And** `go fmt` and `go vet` pass

### Story 8a.2: Cognito User Invitation — Backend

As a **fleet administrator**,
I want to invite new users to the system via email,
So that staff can be onboarded without manual Cognito console access.

**Acceptance Criteria:**

**Given** a `POST /api/v1/users/invite` request with a valid email and `officeID` from context
**When** the handler processes the request
**Then** it calls Cognito `AdminCreateUser` to create the user and trigger the custom message sender Lambda
**And** the created user record is saved to the `users` table with the correct `office_id`
**And** the Cognito `cognito_sub` is stored on the user record
**And** on Cognito or DB failure, the error is returned with the structured envelope
**And** `handler_test.go` covers success and Cognito error cases
**And** `go fmt` and `go vet` pass

### Story 8a.3: User API — Handler, Routes & swaggo Annotations

As a **fleet administrator**,
I want REST endpoints for user management,
So that the frontend can list, update, and soft-delete users.

**Acceptance Criteria:**

**Given** Story 8a.3 is complete
**When** the API is running
**Then** `GET /api/v1/users?page=1&limit=20` returns office-scoped `PaginatedResponse<User>`
**And** `GET /api/v1/users/:id`, `PUT /api/v1/users/:id`, `DELETE /api/v1/users/:id` all function with office scoping
**And** `POST /api/v1/users/invite` triggers Cognito invitation (Story 8a.2)
**And** all handlers have swaggo annotations; routes registered in `main.go`
**And** `go fmt` and `go vet` pass

### Story 8a.4: User Frontend — List View, Edit & Soft Delete

As a **fleet administrator**,
I want to view, edit, and soft-delete users in my office,
So that I can manage staff access from a single screen.

**Acceptance Criteria:**

**Given** I navigate to `/users`
**When** the page loads
**Then** `UserListClient.tsx` renders a `ReactTable` with columns: Name, Email, Status, Actions (Edit, Delete, Invite)
**And** global filter and offset pagination work; only my office's users are shown
**And** Edit form uses `FormLayout` + `CustomTextField` with React Hook Form + Yup validation
**And** Delete shows confirmation dialog; soft-delete preserves the record
**And** Invite action opens a form with email field and calls `POST /api/v1/users/invite`; success shows `ToastMessage`
**And** `src/user/types.ts` defines `User` interface — no `any`
**And** `next lint` passes

---

## Epic 8b: RBAC & Permission Enforcement

Fleet administrators can assign roles and permissions per user; the system enforces access control across all domain modules via middleware guards on all prior handlers.

### Story 8b.1: Permission Backend — Model, Migration, Repository & UseCase

As a **fleet administrator**,
I want the backend to store and manage role-based permissions,
So that access control rules can be defined and queried efficiently.

**Acceptance Criteria:**

**Given** Story 8b.1 is complete
**When** migrations are run
**Then** a `permissions` table exists with `id`, `user_id` (FK), `module`, `action`, `created_at`, `updated_at` — hard delete (no `deleted_at`)
**And** `internal/repository/models/permission.go` exports a `Permission` GORM struct
**And** `internal/repository/permission/repository.go` exports `PermissionRepository` with `ListByUser`, `Create`, `Delete` methods
**And** `internal/usecase/permission/usecase.go` exports `PermissionUseCase` with `CheckPermission(userID, module, action)` method used by middleware
**And** `usecase_test.go` covers permission check logic
**And** `go fmt` and `go vet` pass

### Story 8b.2: Permission Middleware — Retroactive Handler Guards

As a **fleet administrator**,
I want all management endpoints to enforce role-based access control,
So that staff can only perform actions their role permits.

**Acceptance Criteria:**

**Given** Story 8b.2 is complete
**When** a user without the required permission calls any protected endpoint
**Then** the API returns `403` with `{"code": "FORBIDDEN", "message": "Insufficient permissions", "details": []}`
**And** a `RequirePermission(module, action string)` Echo middleware function is added to `api/middlewares/`
**And** the middleware is applied to all routes in Epics 4–8a (device_types, stocks, units, packages, users)
**And** `go fmt` and `go vet` pass

### Story 8b.3: Permission API — Handler, Routes & swaggo Annotations

As a **fleet administrator**,
I want REST endpoints to manage user permissions,
So that I can assign and revoke roles from the frontend.

**Acceptance Criteria:**

**Given** Story 8b.3 is complete
**When** the API is running
**Then** `GET /api/v1/permissions?user_id=:id` returns the permission list for a user
**And** `POST /api/v1/permissions` creates a permission entry
**And** `DELETE /api/v1/permissions/:id` removes a permission entry
**And** all handlers have swaggo annotations; routes registered in `main.go`
**And** `go fmt` and `go vet` pass

### Story 8b.4: Permission Frontend — Management UI

As a **fleet administrator**,
I want to view and manage user permissions from the admin interface,
So that I can control what each staff member can do in the system.

**Acceptance Criteria:**

**Given** I navigate to `/permissions`
**When** the page loads
**Then** `PermissionListClient.tsx` renders a `ReactTable` listing users with their assigned module/action permissions
**And** I can add a new permission via a form (user dropdown, module, action) and remove existing permissions via a Delete action
**And** `src/permission/types.ts` defines `Permission` interface — no `any`
**And** all state uses TanStack Query; errors surface via `ToastMessage`
**And** `next lint` passes
