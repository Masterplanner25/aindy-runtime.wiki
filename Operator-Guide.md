# Operator Guide

Day-two operations for aindy-runtime: health checks, condition code triage, schema
migrations, and common issues.

## Health Check Triage

Start with `/ready` — it gives the clearest picture of what's blocking:

```bash
curl http://localhost:8000/ready | python -m json.tool
```

If `required_failures` is empty, the runtime is ready. If not, each code in the list
tells you what's wrong:

| Code in required_failures | What to check |
|---|---|
| `startup_incomplete` | Process is still initializing — wait a few seconds |
| `postgres` | Database connection. Check `DATABASE_URL` and connectivity |
| `schema` | Schema mismatch. Check `schema_state` field in the response; may need `AINDY_SCHEMA_RECONCILE=true` |
| `redis` | Redis unreachable (required by your deployment profile). Check `REDIS_URL` |
| `queue` | Queue backend unavailable. Check Redis connectivity |
| `event_bus` | Event bus subscriber failed. Check Redis |
| `worker` | Worker heartbeat missing. Start the worker process |
| `scheduler` | Scheduler not running. Check background tasks are enabled |
| `plugin_hosts` | Plugin host unhealthy. Check plugin container or sandbox configuration |

For runtime conditions (the `runtime_conditions` list in `/ready`), see [[Condition Codes]].

## Deep Health

For component-level detail:

```bash
curl http://localhost:8000/health/deep | python -m json.tool
```

Checks: database, Redis, MongoDB, scheduler, flow registry, worker heartbeat, Nodus
runtime, AI provider circuit breaker states, quota backend, syscall registry floor.

## Schema Management

Check current schema state:

```bash
curl http://localhost:8000/platform/db/status \
  -H "Authorization: Bearer $TOKEN"
```

`schema_state` values:

| Value | Meaning |
|---|---|
| `compatible` | Schema matches expectations — no action needed |
| `blank_bootstrap_required` | Fresh database, no tables yet — the runtime will create them at startup |
| `upgrade_required` | New migrations available — run `alembic upgrade head` |
| `incompatible_manual` | Schema is too far out of date — manual migration required before restart |

Running migrations:

```bash
# In Docker
docker compose exec api alembic upgrade head

# Direct
cd aindy-runtime && alembic -c AINDY/alembic.ini upgrade head
```

Migrations use `alembic_version_runtime` (not the default `alembic_version` table).

## Stuck Run Recovery

The stuck-run scanner runs automatically as a scheduled job. To trigger manually:

```bash
curl -X POST http://localhost:8000/platform/observability/stuck-runs/recover \
  -H "Authorization: Bearer $TOKEN"
```

The scanner marks runs that have exceeded `STUCK_RUN_THRESHOLD_MINUTES` (default: 30)
as failed with a `recovery` reason, and dead-letters WAIT runs whose `timeout_at` has
passed.

## Scheduler Status

Check scheduler health and watchdog stats:

```bash
curl http://localhost:8000/platform/observability/scheduler/status \
  -H "Authorization: Bearer $TOKEN"
```

Fields: `scheduler_running`, `is_leader`, lease info, watchdog last-run stats.

## Common Issues

**Port 5432 / 6379 exposed in production**

Use the production compose override to seal internal ports:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

**Redis WAIT/RESUME not propagating across instances**

Check that `REDIS_URL` is set and `AINDY_DEPLOYMENT_PROFILE=distributed-api`. WAIT/RESUME
is local-only when Redis is not configured.

**Agent runs stuck in `approved`**

The orphaned-approved watchdog runs on the scheduler and recovers these automatically.
Check the scheduler status endpoint to confirm the watchdog is registered and running.

**Worker heartbeat missing**

The worker must be running and posting a heartbeat to Redis. Start it:

```bash
docker compose --profile full up -d worker
# or
aindy-runtime worker
```

**Memory nodes not searchable by vector**

The embedding worker may not be running. Check with `GET /health/deep` — look at the
`worker` dependency status. Start the worker with `--profile full`.

## Upgrading

1. Pull the new image: `docker compose pull`
2. Run migrations: `docker compose exec api alembic upgrade head` (or let the startup do it if `AINDY_SCHEMA_RECONCILE=true`)
3. Restart: `docker compose up -d`
4. Verify: `curl http://localhost:8000/ready`

For breaking schema changes, check the release notes for manual migration steps before
restarting.
