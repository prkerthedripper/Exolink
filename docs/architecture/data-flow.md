# Data Flow

> **Status:** Proposed design — not implemented.

This document follows one request through every subsystem, with the payload class, the
transport, and the holder of each credential at every hop. The scenario is the education use
case: *"Use my research folder to draft my HIST-214 essay."* It is chosen because it exercises
every data class in the system, including a document read, a local write, and a memory commit,
without crossing into an irreversible external action.

## 1. Data classes

| Class | Contents | Default sensitivity | Allowed domains | Default retention |
|---|---|---|---|---|
| `audio` | Raw microphone capture | Restricted | D1, D2; D3 or D4 only with opt-in | Deleted after transcription, target < 60 s |
| `transcript` | Recognized text and confidence | Sensitive | D1–D3; D4 only with opt-in | 30 days, configurable to 0 |
| `objective` | Structured intent record | Sensitive | D2–D3 | Life of task plus 90 days |
| `context_excerpt` | Retrieved document or memory spans | Restricted | D2–D3 by default | Life of task |
| `plan` | Task DAG and node arguments | Sensitive | D1–D3 | 1 year (audit value) |
| `authorization` | Approval decisions, grant tokens | High | D2–D3 | Grants: minutes. Decisions: 1 year |
| `execution` | Tool invocations and parameters | Sensitive | D1–D3 | 90 days |
| `result` | Outputs, artifacts, summaries | Sensitive | D1–D3 | Until user deletes |
| `credential` | Tokens, keys, passwords | Critical | Where used only; never transits | Managed by secret store |
| `telemetry` | Timings, error codes, counters | Low | D2–D4 | 90 days, no content |

Three of these classes never appear in the same message as another. A `credential` is never
attached to a `command`; a `grant` is a reference to a decision, never a copy of a secret.

## 2. Hop-by-hop trace

| # | From → To | Payload | Transport and protection | Credential held by |
|---|---|---|---|---|
| 1 | User → EX-01 | Button press | Physical | none |
| 2 | EX-01 → Mobile Bridge | `audio` (≤ 30 s window) | BLE, bonded and encrypted with a per-device key | Device private key on the MCU |
| 3 | Mobile Bridge → Core | `audio` or `transcript` | TLS over the local network or a paired relay | Session token on the phone |
| 4 | Core → Memory | `context_excerpt` request | Loopback or mTLS on the private network | Memory read scope, task-scoped |
| 5 | Memory → Core | `context_excerpt` + source paths | Same channel, response-bound | none returned |
| 6 | Core → Sentinel | `authorization` request: nodes, levels, digests | mTLS, signed envelope | Core's service key |
| 7 | Sentinel → Mobile Bridge → User | Approval prompt with action digest | TLS, then an OS notification | Approval token issued on accept |
| 8 | Core → Executor | `execution` job with grant reference | mTLS, signed envelope | none — grant is a reference |
| 9 | Executor → Desktop Agent | `execution` capability call | mTLS on the private network | Task-scoped grant, minutes |
| 10 | Desktop Agent → filesystem | Read of granted roots | Local OS calls | OS-level user session |
| 11 | Desktop Agent → Executor | `result` evidence and artifact hash | mTLS | none |
| 12 | Executor → Core | `result` with verification outcome | mTLS | none |
| 13 | Core → Mobile Bridge → User | Spoken summary and haptic pattern | TLS, then BLE | Session token on the phone |
| 14 | Core → Memory | `memory write` candidate facts | Loopback or mTLS | Memory write scope, task-scoped |
| 15 | All → Sentinel | `telemetry` and audit events | Append-only, local | Sentinel's signing key |

The full picture is rendered in [data-flow.svg](../../assets/diagrams/data-flow.svg).

## 3. What each hop reveals

Hop 2 is the only place raw audio exists outside the device, and it exists on the phone. Under
the default configuration it is deleted as soon as a transcript is produced, and the phone's
lock state gates the BLE link so that a device left on a table cannot be used to record a room.

Hop 3 is where a topology choice becomes a privacy decision. In T1 and T2 the audio or
transcript never leaves the local network. In T3 it reaches a hosted Core, which is why the
`audio` class defaults to restricted and requires explicit per-user opt-in for remote routing.

