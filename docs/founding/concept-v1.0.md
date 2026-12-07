# CONCEPT v1.0 — PROJECT EXOMIND

> **Status:** Founding document. Preserved as written. Represents intent, not achievement.
> **Version:** 1.0 of the concept · published as documentation release 0.1.0 on December 7, 2026.

This is the concept document the repository was built around. It is deliberately longer than the founding record in [FOUNDING.md](../../FOUNDING.md), because it carries the reasoning rather than only the decisions.

## 1. The proposition

A person's ability to act in the digital world is limited by interfaces that were designed around applications rather than intentions.

The proposition of EXOMIND is that this gap can be closed from the outside: a portable device that captures an intention in speech, a distributed system that holds the person's context, and an execution layer that operates their actual software under permissions they granted.

Three sentences describe the whole project:

1. The user states an intention.
2. The system understands, plans, asks where it must, and executes.
3. The user sees what happened and controls what is remembered.

## 2. Why a physical device at all

A reasonable objection: if the intelligence lives on a phone and a computer, why carry a second object?

Four answers were considered, and only one survived scrutiny.

**Rejected: it would be faster.** A phone is already in a pocket. A dedicated device is not obviously faster than a lock-screen shortcut.

**Rejected: it would be more capable.** It cannot be. The device is smaller and less powered than the phone.

**Rejected: it would look impressive.** This is not a design reason.

**Accepted: it changes when the interaction is possible.** A device with one physical key and no screen can be operated while walking, in a pocket, without unlocking, without looking, and without opening an application. The phone is a general-purpose surface that invites attention. The fob is a single-purpose object that does not.

That distinction is the entire justification for the hardware, and it is worth stating plainly: the device exists to make a four-second interaction possible in contexts where a phone would demand ten and a screen.

A secondary justification: **a device with no display and no camera is easy to reason about.** What it can capture is one microphone while a key is held. That is a privacy posture a user can verify by covering a hole.

## 3. The device

Proposed as the EXOMIND Pocket Interface, designation EX-01.

| Attribute | Target |
| --- | --- |
| Envelope | ~62 × 38 × 14 mm |
| Mass | ~38–45 g |
| Body | Matte black, rounded, soft-touch over a rigid frame |
| Input | One tactile key, hold to capture |
| Microphone | Digital MEMS, single channel, 16 kHz |
| Indication | 16-segment RGB ring behind a diffuser |
| Feedback | Linear resonant actuator |
| Radio | BLE 5; Wi-Fi 2.4 GHz only when the phone is absent |
| Power | Protected 1S LiPo, ~350 mAh, USB-C, cradle contacts |
| Privacy | Hardware switch that cuts microphone bias |
| Compute | ESP32-S3 class; no inference |

The device is a **gateway**, not a computer. This is a deliberate allocation of complexity: the part that can be lost or stolen holds almost nothing worth taking.

## 4. The interaction loop

Nine steps were defined. They are documented as a sequence diagram in [assets/diagrams/interaction-sequence.svg](../../assets/diagrams/interaction-sequence.svg).

| Step | Intent | Failure if omitted |
| --- | --- | --- |
| Activation | Physical acknowledgement before any network work | The user does not know whether it heard them |
| Capture | Bounded audio, only while held | Silent surveillance |
| Understanding | Transcript plus an explicit objective | Confident action on the wrong request |
| Planning | A task graph of named capabilities | Unbounded, unexplainable behaviour |
| Authorization | Specific, scoped, expiring consent | Consequence without consent |
| Execution | Isolated, cancellable, logged work | Untraceable side effects |
| Verification | Check the result against the intent | Partial success reported as success |
| Feedback | Physical, quiet, immediate | The user must check a screen |
| Memory | Visible, deletable record | A system that drifts from the user's intent |

The ordering of steps 4, 5 and 6 is the single most consequential decision in the concept. Authorization before execution is what separates an assistant from an autonomous process.

## 5. The nine subsystems

