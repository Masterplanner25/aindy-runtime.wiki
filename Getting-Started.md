# Getting Started

> **v1.0.0** — `aindy-runtime` is stable for self-hosted deployment. The syscall contract, flow engine, and agent runtime are production-ready.

## Prerequisites

- Docker + Docker Compose (recommended path)
- Or: Python 3.11+ for direct install

## Docker Compose (Recommended)

The fastest way to run a complete aindy-runtime stack — API, PostgreSQL, Redis, and MongoDB:

```bash
git clone https://github.com/Masterplanner25/aindy-runtime
cd aindy-runtime
cp AINDY/.env.example AINDY/.env
# Edit .env: set SECRET_KEY, OPENAI_API_KEY (or DEEPSEEK_API_KEY)
docker compose up -d
```

Check it's healthy:

```bash
curl http://localhost:8000/health
# {"status":"healthy"}

curl http://localhost:8000/ready
# {"status":"ready","required_failures":[]}
```

The platform UI is at `http://localhost:8000/platform`.

## Direct Install

```bash
pip install aindy-runtime
```

Set required environment variables:

```bash
export DATABASE_URL=postgresql://user:pass@localhost:5432/aindy
export SECRET_KEY=your-secret-key-32-chars-min
export OPENAI_API_KEY=sk-...
```

Start the server:

```bash
aindy-runtime serve
# or: uvicorn AINDY.runtime_only:app --host 0.0.0.0 --port 8000
```

## Register and Login

```bash
# Register
curl -X POST http://localhost:8000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"you@example.com","password":"yourpassword"}'

# Login — get a JWT
curl -X POST http://localhost:8000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"you@example.com","password":"yourpassword"}'
# → {"access_token":"eyJ...","token_type":"bearer"}

export TOKEN=eyJ...
```

## Your First Syscall

All capability calls go through the syscall dispatcher. Write a memory node:

```bash
curl -X POST http://localhost:8000/apps/memory/nodes \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "aindy-runtime stores memory as vector-embedded nodes",
    "namespace": "notes",
    "type": "fact",
    "tags": ["runtime","memory"]
  }'
```

Search memory:

```bash
curl -X POST http://localhost:8000/apps/memory/recall \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "how does memory storage work", "limit": 5}'
```

## Your First Agent Run

Create an agent run:

```bash
curl -X POST http://localhost:8000/apps/agent/runs \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "objective": "Summarize what you know about memory in aindy-runtime",
    "risk_level": "low"
  }'
# → {"id":"run_abc123","status":"pending_approval"}
```

Approve it:

```bash
curl -X POST http://localhost:8000/apps/agent/runs/run_abc123/approve \
  -H "Authorization: Bearer $TOKEN"
# → {"id":"run_abc123","status":"approved"}
```

Poll for completion:

```bash
curl http://localhost:8000/apps/agent/runs/run_abc123 \
  -H "Authorization: Bearer $TOKEN"
# → {"status":"completed","result":{...}}
```

## Promote an Admin

The first user you create is a regular user. Promote an admin:

```bash
# Via CLI (no restart needed)
aindy-runtime auth promote-admin you@example.com

# Or via env var (requires restart)
export AINDY_BOOTSTRAP_ADMIN_EMAIL=you@example.com
```

## Next Steps

- [[Architecture]] — understand the execution model
- [[Deployment Profiles]] — choose the right profile for production
- [[Syscall System]] — call capabilities directly from your own code
- [[Agent Runtime]] — build structured AI workflows
- [[Plugin Registry]] — extend the runtime with your own domain app
