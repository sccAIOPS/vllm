# Multi-Agent System Overview

[TOC]

## Scope

This architecture set documents two things together:

1. The current vLLM serving runtime that already exists in this repository.
2. A proposed multi-agent control plane that uses vLLM as its inference
   substrate without modifying the scheduler or executor hot path.

The proposal is grounded in the current serving and engine boundaries described
in [../design/arch_overview.md](../design/arch_overview.md), especially the
OpenAI-compatible API server, the V1 engine core, and the executor stack.

## Why A Separate Agent Layer

vLLM is optimized around a tight request scheduling loop:

- request ingress and normalization in
  [vllm/entrypoints/openai/api_server.py](../../vllm/entrypoints/openai/api_server.py)
- serving facade logic in
  [vllm/entrypoints/openai/engine/serving.py](../../vllm/entrypoints/openai/engine/serving.py)
- request assembly in
  [vllm/v1/engine/input_processor.py](../../vllm/v1/engine/input_processor.py)
- scheduling in
  [vllm/v1/core/sched/scheduler.py](../../vllm/v1/core/sched/scheduler.py)
- execution in
  [vllm/v1/executor/multiproc_executor.py](../../vllm/v1/executor/multiproc_executor.py),
  [vllm/v1/executor/uniproc_executor.py](../../vllm/v1/executor/uniproc_executor.py),
  [vllm/v1/executor/ray_executor.py](../../vllm/v1/executor/ray_executor.py), and
  [vllm/v1/executor/ray_executor_v2.py](../../vllm/v1/executor/ray_executor_v2.py)
- output streaming in
  [vllm/v1/engine/output_processor.py](../../vllm/v1/engine/output_processor.py)

That path should remain token-focused and latency-sensitive. A multi-agent
system should therefore run above it, on a turn-oriented control plane.

## Context And Containers

The source diagrams for this section are:

- [diagrams/c4-context.puml](diagrams/c4-context.puml)
- [diagrams/c4-container.puml](diagrams/c4-container.puml)

### Current Containers

| Container | Responsibility | Code Anchors |
| - | - | - |
| CLI and HTTP ingress | Parses command line, serves OpenAI-compatible HTTP traffic, owns process lifecycle | [vllm/entrypoints/cli/main.py](../../vllm/entrypoints/cli/main.py), [vllm/entrypoints/openai/api_server.py](../../vllm/entrypoints/openai/api_server.py) |
| Serving facade | Validates request shape, model selection, tool parsing, LoRA management | [vllm/entrypoints/openai/engine/serving.py](../../vllm/entrypoints/openai/engine/serving.py), [vllm/entrypoints/openai/models/serving.py](../../vllm/entrypoints/openai/models/serving.py) |
| Engine facade | Converts external requests into engine-core requests and exposes sync/async control methods | [vllm/v1/engine/llm_engine.py](../../vllm/v1/engine/llm_engine.py), [vllm/v1/engine/core_client.py](../../vllm/v1/engine/core_client.py) |
| Engine core | Owns scheduling loop, KV cache coordination, and worker orchestration | [vllm/v1/core/sched/scheduler.py](../../vllm/v1/core/sched/scheduler.py), [vllm/config/scheduler.py](../../vllm/config/scheduler.py) |
| Executors and workers | Execute model steps across one process, many processes, or Ray actors | [vllm/v1/executor/uniproc_executor.py](../../vllm/v1/executor/uniproc_executor.py), [vllm/v1/executor/multiproc_executor.py](../../vllm/v1/executor/multiproc_executor.py), [vllm/v1/executor/ray_executor.py](../../vllm/v1/executor/ray_executor.py), [vllm/v1/executor/ray_executor_v2.py](../../vllm/v1/executor/ray_executor_v2.py) |
| Transfer and connector plane | Moves KV state and related payloads across workers or external peers | [vllm/distributed/kv_transfer/kv_connector/v1](../../vllm/distributed/kv_transfer/kv_connector/v1) |

### Proposed Agent Containers

| Container | Responsibility | Placement |
| - | - | - |
| Agent Gateway | Session-aware HTTP or RPC entrypoint for agent turns | Recommended as a sidecar or separate service |
| Orchestrator | Plans steps, coordinates tools, enforces budgets, resumes model execution | Separate process or service |
| Policy and quota service | Authorizes tools, models, tenant budgets, and max step counts | Separate service or embedded library |
| Session and memory store | Persists turn history, task graph state, tool outputs, trace linkage | External durable store |
| vLLM adapter | Converts agent-level prompts and constraints into vLLM requests | Thin integration layer close to orchestrator |

## Recommended Layering

1. Keep vLLM responsible for token generation, scheduling, and distributed model
   execution.
2. Put planning, tool execution, and policy checks in an agent control plane.
3. Persist agent session state outside the engine core.
4. Use vLLM through the OpenAI-compatible server first; add direct engine-core
   integration only when measured overhead justifies it.

## Architectural Constraints

- vLLM request processing is multi-process and uses queue, socket, and shared
  memory boundaries that are already tuned for inference throughput.
- The scheduler is fairness-sensitive and should not absorb slow tool or policy
  work.
- Current core request and scheduler state is primarily in-memory. A multi-agent
  system needs an explicit durable state model.
- Cancellation must propagate across HTTP clients, orchestrator tasks, tools,
  and inference requests.

## Decision Summary

The correct system shape is not "agent logic inside the scheduler". It is a
two-plane system:

- an inference plane that remains vLLM-native
- a control plane that manages multi-step reasoning, tools, memory, and policy

That split preserves vLLM's current performance model while making agent
behavior observable, restartable, and governable.
