# Syscall System

The `SyscallDispatcher` is the single entry point for all capability calls in
aindy-runtime. Every operation that reads, writes, or transforms data flows through
the dispatcher rather than being called directly. This enforces schema validation,
capability checking, tenant isolation, and idempotency uniformly.

## Syscall Name Format

```
sys.v1.domain.action
```

- `sys` — all syscalls are in the `sys` namespace
- `v1` — API version (stable surface, changes require a major version bump)
- `domain` — capability domain (memory, flow, event, llm, job, ...)
- `action` — the specific operation

## Calling a Syscall via HTTP

Syscalls are invoked via the `/platform/syscalls` surface or indirectly through
domain-specific route handlers (which call the dispatcher internally).

Direct dispatch (platform API key required):

```bash
curl -X POST http://localhost:8000/platform/syscalls/dispatch \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "syscall": "sys.v1.memory.write",
    "input": {
      "content": "Hello from syscall",
      "namespace": "demo",
      "type": "note"
    }
  }'
```

## Response Envelope

Every syscall returns a uniform envelope:

```json
{
  "status": "success",
  "data": { ... },
  "trace_id": "abc123",
  "execution_unit_id": "eu_xyz",
  "syscall": "sys.v1.memory.write",
  "version": "v1",
  "duration_ms": 42,
  "error": null,
  "warning": null
}
```

`status` is always `"success"` or `"error"`. On error, `data` is null and `error`
contains the message.

## Stable Syscall Reference

| Syscall | Description |
|---|---|
| `sys.v1.memory.write` | Write a MemoryNode (queues embedding in background) |
| `sys.v1.memory.read` | Read a MemoryNode by MAS path |
| `sys.v1.memory.search` | Hybrid retrieval — vector similarity + tag filter + path query |
| `sys.v1.memory.tree` | List MemoryNodes under a MAS path prefix |
| `sys.v1.memory.trace` | Record a memory trace event |
| `sys.v1.flow.run` | Execute a registered flow by name |
| `sys.v1.flow.execute_intent` | Execute a flow from an intent description |
| `sys.v1.event.emit` | Publish an event (resumes any waiting flows) |
| `sys.v1.event.wait` | Suspend the current flow until an event fires |
| `sys.v1.nodus.execute` | Execute a Nodus script with injected context |
| `sys.v1.job.submit` | Submit a background job to the distributed queue |
| `sys.v1.llm.complete` | Structured LLM completion (OpenAI or DeepSeek backend) |

## Capability Enforcement

Every syscall call is associated with a `SyscallContext` that carries the caller's
granted capabilities. If the caller's context does not include the required capability
for the syscall, dispatch raises `SyscallContractViolation` before the handler runs.

Capabilities are granted through Platform API keys (scoped at creation) or through
agent capability tokens (scoped per agent run approval).

## Idempotency

Syscall handlers marked `EXACTLY_ONCE` use the `EffectRecord` gate:

1. Before executing, the dispatcher writes a `pending` EffectRecord to the database
2. After success, it updates to `success` (durable commit)
3. On a duplicate call with the same idempotency key, the cached result is returned without re-executing the handler

This ensures that retried requests (network errors, client retries) never double-apply
side effects. The idempotency key is passed in the `X-Idempotency-Key` request header.

## Listing Available Syscalls

```bash
curl http://localhost:8000/platform/syscalls \
  -H "Authorization: Bearer $TOKEN"
```

Returns all registered syscalls with their name, version, capability requirements,
and schema.
