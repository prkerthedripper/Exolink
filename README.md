<p align="center">
  <img src="assets/branding/exomind-banner.svg" alt="EXOMIND — Intelligence beyond the human mind" width="100%">
</p>

<h3 align="center">Intelligence beyond the human mind.</h3>

<p align="center">
  A non-invasive portable personal intelligence system.<br>
  A proposal for closing the gap between what a person intends and what their computer actually does.
</p>

<p align="center">
  <sub><b>Status:</b> concept and research · <b>Documentation release:</b> 0.1.0 (December 2026) · <b>No functional software or hardware exists</b></sub>
</p>

---

> **This repository is a design document, not a product.**
> Everything described here is proposed. Nothing has been built, tested, measured, funded or shipped. Where a claim would require evidence, this repository says so instead of inventing it.

## Current development status

| Area | State | What that means |
| --- | --- | --- |
| Founding documentation | **Published** | Vision, architecture, threat model and research survey are written and versioned |
| Repository scaffolding | **Published** | Empty component directories document intended purpose only |
| Intelligence prototype | **Not started** | No speech pipeline, planner or tool execution code exists |
| Desktop agent | **Not started** | No privileged local service exists |
| Personal memory | **Not started** | No index, embedding store or retrieval system exists |
| Mobile bridge | **Not started** | No companion application exists |
| EX-01 hardware | **Not started** | No board, enclosure, firmware or measurement exists |

The honest summary: this is the written foundation of a research programme. It is the part that comes before the first line of working code.

## Founding information

| | |
| --- | --- |
| **Project** | EXOMIND |
| **Internal codename** | JARVIS |
| **Founder and original project developer** | Parker Widner |
| **Concept initiation (founder-stated)** | December 6, 2026 |
| **Repository publication** | December 7, 2026 |
| **Documentation version** | 0.1.0 — "Founding Concept" |
| **Classification** | Non-invasive portable personal intelligence system |
| **Tagline** | Intelligence beyond the human mind. |

The founding record is preserved in [FOUNDING.md](FOUNDING.md) and [docs/founding/concept-v1.0.md](docs/founding/concept-v1.0.md).

## Executive summary

EXOMIND is a proposed portable artificial intelligence ecosystem built around a single idea: **a person should be able to state an intention from anywhere and have an intelligent system carry it out**, using the digital environment they already own, under permissions they actually granted.

The system has two halves.

**A physical half** — the EXOMIND Pocket Interface, internally designated **EX-01**: a device about the size of a car key fob with one push-to-talk key, one microphone, one light ring, haptic feedback, BLE, USB-C and a hard privacy switch. It captures a spoken intention and provides feedback. It performs no language-model inference at all.

**A software half** — a distributed stack of nine subsystems that understand the objective, retrieve the user's own context, plan, request authorization where it matters, execute on the user's machines and services, verify the result, and remember only what the user permits.

EXOMIND is not intended to be another chatbot. A chatbot returns text. EXOMIND is proposed as an **action-oriented personal computing interface**: the thing that does the work, shows its reasoning, and stops when it is not allowed to continue.

## The problem

Modern computing still charges a tax on every intention.

A person knows what they want in a sentence. Delivering it takes a sequence of applications, windows, file paths, menus, logins and context switches. The gap between *"find the research I did last month and turn it into a draft"* and the finished draft is measured in dozens of manual operations, most of which carry no intellectual content.

Existing voice assistants sit at the shallow end of this problem: they set timers, answer questions, and control a small set of first-party devices. Existing chat assistants sit at the other extreme: they are excellent at producing text about a task and largely unable to act on the user's actual machine, files and accounts.

What is missing is the middle: an interface that holds the user's context, acts inside their environment, asks before doing anything consequential, and reports honestly on what it did.

Four constraints shape this project's answer:

1. **No surgery.** The proposal is non-invasive by construction. There is no implant, no neural interface, no electrode. EXOMIND is an external extension of a person's digital capabilities, not a brain-computer interface.
2. **No black box.** Every action is attributable, logged and visible in a Control Center. A user can always answer "what did it just do, and why was it allowed?"
3. **No unlimited authority.** Least privilege is designed in from the first document, not retrofitted after an incident.
4. **No single point of failure.** The architecture must not depend entirely on one AI provider, one cloud, or one vendor.

## The long-term vision

