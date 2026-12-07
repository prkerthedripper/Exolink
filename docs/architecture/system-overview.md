# System Overview

> **Status:** Proposed design — not implemented.

EXOMIND is specified here as a distributed system with nine named subsystems, four trust
domains, and one rule that governs every design decision below: **the interface requests, and
the authorization layer decides.** Nothing in this repository has been built. This document
describes the structure the project intends to build toward, the interfaces those parts would
expose, and the constraints that make the structure defensible.

## 1. What the architecture has to achieve

The system has a small set of hard requirements, and most of the apparent complexity below
comes from satisfying all of them at once:

1. **The interface is not the computer.** The EX-01 carries a microphone, a button, an LED, a
   haptic driver, and a radio. It performs no language-model inference and holds no user
   documents. Its only job is to capture an intention and report status.
2. **Intention is data, not authority.** A spoken sentence becomes a structured objective. It
   does not become a command with the user's ambient privileges attached. Every action carries
   its own declared permission level.
3. **Local-first context.** Personal documents, project history, and memory live on hardware the
   user controls by default. Cloud participation is a configuration choice with a visible
   boundary, not an assumption.
4. **Consequential actions are approved or reversible.** The system is designed around the
   assumption that it will sometimes be wrong.
5. **Provider independence.** No single model vendor, cloud, or integration may be a single point
   of failure for the whole system.

## 2. Subsystem map

| Subsystem | Proposed runtime | Primary responsibility | Holds credential material | Permission ceiling it can reach alone |
|---|---|---|---|---|
| **EXOMIND Pocket Interface** | ESP32-S3 class MCU | Audio capture, push-to-talk, LED and haptic feedback, BLE link, privacy switch | Device private key only | None — no tool access |
| **EXOMIND Mobile Bridge** | iOS / Android app | BLE pairing, audio routing, notifications, approval prompts, session lifetime | Device binding keys, refresh tokens | Level 2 approval issuance, never execution |
| **EXOMIND Core** | Python / FastAPI service | Objective understanding, planning, tool selection, execution coordination | No long-lived secrets | Selects capabilities; cannot invoke them without Sentinel |
| **EXOMIND Memory** | PostgreSQL + pgvector | Authorized context index, semantic retrieval, project history, preferences, outcomes | Encryption key for the memory store | Level 0 reads, Level 1 writes to memory |
| **EXOMIND Desktop Agent** | Local privileged service | Files, applications, development tools, browser automation on the user's machine | Integration tokens scoped to granted roots | Level 1 by default, Level 2 with approval |
| **EXOMIND Connect** | Integration gateway | External APIs, OAuth flows, MCP-compatible tools | Per-integration OAuth tokens | Level 0–1 reads; Level 2 writes with approval |
| **EXOMIND Executor** | Worker pool | Isolated execution, retries, cancellation, logs, verification | Short-lived per-task secrets only | Executes what it is handed, nothing more |
| **EXOMIND Sentinel** | Policy service | Authentication, authorization, approval policy, audit, kill switch | Root of trust; signs policy | Enforces all levels; executes nothing |
| **EXOMIND Control Center** | React desktop and mobile UI | Task visibility, approvals, connected services, memory controls, status | Session token only | Displays and approves; never executes |

The important asymmetry: the two subsystems that can see the most data (Core and Memory) hold
the least authority, and the subsystem that holds authority (Sentinel) performs no work.

## 3. Trust domains

| Domain | What lives here | Proposed transport | Assumption the design makes | What must never appear here |
|---|---|---|---|---|
| **D1 — Device** | EX-01 firmware, device key, audio buffer | BLE 5 to phone; USB-C for charging and provisioning | Physical possession is likely; the device can be stolen and opened | Document contents, integration tokens, long-lived user credentials |
| **D2 — Phone** | Mobile Bridge, session keys, approval UI | TLS to local network or cloud relay | The phone is the trust anchor and is usually with the user | Bulk document storage, model API keys |
| **D3 — Trusted local** | Core-lite, Desktop Agent, Memory store | Loopback, plus mutual TLS over a private network (Tailscale-class) | The workstation is trusted but not assumed clean | Third-party OAuth tokens outside the OS keychain |
| **D4 — Cloud (optional)** | Hosted Core, hosted Executor, relay | TLS, per-tenant isolation | The operator is a potential observer of anything it processes | Raw audio by default, full document bodies, credentials |
| **D5 — Third party** | Calendar, mail, code hosting, finance aggregators | OAuth 2.0 with minimum scopes, per-service | Each integration can be compromised independently | Anything outside the granted scope; tokens for other services |

Trust does not flow downward. A message that arrives in D3 from D4 is treated as untrusted
input, and a message that arrives in D2 from D1 is treated as untrusted input as well. The
device is a sensor, not a principal with rights beyond "request capture".

## 4. Deployment topologies

| Topology | Composition | Advantages | What it gives up |
|---|---|---|---|
| **T1 — Single workstation** | Core, Memory, Executor, Desktop Agent, Sentinel all on one machine; Control Center as a local web UI | Simplest to reason about; no cloud dependency for context; easiest audit | No pocket access; no remote approval; laptop must be awake |
| **T2 — Workstation + phone (baseline)** | T1 plus Mobile Bridge and the EX-01 | Intention capture away from the desk; approvals in hand; audio never leaves the room | Requires a reachable path from phone to workstation; two devices to secure |
| **T3 — Cloud-assisted** | T2 plus hosted Core routing and a hosted Executor for long-running background tasks | Work continues when the laptop is closed; heavier models available | A remote party processes prompts; stricter data-class restrictions apply |

The 0.x documentation targets **T2** as the reference topology and treats T1 and T3 as
configurations of the same contracts, not as different products.

