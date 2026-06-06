# Flow Engine

The flow engine executes directed acyclic graphs (DAGs) of nodes. Each node is a
registered callable that receives input, produces output, and may call syscalls.
Flows support WAIT/RESUME semantics — a flow can suspend mid-execution, survive a
process restart, and resume when an external event fires.

## Flow Concepts

**Flow definition** — a named DAG registered in the flow registry. Defined in Python
code or via the plugin ABI.

**FlowRun** — a single execution instance of a flow. Has a unique `run_id`, persisted
state, and a status in `{running, waiting, completed, failed}`.

**Node** — one step in the DAG. Receives the output of predecessor nodes and the
flow's shared context dict.

**WAIT node** — suspends the flow until a named event fires. The runtime saves the
flow state and releases the execution thread. When the event fires, the flow is
re-enqueued and execution continues from the WAIT node.

## Running a Flow

Via the REST API:

```bash
curl -X POST http://localhost:8000/apps/flows/run \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "flow_name": "my_flow",
    "input": {"key": "value"}
  }'
# → {"run_id": "run_abc123", "status": "running"}
```

Via syscall:

```json
{
  "syscall": "sys.v1.flow.run",
  "input": {
    "flow_name": "my_flow",
    "input": {"key": "value"}
  }
}
```

## Flow Run Lifecycle

```
pending → executing → completed
                   ↘ failed
                   ↘ waiting → (event fires) → executing → ...
```

| Status | Meaning |
|---|---|
| `running` | Execution is in progress |
| `waiting` | Suspended on a WAIT node; `waiting_for` field names the event |
| `completed` | Flow finished successfully |
| `failed` | Flow terminated with an error |

## WAIT / RESUME

A flow enters `waiting` when a node calls `sys.v1.event.wait`:

```python
# Inside a flow node
result = await dispatcher.dispatch(
    "sys.v1.event.wait",
    input={"event_type": "payment.confirmed", "timeout_seconds": 3600},
    context=syscall_context,
)
```

The flow remains suspended until another caller emits the matching event:

```bash
curl -X POST http://localhost:8000/apps/flows/events \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"event_type": "payment.confirmed", "payload": {"order_id": "ord_123"}}'
```

**Cross-instance resume** — when Redis is configured, `EventBus` broadcasts the event
via pub/sub to all API instances. Any instance that has the flow registered in its
local scheduler picks up the resume. Without Redis, resume is local-only.

**Crash safety** — on restart, the rehydration system re-registers all `waiting`
FlowRun rows with the scheduler engine. No flows are permanently stranded.

## Priority Scheduling

The scheduler engine has three priority lanes: `high`, `normal`, `low`. Flows
submitted via `sys.v1.flow.run` default to `normal`. Priority can be specified in
the flow definition or overridden at runtime.

## Nodus Script Execution

Flows can execute `.nd` (Nodus) scripts via `sys.v1.nodus.execute`. The Nodus worker
injects memory builtins (`recall`, `search`, `write`) backed by the flow's memory
context, and a `WorkerWaitSignal` exception that propagates WAIT semantics back to
the flow engine.

See the [nodus-lang](https://github.com/Masterplanner25/Nodus) repository for the
Nodus language reference.
