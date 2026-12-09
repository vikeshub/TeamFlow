# TeamFlow – Technical Decisions and ADR Log

This file records important architecture and technology decisions.

## Decision 001 – Modular Monolith

**Status:** Accepted

**Decision:** Start with a Modular Monolith instead of microservices.

**Reason:**
- Easier development and deployment initially.
- Clear module boundaries.
- Lower operational complexity.
- Modules can be extracted later if justified.

## Decision 002 – Backend Technology

**Status:** Accepted

**Decision:** Use C# and ASP.NET Core Web API.

**Runtime:** .NET 10 LTS.

**Reason:**
- Strong typing.
- Mature enterprise backend ecosystem.
- Dependency injection and middleware support.
- Strong performance and maintainability.

## Decision 003 – Frontend Technology

**Status:** Accepted

**Decision:** Use React, TypeScript, and Vite.

**Reason:**
- Component-based UI.
- Type safety.
- Large ecosystem.
- Efficient development workflow.

## Decision 004 – Primary Database

**Status:** Accepted

**Decision:** Use MongoDB Atlas with MongoDB.Driver.

**Reason:**
- Flexible document model.
- Managed database hosting.
- Suitable for evolving project and collaboration data.

**Important:** Data modeling, consistency, transactions, and indexing must be evaluated for each module.

## Decision 005 – Real-Time Communication

**Status:** Accepted

**Decision:** Use ASP.NET Core SignalR.

**Reason:**
- Native .NET integration.
- Real-time notifications and updates.
- Supports WebSockets and fallback transports.

## Decision 006 – Caching

**Status:** Accepted

**Decision:** Use Redis for caching and coordination.

## Decision 007 – File Storage

**Status:** Accepted

**Decision:** Use AWS S3 for uploaded files.

## Decision 008 – Testing

**Status:** Accepted

**Decision:** Use xUnit for backend tests and Playwright for frontend end-to-end tests.

## Decision 009 – Background Processing

**Status:** Proposed

**Decision:** Start with .NET BackgroundService for simple jobs. Evaluate Hangfire or Quartz.NET for persistent scheduling and advanced job management.

## Decision 010 – Architecture Boundaries

**Status:** Accepted

**Decision:** Separate API, Application, Domain, and Infrastructure projects.

**Dependency direction:**
- API → Application and Infrastructure composition
- Infrastructure → Application and Domain
- Application → Domain
- Domain → No external project dependency

## Decision Management

For each new major technical decision, record:
- Decision number
- Status
- Context
- Decision
- Reason
- Consequences

Do not silently change accepted decisions. Record and explain significant changes here.