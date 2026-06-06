# Security

## Trust Model

aindy-runtime's current maximum supported security claim is **trusted-internal**:

- All connected clients, plugins, and operators are assumed to be trusted actors under your control
- Third-party plugin code should be treated as first-party trusted code unless the OCI sandbox is configured
- The runtime is not certified for running hostile third-party workloads without the `hostile-third-party` deployment profile and verified sandbox attestation

This is stated explicitly in the deployment profile contracts and will not be silently upgraded.

## Authentication

### JWT Auth

All API endpoints (except `/health`, `/ready`, `/api/version`) require a JWT bearer token.

```bash
# Login to get a token
curl -X POST http://localhost:8000/auth/login \
  -d '{"email":"you@example.com","password":"yourpassword"}'
```

Tokens are signed with `SECRET_KEY` using `HS256`. Set `ACCESS_TOKEN_EXPIRE_MINUTES` to
control expiry (default: 60 minutes).

### Platform API Keys

For service-to-service or SDK access, create a scoped Platform API key:

```bash
curl -X POST http://localhost:8000/platform/keys \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"name":"my-service","scopes":["read_memory","write_memory"]}'
```

API keys carry explicit capability scopes — they cannot call syscalls outside their
granted set. Keys are stored as bcrypt-hashed values; the raw key is only returned at
creation time.

## Admin Bootstrap

The admin grant system is **grant-only** — `is_admin` can be set to `true` but never
to `false` via the bootstrap mechanism.

Two grant paths:
- **Env var** (requires restart): `AINDY_BOOTSTRAP_ADMIN_EMAIL=you@example.com`
- **CLI** (no restart): `aindy-runtime auth promote-admin you@example.com`

**First-registered-user-gets-admin is intentionally not implemented.** `POST /auth/register`
is unauthenticated and public. Granting admin to the first caller would be a
privilege-escalation race on any non-localhost deployment.

## Capability Enforcement

Every syscall call is checked against the caller's `SyscallContext.capabilities`. A
caller without the required capability receives `SyscallContractViolation` before the
handler runs — no partial execution. Capabilities are granted via:

- Platform API keys (scoped at creation)
- Agent capability tokens (scoped at approval time, cannot be expanded mid-execution)

## Extension Sandbox Policy

aindy-runtime runs extension/plugin code through a sandbox. Three tiers:

| Runner | Assurance class | When to use |
|---|---|---|
| `insecure_dev_subprocess` | insecure-dev | Local development only; never in production with third-party code |
| `containerized_oci` | container-grade-sandbox | Production with first-party or trusted third-party plugins |
| `strong_sandbox_vm` | strong-sandbox-tier | Required for `hostile-third-party` profile (experimental) |

Configure:

```bash
AINDY_PLUGIN_SANDBOX_RUNNER=containerized_oci
AINDY_PLUGIN_CONTAINER_IMAGE=your-image:pinned
```

The sandbox escape suite (`pytest -m sandbox_escape`) verifies runtime isolation
guarantees on the CI host. See the `docs/runtime/SANDBOX_ESCAPE_AUDIT.md` in the
repository for the full audit log.

## CORS

Configure allowed origins via `ALLOWED_ORIGINS` (comma-separated). In production,
set this to your exact frontend domain(s). Default in development is `*`.

## Rate Limiting

Per-endpoint rate limits are enforced via `slowapi`. Defaults are conservative for
production. Limits are configurable per-route in the route definitions.

## Reporting Security Issues

Please report security vulnerabilities privately to the maintainer before public
disclosure. See the GitHub repository security policy for contact details.
