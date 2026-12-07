# FOUNDING RECORD — PROJECT EXOMIND

> **Status:** Historical document. Preserved as written for documentation release 0.1.0.
> This document establishes the project's documented vision. It is **not** proof of patent priority, scientific novelty, or a completed invention.

| Field | Value |
| --- | --- |
| **Project name** | EXOMIND |
| **Internal codename** | JARVIS |
| **Founder and original project developer** | Parker Widner |
| **Concept initiation (founder-stated)** | December 6, 2026 |
| **Documentation publication** | December 7, 2026 |
| **Documentation version** | 0.1.0 |
| **Release designation** | EXOMIND v0.1.0 — Founding Concept |
| **Classification** | Non-invasive portable personal intelligence system |
| **Tagline** | Intelligence beyond the human mind. |

---

## Founding declaration

> Project EXOMIND was initiated as an independent exploration of non-invasive personal intelligence systems. Its founding objective is to reduce the distance between human intention and digital execution through portable voice interaction, persistent personal context, and authorized autonomous task execution.

This declaration is the fixed reference point for the project. Later documents may extend it; they do not silently replace it.

## What this document is, and is not

It **is** the record of what the founder proposed, when, and why — written at the moment of publication so that later versions of the project can be compared against the original intent.

It is **not**:

- evidence of priority over any other person or organization working in adjacent areas;
- a claim of scientific or technical novelty;
- a patent disclosure, a provisional application, or legal advice;
- a description of working technology;
- a commitment to deliver any capability described.

Public disclosure of technical material can affect patent rights in some jurisdictions. That is one of the reasons no license has been attached and why the licensing strategy is an open decision.

## Original motivation

The motivation came from a specific irritation rather than a technology trend.

A person can state a complete intention in one sentence — *"take the research I did last month, check it against the assignment brief, and give me a draft"* — and then spend an hour performing that sentence across five applications. The intention is cheap. The execution is expensive. Almost none of the hour is intellectual work.

Existing tools address the two extremes. Voice assistants handle shallow, first-party commands. Chat assistants produce excellent text about a task, but cannot open the file, run the test, or write the calendar entry.

The founding observation was that the interesting work is in the middle: an intelligence that holds a person's context, acts inside their actual environment, and asks before doing anything that cannot be undone.

A second motivation shaped the physical form. A system that lives in a pocket and answers to a held key is available in the moments when intentions actually occur — walking, commuting, away from a desk — rather than only when a laptop is already open.

A third motivation was negative, and it constrained everything else: the project would not propose an implant, a neural interface, or any device requiring surgery. The ambition is to extend a person's digital reach, not to modify the person.

## Original technical proposal

EXOMIND was proposed as a distributed system with a deliberately simple physical edge.

**The physical edge — EXOMIND Pocket Interface, designation EX-01.** A device approximately the size of a car key fob, held in the hand, with a single push-to-talk key, a digital MEMS microphone, an RGB status ring, haptic feedback, a rechargeable battery, USB-C charging, Bluetooth Low Energy, Wi-Fi where appropriate, secure device authentication, optional wireless earbud connection, physical privacy controls, and low-power standby.

The device performs no language-model inference. It is a gateway: it captures an intention, provides immediate physical feedback, and hands the work to the rest of the system.

**The distributed half — nine subsystems.**

| Subsystem | Proposed responsibility |
| --- | --- |
| Pocket Interface | Physical input and feedback hardware |
| Mobile Bridge | Connectivity, authentication, notifications, audio routing, approvals |
| Core | Objective understanding, reasoning, planning, tool selection, coordination |
| Memory | Authorized document indexing, semantic retrieval, project history, preferences |
| Desktop Agent | Acting on authorized local files, applications and interfaces |
| Connect | External services, APIs, MCP-compatible tools, authorized accounts |
| Executor | Isolated execution, background workers, retries, cancellation, verification |
| Sentinel | Authentication, authorization, credentials, approval policy, audit, kill switch |
| Control Center | Task, approval, service, memory and status interface |

**The proposed interaction loop** was defined as nine steps: activation, voice capture, understanding, planning, authorization, execution, verification, feedback, memory.

The ordering that mattered most at founding was placing **authorization before execution**, and treating **verification** as a required step rather than an optimistic assumption.

## Original interaction proposal

The founding proposal fixed several interaction commitments that later design work should be measured against:

1. **Hold to speak.** Capture happens while a physical key is held, not by a wake word. There is no always-on listening mode in the proposal.
2. **Immediate physical acknowledgement.** The ring lights and the device moves within the first moments of a press, before any network round trip.
3. **Ambiguity is surfaced, not guessed.** If the objective is unclear, the system asks, in the smallest number of questions that resolves it.
4. **Consequence is disclosed before it happens.** An approval prompt states what will happen, to what, with what effect, whether it is reversible, and when it expires.
5. **Silence is not success.** If a task fails, the user is told it failed.

