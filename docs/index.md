# IoT Management App - Documentation Index

Welcome to the documentation for the IoT Management App. This index serves as the primary entry point for understanding the project's architecture, development, and integration.

## Project Overview
- **Type:** Multi-part Repository
- **Primary Languages:** TypeScript (Frontend), Go (Backend)
- **Architecture:** Decoupled Frontend/Backend with Clean Architecture

## Core Documentation

### 🚀 Getting Started
- [Project Overview](./project-overview.md) - High-level summary of the system.
- [Development Guide](./development-guide.md) - Setup, build, and test instructions.

### 🏗️ Architecture & Design
- [Source Tree Analysis](./source-tree-analysis.md) - Annotated directory structure.
- [Integration Architecture](./integration-architecture.md) - How parts communicate.
- [Data Models - Core API](./data-models-api.md) - Database entities and schema.

### 🔌 API Documentation
- [API Contracts - Core API](./api-contracts-api.md) - REST endpoints and authentication.

## Project Parts

| Part | Type | Tech Stack | Root |
| :--- | :--- | :--- | :--- |
| **Frontend Admin** | Web | Next.js, MUI, TS | `./iot-management-admin` |
| **Core API** | Backend | Go, Echo, GORM | `./iot-management-api` |
| **Cognito Sender** | Backend | Go, Lambda | `./iot-management-cognito-custom-message-sender` |

---
_Last Updated: 2026-06-01_
