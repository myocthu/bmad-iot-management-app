# Data Models - Core API

This document describes the primary data entities used in the Core API.

## Core Entities

### User (`internal/repository/models/user.go`)
Represents system users with roles and permissions. Integrated with Amazon Cognito.

### Stock (`internal/repository/models/stock.go`)
The central entity for IoT equipment inventory. Tracks stock levels, locations, and movements.

### Unit (`internal/repository/models/unit.go`)
Represents an IoT unit or installation site.

### Device Type (`internal/repository/models/device_type.go`)
Categorization for different types of hardware (e.g., Sensors, Gateways).

### Package (`internal/repository/models/package.go`)
Service packages and contracts associated with units or customers.

### Permission (`internal/repository/models/permission.go`)
Granular access control rules for system modules.

### Event Log (`internal/repository/models/eventLog.go`)
Audit trail for system actions.

## Database
- **Engine:** PostgreSQL
- **ORM:** GORM
- **Migrations:** Managed via `internal/repository/migration`.
