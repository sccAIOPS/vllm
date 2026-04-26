# Component Design

[TOC]

## Current Runtime Component Map

The current serving path is already layered enough to support an external
control plane.

| Layer | Components | Notes |
| - | - | - |
| Ingress | CLI, FastAPI app, request middleware, route handlers | Handles network and request lifecycle |
| Serving facade | OpenAI request models, model registry, LoRA integration, tool parser selection | Normalizes user-facing semantics |
| Engine facade | `AsyncLLM`, `LLMEngine`, `EngineCoreClient` | Converts public calls into engine operations |
| Scheduling core | `Scheduler`, `AsyncScheduler`, KV cache manager | Hot path for fairness and throughput |
| Execution | `Executor` implementations and worker wrappers | Device and process orchestration |
| Transfer plane | KV connectors, offloading, NCCL/RDMA helpers | Cross-worker or cross-instance state movement |
| Observability | metrics loggers, tracing, load endpoints | Already exposes useful control-plane signals |

The source diagram for this section is
[diagrams/c4-component-serving.puml](diagrams/c4-component-serving.puml).

## Proposed Agent Components

### Agent Gateway

Responsibilities:

- authenticate callers
- normalize agent turn requests
- attach tenant, session, and idempotency metadata
- stream step updates and final responses back to clients

### Orchestrator

Responsibilities:

- evaluate whether the turn is direct inference or multi-step execution
- build a task graph from planner output
- enforce max step count, timeout, and retry policy
- coordinate tool results with resumed inference

### Planner

Responsibilities:

- select the next action: infer, call tool, or terminate
- emit a bounded task graph rather than recursive uncontrolled turns
- keep planner prompts and tool affordances versioned

### Policy Engine

Responsibilities:

- authorize model and tool access
- validate tenant quotas and step budgets
- enforce safe fallbacks when tools are denied or unavailable

### Tool Runner

Responsibilities:

- execute external tools in isolated workers
- enforce per-tool timeout and retry policy
- return structured outputs and typed failure reasons

### Session And Memory Store

Responsibilities:

- persist conversation state and task graph progress
- store tool outputs and correlation IDs
- support idempotent turn replay after orchestrator restart

### vLLM Adapter

Responsibilities:

- translate agent step requests into chat or completion requests
- map trace IDs, tenant tags, and cancellation signals
- optionally choose between OpenAI-compatible HTTP and direct engine calls

## Dependency Rules

1. The orchestrator may call the vLLM adapter, but the scheduler must never call
   back into the orchestrator.
2. Tool execution must be out-of-process relative to the inference hot path.
3. Policy checks must complete before model execution or tool invocation begins.
4. Durable writes should occur at step boundaries, not per generated token.

## Integration Modes

### Mode A: Sidecar Or Service Boundary

Recommended first implementation.

- lowest risk to current vLLM serving path
- easiest to scale independently
- clear failure isolation between orchestration and inference

### Mode B: In-Process Integration

Use only when measured overhead from HTTP or RPC is unacceptable.

- lower network overhead
- tighter coupling to vLLM release cadence
- higher blast radius for orchestration defects

## Component Boundaries That Must Stay Stable

- `Scheduler` and executor interfaces should remain inference-only.
- `InputProcessor` and `OutputProcessor` should not become general-purpose
  workflow engines.
- The control plane should treat vLLM as a capability provider, not as a home
  for agent business logic.
