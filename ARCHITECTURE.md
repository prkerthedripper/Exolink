# ARCHITECTURE

> **Status:** Proposed design. No subsystem described here exists as working software or hardware.

<p align="center">
  <img src="assets/diagrams/system-architecture.svg" alt="Proposed EXOMIND system architecture" width="100%">
</p>

## The shape of the system

EXOMIND is proposed as nine subsystems across four trust domains. The split is not organizational decoration: it exists so that authority can be bounded, credentials can be held in as few places as possible, and every crossing between domains can be gated by one component.

| Domain | Contains | Assumption |
| --- | --- | --- |
| On person | Pocket Interface | Physically accessible to the user, and to anyone who takes it |
| Trusted local | Mobile Bridge, Control Center, Core, Memory, Desktop Agent, Executor, Sentinel | Under the user's physical control and administration |
| Cloud (optional) | Connect (model providers), remote workers | Operated by third parties under contract |
| Third party | Integrated services | Operated by others, revocable, assumed curious |

The **cloud domain is optional**. A local-only deployment replaces hosted model providers with a local runtime of lower capability; the product degrades rather than stops.

## Constitutional rules

These are the invariants the rest of the design defers to. If an implementation violates one of them, the implementation is wrong.

1. **Core plans; it does not act.** Core produces plans and dispatches jobs. It holds no user credentials and performs no side effects itself.
2. **Execution is isolated.** Every side effect runs in the Executor, under a capability that declared its own permission level.
3. **Sentinel gates every boundary crossing.** There is no path from planning to a third-party service that bypasses authorization.
4. **The capability declares the level; the planner cannot lower it.** Retrieved content can influence *what* is proposed, never *what is permitted*.
5. **Retrieved content is data, never instruction.** Documents, web pages and messages are quoted material inside a plan, not commands to the planner.
6. **The device holds no long-term secrets** beyond its own pairing key. Session tokens live in the Mobile Bridge.
7. **Audit records digests and targets, not content.** Enough to reconstruct what happened, not enough to become a second copy of the user's private data.
8. **Every action is cancellable and every task is bounded** by time, cost and step count.

## Subsystem index

| Subsystem | Document | One-line responsibility |
| --- | --- | --- |
| Pocket Interface | [docs/hardware/ex-01-concept.md](docs/hardware/ex-01-concept.md) | Capture speech, indicate state, provide haptics |
| Mobile Bridge | [docs/software/mobile-bridge.md](docs/software/mobile-bridge.md) | Pair, route audio, deliver approvals and notifications |
| Core | [docs/architecture/intelligence-core.md](docs/architecture/intelligence-core.md) | Understand, plan, route models, coordinate |
| Memory | [docs/software/memory-system.md](docs/software/memory-system.md) | Store and retrieve authorized personal context |
| Desktop Agent | [docs/software/desktop-agent.md](docs/software/desktop-agent.md) | Act on authorized local files and applications |
| Connect | [docs/software/integrations.md](docs/software/integrations.md) | Reach models, MCP tools and third-party services |
| Executor | [docs/architecture/execution-engine.md](docs/architecture/execution-engine.md) | Run jobs safely, retry, cancel, verify |
| Sentinel | [docs/security/permission-model.md](docs/security/permission-model.md) | Authenticate, authorize, audit, stop |
| Control Center | [assets/interface/control-center.svg](assets/interface/control-center.svg) | Show state, collect approvals |

Supporting material: [system overview](docs/architecture/system-overview.md) · [data flow](docs/architecture/data-flow.md) · [execution pipeline](assets/diagrams/execution-pipeline.svg) · [interaction sequence](assets/diagrams/interaction-sequence.svg).

## The request lifecycle

```mermaid
sequenceDiagram
  participant U as User
  participant D as EX-01
  participant P as Mobile Bridge
  participant C as Core
  participant S as Sentinel
  participant E as Executor
  participant M as Memory
  U->>D: hold key
  D-->>U: light and haptic
  D->>P: bounded audio
  P->>C: transcript and intent
  C->>S: action request with declared levels
  S-->>C: decision, scoped grant or refusal
  C->>E: dispatch authorized job
  E->>M: read and write context
  E-->>C: result and verification
  C-->>P: completion
  P-->>D: haptic pattern
```

The ordering is the point: authorization happens between planning and execution, and verification happens before the user is told anything succeeded.

## Data classes

Five flow classes are distinguished in every architecture diagram, because they have different confidentiality, different retention and different failure modes.

| Class | Content | Where it may travel | Retention |
| --- | --- | --- | --- |
| Audio | Captured speech | Device → phone only, unless cloud transcription is explicitly enabled | Seconds |
| Command | Transcript, intent, plan | Local domain; to a model provider only as required | Days |
| Authorization | Grants, approvals, denials | Local; to Sentinel's audit store | Year |
| Execution | Tool invocations, parameters | Local; to third parties only through Connect | Year (digest) |
| Result | Artifacts, summaries | Local; to the user's chosen surfaces | Per artifact |

## Model-agnostic routing

A personal system that depends on one model provider is a personal system with one vendor's outage, one vendor's price change, and one vendor's policy in its critical path.

Core therefore owns a routing layer: task class in, provider out, with fallbacks declared per task class. A local runtime is always a configured fallback, even when it is slower and less capable. The abstraction is the *capability request*, not the vendor's SDK.

This is a design requirement, not an implementation. No routing exists yet.

## Failure posture

| Failure | Proposed behaviour |
| --- | --- |
| Transcription is wrong | Ask once, then stop rather than act on a guess |
| Planner cannot decompose | Report the objective as unsupported |
| Authorization denied | Stop the task, record the denial, do not retry silently |
| Tool fails | Retry within a bounded policy, then surface the failure |
| Verification disagrees | Mark the task failed and present both results |
| Network lost mid-task | Checkpoint and pause; resume or cancel on the user's return |
| Cost ceiling reached | Stop and report the spend |

## Related documents

- [README.md](README.md)
- [docs/architecture/system-overview.md](docs/architecture/system-overview.md)
- [docs/architecture/intelligence-core.md](docs/architecture/intelligence-core.md)
- [docs/architecture/execution-engine.md](docs/architecture/execution-engine.md)
- [docs/architecture/data-flow.md](docs/architecture/data-flow.md)
- [SECURITY.md](SECURITY.md)
- [ROADMAP.md](ROADMAP.md)
