# State Machines

[TOC]

Source diagrams:

- [diagrams/request-state-machine.puml](diagrams/request-state-machine.puml)
- [diagrams/agent-task-state-machine.puml](diagrams/agent-task-state-machine.puml)

## Current Request Lifecycle

The inference request lifecycle can be summarized as:

`received -> validated -> queued -> running -> streaming -> finished`

With side exits:

- `aborted`
- `failed`
- `waiting_for_streaming_input`
- `preempted` or rescheduled when scheduler constraints require it

This lifecycle is split across public serving code, the engine core request
state, and the output processor.

## Proposed Agent Task Lifecycle

The control plane needs an explicit task state model:

`received -> authorized -> planned -> executing -> waiting_on_tool`

or

`received -> authorized -> planned -> executing -> waiting_on_inference`

with terminal states:

- `completed`
- `degraded`
- `cancelled`
- `failed`

## Why Separate State Machines Matter

- The vLLM request lifecycle is optimized for inference throughput.
- The agent lifecycle is optimized for recoverability, auditability, and policy
  control.
- Conflating them would make retry, restart, and operator diagnosis much harder.