The long-horizon objective is a **persistent personal intelligence layer**: a coherent system that knows a person's projects, documents, preferences and history, and can be addressed naturally from anywhere to do real work across their devices.

In that end state:

- Intentions are expressed in seconds, not executed in hours of interface labour.
- The system carries context across applications that were never designed to share it.
- Long-running work continues after the person walks away, and reports back.
- The person retains authority over what is remembered, what is connected, and what may happen without asking.
- The intelligence is model-agnostic: today's best reasoning provider is replaceable tomorrow without rewriting the user's life into it.

This is a research direction, not a delivery date. [VISION.md](VISION.md) states it in full.

## Hardware concept — EX-01

<p align="center">
  <img src="assets/hardware/ex-01-front.svg" alt="EX-01 front elevation" width="70%">
</p>

The Pocket Interface is deliberately unambitious as hardware. It is a gateway, not a computer.

| Property | Proposed target |
| --- | --- |
| Envelope | ≈ 62 × 38 × 14 mm, car-key-fob class |
| Mass | ≈ 38–45 g (target, unmeasured) |
| Input | One tactile push-to-talk key, hold to capture |
| Capture | Digital MEMS microphone, single channel, 16 kHz |
| Indication | 16-segment RGB light ring behind a diffuser |
| Feedback | Linear resonant actuator |
| Radio | Bluetooth Low Energy 5; Wi-Fi 2.4 GHz only when the phone is absent |
| Power | Protected 1S lithium-polymer, USB-C charge, pogo cradle |
| Privacy | Physical switch that cuts microphone bias in hardware |
| Inference | **None on device** |

<details>
<summary><b>Why the device is this simple</b></summary>

<br>

Every capability added to the device is a capability that can be stolen, reversed, or abused. A fob-shaped object with no display, no camera, no speaker, no removable storage and no local model has a correspondingly small attack surface, a small battery, and a clear story about what it can and cannot do.

The complexity belongs where it can be inspected, updated and revoked: on the phone and the computer. The device is the part you can hand to someone without exposing your life.

</details>

<table>
<tr>
<td width="50%"><img src="assets/hardware/ex-01-side.svg" alt="EX-01 side profile" width="100%"></td>
<td width="50%"><img src="assets/hardware/ex-01-exploded.svg" alt="EX-01 exploded assembly" width="100%"></td>
</tr>
<tr>
<td align="center"><sub>Side profile: 14 mm buys roughly a 350 mAh cell</sub></td>
<td align="center"><sub>Proposed six-layer assembly</sub></td>
</tr>
</table>

Further concept illustrations — rear elevation, grip schematic, scale comparison, charging configuration, indicator states and the proposed hardware revision path — live in [docs/hardware/ex-01-concept.md](docs/hardware/ex-01-concept.md) and [assets/hardware](assets/hardware).

> All hardware visuals are **original vector technical illustrations of a proposed design**. They are not photographs, renders of a manufactured product, or engineering drawings.

## How EXOMIND works

The interaction loop has nine steps. Authorization sits between planning and execution, not after it.

<p align="center">
  <img src="assets/diagrams/interaction-sequence.svg" alt="Nine-step interaction sequence" width="100%">
</p>

| Step | What happens | Typical level |
| --- | --- | --- |
| 1 — Activation | The key is held; the ring lights and a haptic confirms | — |
| 2 — Capture | Speech is captured and streamed while the key is held | — |
| 3 — Understanding | Speech becomes text; intent and required context are identified | Level 0 |
| 4 — Planning | The objective becomes a task graph of named capabilities | Level 0 |
| 5 — Authorization | Sentinel decides: automatic, needs approval, or refused | — |
| 6 — Execution | Isolated workers run the authorized steps | 0–2 |
| 7 — Verification | Results are checked; failures are detected rather than assumed away | Level 0 |
| 8 — Feedback | Haptic, notification, spoken summary, Control Center entry | — |
| 9 — Memory | Outcome is committed only if the user permits it | Level 1 |

```mermaid
flowchart LR
  A[Intention<br/>spoken] --> B[Understand]
  B --> C[Plan]
  C --> D{Authorized?}
  D -- no --> E[Ask the user]
  E --> D
  D -- yes --> F[Execute]
  F --> G[Verify]
  G -- failed --> H[Recover or ask]
  H --> F
  G -- ok --> I[Report]
  I --> J[Remember<br/>if permitted]
```

## System architecture

<p align="center">
  <img src="assets/diagrams/system-architecture.svg" alt="Proposed EXOMIND system architecture" width="100%">
