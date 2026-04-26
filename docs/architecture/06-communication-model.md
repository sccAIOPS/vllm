# Communication Model

[TOC]

The source diagram for this section is
[diagrams/comms-model.puml](diagrams/comms-model.puml).

## Current Communication Paths

| From | To | Channel | Semantics |
| - | - | - | - |
| Client | API server | HTTP / SSE | Request-response with optional streaming |
| API server | Async engine facade | In-process async calls | High-level request lifecycle |
| Engine facade | Engine core | ZMQ or in-process call | Request submission and engine control |
| Engine core | Workers | Message queues and shared memory | Batch dispatch and response collection |
| Workers | Workers | NCCL and device collectives | Tensor-parallel or pipeline execution |
| Scheduler | KV connectors | Connector-specific RPC or shared memory | Prefix cache, remote KV transfer, or offload coordination |
| Runtime | Metrics and traces | logging, metrics, tracing | Observability and debugging |

## Proposed Agent Communication Paths

| From | To | Channel | Semantics |
| - | - | - | - |
| Client | Agent gateway | HTTP or RPC | Turn submission, streaming updates, cancellation |
| Agent gateway | Orchestrator | In-process call or RPC | Normalized turn execution |
| Orchestrator | Policy engine | RPC or library call | Authorization, quotas, and degradation decisions |
| Orchestrator | Tool runner | RPC or queue | Slow or side-effecting tool execution |
| Orchestrator | Memory store | Database client | Step-boundary persistence |
| Orchestrator | vLLM adapter | In-process call or RPC | Inference step invocation |
| vLLM adapter | vLLM API server | HTTP | Lowest-risk integration mode |
| vLLM adapter | Direct engine client | Process-local call | Lower overhead, higher coupling |

## Correlation Requirements

Every external turn should carry:

- `tenant_id`
- `session_id`
- `turn_id`
- `trace_id`
- `idempotency_key`

Those identifiers must survive across gateway logs, orchestrator persistence,
tool execution records, and vLLM request metadata.

## Backpressure Rules

1. Apply queue limits at the agent gateway before vLLM admission.
2. Apply separate limits for tool concurrency and inference concurrency.
3. Treat streaming fanout as a distinct resource from inference throughput.
4. Never let slow tool calls hold scheduler resources indirectly.
