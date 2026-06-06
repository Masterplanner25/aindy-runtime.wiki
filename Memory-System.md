# Memory System

aindy-runtime's memory system stores structured, vector-embedded nodes in PostgreSQL
(via pgvector). Memory nodes are retrieved by vector similarity, tag filter, or path
query — or any combination.

## MemoryNode Schema

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Unique identifier |
| `content` | Text | The memory content |
| `namespace` | String | Logical grouping (e.g. `sales`, `notes`, `agent_output`) |
| `type` | String | Node type (e.g. `fact`, `observation`, `summary`, `trace`) |
| `tags` | String[] | Searchable tags |
| `embedding` | Vector(1536) | OpenAI text-embedding-ada-002 vector |
| `impact_score` | Float | Manual or computed importance score |
| `usage_count` | Int | Times this node has been read/referenced |
| `causal_depth` | Int | Depth in a causal chain (for trace nodes) |
| `mas_path` | String | Full Memory Address Space path |
| `created_at` | Timestamp | Write timestamp |

## Memory Address Space (MAS) Paths

Every memory node has an address: `/memory/{tenant}/{namespace}/{type}/{id}`

Examples:
```
/memory/default/sales/fact/uuid-123
/memory/default/agent_output/summary/uuid-456
/memory/default/notes/observation/uuid-789
```

This path structure enables tree queries — read everything under a namespace, or
filter to a specific type within a namespace.

## Writing Memory

Via the REST API:

```bash
curl -X POST http://localhost:8000/apps/memory/nodes \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "Q2 revenue exceeded target by 12%",
    "namespace": "sales",
    "type": "fact",
    "tags": ["revenue", "q2", "performance"],
    "impact_score": 0.9
  }'
```

Via syscall:

```json
{
  "syscall": "sys.v1.memory.write",
  "input": {
    "content": "Q2 revenue exceeded target by 12%",
    "namespace": "sales",
    "type": "fact",
    "tags": ["revenue", "q2"]
  }
}
```

Writes are immediately acknowledged. Embedding computation runs in a background
worker queue — the node is searchable by exact match and tag immediately, and by
vector similarity once the embedding job completes.

## Searching Memory

Hybrid retrieval combines vector similarity with filters:

```bash
curl -X POST http://localhost:8000/apps/memory/recall \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "recent revenue performance",
    "namespace": "sales",
    "tags": ["q2"],
    "limit": 10,
    "min_score": 0.75
  }'
```

Results are ranked by: vector similarity × impact_score × usage_count × causal_depth.

## Reading by Path

```bash
curl "http://localhost:8000/apps/memory/nodes?mas_path=/memory/default/sales/fact" \
  -H "Authorization: Bearer $TOKEN"
```

## Memory Traces

A memory trace records a causal chain — for example, the sequence of memory reads
that led to an agent's decision. Traces are written as nodes of type `trace` and
linked by `causal_depth`.

```json
{
  "syscall": "sys.v1.memory.trace",
  "input": {
    "content": "Agent recalled 3 sales facts; decided to escalate",
    "namespace": "agent_output",
    "source_node_ids": ["uuid-123", "uuid-456"],
    "causal_depth": 2
  }
}
```

## Embedding Pipeline

1. `memory_ingest_service.write()` writes the node row and queues an embedding job
2. The background embedding worker calls OpenAI `text-embedding-ada-002`
3. The embedding vector (1536 dimensions) is stored in the `embedding` column
4. pgvector enables ANN search with `<=>` (cosine distance) at query time

The worker runs as a separate process in distributed deployments (`--profile full`).
In single-instance mode it runs as a background thread.

## pgvector Requirement

The PostgreSQL instance must have the `vector` extension enabled. The Docker Compose
setup uses `pgvector/pgvector:pg16` which has it pre-installed. For a custom
PostgreSQL instance, run `CREATE EXTENSION IF NOT EXISTS vector;` before starting
the runtime.
