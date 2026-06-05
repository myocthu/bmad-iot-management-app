---
stepsCompleted: ['step-01-preflight-and-context', 'step-02-generation-mode', 'step-03-test-strategy', 'step-04-generate-tests']
lastStep: 'step-04-generate-tests'
lastSaved: '2026-06-02'
storyId: 'p0-backend'
storyKey: 'p0-backend'
storyFile: '_bmad-output/planning-artifacts/epics.md'
atddChecklistPath: '_bmad-output/test-artifacts/atdd-checklist-p0-backend.md'
generatedTestFiles:
  - iot-management-api/api/middlewares/auth_test.go
  - iot-management-api/internal/usecase/stock/usecase_test.go
  - iot-management-api/internal/usecase/unit/usecase_test.go
  - iot-management-api/internal/usecase/package/usecase_test.go
  - iot-management-api/internal/usecase/user/usecase_test.go
inputDocuments:
  - _bmad-output/planning-artifacts/epics.md
  - _bmad-output/test-artifacts/test-design/test-design-epic-all.md
  - _bmad-output/project-context.md
---

# ATDD Checklist — P0 Backend Red-Phase Scaffolds

## Stories Covered

- Story 1.3: Auth Middleware — JWT Validation & office_id Extraction
- Story 5.1: Stock Backend — EventLog Transactional Rollback
- Story 6.1: Unit Backend — EventLog Transactional Rollback
- Story 7.1: Package Backend — EventLog Transactional Rollback
- Story 8a.1: User Backend — EventLog Transactional Rollback

## TDD Phase: RED 🔴

All tests are scaffolded with `t.Skip("RED: not implemented")`.
They will FAIL (skip) until the feature is implemented.
Remove `t.Skip(...)` line-by-line as each AC is implemented.

## Generated Test Files

| File | Story | Tests | Status |
|---|---|---|---|
| `iot-management-api/api/middlewares/auth_test.go` | 1.3 | 4 | 🔴 RED |
| `iot-management-api/internal/usecase/stock/usecase_test.go` | 5.1 | 2 | 🔴 RED |
| `iot-management-api/internal/usecase/unit/usecase_test.go` | 6.1 | 2 | 🔴 RED |
| `iot-management-api/internal/usecase/package/usecase_test.go` | 7.1 | 2 | 🔴 RED |
| `iot-management-api/internal/usecase/user/usecase_test.go` | 8a.1 | 2 | 🔴 RED |

## ATDD Activation Checklist

### Story 1.3 — Auth Middleware
- [ ] `TestAuthMiddleware_MissingToken_Returns401` — remove skip when middleware rejects missing JWT
- [ ] `TestAuthMiddleware_ValidToken_InjectsOfficeID` — remove skip when office_id extracted from claims
- [ ] `TestAuthMiddleware_ValidToken_MissingOfficeID_Returns403` — remove skip when missing claim returns 403
- [ ] `TestAuthMiddleware_OfficeID_NotAcceptedAsQueryParam` — remove skip when query param is ignored

### Story 5.1 — Stock EventLog Rollback
- [ ] `TestStockUseCase_Create_EventLogFailure_RollsBack` — remove skip when transaction rollback implemented
- [ ] `TestStockUseCase_Update_EventLogFailure_RollsBack` — remove skip when transaction rollback implemented

### Story 6.1 — Unit EventLog Rollback
- [ ] `TestUnitUseCase_Create_EventLogFailure_RollsBack` — remove skip when transaction rollback implemented
- [ ] `TestUnitUseCase_Update_EventLogFailure_RollsBack` — remove skip when transaction rollback implemented

### Story 7.1 — Package EventLog Rollback
- [ ] `TestPackageUseCase_Create_EventLogFailure_RollsBack` — remove skip when transaction rollback implemented
- [ ] `TestPackageUseCase_Update_EventLogFailure_RollsBack` — remove skip when transaction rollback implemented

### Story 8a.1 — User EventLog Rollback
- [ ] `TestUserUseCase_Create_EventLogFailure_RollsBack` — remove skip when transaction rollback implemented
- [ ] `TestUserUseCase_Update_EventLogFailure_RollsBack` — remove skip when transaction rollback implemented

## Next Steps

1. Copy generated scaffold files to the actual source locations listed above
2. Run `go test ./...` — all new tests should SKIP (red phase confirmed)
3. Implement Story 1.3, then remove skips from auth_test.go — tests should now PASS
4. Proceed through stories, removing skips as each AC is implemented
5. Run `bmad-testarch-test-review` [RV] after implementation to quality-audit the full suite
