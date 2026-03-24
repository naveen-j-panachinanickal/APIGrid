# APIGrid Architecture

## Recommended Starting Point

Build APIGrid as a modular monolith first, with clear domain modules that can later be extracted into services. This keeps deployment and debugging simple while preserving a clean scaling path.

## System Context

### Clients

- Web application
- Future CLI
- Future browser extension

### Core Backend Domains

- Auth and tenant management
- Workspace and collection management
- Request execution
- Environment variable resolution
- History logging
- Monitoring scheduler
- Notifications

## Proposed MVP Architecture

### Frontend

- Next.js application
- React-based request builder UI
- Monaco Editor for JSON bodies and future scripting

### Backend

- Spring Boot application
- Domain modules separated by package and service boundary
- REST APIs for frontend consumption
- Async job handling for longer-running executions if needed

### Data Layer

- PostgreSQL as primary database
- Redis for cache, rate limiting, and short-lived execution state
- S3 for large payload archival and backups in later phases

## Domain Modules

### Auth Module

- User registration and login
- JWT issuance
- Role and membership checks

### Tenant Module

- Tenant creation
- Membership management
- Workspace ownership and access rules

### Collection Module

- Collections CRUD
- Request CRUD
- Sharing within workspaces

### Environment Module

- Environment CRUD
- Variable resolution and precedence

### Execution Module

- Outbound request execution
- Auth header injection
- Response parsing
- Timing metrics
- Guardrails for restricted destinations

### History Module

- Execution logging
- Request/response summaries
- Filtering and retrieval APIs

## Security Architecture

### Outbound Request Protection

- Block private IP ranges by default
- Resolve DNS before execution and validate target IPs
- Limit redirects and re-validate every hop
- Enforce method, timeout, header, and body size restrictions

### Abuse Prevention

- Per-user and per-tenant rate limits
- Daily quotas by plan
- Payload and response size caps
- Audit logs for suspicious behavior

### Secret Handling

- Encrypt environment secrets at rest
- Mask sensitive values in logs and UI
- Separate secret read permissions from general edit permissions

## Scaling Path

### Step 1

Single deployable application with module boundaries.

### Step 2

Extract execution and monitoring into separate services if request load grows significantly.

### Step 3

Introduce an event backbone for history, monitoring events, and notifications.

## Event Candidates for Later Phases

- `request.executed`
- `history.logged`
- `monitor.check.completed`
- `alert.triggered`
- `collection.shared`

## Deployment Recommendation

### MVP

- Next.js frontend
- Spring Boot backend
- PostgreSQL RDS
- Redis
- ECS deployment

### Later

- Separate worker services
- Managed queue/event platform
- Regional scaling and enterprise isolation

## Observability

- Structured application logs
- Metrics for execution count, latency, failures, and rate-limit hits
- Error tracking for frontend and backend
- Basic dashboards for tenant activity and system health
