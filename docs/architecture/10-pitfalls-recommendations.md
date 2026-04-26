# Pitfalls And Recommendations

[TOC]

## Ranked Pitfalls

### P0: Putting Agent Logic In The Scheduler

Why it fails:

- mixes slow control work with hot-path batch scheduling
- makes fairness and latency regressions hard to diagnose
- couples workflow policy to inference internals

Recommendation:

- keep orchestration outside the scheduler
- integrate through the API server or a narrow adapter boundary

### P0: No Durable Step State

Why it fails:

- retries become duplicate tool calls
- orchestrator restarts lose in-flight progress
- audits become incomplete

Recommendation:

- persist step boundaries, tool outputs, and policy decisions

### P1: Shared Failure Domain For Tools And Inference

Why it fails:

- a slow or hanging tool steals resources from the inference plane
- crash recovery is harder when failures share a process tree

Recommendation:

- run tool workers in separate executors or services

### P1: Missing End-To-End Cancellation

Why it fails:

- abandoned client requests keep consuming tool and inference capacity

Recommendation:

- propagate cancellation across gateway, orchestrator, tools, and vLLM request IDs

### P1: Unbounded Model-Led Recursion

Why it fails:

- runaway token use
- hard-to-predict latency and cost

Recommendation:

- represent every turn as a bounded task graph with max step count and budget

### P2: Weak Correlation IDs

Why it fails:

- traces and audit records cannot be joined across layers

Recommendation:

- require `session_id`, `turn_id`, `trace_id`, and `idempotency_key`

## Concrete Recommendations

1. Start with a sidecar agent gateway and orchestrator that talk to the existing
   OpenAI-compatible server.
2. Persist orchestration state at step boundaries in an external store.
3. Keep tool execution and policy checks off the inference hot path.
4. Measure the sidecar overhead before considering direct engine integration.
5. Add direct engine integration only for the no-tool path if data shows the
   HTTP boundary is the dominant overhead.
