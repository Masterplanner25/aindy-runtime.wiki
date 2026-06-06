# aindy-runtime

> **v1.0.0** — Self-hostable AI agent execution runtime. Ships as `aindy-runtime` on PyPI. Deploy with Docker Compose in minutes.

aindy-runtime is the execution substrate of the A.I.N.D.Y. platform. It provides a
structured, syscall-based contract for running AI agents, DAG flows, and persistent
vector memory in production.

**Core capabilities:**
- **Syscall execution contract** — all capability calls flow through a single validated dispatcher with capability enforcement, idempotency gates, and distributed tracing
- **DAG flow engine** — directed acyclic graph execution with WAIT/RESUME semantics and crash-safe rehydration on restart
- **Structured agent runtime** — goal → plan → approval gate → execute loop with scoped capability tokens and trigger evaluation
- **Persistent vector memory** — `MemoryNode` rows with pgvector embeddings, hybrid retrieval (vector similarity + tag filter + path query), and memory traces
- **Plugin registry** — mount routers, flows, jobs, syscalls, and event handlers from external Python packages at boot time
- **Platform operator UI** — SPA dashboard served at `/platform` for flows, agents, scheduler status, and memory inspection

**Install:**
```bash
pip install aindy-runtime
aindy-runtime serve
```

**Docker Compose (recommended):**
```bash
git clone https://github.com/Masterplanner25/aindy-runtime
docker compose up -d
```

---

## Navigation

### Getting Started
| Page | Description |
|---|---|
| [[Getting Started]] | Install, Docker Compose, first request, first agent |
| [[Architecture]] | Layer model, execution pipeline, key design concepts |
| [[Configuration]] | All environment variables and their defaults |

### Core Systems
| Page | Description |
|---|---|
| [[Syscall System]] | SyscallDispatcher, envelope format, stable syscall list |
| [[Flow Engine]] | DAG flows, node types, WAIT/RESUME semantics |
| [[Agent Runtime]] | Agent lifecycle, approval gate, capability tokens, trigger evaluation |
| [[Memory System]] | MemoryNode, MAS paths, hybrid retrieval, embedding pipeline |

### Operations
| Page | Description |
|---|---|
| [[Deployment Profiles]] | single-instance, distributed-api, distributed-worker, hostile-third-party |
| [[REST API]] | Key HTTP surfaces with curl examples |
| [[Operator Guide]] | Health checks, condition code triage, schema migrations, upgrades |
| [[Condition Codes]] | Stable operator-facing status codes reference |

### Extending
| Page | Description |
|---|---|
| [[Plugin Registry]] | Building plugins — register_router, register_flow, register_job, register_syscall |

### Project
| Page | Description |
|---|---|
| [[Security]] | Trust model, admin bootstrap, JWT auth, sandbox policy |
| [[Changelog]] | Version history |
