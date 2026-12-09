# TeamFlow – API Documentation

## 1. API Standards

- Protocol: HTTPS
- Style: REST
- Base path: /api/v1
- Request/response format: JSON
- Authentication: Bearer JWT (when authentication is implemented)
- Dates: ISO 8601 in UTC
- Pagination: page and pageSize initially
- Validation: server-side request validation

## 2. Standard Response Principles

Successful responses should use appropriate HTTP status codes.

Examples:
- 200 OK
- 201 Created
- 204 No Content

Error responses should use a consistent Problem Details format.

Common errors:
- 400 Bad Request
- 401 Unauthorized
- 403 Forbidden
- 404 Not Found
- 409 Conflict
- 422 Unprocessable Entity (when used by the API contract)
- 500 Internal Server Error

## 3. Planned Endpoint Groups

### Health

GET /api/v1/health

### Authentication

POST /api/v1/auth/register

POST /api/v1/auth/login

POST /api/v1/auth/refresh

POST /api/v1/auth/logout

POST /api/v1/auth/forgot-password

POST /api/v1/auth/reset-password

### Organizations

GET /api/v1/organizations

POST /api/v1/organizations

GET /api/v1/organizations/{organizationId}

PUT /api/v1/organizations/{organizationId}

### Organization Members

GET /api/v1/organizations/{organizationId}/members

POST /api/v1/organizations/{organizationId}/invitations

DELETE /api/v1/organizations/{organizationId}/members/{userId}

### Teams

GET /api/v1/organizations/{organizationId}/teams

POST /api/v1/organizations/{organizationId}/teams

GET /api/v1/organizations/{organizationId}/teams/{teamId}

PUT /api/v1/organizations/{organizationId}/teams/{teamId}

DELETE /api/v1/organizations/{organizationId}/teams/{teamId}

### Projects

GET /api/v1/organizations/{organizationId}/projects

POST /api/v1/organizations/{organizationId}/projects

GET /api/v1/organizations/{organizationId}/projects/{projectId}

PUT /api/v1/organizations/{organizationId}/projects/{projectId}

DELETE /api/v1/organizations/{organizationId}/projects/{projectId}

### Tasks

GET /api/v1/organizations/{organizationId}/projects/{projectId}/tasks

POST /api/v1/organizations/{organizationId}/projects/{projectId}/tasks

GET /api/v1/organizations/{organizationId}/tasks/{taskId}

PUT /api/v1/organizations/{organizationId}/tasks/{taskId}

DELETE /api/v1/organizations/{organizationId}/tasks/{taskId}

### Comments

GET /api/v1/organizations/{organizationId}/tasks/{taskId}/comments

POST /api/v1/organizations/{organizationId}/tasks/{taskId}/comments

## 4. API Security

- Authenticate protected endpoints.
- Verify organization membership.
- Verify resource-level permissions.
- Validate all request data.
- Apply rate limits to sensitive endpoints.
- Never trust a client-supplied organizationId without authorization.

## 5. Pagination

List endpoints should support pagination.

Example:

GET /api/v1/organizations/{organizationId}/projects?page=1&pageSize=20

## 6. API Documentation Status

These endpoints are planned, not yet implemented.

Actual request/response schemas and examples must be added as each endpoint is developed.