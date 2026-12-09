# TeamFlow – Database Design

## 1. Database Technology

Primary database: MongoDB Atlas

Application access: MongoDB.Driver

Redis is used for caching and coordination, not as the primary database.

## 2. Design Principles

- Use MongoDB collections based on domain boundaries.
- Use ObjectId for document identifiers unless a specific requirement justifies another type.
- Store timestamps in UTC.
- Add indexes for frequently queried fields.
- Avoid unbounded embedded arrays.
- Validate document structures.
- Include tenant identifiers in tenant-scoped documents.
- Enforce tenant isolation in repository and application layers.

## 3. Planned Collections

### Identity and Organizations

**users**
- _id
- email
- normalizedEmail
- passwordHash
- displayName
- avatarUrl
- isEmailVerified
- status
- createdAt
- updatedAt

**organizations**
- _id
- name
- slug
- ownerUserId
- settings
- createdAt
- updatedAt

**memberships**
- _id
- organizationId
- userId
- role
- status
- joinedAt

**invitations**
- _id
- organizationId
- email
- role
- tokenHash
- expiresAt
- invitedBy
- status
- createdAt

### Teams and Projects

**teams**
- _id
- organizationId
- name
- description
- leadUserId
- memberUserIds
- createdAt
- updatedAt

**projects**
- _id
- organizationId
- name
- description
- status
- priority
- managerUserId
- teamIds
- startDate
- dueDate
- createdAt
- updatedAt

**projectMemberships**
- _id
- organizationId
- projectId
- userId
- role
- createdAt

### Tasks and Collaboration

**tasks**
- _id
- organizationId
- projectId
- title
- description
- status
- priority
- assigneeUserIds
- reporterUserId
- dueDate
- parentTaskId
- labelIds
- dependencyTaskIds
- createdAt
- updatedAt

**comments**
- _id
- organizationId
- taskId
- authorUserId
- content
- createdAt
- updatedAt

**attachments**
- _id
- organizationId
- taskId
- uploadedByUserId
- storageKey
- fileName
- contentType
- size
- createdAt

**activityLogs**
- _id
- organizationId
- actorUserId
- resourceType
- resourceId
- action
- metadata
- createdAt

### Notifications

**notifications**
- _id
- organizationId
- recipientUserId
- type
- title
- message
- resourceType
- resourceId
- isRead
- createdAt

## 4. Important Indexes

Planned indexes include:

- users.normalizedEmail: unique
- organizations.slug: unique
- memberships: unique compound index on organizationId + userId
- tasks: organizationId + projectId + status
- tasks: organizationId + assigneeUserIds + dueDate
- comments: organizationId + taskId + createdAt
- notifications: organizationId + recipientUserId + isRead + createdAt

Index definitions must be validated against actual query patterns before implementation.

## 5. Data Isolation

Every tenant-owned document must contain organizationId.

Repository queries must include the authorized organizationId.

Do not rely on frontend filtering for tenant isolation.

## 6. Relationship Strategy

MongoDB references will be used for relationships that:
- Grow independently
- Are frequently queried separately
- Could create large documents

Embedding will be considered for small, bounded, tightly coupled data.

## 7. Migration and Schema Changes

MongoDB does not use relational migrations in the same way as SQL databases.

Schema changes must be versioned and applied through controlled migration or backfill scripts when necessary.

## 8. Implementation Status

This is an initial logical design. Final collection schemas, validation rules, indexes, and query strategies will be refined during implementation.