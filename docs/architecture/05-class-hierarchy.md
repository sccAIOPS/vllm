# Class Hierarchy

[TOC]

## Current Runtime Abstractions

The source diagram for this section is
[diagrams/class-core-runtime.puml](diagrams/class-core-runtime.puml).

### Engine Layer

- `LLMEngine` is the public synchronous facade and currently aliases the V1
  implementation in [vllm/engine/llm_engine.py](../../vllm/engine/llm_engine.py).
- `AsyncLLM` is the serving-oriented asynchronous facade used by the API server.
- `EngineCoreClient` is the abstraction that separates in-process, sync
  multiprocess, and async multiprocess execution modes.

### Scheduling Layer

- `Scheduler` implements the core request scheduling policy.
- `AsyncScheduler` extends `Scheduler` for async scheduling details without
  changing the public scheduling boundary.
- `SchedulerConfig.get_scheduler_cls()` is the main extension point for custom
  scheduler selection.

### Execution Layer

- `Executor` is the main abstraction for worker orchestration.
- `UniProcExecutor`, `MultiprocExecutor`, `RayDistributedExecutor`, and
  `RayExecutorV2` specialize execution for single-process, local multi-process,
  and Ray-backed distributed deployments.

### Output And Serving Layer

- `InputProcessor` turns public request shapes into engine requests.
- `OutputProcessor` reconstructs streamed and final outputs.
- `OpenAIServingModels` and related serving classes provide user-facing routing
  and model registry behavior.

## Proposed Agent Interfaces

The multi-agent layer should add new abstractions rather than extending current
inference classes with workflow responsibilities.

Recommended interfaces:

- `AgentGateway`
- `Orchestrator`
- `Planner`
- `PolicyEngine`
- `ToolRunner`
- `MemoryStore`
- `VllmAdapter`

These interfaces should depend on one another through explicit protocols or
abstract base classes so the sidecar deployment and in-process deployment share
the same orchestration core.

## Extension Rule

If a new class needs persistent workflow state, retries, or external side
effects, it belongs in the agent layer, not under `Scheduler`, `Executor`, or
`OutputProcessor`.
