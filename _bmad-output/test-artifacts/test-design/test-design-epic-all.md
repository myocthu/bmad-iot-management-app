---
workflowStatus: 'completed'
totalSteps: 5
stepsCompleted: ['step-01-detect-mode', 'step-02-load-context', 'step-03-risk-and-testability', 'step-04-coverage-plan', 'step-05-generate-output']
lastStep: 'step-05-generate-output'
nextStep: ''
lastSaved: '2026-06-02'
inputDocuments:
  - _bmad-output/planning-artifacts/architecture.md
  - _bmad-output/planning-artifacts/epics.md
  - _bmad-output/project-context.md
---

# Test Design: iot-management-app — All Epics

**Date:** 2026-06-02
**Author:** Admin
**Status:** Draft

---

## Executive Summary

**Scope:** Epic-Level test design for all 9 epics (37 stories) — iot-management-app full-stack IoT hardware management system.

**Risk Summary:**
- Total risks identified: 15
- High-priority risks (≥6): 5 (R01, R02, R03, R04, R06)
- Critical categories: SEC (2), DATA (1), TECH (2)

**Coverage Summary:**
- P0 scenarios: 14 (~15–25 hours)
- P1 scenarios: 16 (~20–35 hours)
- P2/P3 scenarios: 15 (~17–30 hours)
- **Total effort**: ~52–90 hours

---

## Not in Scope

| Item | Reasoning | Mitigation |
|---|---|---|
| Performance/load testing (k6) | No RTO/RPO targets defined | Define before production; add as post-MVP story |
| Vietnam data residency compliance | Legal review not completed | Architecture open question; flag before go-live |
| End-to-end Cognito email delivery | External service; Lambda tested separately | Manual smoke test on staging |
| Visual regression testing | No baseline screenshots exist | Add to post-MVP backlog |

---

## Risk Assessment

### High-Priority Risks (Score ≥6) — MITIGATE

| Risk ID | Category | Description | P | I | Score | Mitigation | Owner | Timeline |
|---|---|---|---|---|---|---|---|---|
| R01 | SEC | Auth middleware fails to extract office_id from JWT — users see cross-office data | 2 | 3 | **6** | Story 1.3: integration tests with tampered/missing JWT and missing office_id claim | Dev | Epic 1 |
| R02 | DATA | EventLog insert failure silently corrupts audit trail without rolling back parent transaction | 2 | 3 | **6** | Stories 5.1/6.1/7.1/8a.1: UseCase unit tests assert rollback on EventLog insert failure | Dev | Epics 5–8a |
| R03 | TECH | golang-migrate applied in wrong order — DB schema diverges from GORM models | 2 | 3 | **6** | Story 1.2: include .down.sql validation; CI runs migrations in sequence with version check | Dev | Epic 1 |
| R04 | TECH | Cognito JWT token refresh race condition — Axios interceptor causes loop or drops 401 response | 2 | 3 | **6** | Story 1.4: unit tests for concurrent 401 scenario, single refresh attempt enforcement | Dev | Epic 1 |
| R06 | SEC | RBAC retroactive pass (Epic 8b) incomplete — one or more handlers unprotected after permission enforcement | 2 | 3 | **6** | Story 8b.2: explicit integration tests for each prior module's protected routes | Dev | Epic 8b |

### Medium-Priority Risks (Score 3–5) — MONITOR

| Risk ID | Category | Description | P | I | Score | Monitor |
|---|---|---|---|---|---|---|
| R07 | TECH | Stock→DeviceType FK fails if Epic 4 migration not yet applied before Epic 5 | 2 | 2 | 4 | Explicit Epic 5 AC dependency note |
| R08 | TECH | `time.Now()` called directly in UseCase — flaky tests on CI due to non-deterministic time | 2 | 2 | 4 | Clock interface enforced; MockClock in all UseCase tests |
| R09 | TECH | MUI v6 'use client' boundary misplaced — hydration mismatch crashes route | 2 | 2 | 4 | Code review checklist; feature-shell pattern enforced per story AC |
| R10 | DATA | Cognito AdminCreateUser fails silently — user invited but not persisted to DB | 2 | 2 | 4 | Story 8a.2 integration test asserts Cognito failure returns error and no DB row is written |
| R12 | DATA | Soft-deleted records returned by repository queries (missing DeletedAt filter) | 2 | 2 | 4 | Story 5.2/6.2/7.2/8a.3 API tests assert deleted records excluded from list responses |

