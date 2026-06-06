# REST API

Core HTTP surfaces. All authenticated endpoints require `Authorization: Bearer {token}`.
Responses are JSON. Error responses follow the standard error envelope.

## Auth

### Register

```
POST /auth/register
```

```bash
curl -X POST http://localhost:8000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"you@example.com","password":"yourpassword"}'
```

### Login

```
POST /auth/login
```

Returns a JWT access token.

```bash
curl -X POST http://localhost:8000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"you@example.com","password":"yourpassword"}'
# → {"access_token":"eyJ...","token_type":"bearer","expires_in":3600}
```

## Health and Readiness

### Liveness

```
GET /health
```

Always returns 200 while the process is running. Returns `{"status":"healthy"}`.

### Deep Health

```
GET /health/deep
```

Returns component-level health: database, Redis, MongoDB, scheduler, syscall
registry, AI providers (circuit breaker state), and more.

### Readiness Gate

```
GET /ready
```

Returns 200 with `status: "ready"` when all required dependencies are healthy.
Returns 503 with `status: "not_ready"` and a `required_failures` list when not ready.
Used by Docker Compose and Kubernetes readiness probes.

## Runtime Version

```
GET /api/version
```

Returns runtime package version, compatibility metadata, boot mode, deployment
profile, and stable surface declarations.

## Platform API Keys

Platform API keys are scoped credentials for SDK or service-to-service access.

```
POST /platform/keys         — create a key
GET  /platform/keys         — list your keys
DELETE /platform/keys/{id}  — revoke a key
```

```bash
curl -X POST http://localhost:8000/platform/keys \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"my-service","scopes":["read_memory","write_memory"]}'
```

## Syscall Dispatch

```
GET  /platform/syscalls            — list all registered syscalls
POST /platform/syscalls/dispatch   — invoke a syscall directly
```

See [[Syscall System]] for the full dispatch interface.

## Memory

```
POST /apps/memory/nodes      — write a memory node
GET  /apps/memory/nodes      — list / filter by MAS path, namespace, type, tags
GET  /apps/memory/nodes/{id} — read a specific node
POST /apps/memory/recall     — hybrid search (vector + tag + path)
```

See [[Memory System]] for field details and retrieval semantics.

## Flows

```
POST /apps/flows/run      — execute a registered flow
GET  /apps/flows/runs     — list flow runs
GET  /apps/flows/runs/{id} — get a specific run
POST /apps/flows/events   — publish an event (resumes waiting flows)
```

## Agents

```
POST /apps/agent/runs             — create an agent run
GET  /apps/agent/runs             — list runs
GET  /apps/agent/runs/{id}        — get a specific run
POST /apps/agent/runs/{id}/approve — approve a pending_approval run
POST /apps/agent/runs/{id}/replay — create a replay of a completed run
```

## Operator / Platform

```
GET /platform/observability/scheduler/status  — scheduler role, lease, watchdog stats
GET /platform/observability/dashboard         — runtime state, conditions, deployment contract
GET /platform/db/status                       — schema state
GET /platform/syscalls                        — syscall registry listing
```

## Error Envelope

All error responses use a consistent shape:

```json
{
  "error": "Description of what went wrong",
  "code": "ERROR_CODE",
  "trace_id": "abc123"
}
```

Common HTTP status codes:
- `400` — invalid input
- `401` — missing or expired token
- `403` — insufficient capabilities
- `404` — resource not found
- `409` — conflict (e.g. concurrent approval)
- `503` — runtime not ready