Hop 6 is the pivot of the whole design. Core does not ask for permission in prose; it submits a
list of nodes with capability identifiers, declared levels, and canonical argument digests.
Sentinel can therefore evaluate exactly what will happen without trusting Core's summary of it.

Hop 7 is the only place a human makes a decision. The prompt shows the action in concrete terms
("create a new file at ~/Documents/HIST-214/draft-v1.md") rather than an abstract scope, because
approvals that require the user to reason about scopes degrade into reflexive tapping.

Hop 9 is where authority becomes concrete. The grant names one capability, one path, and an
expiry in minutes. It is not a role, not a session, and not transferable.

## 4. What never leaves the local trust domain

Under the default configuration in T1 and T2:

- Raw audio after transcription.
- Full document text. Memory sends excerpts and embeddings; documents stay where they are.
- Credentials of any kind. Integrations authenticate from the subsystem that uses them, and
  Sentinel issues references to grants rather than copies of secrets.
- Raw financial transaction records. Only user-requested aggregates leave the finance
  integration, and only as a rendered summary.
- The memory store's encryption key, which never leaves the machine that holds the database.
- Audit events, which are local and append-only unless the user exports them.

This list is a configuration contract, not a physical guarantee: a user who opts into remote
routing changes it, and the system is required to say so at the moment of the choice.

## 5. Retention

| Item | Default | User control | Deletion mechanism |
|---|---|---|---|
| Audio buffer | Minutes | Disable remote transcription; reduce buffer | Overwritten on ring buffer reuse |
| Transcripts | 30 days | 0–365 days, or off | Row delete plus index vacuum |
| Task traces and plans | 1 year | Export or delete per task | Cascade delete, audit tombstone retained |
| Artifacts and drafts | Until deleted | Per-file, per-project | File delete plus artifact record delete |
| Memory records | Per category default | Per record, per category, or all | Record delete, embedding delete, tombstone |
| Audit events | 1 year | Export only (integrity-preserving) | Rotation with signed digest chain |
| Telemetry | 90 days | Off switch | Aggregate rollup then purge |

Deletion is designed to be verifiable: the system reports what was deleted, and derived data
(embeddings, caches, search indexes) is deleted with the source rather than orphaned.

## 6. Audit event proposal

```json
{
  "schema": "exomind.audit/0.1",
  "event_id": "evt-01J8Z7A2",
  "occurred_at": "2026-12-07T14:04:52Z",
  "trace_id": "trace-2026-12-07T14-02-11Z-8f21",
  "actor": { "subsystem": "core", "instance": "wkstn-01" },
  "subject": { "device": "ex01-3f9c", "user": "local-owner" },
  "capability": "doc.write_draft",
  "declared_level": 1,
  "decision": "allow",
  "policy_rule": "level1.autonomous.reversible",
  "grant_id": "grant-4b7e",
  "action_digest": "sha256:6b1f...c02a",
  "target": "~/Documents/HIST-214/draft-v1.md",
  "outcome": "succeeded",
  "evidence": ["art-1a2b", "sha256:44de...0b91"],
  "content_included": false
}
```

The audit record deliberately stores a digest and a target, not the content, so that the audit
trail remains useful for years without becoming a second copy of the user's documents.

## 7. Where attacks enter this flow

| Entry point | Class of attack | Control |
|---|---|---|
| Hop 2 (BLE) | Device spoofing, replay | Bonding, per-device key, monotonic counters |
| Hop 4/5 (retrieval) | Indirect prompt injection in a document | Untrusted-content fencing, capability isolation, level immutability |
| Hop 7 (approval) | Social engineering of the approver | Concrete action display, digest binding, no approval batching for level 3 |
| Hop 9 (desktop) | Path traversal beyond granted root | Canonical path resolution and root containment check |
| Hop 11 (result) | Fabricated success | Evidence requirement, independent verifier |
| Hop 14 (memory) | Poisoned persistent context | Candidate review, source attribution, per-record delete |
| Hop 15 (audit) | Tampering with the record | Append-only storage and digest chain |

Every one of these is a proposal with residual risk. None has been implemented or tested.

## Related documents

- [System Overview](system-overview.md)
- [Intelligence Core](intelligence-core.md)
- [Execution Engine](execution-engine.md)
- [Privacy Principles](../security/privacy-principles.md)
- [Threat Model](../security/threat-model.md)
- [Data flow diagram](../../assets/diagrams/data-flow.svg)