### Low-Priority Risks (Score 1–3) — DOCUMENT

| Risk ID | Category | Description | P | I | Score | Action |
|---|---|---|---|---|---|---|
| R05 | SEC | office_id accepted as query param — tenant isolation bypassed | 1 | 3 | 3 | AC explicitly prohibits it; handler tests verify rejection |
| R11 | TECH | handler/ vs handlers/ naming inconsistency in new modules | 2 | 1 | 2 | Confirm convention before Epic 4; document in architecture note |
| R13 | OPS | swaggo annotations stale — Swagger UI diverges from API | 2 | 1 | 2 | Story 1.5 AC; CI builds swagger spec |
| R14 | BUS | Asia/Yangon hardcoded — wrong for Vietnam users | 1 | 2 | 2 | Architecture open question; acceptable for MVP |
| R15 | PERF | pgx connection pool misconfigured under ECS Fargate load | 1 | 3 | 3 | Define RTO/RPO before production; not blocking MVP |

### Risk Category Legend
- **TECH**: Technical/Architecture | **SEC**: Security | **PERF**: Performance | **DATA**: Data Integrity | **BUS**: Business Impact | **OPS**: Operations

---

## NFR Planning

| NFR Category | Requirement / Threshold | Risk Link | Planned Validation | Evidence Needed |
|---|---|---|---|---|
| Security — AuthN | Cognito JWT required on all /api/v1/ endpoints | R01 | API tests: 401 without token; 403 without office_id | Handler test suite pass |
| Security — AuthZ | RequirePermission middleware on all business endpoints | R06 | API integration tests per module | Story 8b.2 test results |
| Security — Credentials | Zero hardcoded secrets in codebase | — | SAST scan in CodeBuild buildspec | CodeBuild SAST job pass |
| Data Integrity — Tenancy | All list/get queries include officeID filter | R01, R05 | Repository unit tests with multi-office fixtures | Repo test suite pass |
| Data Integrity — Timestamps | UTC stored in DB; Asia/Yangon at display only | R08 | UseCase unit tests with MockClock; repo tests assert UTC | Unit test suite pass |
| Data Integrity — Audit | EventLog co-committed with parent transaction | R02 | UseCase mutation tests assert rollback on EventLog failure | Mutation test suite pass |
| Data Integrity — Soft Delete | deleted_at records excluded from all list responses | R12 | API integration tests with seeded soft-deleted records | API test suite pass |
| Maintainability | Clean Architecture: no handler→repo direct imports | — | Go import analysis / code review | CI build + code review |
| Maintainability | go fmt + go vet + next lint zero errors | — | Story AC gates in every story | CI lint job pass |
| Error Contract | All API errors return {code, message, details} | — | Handler tests assert error envelope shape | Handler test suite pass |
| Pagination Contract | All list endpoints: ?page&limit; response {data,page,limit,total} | — | API integration tests | API test suite pass |
| Performance / RTO/RPO | **UNKNOWN** — not defined | R15 | Define before production deployment | Not in scope for MVP |

**Unknown thresholds:** RTO/RPO not defined. All other NFR thresholds are defined or derivable from architecture decisions.

---

## Entry Criteria

- [ ] Epic 1 stories complete (golang-migrate, pkg/clock, pkg/errors, offices migration, auth middleware, error envelope)
- [ ] Docker Compose local PostgreSQL running for backend tests
- [ ] AWS CLI profiles configured for local dev auth
- [ ] Test fixtures / factory patterns established (multi-office seeding)
- [ ] Epic under test deployed to test environment (or testable via Go test + Vitest)

## Exit Criteria

- [ ] All P0 tests passing (100%)
- [ ] All P1 tests passing (≥95%)
- [ ] R01, R02, R03, R04, R06 mitigations verified by passing tests
- [ ] No soft-deleted records returned by any list endpoint
- [ ] go fmt + go vet + next lint pass on all changed files
- [ ] Epic-specific acceptance criteria verified

---

## Test Coverage Plan

### P0 (Critical) — Run on every commit

**Criteria:** Blocks core journey + High risk (≥6) + No workaround