## Proposed physical interface

The founding concept described the device in the terms below. Every value is a target, not a measurement.

| Attribute | Proposed |
| --- | --- |
| Envelope | Approximately 62 × 38 × 14 mm, key-fob class |
| Mass | Approximately 38–45 g |
| Enclosure | Matte black, compact, rounded, soft-touch |
| Input | One tactile push-to-talk key |
| Capture | Digital MEMS microphone, one channel |
| Indication | RGB light ring |
| Feedback | Haptic vibration |
| Power | Rechargeable lithium-polymer, USB-C, cradle contacts |
| Radio | Bluetooth Low Energy; Wi-Fi where appropriate |
| Security | Device authentication and pairing bound to one phone |
| Privacy | Physical switch that cuts the microphone |
| Standby | Low-power idle with fast wake |

## Proposed software ecosystem

The founding proposal named candidate technologies rather than selecting them, and required that the architecture not depend entirely on one AI provider:

- **Device:** ESP32-S3 with ESP-IDF.
- **Backend:** Python and FastAPI, PostgreSQL with pgvector, Redis, background workers, WebSocket.
- **Clients:** a mobile companion (Swift or a cross-platform framework) and a desktop dashboard (React or comparable).
- **Automation:** Playwright and accessibility APIs for real applications.
- **Integrations:** MCP-compatible tools and authorized third-party services.
- **Networking:** Tailscale or an equivalent private mesh.
- **Intelligence:** model-agnostic routing, with the Claude API as one candidate reasoning provider, OpenAI-compatible endpoints, and local model support.
- **Speech:** Whisper-class recognition and Kokoro-class synthesis as candidates.
- **Retrieval:** embedding models for semantic search over authorized material.

None of these were integrated at founding. All remain candidates.

## Initial research objectives

At founding, the project set out to answer, with evidence:

1. Whether a spoken intention can become an executable, reviewable plan at a useful success rate.
2. What minimum context produces continuity without intrusion.
3. How much authorization friction is tolerable before usefulness collapses.
4. Whether retrieved content can be made non-executable at the planner boundary.
5. What the real latency budget is for a hold-to-talk interaction.
6. How a personal system should fail.
7. Whether a device this small can sustain a day of intermittent use.
8. What survives when the cloud is removed entirely.

These are recorded as questions, deliberately, because none had an answer at founding.

## Known limitations at founding

Recorded at the time of publication so that progress is measurable against a stated baseline:

- No implementation of any subsystem.
- No hardware, board, enclosure or firmware.
- No measured latency, accuracy, battery life or cost.
- No user testing of grip, indication or approval flows.
- No evaluation harness for agent success.
- No resolved position on desktop automation fragility.
- No licensing decision.
- No funding, partnership, employment or institutional affiliation.

## Initial development roadmap

The founding roadmap proposed eight phases, in this order:

| Phase | Scope |
| --- | --- |
| 0 | Project foundation: documentation, research, architecture, repository, security requirements |
| 1 | Intelligence prototype: speech to text, model integration, planning, basic tools, history |
| 2 | Desktop execution: secure agent, file access, browser automation, development tools, verification |
| 3 | Personal memory: indexing, semantic search, project context, preferences, management |
| 4 | Mobile connectivity: companion application, remote communication, notifications, approvals |
| 5 | EX-01 hardware prototype: development board, microphone, key, haptics, radio, enclosure |
| 6 | Integrated system: end-to-end execution, reliability, security testing, battery, usability |
| 7 | Experimental autonomy: background workflows, proactive assistance, advanced integrations, multi-agent orchestration |

At publication, Phase 0 is in progress and no other phase has begun. The current state is recorded in [ROADMAP.md](ROADMAP.md).

## Version identifier

**EXOMIND documentation 0.1.0** — released December 7, 2026 as `v0.1.0-concept`.

Version 0.1.0 consists of documentation, original vector visual identity, and repository scaffolding. It contains no functional software and no hardware.

## Preservation policy

The founding document is preserved rather than rewritten.

- Future versions must not silently alter this record.
- Corrections are appended with a date and a reason.
- If the vision changes, the change is documented in a new version, and this file remains available in version history.
- The founding declaration above is fixed and may be quoted but not edited.

This policy exists because a project's original intent is one of the few things that cannot be reconstructed later, and because a research record that silently rewrites itself is not a record.

## Related documents

- [README.md](README.md)
- [VISION.md](VISION.md)
- [docs/founding/concept-v1.0.md](docs/founding/concept-v1.0.md)
- [docs/founding/project-history.md](docs/founding/project-history.md)
- [ROADMAP.md](ROADMAP.md)
- [devlogs/0001-project-inception.md](devlogs/0001-project-inception.md)
