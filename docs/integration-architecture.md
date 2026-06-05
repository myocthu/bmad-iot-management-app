# Integration Architecture

This document describes how the different parts of the IoT Management App communicate and integrate with external services.

## Overview
The application follows a distributed architecture with a clear separation between the frontend, core backend API, and auxiliary authentication utilities.

## Internal Integrations

### Frontend ↔ Core API
- **Protocol:** HTTPS / REST
- **Authentication:** JWT (Bearer Token)
- **Data Format:** JSON
- **Mechanism:** The `iot-management-admin` frontend makes asynchronous requests to the `iot-management-api` using TanStack Query and Axios.

### Core API ↔ Custom Message Sender
- **Trigger:** Amazon Cognito Events
- **Mechanism:** When Cognito sends a message (e.g., User Invitation), it triggers the `iot-management-cognito-custom-message-sender` Lambda function. This function may interact with shared secrets or KMS for encryption before the message is delivered.

## External Integrations

### Amazon Cognito (Authentication)
- **Frontend Integration:** Uses `amazon-cognito-identity-js` for user sign-in and session management.
- **Backend Integration:** The Core API validates JWT tokens issued by Cognito using the public key set (JWKS).

### PostgreSQL (Data Storage)
- **Mechanism:** The Core API uses GORM to interact with a PostgreSQL database for all persistent business data (Units, Stocks, Users, etc.).

### AWS Secrets Manager / KMS
- **Purpose:** Used for managing database credentials and encryption keys for secure message delivery.

## Data Flow Diagram (Conceptual)
1. **User Login**: Frontend → Cognito.
2. **Authorized Request**: Frontend (with JWT) → Core API.
3. **Data Access**: Core API → PostgreSQL.
4. **Auth Event**: Cognito → Custom Message Sender (Lambda).