## 5. Proposed request lifecycle

The nine-step interaction loop from the founding document maps onto subsystem hops as follows.

1. **Activation** — the EX-01 button is held; firmware asserts haptic click and drives the LED
   ring. No network activity yet.
2. **Voice capture** — the device records a bounded audio window locally and streams it over an
   established, bonded BLE link to Mobile Bridge.
3. **Understanding** — Mobile Bridge transcribes locally where hardware allows, otherwise
   forwards audio to Core; Core produces a structured objective.
4. **Planning** — Core assembles context from Memory, queries the capability registry, and
   emits a task DAG whose nodes name capabilities and declared permission levels.
5. **Authorization** — Sentinel evaluates the DAG node by node against policy. Nodes above
   Level 1 produce an approval request delivered through Mobile Bridge or Control Center.
6. **Execution** — approved nodes are enqueued to Executor, which invokes Desktop Agent or
   Connect under a per-task, short-lived grant.
7. **Verification** — Executor's verifier inspects the declared expected effect against
   observed state and records evidence.
8. **Feedback** — result summary returns through Core to Mobile Bridge (haptic pattern plus
   optional spoken summary) and to Control Center.
9. **Memory** — Memory commits a task record and, if permitted, candidate facts extracted from
   the outcome.

## 6. Proposed message envelope

Every inter-subsystem message would use one signed envelope so that data class, authority, and
provenance travel together. This is a schema proposal; no implementation exists.

```json
{
  "schema": "exomind.envelope/0.1",
  "message_id": "01J8Z6Q0K3V9T2R4M7N1P5S8XW",
  "trace_id": "trace-2026-12-07T14-02-11Z-8f21",
  "parent_id": "01J8Z6Q0K3V9T2R4M7N1P5S8XV",
  "issued_at": "2026-12-07T14:02:11Z",
  "issued_by": { "subsystem": "core", "instance": "wkstn-01" },
  "audience": ["executor"],
  "data_class": "command",
  "permission_level": 1,
  "action_digest": "sha256:6b1f...c02a",
  "approval_token": null,
  "ttl_seconds": 120,
  "payload": { "cipher": "xchacha20poly1305", "body": "<opaque>" },
  "signature": { "alg": "ed25519", "key_id": "core-2026-12", "value": "base64:..." }
}
```

Three fields do most of the work. `data_class` constrains which domains may receive the
message. `permission_level` plus `action_digest` binds authority to one specific action rather
than to a session. `ttl_seconds` keeps a stale plan from executing after the user's intent has
changed.

## 7. Failure behavior and degradation

| Failure | Visible symptom | Proposed response | What the user sees |
|---|---|---|---|
| Phone out of range | Button press does nothing | Device buffers a short audio note and retries the link with backoff | Amber ring, then a stored-note haptic when reconnected |
| Workstation asleep | No Core response | Mobile Bridge offers wake-on-LAN or queues the objective | "Your computer is asleep" with a one-tap wake option |
| Memory index stale | Confident but outdated answers | Retrieval returns a freshness flag; Core must surface it | Answer includes "based on files as of 12 Nov" |
| Model provider outage | Slow or failed planning | Router fails over to an alternate provider or local model | Longer wait, lower-capability notice if it degrades |
| Approval timeout | Task stuck in `awaiting_approval` | Node expires; the DAG is abandoned, not auto-approved | "I did not do this because you did not answer" |
| Desktop Agent crash | Tool call returns nothing | Executor marks the node indeterminate and re-verifies before retrying | Possible duplicate-safe retry, or a clear partial result |
| Kill switch | Everything stops | Sentinel revokes sessions, drops grants, stops workers | Explicit confirmation that the system is stopped, and what was interrupted |

## 8. What is deliberately not centralized

- **No global credential vault.** Tokens stay with the subsystem that uses them, in the OS
  keychain or a local secret store. Sentinel issues short-lived grants, not copies of secrets.
- **No universal memory.** Memory is per-user and per-device by default; sharing between a
  phone and a workstation is an explicit pairing, not an implicit sync.
- **No always-on capture path.** The microphone is gated by a physical switch and by firmware
  that does not open the audio stream outside a push-to-talk window.
- **No ambient Executor authority.** Workers start with no filesystem access, no network
  egress, and no credentials until a task grant names them.
- **No privileged shell.** The capability registry has no "run arbitrary command" verb in the
  0.x design; Desktop Agent exposes typed operations only.
- **No Control Center execution path.** The UI renders and approves. It cannot call tools.

## 9. Non-goals for 0.x

EXOMIND is not a brain-computer interface and does not read neural signals. It is not an
always-recording device. It does not move money, reset passwords, or manage infrastructure
without per-action approval. It is not multi-tenant: one installation serves one person.

## 10. Open architectural questions

| Question | Why it matters | Current leaning |
|---|---|---|
| Where does Memory live in T3? | Determines whether document text is processed remotely | Local by default; remote only as an encrypted index of user-approved scopes |
| Who owns transcription? | Latency and privacy trade off directly | On-phone where feasible, workstation otherwise, cloud only with explicit opt-in |
| Attestation of the EX-01 | A cloned device could impersonate a user | Secure boot plus a per-device key provisioned at pairing; open question whether a discrete secure element is warranted |
| How much planning runs locally? | Capability ceiling versus latency | Local router for classification, remote reasoning for multi-step plans |

## Related documents

- [Intelligence Core](intelligence-core.md)
- [Execution Engine](execution-engine.md)
- [Data Flow](data-flow.md)
- [Threat Model](../security/threat-model.md)
- [Permission Model](../security/permission-model.md)
- [Memory System](../software/memory-system.md)
- [System Architecture diagram](../../assets/diagrams/system-architecture.svg)