| Subsystem | Why it exists separately |
| --- | --- |
| Pocket Interface | The only part with physical presence |
| Mobile Bridge | Holds the trust anchor; the device must not |
| Core | Plans; deliberately holds no credentials and performs no side effects |
| Memory | Separates *knowing* from *acting*, and makes memory revocable |
| Desktop Agent | The only part that touches the user's real machine |
| Connect | The only path to third parties, so the only place to revoke them |
| Executor | Isolates side effects and makes them cancellable |
| Sentinel | A single place where a decision to allow or refuse is made |
| Control Center | Makes state, approval and history visible |

The architecture is intentionally closer to a security design than to a software diagram. Most of the subsystems exist to prevent a category of mistake.

## 6. Memory

A personal intelligence system without memory is a search box with a voice. A personal intelligence system with unbounded memory is a liability.

The concept proposes ten categories — preferences, active projects, education and assignments, authorized documents, development environments, previous conversations, task history, scheduling, authorized financial summaries, and routines — each with its own sensitivity and retention default.

Three mechanisms were considered essential:

**Visible writes.** A memory the user did not see being created is a memory they cannot trust or correct.

**Separation of secrets.** Credentials are not memories. A token in a context index is a token in a prompt.

**Real deletion.** Deleting a record must delete its index entries and its derived embeddings, or deletion is a cosmetic act.

The retrieval problem — precision, recall, staleness, and the context budget — is unresolved and is recorded as a research question rather than answered in prose.

## 7. Security

The concept was written with a threat model rather than a security section. Twelve threats are analyzed in [docs/security/threat-model.md](../security/threat-model.md), including device theft, unauthorized remote access, voice impersonation, prompt injection, malicious web content, compromised integrations, accidental destructive operations, credential exposure, excessive permissions, financial abuse, data leakage and unintended background execution.

Four permission levels were fixed:

- **Level 0** — Read-only information retrieval.
- **Level 1** — Reversible local operations and drafting.
- **Level 2** — Externally visible or consequential operations requiring approval.
- **Level 3** — Highly sensitive operations requiring strong authentication and explicit confirmation, or prohibited entirely.

Four prohibitions were fixed with them: no unrestricted bank access, no plaintext password retrieval, no arbitrary privileged shell, and no silent financial transfer.

The concept accepts that these will be inconvenient. A system that can do anything is a system whose failures are unbounded.

## 8. What was deliberately left open

An honest concept document records its gaps.

- **Desktop automation fragility.** Driving real applications is the least reliable part of the plan. It is named in [technical challenges](../research/technical-challenges.md) rather than solved.
- **Latency.** The target for a hold-to-talk round trip is unset because it has not been measured.
- **Cost.** Per-task cost is unestimated because no task has run.
- **Battery.** The 350 mAh figure follows from the 14 mm envelope, not from a power budget.
- **Approval fatigue.** How much friction users tolerate is unknown and is one of the eight research questions.
- **Novelty.** No claim is made. The survey records adjacent work.
- **Licensing.** Undecided at publication.

## 9. Research objectives

The concept reduces to eight questions that can be answered with evidence. They are specified with metrics and falsification thresholds in [research objectives](../research/research-objectives.md).

The most important of them is the fourth: **can retrieved content be made reliably non-executable at the planner boundary?** If the answer is no, the architecture's central security claim fails, and the project should know that early.

## 10. Publication statement

This concept was written before any implementation. It is published so that later work can be compared against the original intent, including the parts that turn out to be naive.

It is not a patent disclosure, does not establish priority, and does not claim scientific novelty.

> Project EXOMIND was initiated as an independent exploration of non-invasive personal intelligence systems. Its founding objective is to reduce the distance between human intention and digital execution through portable voice interaction, persistent personal context, and authorized autonomous task execution.

## Related documents

- [FOUNDING.md](../../FOUNDING.md)
- [project-history.md](project-history.md)
- [VISION.md](../../VISION.md)
- [ARCHITECTURE.md](../../ARCHITECTURE.md)
- [docs/security/threat-model.md](../security/threat-model.md)
- [docs/research/research-objectives.md](../research/research-objectives.md)