</p>

| Subsystem | Responsibility | Would run on |
| --- | --- | --- |
| **Pocket Interface** | Physical input, indication and feedback | EX-01 |
| **Mobile Bridge** | Connectivity, authentication, audio routing, notifications, approvals | Phone |
| **Core** | Objective understanding, planning, capability selection, model routing | Laptop or trusted host |
| **Memory** | Authorized document index, project context, preferences, task history | Local, encrypted |
| **Desktop Agent** | Acting on authorized files, applications and development tools | User's computer |
| **Connect** | Model providers, MCP tools, third-party service integrations | Local or cloud |
| **Executor** | Isolated workers, queues, retries, cancellation, verification | Local or cloud |
| **Sentinel** | Authentication, authorization, credentials, approvals, audit, kill switch | Every boundary |
| **Control Center** | Tasks, approvals, services, status, memory settings | Desktop and mobile |

The full treatment — trust domains, message envelopes, the planner, the task state machine and an end-to-end data trace — is in [ARCHITECTURE.md](ARCHITECTURE.md) and [docs/architecture](docs/architecture).

## Proposed capabilities

Everything in this table is a design intention. None of it is implemented.

| Capability | Description | Ceiling |
| --- | --- | --- |
| Locate and read authorized documents | Search the folders a user granted, not the whole disk | Level 0 |
| Draft and revise | Produce drafts in the user's own files and formats | Level 1 |
| Operate desktop applications | Drive applications through named, audited tools | Level 1–2 |
| Browse and read the web | Retrieve information with injection defenses | Level 0 |
| Write and test software | Branch, edit, run tests, report results | Level 1–2 |
| Organize files | Move, rename, group, with a reversible plan | Level 1 |
| Read authorized communications | Summarize mail and messages where granted | Level 0 |
| Manage schedules | Propose, then write calendar events with approval | Level 2 |
| Run background workflows | Continue long tasks after the user disconnects | Level 1–2 |
| Proactive assistance | Surface deadlines and failures, opt-in only | Level 0 |

**Out of scope by design:** unrestricted bank access, plaintext password retrieval, arbitrary privileged shell execution, silent financial transfers, and always-on recording.

## Real-world use cases

<p align="center">
  <img src="assets/diagrams/use-case-education.svg" alt="Education use case flow" width="100%">
</p>

<table>
<tr>
<td width="50%" valign="top">

**Education** — a student away from their desk remembers an assignment is due, and asks EXOMIND to locate their research, read the requirements, and prepare a draft for review.

[Read the full use case →](docs/use-cases/education.md)

</td>
<td width="50%" valign="top">

**Software development** — a developer asks for improvements to a game project while away from the workstation. EXOMIND branches, edits, tests and reports.

[Read the full use case →](docs/use-cases/software-development.md)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Personal finance** — "how much did I spend this month?" Read-only aggregation, categorization and subscription detection. Transfers are never silent.

[Read the full use case →](docs/use-cases/personal-finance.md)

</td>
<td width="50%" valign="top">

**Everyday assistance** — plan the week, run a long task in the background, and receive a notification only when it is finished or needs a decision.

[Read the full use case →](docs/use-cases/everyday-assistance.md)

</td>
</tr>
</table>

All use cases are **proposed future functionality**, illustrated with proposed workflows in [assets/diagrams](assets/diagrams).

## Personal memory

<p align="center">
  <img src="assets/diagrams/memory-lifecycle.svg" alt="Proposed memory lifecycle" width="100%">
</p>

Memory is what separates a personal intelligence system from a search box. It is also the component most capable of doing harm, so it is designed as a **user-visible record store with categories, retention windows and a delete that reaches derived embeddings**.

Ten categories are proposed: personal preferences, active projects, education and assignments, authorized documents, development environments, previous conversations, task history, scheduling information, authorized financial summaries, and user-defined routines.

Three rules are fixed regardless of implementation:

1. **Writes are visible.** No silent memorization.
2. **Credentials are not memory.** Passwords and tokens live in a secret store, never in the context index.
3. **Deletion is real.** Removing a record removes its index entries and its derived vectors.

[Memory system design →](docs/software/memory-system.md)

## Security and privacy

Security is a founding requirement, not a phase. The proposal is built on least privilege, scoped and expiring authorization, encrypted transport, isolated execution and an audit trail that records the digest of what happened.

