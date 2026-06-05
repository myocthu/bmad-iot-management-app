---
project_name: 'iot-management-app'
user_name: 'Admin'
date: '2026-06-01'
sections_completed: ['technology_stack', 'language_rules', 'framework_rules', 'testing_rules', 'quality_rules', 'workflow_rules', 'anti_patterns']
status: 'complete'
rule_count: 24
optimized_for_llm: true
---

# Project Context for AI Agents

_This file contains critical rules and patterns that AI agents must follow when implementing code in this project. Focus on unobvious details that agents might otherwise miss._

---

## Technology Stack & Versions

### Frontend (iot-management-admin)
- **Framework:** Next.js 13.5.6 (App Router)
- **Language:** TypeScript 5.x
- **UI:** MUI v6, Emotion
- **State Management:** TanStack React Query v5
- **Forms:** React Hook Form v7, Yup
- **Auth:** Amazon Cognito (amazon-cognito-identity-js 6.3.15)

**Implementation Constraints:**
- **Component Boundaries:** Strictly enforce `'use client'` discipline for MUI v6 components within `src/components/`.
- **SSR Compatibility:** Verify Emotion cache configuration in `src/layout.tsx` for proper server-side rendering support.
- **TanStack Query:** Use functional syntax for `queryFn` as established in `libs/react-query.ts`.

### Backend (iot-management-api)
- **Language:** Go 1.24.0 (Bleeding Edge)
- **Framework:** Echo v4.12.0
- **ORM:** GORM v1.25.12 (Postgres driver `pgx/v5`)
- **AWS SDK:** SDK v2 (Modular version: `github.com/aws/aws-sdk-go-v2`)

**Implementation Constraints:**
- **Go Version:** Explicitly target Go 1.24 features and syntax; ensure CI/CD (CodeBuild) uses matching 1.24.x environment.
- **Database:** Middleware must explicitly handle `pgx/v5` connection pooling.
- **Cognito Integration:** Custom message sender triggers in `iot-management-cognito-custom-message-sender/cmd/` must remain compatible with Go 1.24.0 Lambda environments.

---

## Critical Implementation Rules

### Language-Specific Rules

#### Go (Backend)
- **Typing & Conversion:** Use `strconv` and explicit type conversions in handlers; do not rely on implicit casting.
- **Structure:** Strictly adhere to the `internal/` and `pkg/` separation pattern. Business logic lives in `internal/usecase`.
- **Context:** Always pass `c.Request().Context()` from Echo handlers down through UseCases and Repositories to ensure proper cancellation and tracing.

#### TypeScript (Frontend)
- **Strict Mode:** Maintain `"strict": true` in `tsconfig.json`. No `any` type usage unless explicitly justified.
- **Imports:** Always use the `@/*` alias for internal project imports.
- **Routing:** Follow Next.js App Router conventions, utilizing group folders (e.g., `(auth)`, `(root)`) for logical layout separation.

### Framework-Specific Rules

#### Next.js & React (Frontend)
- **Component Organization:** Organize code by feature in `src/` (e.g., `src/device`, `src/user`). Aim for encapsulation, but allow shared utilities from `src/utils/` or `libs/` when needed.
- **MUI v6 Styling:** Always prefer using the global `theme.ts` and `styles.ts`. Use `sx` props for component-specific overrides, but avoid hardcoded hex values; use theme tokens instead.
- **App Router Boundaries:** Prefer Server Components for data fetching and layout. Use `'use client'` for interactive elements or when MUI components require it. Flexibility is allowed to ensure smooth DX and MUI compatibility.
- **Loading & Errors:** Utilize `loading.tsx` and `error.tsx` at the route level to provide a polished user experience during transitions.

#### Echo & GORM (Backend)
- **Dependency Injection:** Maintain explicit, manual DI in `main.go`. Do not introduce magic DI containers.
- **Repository Pattern:** Decouple business logic from GORM by using interfaces in `internal/repository/`.
- **Middleware:** Register cross-cutting concerns (Auth, CORS, Logging) in `main.go` using the `middlewares` package.

### Testing Rules

#### Backend (Go)
- **Frameworks:** Use the standard `testing` package along with `github.com/stretchr/testify` for assertions and mocking.
- **Coverage:** Aim for 100% coverage on critical error-handling paths in middleware and handlers.
- **Mocking:** Use `testify/mock` to isolate dependencies. Repositories must be mocked when testing UseCases.
- **Organization:** Keep tests in the same package as the code being tested (e.g., `user_test.go` alongside `user.go`).

#### Frontend (Next.js)
- **Unit Testing:** Utilize **Vitest** and **React Testing Library** for hooks, utilities, and isolated component logic.
- **E2E Testing:** (Planned) Integration tests should target critical user journeys (e.g., Device Reset, User Login).

### Code Quality & Style Rules

- **Linting:** Frontend must pass `next lint`. Backend should adhere to `go fmt` and `go vet` standards.
- **Naming:** 
  - **Go:** Use `snake_case` for file names and `PascalCase` for exported symbols.
  - **TypeScript:** Use `camelCase` for variables/functions and `PascalCase` for components and interfaces.

### Development Workflow Rules

- **Local Environment:** Use `docker-compose.yaml` in `iot-management-api` to provision local infrastructure (Postgres).
- **Environment Variables:** Reference `.env.example` files for required configuration. **NEVER** commit actual secrets or `.env` files.
- **CI/CD Alignment:** Ensure any changes to build or test processes are reflected in the AWS CodeBuild `buildspec.yml` files.
- **Timezones:** The backend explicitly sets `Asia/Yangon` in `main.go`. All time-sensitive logic must account for this offset.

### Critical Don't-Miss Rules

- **Clean Architecture Integrity:** **DO NOT** bypass the UseCase layer. Handlers must only communicate with UseCases, and UseCases with Repositories.
- **Type Safety:** **DO NOT** use `any` for API responses in the frontend. Define explicit interfaces in `src/libs/models`.
- **AWS Security:** **DO NOT** hardcode AWS credentials. Always utilize the standard SDK credential provider chain.
- **Cognito Parity:** Changes to the Cognito custom message sender must be validated against the Go 1.24.0 Lambda environment requirements.

---

## Usage Guidelines

**For AI Agents:**
- Read this file before implementing any code.
- Follow ALL rules exactly as documented.
- When in doubt, prefer the more restrictive option.
- Update this file if new patterns emerge.

**For Humans:**
- Keep this file lean and focused on agent needs.
- Update when technology stack changes.
- Review quarterly for outdated rules.

Last Updated: 2026-06-01
