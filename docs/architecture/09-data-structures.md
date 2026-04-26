# Data Structures And Algorithm Audit

[TOC]

## Current Runtime Structures

| Structure | Current Use | Expected Complexity | Scalability Ceiling | Recommendation |
| - | - | - | - | - |
| `dict[str, Request]` | request registry in scheduler | average `O(1)` lookup/update | memory grows with admitted requests | keep bounded by admission control |
| request queue implementation | FCFS or priority waiting queue | `O(1)` dequeue for FCFS, `O(log n)` for heap-like priority behavior | starvation risk under poor priority policy | keep priority use explicit and observable |
| `list[Request]` running set | tracks active requests | iteration `O(n)` per scheduling pass | scheduler step cost rises with active concurrency | avoid adding agent-level steps here |
| `set[str]` finished or failed IDs | batch-local membership checks | average `O(1)` | low risk | retain |
| `deque` and future queues | async response and worker coordination | `O(1)` append/pop ends | head-of-line delay if consumers stall | isolate streaming fanout |
| KV block maps and connector metadata | cache ownership and remote transfer | proportional to blocks and groups | large prompts and long sessions stress CPU bookkeeping | keep agent memory out of KV data structures |

## Current Algorithmic Hot Spots

1. Scheduling loops are sensitive to the number of active requests and tokens.
2. Prefix caching and KV transfer bookkeeping scale with prompt length and cache
   churn.
3. Output assembly cost scales with streamed token volume and request fanout.

## Proposed Agent Structures

| Structure | Use | Recommended Shape |
| - | - | - |
| Task graph | bounded turn plan | adjacency list keyed by `step_id` |
| Session state | durable conversation envelope | key-value row keyed by `session_id` with version counter |
| Tool execution ledger | audit and retry control | append-only event table keyed by `tool_call_id` |
| Memory index | retrieval over summarized state | document store or vector index outside the engine core |

## Main Recommendation

Do not reuse scheduler structures for agent workflows. The scheduler is tuned for
token batches, while the agent layer needs durable, step-oriented data
structures with explicit retry and audit behavior.
