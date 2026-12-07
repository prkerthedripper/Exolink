# Execution Engine

> **Status:** Proposed design — not implemented.

EXOMIND Executor is the only subsystem that changes state outside itself. It receives approved
nodes, runs them in isolated workers, retries what is safe to retry, makes cancellation
possible, records what happened, and verifies the result against the effect the planner
declared. It has no planning ability and no authority of its own: a worker starts with no
credentials, no filesystem access, and no network egress until a task grant names them.

## 1. Task state machine

| State | Meaning | Entered from | Exits to |
|---|---|---|---|
| `pending` | Accepted, not yet planned | Creation | `planning`, `cancelled` |
| `planning` | Core is producing or revising the DAG | `pending` | `awaiting_approval`, `running`, `needs_input`, `failed` |
| `awaiting_approval` | At least one node needs user authorization | `planning`, `running` | `running`, `cancelled`, `failed` |
| `running` | Approved nodes executing | `planning`, `awaiting_approval`, `verifying` | `verifying`, `needs_input`, `failed`, `cancelled` |
| `verifying` | Evidence being checked against expected effects | `running` | `succeeded`, `running` (retry), `failed` |
| `needs_input` | Blocked on a question or missing artifact | `planning`, `running` | `planning`, `cancelled` |
| `succeeded` | All nodes satisfied with evidence | `verifying` | Terminal |
| `failed` | Unrecoverable after retry policy | `planning`, `running`, `verifying` | Terminal |
| `cancelled` | Stopped by user, policy, or kill switch | Any non-terminal | Terminal |

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> planning
    planning --> awaiting_approval
    planning --> running
    planning --> needs_input
    awaiting_approval --> running
    awaiting_approval --> cancelled
    running --> verifying
    running --> needs_input
    running --> failed
    running --> cancelled
    verifying --> succeeded
    verifying --> running
    verifying --> failed
    needs_input --> planning
    needs_input --> cancelled
    succeeded --> [*]
    failed --> [*]
    cancelled --> [*]