| Level | Meaning | Examples |
| --- | --- | --- |
| **Level 0** | Read-only information retrieval | Search documents, read a calendar, summarize mail |
| **Level 1** | Reversible local operations and drafting | Write a draft file, move files with an undo plan |
| **Level 2** | Externally visible or consequential operations requiring approval | Send mail, write calendar events, push a branch |
| **Level 3** | Highly sensitive operations requiring strong authentication and explicit confirmation, or prohibited entirely | Deleting data at scale, changing account recovery — or refused |

An emergency **kill switch** revokes active device sessions and stops background execution.

Twelve threats are analyzed — from device theft and voice impersonation to prompt injection, compromised integrations and unintended background execution — in [docs/security/threat-model.md](docs/security/threat-model.md). The permission machinery is specified in [docs/security/permission-model.md](docs/security/permission-model.md), and the repository policy is [SECURITY.md](SECURITY.md).

<p align="center">
  <img src="assets/diagrams/permission-model.svg" alt="Proposed permission model" width="100%">
</p>

## Technology stack

Candidate technologies, evaluated and **not yet integrated**.

| Layer | Candidate | Why it is being considered | Main limitation |
| --- | --- | --- | --- |
| Device compute | ESP32-S3 | Wi-Fi and BLE in one part, native USB, mature ESP-IDF, low cost | Not a secure element; needs secure boot discipline |
| Capture | Digital MEMS microphone over I2S | Digital output, small, well understood | Noise performance depends on porting |
| Haptics | LRA with a dedicated driver | Crisp, quiet, low latency | Adds a driver IC and board area |
| Backend | Python, FastAPI | Fast iteration for orchestration and tooling | Not the fastest runtime for tight loops |
| Data | PostgreSQL with pgvector | One store for records and embeddings | Vector search at scale needs tuning |
| Queue | Redis plus workers | Simple, well-known task dispatch | Durability needs care |
| Transport | WebSocket | Bidirectional task state and approvals | Reconnection logic must be written |
| Desktop | Playwright and accessibility APIs | Real interaction with real applications | Fragile against UI change |
| Mobile | Swift or a cross-platform framework | Native approvals and notifications | Framework choice is deferred |
| Dashboard | React | Rich state-heavy UI | Build weight |
| Networking | Tailscale or equivalent | Private mesh without exposing ports | External dependency for a core path |
| Models | Model-agnostic routing; Claude API as a candidate | Best-available reasoning without lock-in | Cost and latency per task |
| Speech | Whisper-class ASR, Kokoro-class TTS | Mature open components | Accuracy in noise is unresolved |
| Tools | MCP integrations | Standard tool surface | Trust boundary is the hard part |

The architecture explicitly does **not** depend on one AI provider: model routing is a Core responsibility with fallbacks and a local-only mode of reduced capability.

[Research survey and citations →](docs/research/related-technologies.md) · [Technical challenges →](docs/research/technical-challenges.md)

## Development roadmap

<p align="center">
  <img src="assets/diagrams/roadmap.svg" alt="Proposed development roadmap" width="100%">
</p>

| Phase | Scope | Status |
| --- | --- | --- |
| **0 — Foundation** | Founding documentation, research, architecture, repository, security requirements | **In progress** — documentation published, nothing else |
| **1 — Intelligence prototype** | Speech to text, model integration, planning, basic tools, local history | Not started |
| **2 — Desktop execution** | Secure agent, file access, browser automation, dev tools, verification | Not started |
| **3 — Personal memory** | Indexing, semantic search, project context, preferences, controls | Not started |
| **4 — Mobile connectivity** | Companion app, remote link, notifications, approvals | Not started |
| **5 — EX-01 hardware** | Dev board, microphone, key, haptics, radio, printed enclosure | Not started |
| **6 — Integrated system** | End-to-end execution, reliability, security testing, battery, usability | Not started |
| **7 — Experimental autonomy** | Background workflows, proactive assistance, multi-agent orchestration | Research question |

A phase is complete only when its exit criteria are met and recorded. [ROADMAP.md](ROADMAP.md) defines those criteria and states what would have to be measured.

## Current limitations

Written down deliberately, because a repository that only lists ambitions is not a research repository.

