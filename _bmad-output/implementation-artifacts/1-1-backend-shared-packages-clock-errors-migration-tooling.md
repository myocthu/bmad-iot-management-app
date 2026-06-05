# Story 1.1: Backend Shared Packages (Clock, Errors, Migration Tooling)

Status: ready-for-dev

## Story

As a **backend developer**,
I want the `pkg/clock/` and `pkg/errors/` packages created and golang-migrate installed and configured,
So that all subsequent backend stories have testable time logic, a consistent domain error type, and a safe migration workflow.

## Acceptance Criteria

1. `pkg/clock/clock.go` exports a `Clock` interface with `Now() time.Time`, a `RealClock` implementation, and a `MockClock` for tests
2. `pkg/errors/errors.go` exports a `DomainError` struct with `Code string`, `Message string`, `Details []string` fields
3. golang-migrate is added as a dependency in `go.mod` and a `Makefile` target (or `scripts/migrate.sh`) exists for running migrations up/down
4. `internal/repository/migration/` directory exists with a `README.md` documenting the migration file naming convention (`{sequence}_{description}.up.sql` / `.down.sql`)
5. `go fmt` and `go vet` pass with zero errors on the entire `iot-management-api` module

## Tasks / Subtasks

- [ ] Task 1: Create `pkg/clock/` package (AC: 1)
  - [ ] Create `iot-management-api/pkg/clock/clock.go` with `Clock` interface, `RealClock`, and `MockClock`
  - [ ] Write unit test `pkg/clock/clock_test.go` verifying `RealClock.Now()` returns non-zero time and `MockClock` returns the fixed time it was initialized with
  - [ ] Verify `MockClock` is importable in `usecase` tests via `gorm_testing/pkg/clock`

- [ ] Task 2: Create `pkg/errors/` package (AC: 2)
  - [ ] Create `iot-management-api/pkg/errors/errors.go` with `DomainError` struct
  - [ ] Add `Error() string` method on `DomainError` so it satisfies the `error` interface
  - [ ] Write unit test `pkg/errors/errors_test.go` verifying struct fields and `Error()` output
  - [ ] **Do NOT remove or modify existing error types** in `internal/domain/error/` or `api/error/` — `DomainError` is additive

- [ ] Task 3: Install golang-migrate and replace AutoMigrate (AC: 3, 4)
  - [ ] Add `github.com/golang-migrate/migrate/v4` to `go.mod` via `go get github.com/golang-migrate/migrate/v4`
  - [ ] Add `github.com/golang-migrate/migrate/v4/database/postgres` driver
  - [ ] Create `internal/repository/migration/migrations/` directory for SQL files
  - [ ] Create `internal/repository/migration/README.md` documenting naming convention
  - [ ] Create `internal/repository/migration/migrate.go` (new file) with a `RunMigrations(db *sql.DB) error` function using golang-migrate
  - [ ] **CRITICAL**: `gorm_connection.go` currently calls `m.MigrateTables(db)` (AutoMigrate). Wrap the existing `MigrateTables` call behind a build tag or env flag so it only runs in `LOCAL` env. Migration files will replace it in production. Do NOT remove `MigrateTables` yet — it will be deprecated story by story as SQL migration files are added.
  - [ ] Create `Makefile` at `iot-management-api/Makefile` with targets:
    - `migrate-up`: runs all pending migrations
    - `migrate-down`: rolls back the last migration
    - `migrate-create`: creates a new migration file pair
  - [ ] Create `internal/repository/migration/README.md` with naming convention docs

- [ ] Task 4: Run quality gates (AC: 5)
  - [ ] Run `go fmt ./...` — fix any formatting issues
  - [ ] Run `go vet ./...` — fix any vet warnings
  - [ ] Run `go test ./pkg/...` — all new package tests pass
  - [ ] Run `go build ./...` — project still compiles without errors

## Dev Notes

### CRITICAL: Module Name Is `gorm_testing`

The Go module is named `gorm_testing` (not `iot-management-api`). All import paths use this prefix:

```go
import "gorm_testing/pkg/clock"
import "gorm_testing/pkg/errors"
```

**Do NOT rename the module** in this story — module renaming is a separate high-risk refactor.

### CRITICAL: Do NOT Break Existing AutoMigrate

`internal/repository/gorm_connection.go` currently calls `m.MigrateTables(db)` at startup via:

```go
import m "gorm_testing/internal/repository/migration"
// ...
m.MigrateTables(db)
```

`MigrateTables` calls `db.AutoMigrate(...)` for 24 models. **Do NOT remove this** — it is the only schema management mechanism today. Story 1.2 will add the first golang-migrate SQL files, and future stories will progressively migrate away from AutoMigrate. For now, golang-migrate is added as tooling; the `RunMigrations` function should be wired up in `gorm_connection.go` but only called when `SQL_MIGRATIONS=true` env var is set, to avoid breaking the existing flow.

### Existing Error Types — Be Additive

Three error packages already exist:

- `internal/domain/error/` — `ErrUserReferenced`, `err.go`
- `api/error/` — `invalidfield.go`, `unauthorized.go` (transport-layer errors)
- `internal/usecase/error/` — `email_already_used.go`

The new `pkg/errors/DomainError` is a **new architectural standard** for future stories. Do NOT touch or import existing error packages in this story. Just create the new package cleanly.

### Clock Interface — Existing `time.Now()` Usage

`main.go` calls `time.Now()` directly:

```go
time.Local = loc
now := time.Now()
log.Println("Current local time:", now)
```

