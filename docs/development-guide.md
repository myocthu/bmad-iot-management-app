# Development Guide

This guide provides instructions for setting up and running the IoT Management App locally.

## Prerequisites
- Node.js (v18+)
- Go (v1.24+)
- Docker & Docker Compose
- AWS CLI (configured for Cognito access)

## Backend Setup (iot-management-api)

1. **Environment Configuration:**
   Copy `.env.example` to `.env` and fill in the required values (DB connection, Cognito settings).

2. **Infrastructure:**
   Start the local database:
   ```bash
   cd iot-management-api
   docker-compose up -d
   ```

3. **Run the API:**
   ```bash
   go run main.go
   ```
   The API will be available at `http://localhost:8080`.

## Frontend Setup (iot-management-admin)

1. **Install Dependencies:**
   ```bash
   cd iot-management-admin
   npm install
   ```

2. **Run Development Server:**
   ```bash
   npm run dev
   ```
   The admin panel will be available at `http://localhost:3000`.

## Testing

### Backend
Run unit tests:
```bash
go test ./...
```

### Frontend
Run linting:
```bash
npm run lint
```

## Build & Deployment
The project uses AWS CodeBuild. Refer to the `buildspec.yml` files in each sub-directory for CI/CD details.