- **No implementation exists.** No code, firmware, board, application or test.
- **No measurements exist.** Every number in this repository is a design target or a datasheet figure, never a result.
- **No user testing exists.** Grip comfort, indicator legibility and approval UX are open questions.
- **No cost model exists.** Bill-of-materials and operating cost are deliberately unestimated.
- **No novelty claim is made.** The survey records prior work; EXOMIND is not asserted to be first at anything.
- **No license has been selected.** See [Licensing](#licensing) below.
- **No partner, funder or affiliation is claimed.** There is none.
- **Latency, reliability and safety are unproven.** The hard problems are named in [technical challenges](docs/research/technical-challenges.md) rather than solved in prose.

## Repository navigation

```
exomind/
├── README.md              you are here
├── FOUNDING.md            historical founding record
├── VISION.md              the long-term objective
├── ROADMAP.md             phases, exit criteria, status
├── ARCHITECTURE.md        architecture entry point
├── SECURITY.md            security policy
├── CONTRIBUTING.md        how to engage with the project
├── CHANGELOG.md           documentation releases
├── CITATION.cff           how to cite this work
├── assets/                original visual identity and diagrams
├── docs/                  founding, architecture, hardware, software, security, research, use cases
├── hardware/              planned: schematic, PCB, mechanical
├── firmware/              planned: ESP-IDF device firmware
├── core/                  planned: orchestration and planning
├── desktop/               planned: desktop agent
├── mobile/                planned: mobile bridge
├── integrations/          planned: Connect integrations
├── tests/                 planned: verification and evaluation
└── devlogs/               engineering log
```

| Start here | If you want |
| --- | --- |
| [FOUNDING.md](FOUNDING.md) | The historical record and founding declaration |
| [VISION.md](VISION.md) | What the project is trying to become |
| [ARCHITECTURE.md](ARCHITECTURE.md) | How the subsystems fit together |
| [docs/security/threat-model.md](docs/security/threat-model.md) | What could go wrong, honestly assessed |
| [docs/research/related-technologies.md](docs/research/related-technologies.md) | What already exists, with sources |
| [ROADMAP.md](ROADMAP.md) | What would be built, in what order, and how it would be judged |
| [devlogs/0001-project-inception.md](devlogs/0001-project-inception.md) | The first engineering log |

## Research objectives

The project is organized around questions that can be answered with evidence:

1. Can a spoken intention be converted into an executable, reviewable plan with a useful success rate?
2. What is the minimum context required for a personal system to feel continuous without becoming invasive?
3. How much authorization friction do users actually tolerate before a system stops being useful?
4. Can retrieved content be made reliably non-executable at the planner boundary?
5. What is the real round-trip latency budget for a hold-to-talk interaction, and where does it break?
6. How should a personal system fail: ask, stop, or attempt recovery?
7. Can a device this small sustain a day of intermittent use?
8. Which parts of "personal intelligence" survive when the cloud is removed entirely?

Metrics, test plans and falsification thresholds are in [docs/research/research-objectives.md](docs/research/research-objectives.md).

## Founder

**Parker Widner** — founder and original project developer.

An independent developer exploring artificial intelligence, personal computing, autonomous software systems and human-computer interaction. EXOMIND is his independent research project, initiated on December 6, 2026 as an exploration of non-invasive personal intelligence systems.

No degrees, employers, publications, awards, patents or affiliations are claimed here, because there are none to claim in this context.

## Citation

```bibtex
@misc{widner2026exomind,
  author       = {Widner, Parker},
  title        = {EXOMIND: A Non-Invasive Portable Personal Intelligence System (Founding Concept)},
  year         = {2026},
  month        = {12},
  version      = {0.1.0},
  howpublished = {\url{https://github.com/prkerthedripper/Exolink}},
  note         = {Founding documentation. Concept and research; no implementation.}
}
```

A machine-readable record is in [CITATION.cff](CITATION.cff). No DOI is registered. If the documentation is later archived with a DOI, it will be added in a future release rather than invented now.

### Licensing

**No open-source license has been selected for this repository.** Publication is not a grant of reuse rights. The licensing strategy is an open decision for the founder, and public disclosure can affect patent options, so it is being made deliberately rather than by default.

If you are considering building on this work, read [CONTRIBUTING.md](CONTRIBUTING.md) first and ask before assuming permission.

---

<p align="center">
  <sub>
    EXOMIND · documentation release 0.1.0 · published December 7, 2026<br>
    Concept and research. Not a product. Not affiliated with any company.<br>
    "JARVIS" is an internal codename; no claim is made to any third-party mark.
  </sub>
</p>