```

Terminal states are final. A "resume" creates a new task with a new trace that references the
old one, so the audit record never rewrites history.

## 2. Queueing and scheduling

Work is proposed as Redis-backed queues with three priority classes: `interactive` (a user is
waiting on a voice request), `standard`, and `background` (long-running jobs that survive the
user disconnecting). Scheduling is fair-share across tasks rather than strict priority, so one
large background job cannot starve a button press.

Resource controls at this layer:

- Concurrency cap per device and per integration, so a plan cannot open forty tabs.
- Per-task parallelism cap (proposed: 4 workers).
- Admission control: when the queue depth crosses a threshold, new background tasks are
  refused rather than silently delayed.
- Backpressure to Core, which can then ask the user to narrow the request instead of queueing
  work that will expire.

## 3. Idempotency

Every node carries an idempotency key derived from `hash(trace_id, node_id, canonical(args))`.
Canonicalization sorts object keys, normalizes paths, and strips volatile fields such as
timestamps, so a retried node produces the same key.

Read operations are safe to repeat and are executed `at-least-once`. Write operations with
external consequences are executed `at-most-once`, enforced by a side-effect ledger that records
the key before the call and its outcome after. A worker that restarts mid-call finds the ledger
entry in `in_flight` and must reconcile — query the external system for the effect — rather
than repeating the call. If reconciliation is impossible, the node is reported as indeterminate
rather than retried.

## 4. Retry policy

| Error class | Example | Retry | Backoff | Notes |
|---|---|---|---|---|
| Transient transport | Connection reset, DNS blip | Yes, up to 3 | Exponential, jittered 1s–30s | Safe for reads and idempotent writes |
| Rate limited | 429 from a provider | Yes, up to 5 | Honor `Retry-After`, else exponential | Counted against task cost |
| Provider server error | 5xx | Yes, up to 3, then fail over | Exponential | Router may switch provider |
| Timeout | Tool exceeded its deadline | Once, with a longer deadline | Fixed | Indeterminate if a side effect may have occurred |
| Contract violation | Tool returned wrong shape | No | — | Treated as a bug; surfaced to Core |
| Permission denied | Sentinel refused | No | — | Never retried with broader scope |
| Verification mismatch | Output did not match expected effect | Yes, once, with a revised plan | None | Requires a new plan, not a blind replay |

Retries never widen authority. A refusal is final for that node, and any retry happens in a new
plan that goes back through approval.

## 5. Cancellation and checkpointing

Cancellation is cooperative. Each worker polls a cancellation token between steps and checks
before every external call. A cancelled worker stops at the next safe boundary, writes a
checkpoint, and reports what it had already completed.

Checkpoints record completed node ids, produced artifacts, and the state of the DAG. They make
two things possible: resuming a long background task after a restart, and telling the user
precisely what was done before a cancellation. Cancellation cannot undo a side effect that
already landed; the system says so rather than implying otherwise.

Kill switch behavior is stronger. Sentinel revokes all grants, marks every active task
`cancelled` with reason `kill_switch`, and workers fail their next authorization check
immediately, including in-flight ones.

## 6. Sandboxing

| Layer | Proposed mechanism | What it prevents |
|---|---|---|
| Process | One worker process or container per task | Memory bleed between tasks |
| Filesystem | Explicit bind mounts of granted roots only | Reading arbitrary home directory paths |
| Network | Egress allowlist per task (specific hosts) | Data exfiltration to unexpected endpoints |
| Credentials | Injected per task, short TTL, single audience | A worker reusing a token after the task ends |
| Desktop automation | Typed capability calls, no shell by default | Arbitrary privileged commands |
| Browser | Dedicated profile, no saved passwords, per-task storage | Session hijacking of the user's real browser |
| Device | No executor code on the device at all | Compromise of the fob as a path to files |

The sandbox is a boundary, not a security guarantee. Container escapes are a real class of
vulnerability and are listed in the threat model.

## 7. Artifacts and provenance

Outputs larger than a threshold (proposed: 32 KB) are stored as artifacts rather than passed
inline. Each artifact record carries a content hash, the producing node, the source inputs, and
a creation timestamp. Plans, tool outputs, and generated documents are all versioned, so a
verification step can compare what existed before and after.

Provenance matters more than storage convenience: it is what allows the system to answer "which
source did that sentence come from" after the task is over.

## 8. Logs and audit events

Two streams, deliberately separate:

- **Operational logs** — debug detail, sampled, rotated, local by default, may contain prompt
  text in development builds only.
- **Audit events** — append-only, one per authorization decision and one per external side
  effect, containing identifiers and digests rather than content. These are what Sentinel
  retains and what the user can review.

Every event includes the trace id, the subsystem, the capability verb, the declared level, the
decision, and the approval token id if one was used. Redaction runs before write, not after.

## 9. Verification

The verifier is an independent step, not a success flag from the tool. It receives the declared
`expected_effect`, the observed state, and the artifact list, and it returns one of three
outcomes with evidence attached: satisfied, partially satisfied (with named gaps), or
unsatisfied. It runs on a different model instance from the planner where a model is used at
all, and for many capabilities it is deterministic code — file exists, hash matches, test suite
exit code, calendar entry present with the right attendees.

A partially satisfied result is not a failure to hide. It is reported to the user with the gaps
named, because "I wrote the draft but could not find two of the required sources" is more
useful than a green checkmark.

## 10. Resource and cost limits

| Limit | Proposed default | Enforcement point |
|---|---|---|
| Wall clock per task | 15 min interactive, 4 h background | Executor scheduler |
| Node count per plan | 24 | Core validation |
| Model spend per task | Configurable budget unit cap | Router + Executor |
| External write calls per task | 20 | Executor |
| Artifact storage per task | 200 MB | Artifact store |
| Concurrent tasks per device | 3 | Scheduler |

When a limit is approached, the task pauses and asks rather than silently finishing over
budget. Cost accounting is visible in Control Center per task, per day, and per integration.

## 11. Proposed job envelope

```json
{
  "schema": "exomind.job/0.1",
  "task_id": "task-8f21",
  "node_id": "n2",
  "capability": "doc.write_draft",
  "declared_level": 1,
  "idempotency_key": "sha256:9d2c...71ab",
  "grant": {
    "token_id": "grant-4b7e",
    "audience": "desktop-agent",
    "scopes": ["fs.write:~/Documents/HIST-214/draft-v1.md"],
    "expires_at": "2026-12-07T14:12:11Z"
  },
  "inputs": [{ "artifact": "art-1a2b", "role": "source" }],
  "args": { "path": "~/Documents/HIST-214/draft-v1.md", "word_range": [1500, 1800] },
  "deadline_seconds": 300,
  "expected_effect": "new file exists, cites >= 3 sources from art-1a2b",
  "cancellation_token": "ct-2f19"
}
```

## 12. Failure modes

| Failure | Consequence | Handling |
|---|---|---|
| Worker crash mid-write | Partial file | Checkpoint plus reconciliation; partial artifact flagged and quarantined |
| Duplicate external call | Two calendar entries | Side-effect ledger prevents; if it happens, verifier detects and reports duplicates |
| Queue backlog | Stale intent executed later | Task TTL; expired tasks are cancelled, never run late |
| Runaway background job | Cost and resource exhaustion | Wall-clock and spend caps, plus circuit breaker on repeated node failures |
| Sandbox escape | Host compromise | Out of scope for the sandbox itself; mitigated by least privilege and host hardening, documented as residual risk |
| Verification false positive | User trusts a wrong result | Evidence requirement plus independent verifier instance |

## Related documents

- [System Overview](system-overview.md)
- [Intelligence Core](intelligence-core.md)
- [Data Flow](data-flow.md)
- [Permission Model](../security/permission-model.md)
- [Threat Model](../security/threat-model.md)
- [Execution Pipeline diagram](../../assets/diagrams/execution-pipeline.svg)