| Test ID | Scenario | Level | Story | Risk |
|---|---|---|---|---|
| 1.3-INT-001 | JWT Bearer token missing → 401 with error envelope | API | 1.3 | R01 |
| 1.3-INT-002 | Valid JWT + office_id claim → extracted into Echo context | API | 1.3 | R01 |
| 1.3-INT-003 | Valid JWT + no office_id claim → 403 with error envelope | API | 1.3 | R01 |
| 1.3-INT-004 | office_id passed as query param → rejected (never accepted) | API | 1.3 | R05 |
| 1.4-UNIT-001 | Axios interceptor on 401 → one token refresh attempt, then reject | Unit | 1.4 | R04 |
| 1.4-UNIT-002 | Concurrent 401 responses → single refresh, no loop | Unit | 1.4 | R04 |
| 2.2-E2E-001 | Valid Cognito credentials → JWT stored, redirect to /dashboard | E2E | 2.2 | R04 |
| 2.2-E2E-002 | Invalid credentials → ToastMessage error, remain on /login | E2E | 2.2 | — |
| 5.1-UNIT-001 | EventLog insert failure in Stock mutation → parent TX rolls back | Unit | 5.1 | R02 |
| 6.1-UNIT-001 | EventLog insert failure in Unit mutation → parent TX rolls back | Unit | 6.1 | R02 |
| 7.1-UNIT-001 | EventLog insert failure in Package mutation → parent TX rolls back | Unit | 7.1 | R02 |
| 8a.1-UNIT-001 | EventLog insert failure in User mutation → parent TX rolls back | Unit | 8a.1 | R02 |
| 8b.2-INT-001 | RequirePermission on /api/v1/stocks → 403 without stock permission | API | 8b.2 | R06 |
| 8b.2-INT-002 | RequirePermission on /units, /packages, /device_types, /users → 403 without permission | API | 8b.2 | R06 |

**Total P0: 14 scenarios, ~15–25 hours**

### P1 (High) — Run on PR to main

**Criteria:** Critical paths + Medium risk + Common workflows

| Test ID | Scenario | Level | Story |
|---|---|---|---|
| 1.2-INT-001 | offices table + office_id FKs created; .down.sql reverses cleanly | API | 1.2 |
| 4.2-INT-001 | GET /api/v1/device_types returns paginated envelope | API | 4.2 |
| 4.2-INT-002 | POST /api/v1/device_types creates record, returns 201 | API | 4.2 |
| 4.2-INT-003 | DELETE /api/v1/device_types/:id hard-deletes, returns 204 | API | 4.2 |
| 5.2-INT-001 | GET /api/v1/stocks scoped to authenticated user's officeID only | API | 5.2 |
| 5.2-INT-002 | Stock list from office A never contains office B records | API | 5.2 |
| 5.2-INT-003 | Soft-deleted stocks not returned in list | API | 5.2 |
| 5.3-E2E-001 | Stock list: loads, pagination works, filter narrows results | E2E | 5.3 |
| 5.4-E2E-001 | Create stock: valid form → success toast + list refresh | E2E | 5.4 |
| 5.5-E2E-001 | Delete stock: confirm → soft delete → disappears from list | E2E | 5.5 |
| 6.2-INT-001 | Unit list scoped to officeID; soft-deletes excluded | API | 6.2 |
| 7.2-INT-001 | Package list scoped to officeID; soft-deletes excluded | API | 7.2 |
| 8a.2-INT-001 | Invite user: Cognito AdminCreateUser triggered + user saved with cognito_sub + office_id | API | 8a.2 |
| 8a.2-INT-002 | Cognito failure → 500 error envelope, no DB row written | API | 8a.2 |
| 8b.1-UNIT-001 | CheckPermission: true when user has module+action; false otherwise | Unit | 8b.1 |
| 2.3-E2E-001 | Unauthenticated visit to /stocks → redirect to /login | E2E | 2.3 |

**Total P1: 16 scenarios, ~20–35 hours**

### P2 (Medium) — Run nightly

**Criteria:** Secondary features + Low risk + Edge cases

