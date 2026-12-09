# TeamFlow – System Architecture

## 1. Architecture Overview

TeamFlow will use a Modular Monolith architecture with Clean Architecture principles.

The system will initially be deployed as a single backend application. Modules will have clear boundaries so they can be extracted into separate services later if required.

## 2. Technology Stack

### Frontend
- React
- TypeScript
- Vite
- TanStack Query
- Zustand
- Tailwind CSS

### Backend
- C#
- ASP.NET Core Web API
- .NET 10 LTS
- REST APIs
- SignalR

### Database
- MongoDB Atlas
- MongoDB.Driver

### Infrastructure
- Redis
- AWS S3
- Docker
- AWS

### Testing and Quality
- xUnit
- Integration tests
- Playwright
- OpenAPI
- Serilog

## 3. High-Level Architecture

Frontend communicates with the ASP.NET Core API over HTTPS.

Backend communicates with MongoDB, Redis, and external services.

SignalR provides real-time communication.

AWS S3 stores uploaded files.

## 4. Backend Solution Structure

```text
backend/
├── TeamFlow.sln
├── src/
│   ├── TeamFlow.Api/
│   ├── TeamFlow.Application/
│   ├── TeamFlow.Domain/
│   └── TeamFlow.Infrastructure/
└── tests/
    ├── TeamFlow.UnitTests/
    └── TeamFlow.IntegrationTests/
```

### Project Responsibilities

**TeamFlow.Api**
- Controllers or endpoints
- Middleware
- Authentication configuration
- Dependency injection composition
- API configuration

**TeamFlow.Application**
- Use cases
- Application services
- DTOs
- Interfaces
- Validation
- Business workflows

**TeamFlow.Domain**
- Domain entities
- Value objects
- Domain events
- Business rules
- Domain exceptions

**TeamFlow.Infrastructure**
- MongoDB repositories
- Redis integration
- AWS S3 integration
- Email providers
- External service implementations

## 5. Dependency Direction

- API → Application
- API → Infrastructure (composition root only)
- Infrastructure → Application
- Infrastructure → Domain
- Application → Domain
- Domain → No other project

## 6. Frontend Structure

```text
frontend/
├── src/
│   ├── app/
│   ├── components/
│   ├── features/
│   ├── hooks/
│   ├── services/
│   ├── stores/
│   ├── types/
│   └── utils/
└── public/
```

## 7. Multi-Tenant Architecture

- Each organization is a tenant.
- Users may belong to multiple organizations.
- Tenant-scoped data must be isolated.
- Every protected operation must verify membership and permissions.
- Tenant context must be resolved and validated on the server.

## 8. Real-Time Architecture

Use ASP.NET Core SignalR for:
- Notifications
- Task updates
- Comments
- Project activity

## 9. Background Processing

Use .NET BackgroundService for simple background tasks initially.

Evaluate Hangfire or Quartz.NET when persistent scheduling, retries, or dashboard-based job management becomes necessary.

## 10. File Storage

Use AWS S3 for file storage.

The backend will generate secure, short-lived presigned URLs where appropriate.

## 11. Deployment Architecture

Initial deployment target:
- Dockerized frontend and backend
- MongoDB Atlas
- Managed Redis
- AWS infrastructure

Production topology and scaling strategy will be documented before deployment.