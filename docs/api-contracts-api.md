# API Contracts - Core API

This document outlines the REST API endpoints for the Core API (`iot-management-api`).

## Base URL
The base URL is determined by the environment (Local: `http://localhost:8080`).

## Endpoints

### User Management
- `POST /users`: Create a new user.
- `GET /users`: List all users.
- `GET /users/:id`: Get user details by ID.
- `PATCH /users/:id`: Edit user details.
- `DELETE /users/:id`: Delete a user.
- `POST /users/change-password`: Change user password.
- `GET /me`: Get current user details by Sub ID.

### Permissions
- `GET /permissions`: List all permissions.
- `GET /permissions/:module`: Get permissions for a specific module.

### Units
- `POST /units`: Create a unit.
- `GET /units`: List units.
- `GET /units/:id`: Get unit details (Permission required: Units.View).
- `PATCH /units/:id`: Edit unit (Permission required: Units.Edit).
- `DELETE /units/:id`: Delete unit (Permission required: Units.Delete).

### Devices
- `POST /devices/types`: Create device type.
- `GET /devices/types`: List device types.
- `GET /devices/types/:id`: Get device type details.
- `PATCH /devices/types/:id`: Update device type.
- `DELETE /devices/types/:id`: Delete device type.
- `GET /devices/brands`: List device brands.
- `GET /devices/models`: List device models.

### Stocks & Stores
- `GET /stocks`: List all stocks.
- `GET /stocks/id/:id`: Get stock by ID.
- `GET /stocks/:name`: Get stock by code/name.
- `POST /stocks/stockin`: Record stock in.
- `POST /stocks/stockout`: Record stock out.
- `GET /stores`: List stores.

### Dashboard & Analytics
- `GET /chart`: Get dashboard chart data.
- `GET /topcustomersbyunitslist`: Analytics for top customers.
- `POST /dashboard-setting`: Save user dashboard configuration.

### Other Modules
- `GET /customers`: Customer management.
- `GET /services`: Service management.
- `GET /packages`: Package, Contract, and Service management.
- `GET /suppliers`: Supplier management.
- `GET /tracking/stocks`: Stock tracking lists.
- `GET /eventlog`: System event logs.

## Authentication
Authentication is handled via Amazon Cognito JWT tokens passed in the `Authorization` header.
