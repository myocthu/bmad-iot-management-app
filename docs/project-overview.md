# Project Overview - IoT Management App

A comprehensive management system for IoT hardware inventory, units, and service contracts.

## Project Summary
This application provides a centralized dashboard for tracking IoT equipment (stocks), managing customer installations (units), and handling service lifecycle including packages and contracts. It features a robust permission system and integrates with Amazon Cognito for secure authentication.

## Core Parts

### 1. Frontend Admin (`iot-management-admin`)
- **Technology:** Next.js 13.5, TypeScript, MUI v6.
- **Key Features:** Dashboard with analytics, Inventory management, User/Permission management, Unit tracking.

### 2. Core API (`iot-management-api`)
- **Technology:** Go 1.24, Echo v4, GORM (PostgreSQL).
- **Key Features:** RESTful endpoints for all modules, Clean Architecture, AWS Cognito integration.

### 3. Cognito Custom Sender (`iot-management-cognito-custom-message-sender`)
- **Technology:** Go, AWS Lambda.
- **Purpose:** Customizes and encrypts Cognito messages (e.g., verification emails) for enhanced security.

## High-Level Architecture
The system uses a decoupled frontend-backend architecture. The frontend communicates with the Core API via REST. Authentication is centralized in Amazon Cognito, with the Core API validating JWT tokens.

## Technical Metadata
- **Architecture Style:** Clean Architecture (Backend), Feature-based (Frontend).
- **Primary Database:** PostgreSQL.
- **Cloud Provider:** AWS (Cognito, CodeBuild).
