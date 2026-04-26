# Design Patterns

[TOC]

## Existing Patterns In vLLM

| Pattern | Evidence | Why It Matters |
| - | - | - |
| Facade | `LLMEngine`, `AsyncLLM`, serving facade classes | Shields public callers from engine-core complexity |
| Factory | `EngineCoreClient.make_client`, connector factories, executor selection | Selects concrete runtime strategy from config |
| Strategy | scheduler class selection, scheduling policy choice, executor backend choice | Keeps performance-sensitive behavior configurable |
| Registry | `MULTIMODAL_REGISTRY`, `LoRAResolverRegistry`, `ToolParserManager` | Supports pluggability without central branching |
| Adapter | serving protocol objects and renderer abstractions | Bridges external request models to engine-native formats |
| Producer-consumer | message queues, `RequestOutputCollector`, worker futures queues | Decouples request admission from execution and streaming |
| Observer | metrics loggers, tracing hooks, server load metrics | Enables operational visibility with limited hot-path branching |

## Recommended Patterns For The Agent Layer

| Pattern | Role |
| - | - |
| Orchestrator | Central coordinator for turn execution and bounded task graphs |
| Ports and adapters | Keeps tool, policy, memory, and vLLM integrations replaceable |
| State machine | Makes retries, restarts, and cancellation explicit |
| Saga with compensation | Handles partial failure across tool execution and persistence |
| Bulkhead isolation | Separates inference concurrency from tool concurrency |
| Policy enforcement point | Makes authorization and quota decisions auditable |

## Patterns To Avoid

- embedding orchestration decisions into `Scheduler`
- using recursive free-form model loops without explicit step budgets
- sharing tool-worker failure domains with inference workers
