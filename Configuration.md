# Configuration

aindy-runtime is configured entirely via environment variables. A reference file lives
at `AINDY/.env.example` in the repository.

## Required

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string. Example: `postgresql://user:pass@localhost:5432/aindy` |
| `SECRET_KEY` | JWT signing key. Minimum 32 characters. Generate with `openssl rand -hex 32`. |

## LLM Providers

At least one provider key is required for agent runs.

| Variable | Description |
|---|---|
| `OPENAI_API_KEY` | OpenAI API key for LLM completions and text-embedding-ada-002 |
| `DEEPSEEK_API_KEY` | DeepSeek API key (alternative to OpenAI) |
| `OPENAI_MODEL` | Model name for completions. Default: `gpt-4o` |
| `DEEPSEEK_MODEL` | DeepSeek model name. Default: `deepseek-chat` |

## Infrastructure

| Variable | Description | Default |
|---|---|---|
| `REDIS_URL` | Redis connection URL. Required for distributed profiles and cross-instance WAIT/RESUME. | unset (single-instance fallback) |
| `MONGO_URI` | MongoDB connection string. Required for the embedding/memory ingestion worker. | unset |
| `MONGO_REQUIRED` | Set to `true` to block startup if MongoDB is unavailable. | `false` |

## Deployment Profile

| Variable | Description | Default |
|---|---|---|
| `AINDY_DEPLOYMENT_PROFILE` | Override detected profile. Values: `single-instance`, `distributed-api`, `distributed-worker`, `hostile-third-party`. | auto-detected from `EXECUTION_MODE` |
| `EXECUTION_MODE` | `thread` for single-instance, `distributed` for multi-process. | `thread` |
| `AINDY_BOOT_MODE` | Set to `runtime-only` to start without loading any app plugins. | auto-detected |

## Admin Bootstrap

| Variable | Description |
|---|---|
| `AINDY_BOOTSTRAP_ADMIN_EMAIL` | Email address of a registered user to grant admin on startup. Grant-only — never revokes. |

## Security

| Variable | Description | Default |
|---|---|---|
| `ENV` | Runtime environment. Values: `development`, `production`. Affects schema enforcement strictness. | `development` |
| `ALLOWED_ORIGINS` | Comma-separated CORS origins. | `*` in dev |
| `JWT_ALGORITHM` | JWT signing algorithm. | `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | JWT token lifetime in minutes. | `60` |

## Plugin Sandbox

| Variable | Description | Default |
|---|---|---|
| `AINDY_PLUGIN_SANDBOX_RUNNER` | Sandbox runner for third-party extension nodes. Values: `auto`, `insecure_dev_subprocess`, `containerized_oci`, `strong_sandbox_vm`. | `auto` |
| `AINDY_PLUGIN_CONTAINER_IMAGE` | Docker image for `containerized_oci` runner. Required when using OCI sandbox. | unset |
| `AINDY_TRUST_EXTERNAL_PYTHON_EXTENSIONS` | Legacy override flag. External Python plugins are blocked in-process even if set. | unset |

## Performance

| Variable | Description | Default |
|---|---|---|
| `AINDY_CACHE_BACKEND` | Cache backend. Values: `memory`, `redis`. Distributed profiles require `redis`. | `memory` |
| `AINDY_ENABLE_BACKGROUND_TASKS` | Enable APScheduler background jobs. Set to `false` in tests. | `true` |
| `MAX_WALL_TIME_MS` | Maximum wall-clock milliseconds for agent execution. | `300000` (5 min) |
| `STUCK_RUN_THRESHOLD_MINUTES` | Minutes before a run is considered stuck and eligible for recovery. | `30` |

## Schema Enforcement

| Variable | Description | Default |
|---|---|---|
| `AINDY_ENFORCE_SCHEMA` | Refuse to start if schema is incompatible. | `true` |
| `AINDY_SCHEMA_RECONCILE` | Allow schema reconciliation (migrations) on startup. | `false` |

## Observability

| Variable | Description | Default |
|---|---|---|
| `LOG_LEVEL` | Logging level. Values: `DEBUG`, `INFO`, `WARNING`, `ERROR`. | `INFO` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | OpenTelemetry collector endpoint. Traces are emitted if set. | unset |

## Docker Compose Profiles

When using Docker Compose, select features with `--profile`:

```bash
docker compose up -d                                     # api + postgres + redis + mongo
docker compose --profile full up -d                      # + background worker
docker compose --profile monitoring up -d                # + Prometheus
docker compose -f docker-compose.yml \
  -f docker-compose.prod.yml --profile proxy up -d       # + nginx TLS, sealed internal ports
```
