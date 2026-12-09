# TeamFlow – Security Guidelines

## 1. Security Objectives

Protect:
- User accounts
- Organization data
- Projects and tasks
- Uploaded files
- Authentication tokens
- Internal application services

## 2. Authentication

- Use secure password hashing (prefer ASP.NET Core Identity's password hashing facilities or an established equivalent).
- Never store plaintext passwords.
- Use short-lived access tokens.
- Securely manage refresh tokens.
- Rotate refresh tokens and support revocation.
- Verify email addresses.
- Rate-limit login and password reset endpoints.

## 3. Authorization

- Apply authorization on the backend.
- Use role-based and resource-based authorization.
- Verify permissions for every protected operation.
- Never rely on frontend role checks as the security boundary.

## 4. Multi-Tenant Security

- Resolve the active organization from authenticated and authorized context.
- Verify user membership for every organization-scoped request.
- Include organizationId in tenant-scoped database queries.
- Prevent cross-tenant reads and writes.
- Test access attempts between two different organizations.
- Avoid trusting organization IDs supplied by clients.

## 5. API Security

- Enforce HTTPS in production.
- Validate request payloads.
- Configure CORS with explicit allowed origins.
- Apply rate limits.
- Use secure HTTP headers.
- Return safe error messages.
- Do not expose stack traces in production.
- Protect against mass assignment and over-posting.

## 6. Secrets Management

- Never commit passwords, connection strings, private keys, or API tokens.
- Use local user secrets or environment variables during development.
- Use a secure secret manager in production.
- Rotate compromised credentials.

## 7. File Upload Security

- Validate file size and allowed content types.
- Do not trust file extensions alone.
- Generate server-controlled storage keys.
- Use private S3 buckets by default.
- Use short-lived presigned URLs.
- Enforce tenant and resource authorization for uploads and downloads.

## 8. Logging and Auditing

- Never log passwords, access tokens, refresh tokens, or sensitive secrets.
- Log security-relevant events.
- Record important organization and project changes.
- Restrict access to audit logs.

## 9. Dependencies and Infrastructure

- Keep dependencies updated.
- Scan dependencies for known vulnerabilities.
- Protect production configuration.
- Restrict database and Redis network access.
- Use least-privilege IAM roles.
- Back up important data and test recovery.

## 10. Testing Requirements

Security tests must cover:
- Unauthenticated access
- Unauthorized role access
- Cross-tenant access
- Invalid tokens
- Expired and revoked sessions
- Input validation
- File upload restrictions
- Rate limiting

Security is a release requirement, not a final optional task.