This is fine — `main.go` is infrastructure, not business logic. The `Clock` interface is required only in `UseCase` layer code (business logic). Do NOT modify `main.go` in this story.

### `pkg/clock/` Implementation Pattern

Follow this exact structure to be consistent with the architecture:

```go
// pkg/clock/clock.go
package clock

import "time"

// Clock abstracts time for testability.
type Clock interface {
    Now() time.Time
}

// RealClock returns real wall-clock time.
type RealClock struct{}

func (RealClock) Now() time.Time {
    return time.Now()
}

// MockClock returns a fixed time for deterministic tests.
type MockClock struct {
    Fixed time.Time
}

func (m MockClock) Now() time.Time {
    return m.Fixed
}
```

### `pkg/errors/` Implementation Pattern

```go
// pkg/errors/errors.go
package errors

import "fmt"

// DomainError is the canonical error type for all UseCase layer errors.
// Handlers are the ONLY layer that maps DomainError to HTTP responses.
type DomainError struct {
    Code    string
    Message string
    Details []string
}

func (e *DomainError) Error() string {
    return fmt.Sprintf("[%s] %s", e.Code, e.Message)
}

// Common constructors (add as needed in future stories):
func NewNotFoundError(entity string, id interface{}) *DomainError {
    return &DomainError{
        Code:    entity + "_NOT_FOUND",
        Message: fmt.Sprintf("%s with ID %v not found", entity, id),
        Details: []string{},
    }
}
```

### golang-migrate Pattern

```go
// internal/repository/migration/migrate.go
package repository

import (
    "database/sql"

    migrate "github.com/golang-migrate/migrate/v4"
    "github.com/golang-migrate/migrate/v4/database/postgres"
    _ "github.com/golang-migrate/migrate/v4/source/file"
)

// RunMigrations applies all pending SQL migrations from the migrations/ directory.
func RunMigrations(db *sql.DB) error {
    driver, err := postgres.WithInstance(db, &postgres.Config{})
    if err != nil {
        return err
    }

    m, err := migrate.NewWithDatabaseInstance(
        "file://internal/repository/migration/migrations",
        "postgres",
        driver,
    )
    if err != nil {
        return err
    }

    if err := m.Up(); err != nil && err != migrate.ErrNoChange {
        return err
    }
    return nil
}
```

### Makefile Pattern

```makefile
# iot-management-api/Makefile

DB_URL ?= postgres://$(DB_USER):$(DB_PASSWORD)@$(DB_HOST):$(DB_PORT)/$(DB_DATABASE)?sslmode=$(DB_SSLMODE)
MIGRATIONS_DIR = internal/repository/migration/migrations

migrate-up:
	migrate -path $(MIGRATIONS_DIR) -database "$(DB_URL)" up

migrate-down:
	migrate -path $(MIGRATIONS_DIR) -database "$(DB_URL)" down 1

migrate-create:
	migrate create -ext sql -dir $(MIGRATIONS_DIR) -seq $(name)
```

### Migration README Naming Convention

```markdown
# Migration Files

Naming convention: `{sequence}_{description}.up.sql` / `{sequence}_{description}.down.sql`

Examples:
- `001_create_offices.up.sql`
- `001_create_offices.down.sql`
- `002_add_office_id_to_stocks.up.sql`

Rules:
- Always create both .up.sql AND .down.sql for every migration
- Sequence numbers are zero-padded to 3 digits
- Description uses snake_case
- NEVER modify an existing migration file after it has been applied
- Always test the .down.sql by running migrate-down after migrate-up
```

### Project Structure Notes

- New files go inside `iot-management-api/` — the Go module root
- `pkg/` is for shared utilities with no domain logic (correct location for clock and errors)
- `internal/` is for domain-specific code (handlers, usecases, repositories)
- Migration SQL files go in `internal/repository/migration/migrations/` (new subdirectory)
- Module name stays `gorm_testing` — do NOT change `go.mod` module line

### Directory Structure After This Story

```
iot-management-api/
├── Makefile                                   ← NEW
├── go.mod                                     ← UPDATED (golang-migrate added)
├── pkg/
│   ├── clock/
│   │   ├── clock.go                          ← NEW
│   │   └── clock_test.go                     ← NEW
│   └── errors/
│       ├── errors.go                         ← NEW
│       └── errors_test.go                    ← NEW
└── internal/
    └── repository/
        └── migration/
            ├── migrate.go                     ← UPDATED (RunMigrations added)
            ├── migrate_auto.go               ← RENAME from migrate.go (existing AutoMigrate)
            ├── seeder.go                      ← UNCHANGED
            ├── README.md                     ← NEW
            └── migrations/                   ← NEW directory (empty for now)
```

**Note on existing `migrate.go`**: The current `migrate.go` contains `MigrateTables` (AutoMigrate). Rename it to `migrate_auto.go` to make room for the new `migrate.go` containing `RunMigrations`. Both files share `package repository`.

### References

- Architecture decisions: `_bmad-output/planning-artifacts/architecture.md` — Data Architecture section
- Project context rules: `_bmad-output/project-context.md` — "Critical Don't-Miss Rules"
- Existing migration code: `iot-management-api/internal/repository/migration/migrate.go`
- Existing gorm connection: `iot-management-api/internal/repository/gorm_connection.go`
- golang-migrate docs: https://github.com/golang-migrate/migrate

## Dev Agent Record

### Agent Model Used

_to be filled by dev agent_

### Debug Log References

### Completion Notes List

### File List
