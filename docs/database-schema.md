# APIGrid Database Schema

## Design Principles

- Every tenant-owned table includes `tenant_id`
- Workspaces scope collaboration and shared assets
- Requests belong to collections
- Execution history is append-only
- Secrets are encrypted before persistence

## Core Tables

### `tenants`

| Column | Type | Notes |
|---|---|---|
| id | UUID | Primary key |
| name | VARCHAR(150) | Tenant display name |
| slug | VARCHAR(100) | Unique tenant slug |
| plan_type | VARCHAR(50) | Free, Pro, Enterprise |
| created_at | TIMESTAMP | Creation time |
| updated_at | TIMESTAMP | Update time |

### `users`

| Column | Type | Notes |
|---|---|---|
| id | UUID | Primary key |
| email | VARCHAR(255) | Unique |
| password_hash | TEXT | Secure hash |
| full_name | VARCHAR(150) | Optional display name |
| status | VARCHAR(50) | Active, invited, suspended |
| created_at | TIMESTAMP | Creation time |
| updated_at | TIMESTAMP | Update time |

### `tenant_memberships`

| Column | Type | Notes |
|---|---|---|
| id | UUID | Primary key |
| tenant_id | UUID | FK to tenants |
| user_id | UUID | FK to users |
| role | VARCHAR(50) | Admin, member |
| created_at | TIMESTAMP | Creation time |

Unique constraint:

- (`tenant_id`, `user_id`)

### `workspaces`

| Column | Type | Notes |
|---|---|---|
| id | UUID | Primary key |
| tenant_id | UUID | FK to tenants |
| name | VARCHAR(150) | Workspace name |
| description | TEXT | Optional |
| created_by | UUID | FK to users |
| created_at | TIMESTAMP | Creation time |
| updated_at | TIMESTAMP | Update time |

### `collections`

| Column | Type | Notes |
|---|---|---|
| id | UUID | Primary key |
| tenant_id | UUID | FK to tenants |
| workspace_id | UUID | FK to workspaces |
| name | VARCHAR(150) | Collection name |
| description | TEXT | Optional |
| created_by | UUID | FK to users |
| created_at | TIMESTAMP | Creation time |
| updated_at | TIMESTAMP | Update time |

### `requests`

| Column | Type | Notes |
|---|---|---|
| id | UUID | Primary key |
| tenant_id | UUID | FK to tenants |
| workspace_id | UUID | FK to workspaces |
| collection_id | UUID | FK to collections |
| name | VARCHAR(150) | Request name |
| method | VARCHAR(10) | GET, POST, etc. |
| url | TEXT | Template URL |
| headers_json | JSONB | Stored headers |
| query_params_json | JSONB | Stored query params |
| body_type | VARCHAR(50) | None, json |
| body_content | TEXT | Request body |
| auth_type | VARCHAR(50) | None, bearer, api_key |
| auth_config_json | JSONB | Auth config |
| created_by | UUID | FK to users |
| created_at | TIMESTAMP | Creation time |
| updated_at | TIMESTAMP | Update time |

### `environments`

| Column | Type | Notes |
|---|---|---|
| id | UUID | Primary key |
| tenant_id | UUID | FK to tenants |
| workspace_id | UUID | FK to workspaces |
| name | VARCHAR(150) | Environment name |
| created_by | UUID | FK to users |
| created_at | TIMESTAMP | Creation time |
| updated_at | TIMESTAMP | Update time |

### `environment_variables`

| Column | Type | Notes |
|---|---|---|
| id | UUID | Primary key |
| tenant_id | UUID | FK to tenants |
| environment_id | UUID | FK to environments |
| variable_key | VARCHAR(150) | Variable name |
| variable_value_encrypted | TEXT | Encrypted value |
| is_secret | BOOLEAN | Secret flag |
| created_at | TIMESTAMP | Creation time |
| updated_at | TIMESTAMP | Update time |

Unique constraint:

- (`environment_id`, `variable_key`)

### `execution_logs`

| Column | Type | Notes |
|---|---|---|
| id | UUID | Primary key |
| tenant_id | UUID | FK to tenants |
| workspace_id | UUID | FK to workspaces |
| request_id | UUID | FK to requests, nullable for ad hoc runs |
| executed_by | UUID | FK to users |
| target_url | TEXT | Resolved URL |
| method | VARCHAR(10) | Executed method |
| status_code | INTEGER | Response status |
| duration_ms | INTEGER | Execution time |
| request_headers_json | JSONB | Sanitized request headers |
| request_body_ref | TEXT | Optional object storage ref |
| response_headers_json | JSONB | Response headers |
| response_body_ref | TEXT | Optional object storage ref |
| response_size_bytes | BIGINT | Size tracking |
| execution_status | VARCHAR(50) | Success, error, blocked |
| error_message | TEXT | Nullable |
| created_at | TIMESTAMP | Execution time |

### `api_tests`

| Column | Type | Notes |
|---|---|---|
| id | UUID | Primary key |
| tenant_id | UUID | FK to tenants |
| workspace_id | UUID | FK to workspaces |
| request_id | UUID | FK to requests |
| name | VARCHAR(150) | Test name |
| script_content | TEXT | Test script |
| created_by | UUID | FK to users |
| created_at | TIMESTAMP | Creation time |
| updated_at | TIMESTAMP | Update time |

### `schedules`

| Column | Type | Notes |
|---|---|---|
| id | UUID | Primary key |
| tenant_id | UUID | FK to tenants |
| workspace_id | UUID | FK to workspaces |
| request_id | UUID | FK to requests |
| cron_expression | VARCHAR(100) | Schedule definition |
| enabled | BOOLEAN | On/off state |
| last_run_at | TIMESTAMP | Nullable |
| next_run_at | TIMESTAMP | Nullable |
| created_by | UUID | FK to users |
| created_at | TIMESTAMP | Creation time |
| updated_at | TIMESTAMP | Update time |

## Suggested Indexes

- `users(email)`
- `tenants(slug)`
- `tenant_memberships(tenant_id, user_id)`
- `workspaces(tenant_id, name)`
- `collections(tenant_id, workspace_id)`
- `requests(tenant_id, collection_id)`
- `environments(tenant_id, workspace_id)`
- `environment_variables(environment_id, variable_key)`
- `execution_logs(tenant_id, workspace_id, created_at desc)`
- `execution_logs(request_id, created_at desc)`
- `schedules(tenant_id, enabled, next_run_at)`

## Notes

- Large request and response bodies should eventually move to object storage with references in the database.
- Sensitive values should never be stored or returned in plain text logs.
- For MVP, keep schema simple and normalized enough to support collaboration and auditability.
