# Multi-Agent Orchestration LLD

[TOC]

## Status

Proposed design. This is the low-level counterpart to
[multi_agent_orchestration_hld.md](multi_agent_orchestration_hld.md).

## Recommended Package Layout

If this design is implemented inside this repository, the agent layer should sit
under a dedicated package rather than being merged into scheduler or executor
modules.

```text
vllm/agents/
  api/
    gateway.py
    models.py
  orchestration/
    orchestrator.py
    planner.py
    task_graph.py
    state_machine.py
  policy/
    engine.py
    quotas.py
  tools/
    runner.py
    protocol.py
  memory/
    store.py
    protocol.py
  adapter/
    vllm_adapter.py
```

## Interface Definitions

```python
from collections.abc import AsyncIterator, Sequence
from dataclasses import dataclass
from typing import Any, Protocol


@dataclass
class AgentTurnRequest:
    tenant_id: str
    session_id: str
    turn_id: str
    idempotency_key: str
    messages: list[dict[str, Any]]
    tools: list[dict[str, Any]]
    max_steps: int
    deadline_ms: int


@dataclass
class StepResult:
    step_id: str
    state: str
    payload: dict[str, Any]


class Planner(Protocol):
    async def plan(self, request: AgentTurnRequest,
                   session_state: dict[str, Any]) -> Sequence[dict[str, Any]]: ...


class PolicyEngine(Protocol):
    async def authorize(self, request: AgentTurnRequest) -> dict[str, Any]: ...
    async def on_step_failure(self, step: dict[str, Any],
                              error: Exception) -> dict[str, Any]: ...


class ToolRunner(Protocol):
    async def run(self, step: dict[str, Any]) -> StepResult: ...


class MemoryStore(Protocol):
    async def load_session(self, session_id: str) -> dict[str, Any]: ...
    async def save_step(self, session_id: str, step_result: StepResult) -> None: ...


class VllmAdapter(Protocol):
    async def generate(self, step: dict[str, Any]) -> AsyncIterator[StepResult]: ...


class Orchestrator(Protocol):
    async def execute_turn(self, request: AgentTurnRequest) -> AsyncIterator[StepResult]: ...
```

## Execution Algorithm

1. Receive `AgentTurnRequest`.
2. Run `PolicyEngine.authorize`.
3. Load session state from `MemoryStore`.
4. Ask `Planner` for a bounded sequence of steps.
5. For each step:
   - persist step start metadata
   - if step kind is `tool`, call `ToolRunner.run`
   - if step kind is `infer`, stream from `VllmAdapter.generate`
   - persist step completion metadata
6. Emit terminal event and session summary.

## Mapping To Current vLLM Interfaces

### HTTP Adapter Path

The first implementation should map inference steps onto the existing
OpenAI-compatible server.

Advantages:

- reuses serving validation and routing
- stays outside engine-core internals
- keeps rollout risk low

### Direct Engine Path

Only add when profiling proves the HTTP boundary is the main no-tool overhead.

Potential mapping:

- `VllmAdapter.generate` calls an internal async engine facade
- trace and request IDs are carried into the engine request metadata

## Failure Handling Matrix

| Failure | Handling |
| - | - |
| tool timeout | persist failure, ask policy for retry or degrade |
| tool side-effect uncertainty | require idempotency key and append-only audit entry |
| orchestrator restart | resume from persisted step boundary |
| vLLM request failure | persist terminal inference failure and emit user-safe error |
| client cancellation | cancel active tool or inference step and mark turn cancelled |

## Security Boundaries

- Tool runners must not inherit unrestricted process or network permissions.
- Gateway authentication and tenant metadata must be immutable once the turn is accepted.
- The orchestrator must reject planner outputs that exceed configured step or tool limits.

## Edge Cases

- duplicate turn submission with same idempotency key
- session replay after partial streaming output
- tool result too large to inject back into prompt verbatim
- policy change between planning and later step execution
- inference-only turn that should bypass unnecessary orchestration work

## Test Matrix For Future Implementation

- unit tests for planner, policy, and state machine logic
- integration tests for gateway -> orchestrator -> adapter path
- failure-injection tests for tool timeout and orchestrator restart
- load tests that compare direct inference vs no-tool agent path overhead

## Reference Diagrams

- [../architecture/diagrams/class-core-runtime.puml](../architecture/diagrams/class-core-runtime.puml)
- [../architecture/diagrams/agent-task-state-machine.puml](../architecture/diagrams/agent-task-state-machine.puml)
- [../architecture/diagrams/seq-tool-failure-recovery.puml](../architecture/diagrams/seq-tool-failure-recovery.puml)
