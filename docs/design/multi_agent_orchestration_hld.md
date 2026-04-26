# Multi-Agent Orchestration HLD

[TOC]

## Status

Proposed design. This document describes where a multi-agent system should fit
relative to the current vLLM architecture. It does not imply the feature is
already implemented.

## Goals

- add a bounded multi-agent control plane on top of vLLM
- preserve current scheduler, executor, and worker responsibilities
- support tool use, memory, policy, and restart-safe orchestration
- keep no-tool requests close to the current serving path

## Existing Modules Affected

Primary integration points:

- [vllm/entrypoints/openai/api_server.py](../../vllm/entrypoints/openai/api_server.py)
- [vllm/entrypoints/openai/engine/serving.py](../../vllm/entrypoints/openai/engine/serving.py)
- [vllm/entrypoints/openai/models/serving.py](../../vllm/entrypoints/openai/models/serving.py)
- [vllm/v1/engine/llm_engine.py](../../vllm/v1/engine/llm_engine.py)
- [vllm/v1/engine/core_client.py](../../vllm/v1/engine/core_client.py)
- [vllm/v1/core/sched/scheduler.py](../../vllm/v1/core/sched/scheduler.py)
- [vllm/v1/executor](../../vllm/v1/executor)

Modules that should remain inference-focused and unchanged in responsibility:

- scheduler implementations
- executor implementations
- worker and connector layers

## Proposed Topology

Recommended first topology:

1. Agent gateway as a separate process or service.
2. Orchestrator as a separate process or service.
3. vLLM used through the existing OpenAI-compatible server.
4. Session and memory state stored in an external durable store.

This topology maximizes blast-radius isolation and keeps the current inference
stack stable.

## High-Level Components

### Agent Gateway

- accepts turn requests
- performs authentication and request normalization
- attaches correlation IDs and session identifiers
- handles client streaming and cancellation

### Orchestrator

- loads session state
- invokes the planner
- executes the bounded task graph
- enforces retries, degradation, and deadlines

### Tool Runner

- executes external tools outside the inference process tree
- returns typed tool results and failure reasons

### Policy Engine

- authorizes tools and model classes
- enforces per-tenant quotas and budgets
- chooses fail, retry, or degrade behavior

### vLLM Adapter

- converts step intents into vLLM chat or completion requests
- propagates trace IDs and cancellation handles
- chooses between HTTP and direct-engine integration modes

## External Contracts

### Agent Turn Request

```json
{
  "tenant_id": "tenant-123",
  "session_id": "sess-456",
  "turn_id": "turn-789",
  "idempotency_key": "idem-0001",
  "messages": [],
  "tools": [],
  "limits": {
    "max_steps": 8,
    "deadline_ms": 30000
  }
}
```

### Agent Turn Event

```json
{
  "session_id": "sess-456",
  "turn_id": "turn-789",
  "step_id": "step-003",
  "state": "waiting_on_inference",
  "trace_id": "trace-abc"
}
```

## Security Controls

- explicit tool allowlists
- tenant-scoped quotas checked before execution
- isolated tool runners
- audit records for deny, degrade, retry, and side effects

## Rollout Plan

1. Sidecar gateway + orchestrator with HTTP adapter to current server.
2. Durable state store and tracing.
3. Tool runner and policy engine.
4. Direct-engine adapter only if the no-tool path overhead is materially high.

## Reference Diagrams

- [../architecture/diagrams/c4-container.puml](../architecture/diagrams/c4-container.puml)
- [../architecture/diagrams/seq-agent-turn.puml](../architecture/diagrams/seq-agent-turn.puml)
