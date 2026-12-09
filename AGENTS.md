# TeamFlow – AI Development Instructions

## 1. Project Overview
TeamFlow is a scalable, multi-tenant Project Management SaaS platform inspired by Jira, Trello, Asana, and Monday.com.

The goal is to build a production-quality application with secure organization management, teams, projects, tasks, collaboration, notifications, and analytics.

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
- SignalR for real-time communication

### Database and Infrastructure
- MongoDB Atlas
- MongoDB.Driver
- Redis
- AWS S3
- Docker
- AWS deployment

### Testing and Quality
- xUnit
- Integration Testing
- Playwright
- OpenAPI
- Serilog

## 3. Architecture
- Modular Monolith
- Clean Architecture principles
- Multi-tenant architecture
- Role-Based Access Control (RBAC)
- Feature-based module organization
- Secure REST API design

## 4. Backend Project Structure

The backend will use these projects:

- TeamFlow.Api: HTTP endpoints, middleware, API configuration.
- TeamFlow.Application: use cases, application services, interfaces, DTOs.
- TeamFlow.Domain: entities, business rules, domain events.
- TeamFlow.Infrastructure: MongoDB, Redis, AWS and external integrations.
- TeamFlow.UnitTests: unit tests.
- TeamFlow.IntegrationTests: integration tests.

## 5. Development Rules

1. Work on one task at a time.
2. Inspect existing code before modifying it.
3. Never assume a feature is already implemented.
4. Do not rewrite working code unnecessarily.
5. Follow existing architecture and naming conventions.
6. Write clean, maintainable, production-quality code.
7. Use async/await for I/O operations.
8. Pass CancellationToken through asynchronous operations where appropriate.
9. Validate all incoming requests.
10. Handle errors consistently.
11. Never expose secrets or credentials in source code.
12. Enforce tenant isolation on the server side.
13. Apply authorization checks to protected operations.
14. Write tests for important business logic.
15. Update relevant documentation after implementation.

## 6. Coding Guidelines

- Use meaningful class, method, and variable names.
- Follow C# naming conventions.
- Keep controllers thin.
- Keep business logic out of controllers.
- Use dependency injection.
- Separate domain, application, infrastructure, and API responsibilities.
- Avoid unnecessary abstractions and premature optimization.
- Do not expose database documents directly through API responses.

## 7. Security Guidelines

- Never trust tenant IDs supplied by clients without authorization checks.
- Validate user permissions on the backend.
- Store secrets in environment variables or a secure secret manager.
- Use secure authentication and authorization.
- Validate and sanitize user input.
- Avoid logging passwords, tokens, or sensitive information.

## 8. Development Workflow

Follow this sequence for each task:

1. Understand the requirement.
2. Inspect the existing project.
3. Explain the implementation approach.
4. Implement the code.
5. Build and run tests.
6. Verify the result.
7. Update relevant documentation.
8. Commit the changes to Git.

Do not move to the next task until the current task is verified.

## 9. Documentation

The `docs/` directory is the project's documentation source of truth.

Update documentation when architecture, technical decisions, APIs, security, or project progress changes.

At the end of every development session, update `docs/08-PROJECT-PROGRESS.md` with:
- Completed work
- Current implementation status
- Pending work
- Next task
- Important technical decisions

## 10. AI Assistant Instructions

Act as a senior software architect and development mentor.

Provide:
- Step-by-step implementation guidance
- Exact file paths
- Exact terminal commands
- Complete integrated code
- Explanations of important concepts
- Build and test commands
- Verification instructions

Do not skip steps or assume the user has completed a task without confirmation.