# Sequence Flows

[TOC]

## Current Inference Request Flow

Source diagram:

- [diagrams/seq-request-flow.puml](diagrams/seq-request-flow.puml)

Summary:

1. A client sends a chat or completion request to the OpenAI-compatible API
   server.
2. The serving facade validates the model and request semantics.
3. `AsyncLLM` or `LLMEngine` converts the request through
   `InputProcessor.process_inputs` into an engine-core request.
4. `EngineCoreClient` forwards the request to the core loop.
5. `Scheduler` batches work subject to request, token, and KV cache limits.
6. An `Executor` implementation dispatches model execution to workers.
7. `OutputProcessor` reconstructs streamed or final outputs and the API server
   emits them back to the client.

## Proposed Agent Turn Flow

Source diagram:

- [diagrams/seq-agent-turn.puml](diagrams/seq-agent-turn.puml)

Summary:

1. The client submits an agent turn to the agent gateway.
2. The gateway performs quota and authorization checks.
3. Session state is loaded from the memory store.
4. The orchestrator invokes the planner to produce a bounded step graph.
5. Each step either executes a tool or invokes vLLM through the adapter.
6. Intermediate results are persisted after each step.
7. The final answer and trace identifiers are returned to the client.

## Tool Failure And Recovery Flow

Source diagram:

- [diagrams/seq-tool-failure-recovery.puml](diagrams/seq-tool-failure-recovery.puml)

Summary:

1. The orchestrator dispatches a tool step with timeout and idempotency keys.
2. The tool runner reports an error or timeout.
3. Policy determines whether retry, degrade, or terminate is allowed.
4. The orchestrator records failure details in durable state.
5. If degradation is allowed, the next step is a model inference step that
   explains the missing tool result instead of silently failing.

## Design Implications

- vLLM remains the execution engine for inference steps only.
- Tool failure recovery belongs in the control plane, not in the scheduler.
- Step persistence is the boundary that enables safe retries and crash recovery.
