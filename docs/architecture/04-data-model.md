# Data Model

[TOC]

## Current Runtime Data Model

vLLM does not center its serving path around a durable relational schema. The
core serving data model is mostly transient and process-local.

| Entity | Kind | Purpose | Anchor |
| - | - | - | - |
| `VllmConfig` | Configuration aggregate | Carries model, scheduler, parallel, and observability settings | [vllm/config](../../vllm/config) |
| `EngineCoreRequest` | Request DTO | Canonical request passed into engine core | [vllm/v1/engine/input_processor.py](../../vllm/v1/engine/input_processor.py) |
| `Request` | Mutable runtime state | Tracks scheduling and KV state for one in-flight request | [vllm/v1/request.py](../../vllm/v1/request.py) |
| `RequestState` | Output-side state | Tracks detokenization, streaming, and per-request output assembly | [vllm/v1/engine/output_processor.py](../../vllm/v1/engine/output_processor.py) |
| `SchedulerOutput` | Batch work description | Tells executors what to run in the next step | [vllm/v1/core/sched/output.py](../../vllm/v1/core/sched/output.py) |
| `ModelRunnerOutput` | Worker response | Returns logits, sampled tokens, and model-side metadata | [vllm/v1/outputs.py](../../vllm/v1/outputs.py) |
| `LoRARequest` | Adapter selection state | Binds requests to dynamic adapters | [vllm/lora/request.py](../../vllm/lora/request.py) |

## Proposed Durable Agent Data Model

The source diagram for this section is
[diagrams/erd-runtime-state.puml](diagrams/erd-runtime-state.puml).

| Entity | Key Fields | Purpose |
| - | - | - |
| `AgentSession` | `session_id`, `tenant_id`, `status`, `version` | Durable conversation and orchestration envelope |
| `TaskGraph` | `graph_id`, `session_id`, `root_turn_id`, `status` | Captures the bounded plan for one turn |
| `TaskStep` | `step_id`, `graph_id`, `kind`, `status`, `attempt_count` | Tracks each inference or tool action |
| `InferenceInvocation` | `invocation_id`, `step_id`, `model`, `request_id` | Correlates agent steps with vLLM requests |
| `ToolCallRecord` | `tool_call_id`, `step_id`, `tool_name`, `idempotency_key` | Auditable tool execution record |
| `MemoryItem` | `memory_id`, `session_id`, `scope`, `summary` | Stores distilled context instead of raw token history only |
| `PolicyDecision` | `decision_id`, `session_id`, `subject`, `allow` | Durable record for deny, allow, or degrade decisions |

## Consistency Rules

1. `AgentSession.version` must increment on every successful step commit.
2. `TaskStep` must be persisted before external tool execution begins.
3. `InferenceInvocation.request_id` must store the outward-facing request ID and
   the internal vLLM request ID when both exist.
4. `ToolCallRecord.idempotency_key` must be unique per session and tool intent.
5. `PolicyDecision` must be linked to the triggering session or turn so denials
   are explainable.

## Storage Guidance

- Keep the high-volume token stream in vLLM's transient runtime.
- Persist only step boundaries, summaries, and external side effects.
- Prefer append-only audit records for tool and policy events.