| Test ID | Scenario | Level | Story |
|---|---|---|---|
| 3.2-UNIT-001 | ReactTable renders paginated data, fires onPageChange/onLimitChange | Unit | 3.2 |
| 4.3-E2E-001 | DeviceType list: global filter, pagination, action cells render | E2E | 4.3 |
| 4.4-E2E-001 | Create/edit DeviceType: validation, submit, cache invalidation | E2E | 4.4 |
| 4.5-E2E-001 | Delete DeviceType: cancel = no call; confirm = record removed | E2E | 4.5 |
| 6.3-E2E-001 | Unit list, create, edit, soft-delete | E2E | 6.3 |
| 7.3-E2E-001 | Package list, create, edit, soft-delete | E2E | 7.3 |
| 8a.4-E2E-001 | User list, edit, soft-delete, invite flow | E2E | 8a.4 |
| 8b.4-E2E-001 | Permission list, add permission, remove permission | E2E | 8b.4 |
| 1.4-UNIT-003 | ApiError TypeScript type matches error envelope shape | Unit | 1.4 |
| 2.4-E2E-001 | API 403 → ForbiddenMessage renders | E2E | 2.4 |
| 2.4-E2E-002 | Non-403 API error → ToastMessage with ApiError.message | E2E | 2.4 |

**Total P2: 11 scenarios, ~15–25 hours**

### P3 (Low) — On-demand / manual

| Scenario | Level |
|---|---|
| Swagger UI renders at /swagger/index.html after swag init | Manual |
| Bundle analyzer report generates without build errors | Manual |
| Framer Motion entry animation renders on list views | Manual |
| Theme tokens correct in light/dark mode via browser DevTools | Manual |

**Total P3: 4 scenarios, ~2–5 hours**

---

## Execution Order

### PR Gate (<15 min)
- All P0 unit tests (UseCase mutation rollback, Axios interceptor)
- P0 API integration tests (auth middleware, RBAC guards)
- go fmt + go vet + next lint

### PR Gate / Nightly (<30 min)
- P1 API integration tests (pagination, office scoping, soft delete, Cognito invitation)
- P1 E2E critical paths (login, stock CRUD, auth redirect)

### Nightly (<60 min)
- Full P2 E2E suite (all domain module list/create/edit/delete flows)
- SAST scan in CodeBuild

### Pre-release / Weekly
- Full P2/P3 regression
- Manual smoke: Swagger UI, bundle analyzer, animation checks, theme verification

---

## Resource Estimates

| Priority | Scenarios | Hours/Test | Total Hours |
|---|---|---|---|
| P0 | 14 | ~1.5 | ~15–25 |
| P1 | 16 | ~1.5 | ~20–35 |
| P2 | 11 | ~1.5 | ~15–25 |
| P3 | 4 | ~1.0 | ~2–5 |
| **Total** | **45** | — | **~52–90 hours** |

### Prerequisites

**Test Data Factories:**
- `officeFactory` — creates Myanmar + Vietnam office records for multi-tenant isolation tests
- `stockFactory` — creates stock records with required office_id + device_type_id FKs
- `userFactory` — creates users with Cognito sub and office scoping

**Tooling:**
- Go `testing` + `testify/mock` for backend unit and integration tests
- Vitest + React Testing Library for frontend unit tests
- Playwright (Vitest + react) for E2E tests
- Docker Compose for local PostgreSQL

**Environment:**
- Local: Docker Compose PostgreSQL + AWS CLI profiles (`~/.aws/credentials`)
- CI: AWS CodeBuild with Go 1.24.0 + Node matching frontend stack

---

## Quality Gate Criteria

| Gate | Threshold |
|---|---|
| P0 pass rate | 100% — release blocked |
| P1 pass rate | ≥95% — 1 waiver maximum with documented reason |
| R01 (auth middleware) | P0 tests 1.3-INT-001 to 1.3-INT-004 all green |
| R02 (EventLog rollback) | All 4 mutation rollback unit tests green |
| R03 (migration order) | Migration up/down cycle verified in CI |
| R04 (token refresh) | 1.4-UNIT-001 and 1.4-UNIT-002 green |
| R06 (RBAC retroactive) | 8b.2-INT-001 and 8b.2-INT-002 green on all 5 modules |
| Backend unit coverage | ≥80% on `internal/usecase/` and `internal/repository/` |
| Soft-delete queries | Zero list endpoints return records with deleted_at set |
| Code quality | go fmt + go vet + next lint zero errors |

---

## Mitigation Plans

