# Feature: Multi-Agent Orchestration Layer

[TOC]

## BDD Scenarios

### Acceptance Criterion 1: The system can execute a bounded agent turn on top of vLLM

1. Given a session with no pending tool work, when a user submits a simple turn,
   then the orchestrator sends a single inference step to vLLM and streams the
   answer back.
2. Given a turn that requires one tool call, when the planner emits a tool step,
   then the orchestrator runs the tool, persists the result, and resumes model
   inference with the tool output attached.
3. Given a turn that would exceed the configured step budget, when planning is
   attempted, then the orchestrator terminates the turn with a clear budget
   violation instead of recursively continuing.

### Acceptance Criterion 2: The system is restart-safe and failure-aware

1. Given a tool timeout, when the timeout expires, then the orchestrator records
   the failure, evaluates policy, and either retries once or degrades.
2. Given an orchestrator restart after a step commit, when execution resumes,
   then the system reloads session and task-graph state and continues from the
   next incomplete step.
3. Given a duplicate request with the same idempotency key, when it arrives
   while the original turn is active, then the system returns the active result
   handle instead of executing duplicate tool work.

### Acceptance Criterion 3: The system is governable and observable

1. Given a tenant without access to a requested tool, when the turn is received,
   then policy blocks the tool step before execution begins.
2. Given a tenant that has exceeded model or token budget, when the turn is
   received, then the gateway rejects the turn before any vLLM request is issued.
3. Given an SLO breach on orchestration latency, when thresholds are crossed,
   then the system exposes telemetry that identifies whether the bottleneck is
   gateway, policy, tool, or inference time.

## Functional Requirements

- FR-01: Accept agent turn requests with tenant, session, and idempotency metadata.
- FR-02: Normalize turns into a bounded step graph before execution.
- FR-03: Route inference steps to vLLM without modifying scheduler semantics.
- FR-04: Execute tool steps in isolated workers or services.
- FR-05: Persist session, task graph, tool results, and policy decisions at step boundaries.
- FR-06: Support end-to-end cancellation across gateway, orchestrator, tools, and vLLM requests.
- FR-07: Support degrade and retry policies for tool and policy failures.
- FR-08: Emit correlation identifiers that join gateway, orchestrator, tool, and vLLM traces.
- FR-09: Enforce per-tenant quota, tool authorization, and max-step policy before execution.
- FR-10: Support both streaming updates and final-response-only modes.

## Non-Functional Requirements

- NFR-01: Performance - added orchestration overhead for the no-tool path should be less than 250 ms p99 before first token.
- NFR-02: Performance - tool execution concurrency must be isolated from inference concurrency.
- NFR-03: Security - tool execution must run with explicit allowlists and tenant-scoped authorization.
- NFR-04: Reliability - step-boundary persistence must support resume after orchestrator restart.
- NFR-05: Observability - every turn must emit a joined trace spanning gateway, orchestrator, tool, and inference layers.
- NFR-06: Maintainability - agent components must depend on narrow interfaces so the transport can change without planner rewrites.

## Out Of Scope

- rewriting the vLLM scheduler to become an agent workflow engine
- embedding persistent memory directly into engine-core request state
- automatic self-modifying prompt loops without explicit step limits
- replacing current OpenAI-compatible serving APIs

## Open Questions

- Should the first implementation be a sidecar service only, or should an in-process adapter be supported from day one?
- Which durable store is authoritative for session and step state?
- What tool schema format is required for safe multi-tenant rollout?
- How should model routing be expressed when different steps need different model capabilities?

## Definition Of Done

- The architecture package in `docs/architecture/` is complete and consistent.
- The HLD and LLD identify all affected modules and new component boundaries.
- The design defines clear interfaces for planner, policy, tool, memory, and vLLM adapter layers.
- The design preserves current vLLM scheduler and executor responsibilities.
- A future implementation can map every BDD scenario to tests.

## Work Packages

| Priority | Package | Dependencies |
| - | - | - |
| P0 | Build sidecar gateway and orchestrator skeleton | none |
| P0 | Define durable session and task-graph schema | none |
| P0 | Implement vLLM adapter via existing OpenAI-compatible server | gateway skeleton |
| P1 | Add policy engine and quota enforcement | session schema |
| P1 | Add isolated tool runner with timeout and idempotency | gateway skeleton |
| P1 | Add end-to-end tracing and correlation IDs | gateway skeleton, adapter |
| P2 | Measure sidecar overhead and decide on direct-engine adapter | adapter, telemetry |
