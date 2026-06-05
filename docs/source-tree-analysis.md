# Source Tree Analysis

This document provides an overview of the directory structure for the IoT Management App.

## Project Structure

The project is organized as a multi-part repository containing a frontend, a core API, and a custom auth utility.

```text
iot-management-app/
├── iot-management-admin/     # Frontend Admin Panel (Next.js)
│   ├── src/
│   │   ├── app/              # Next.js App Router (Routes & Layouts)
│   │   ├── components/       # Reusable UI components (MUI-based)
│   │   ├── context/          # React Context providers
│   │   ├── hooks/            # Custom React hooks (TanStack Query)
│   │   └── libs/             # Shared libraries and models
├── iot-management-api/       # Core Backend API (Go/Echo)
│   ├── api/                  # API Middlewares and handlers
│   ├── internal/
│   │   ├── handlers/         # HTTP Request handlers
│   │   ├── repository/       # Data access layer (GORM)
│   │   ├── routes/           # Route registration
│   │   └── usecase/          # Business logic layer
│   ├── pkg/                  # Shared packages (AWS, etc.)
│   └── main.go               # Application entry point
├── iot-management-cognito-custom-message-sender/ # AWS Lambda Utility
│   └── cmd/
│       └── functions/        # Lambda handler logic
└── docs/                     # Project documentation (AI-optimized)
```

## Critical Folders

### `iot-management-admin/src/app`
Contains the application's page structure using Next.js App Router. Routes are logically grouped (e.g., `(auth)`, `(root)`).

### `iot-management-api/internal`
The heart of the backend logic. It follows Clean Architecture principles:
- **Handlers**: Interface with the HTTP layer (Echo).
- **UseCase**: Contains pure business logic.
- **Repository**: Handles database interactions via GORM.

### `iot-management-api/pkg`
Contains reusable utilities, including AWS integration (Cognito, Secrets Manager).