### R01: Auth middleware fails to extract office_id (Score: 6)
**Strategy:** Story 1.3 handler_test.go must include all four P0 integration scenarios. Code review gate: no handler may be registered without auth middleware applied.
**Owner:** Dev | **Timeline:** Epic 1 completion | **Status:** Planned
**Verification:** P0 tests 1.3-INT-001 to 1.3-INT-004 all pass in CI.

### R02: EventLog silent failure corrupts audit (Score: 6)
**Strategy:** Each UseCase mutation test (Stories 5.1, 6.1, 7.1, 8a.1) must mock EventLog repository to return an error and assert the parent transaction is rolled back — no partial writes.
**Owner:** Dev | **Timeline:** Per epic | **Status:** Planned
**Verification:** `{module}_usecase_test.go` mutation tests pass with rollback assertions.

### R03: Migration ordering corruption (Score: 6)
**Strategy:** Story 1.2 Makefile target runs `migrate up` + `migrate down` + `migrate up` cycle in CI. Migration files named with sequential prefix enforced by naming convention.
**Owner:** Dev | **Timeline:** Epic 1 completion | **Status:** Planned
**Verification:** CI migration cycle succeeds; schema matches GORM models.

### R04: Token refresh race condition (Score: 6)
**Strategy:** Story 1.4 Axios interceptor unit tests simulate concurrent 401 responses and verify only one refresh is attempted per token expiry event (use a refresh lock/flag pattern).
**Owner:** Dev | **Timeline:** Epic 1 completion | **Status:** Planned
**Verification:** 1.4-UNIT-001 and 1.4-UNIT-002 pass.

### R06: RBAC retroactive pass incomplete (Score: 6)
**Strategy:** Story 8b.2 must include explicit integration tests for each of the 5 prior module groups (/device_types, /stocks, /units, /packages, /users) verifying 403 without permission. AC must list each module explicitly.
**Owner:** Dev | **Timeline:** Epic 8b completion | **Status:** Planned
**Verification:** 8b.2-INT-001 and 8b.2-INT-002 pass across all modules.

---

## Assumptions and Dependencies

### Assumptions
1. Local dev PostgreSQL available via Docker Compose for integration tests.
2. AWS CLI profiles configured on developer machines — no LocalStack required for MVP.
3. Playwright installed and configured for E2E tests in `iot-management-admin`.
4. Multi-office test fixtures (Myanmar + Vietnam offices) seeded before office-scoping tests run.

### Dependencies
1. Epic 4 migrations applied before Epic 5 test fixtures seed device_type records (FK constraint).
2. Epic 1 (pkg/clock, pkg/errors, auth middleware) complete before any domain epic tests can pass.
3. Epic 3 (shared components) stable before Epic 4+ E2E tests reference ReactTable/CustomTextField.

---

## Interworking & Regression

| Component | Impact | Regression Scope |
|---|---|---|
| Auth middleware (Story 1.3) | All domain endpoints | P0 auth tests must pass on every PR |
| RBAC middleware (Story 8b.2) | All Epics 4–8a handlers retroactively | P0 RBAC integration tests |
| offices + office_id migrations (Story 1.2) | All business entity repositories | Repository tests with multi-office fixtures |
| Error envelope (Story 1.4) | All frontend error handling | TypeScript type test + handler error assertions |

---

## Follow-on Workflows

- Run `bmad-testarch-atdd` (`[AT]`) to generate failing P0 acceptance test scaffolds before implementation begins.
- Run `bmad-testarch-automate` (`[TA]`) to expand test coverage after implementation.
- Run `bmad-testarch-test-review` (`[RV]`) to quality audit the test suite (0–100 scoring) after automation.

---

## Appendix

### Knowledge Base References
- `risk-governance.md` — Risk classification framework
- `probability-impact.md` — Risk scoring methodology (P×I, 1–9)
- `test-levels-framework.md` — Test level selection (unit/integration/E2E)
- `test-priorities-matrix.md` — P0–P3 prioritization criteria

### Related Documents
- Architecture: `_bmad-output/planning-artifacts/architecture.md`
- Epics & Stories: `_bmad-output/planning-artifacts/epics.md`
- Implementation Readiness Report: `_bmad-output/planning-artifacts/implementation-readiness-report-2026-06-02.md`
- Project Context: `_bmad-output/project-context.md`

---

**Generated by**: BMad TEA Agent — Test Architect Module
**Workflow**: `bmad-testarch-test-design`
**Version**: 4.0 (BMad v6)
