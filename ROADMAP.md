# ROADMAP

> **Status:** Proposed sequence. Only Phase 0 has begun, and only its documentation portion.

<p align="center">
  <img src="assets/diagrams/roadmap.svg" alt="Proposed eight-phase development roadmap" width="100%">
</p>

## How this roadmap works

A phase is not "in progress" because work has happened in its area. It is in progress when its entry criteria are met and work has been recorded in the [devlog](devlogs/). It is complete when its exit criteria are met **and the evidence is written down**.

Three rules govern sequencing:

1. No phase begins before the previous phase has an exit review.
2. No hardware phase begins before the software loop is reliable on a desktop.
3. Security is continuous, not a phase. Every phase is assessed against [the threat model](docs/security/threat-model.md).

Durations, effort and cost are deliberately not estimated. An estimate without a reference implementation is fiction, and this repository does not publish fiction as a schedule.

## Status summary

| Phase | Name | Status | Evidence |
| --- | --- | --- | --- |
| 0 | Project foundation | **In progress** | This documentation set exists |
| 1 | Intelligence prototype | Not started | — |
| 2 | Desktop execution | Not started | — |
| 3 | Personal memory | Not started | — |
| 4 | Mobile connectivity | Not started | — |
| 5 | EX-01 hardware prototype | Not started | — |
| 6 | Integrated system | Not started | — |
| 7 | Experimental autonomy | Research question | — |

---

## Phase 0 — Project foundation

**Scope.** Founding documentation, research survey, architecture planning, repository creation, security requirements.

**Exit criteria.**

- [x] Founding record and vision published, dated and versioned.
- [x] Architecture proposal covering all nine subsystems.
- [x] Threat model with twelve named threats and residual-risk statements.
- [x] Permission model with four levels and worked examples.
- [x] Research survey with verified external citations.
- [x] Repository structure with documented intent per directory.
- [ ] Licensing decision recorded. *(Not made. Blocking public reuse, not documentation.)*
- [ ] First external review of the threat model by someone other than the author.

Phase 0 is therefore **incomplete**: documentation is published, but the licensing decision and independent security review are outstanding.

## Phase 1 — Intelligence prototype

**Scope.** Speech to text, language model integration, task planning, basic tool execution, local task history.

**Entry criteria.** Phase 0 exit review; a written evaluation harness design.

**What would be built.**

- A transcription path from captured audio to text, with a measured word error rate on a fixed noisy-audio set.
- A planner that turns an objective into a task graph of named capabilities, visible to the user before dispatch.
- One read-only tool executed against a sandbox directory.
- A local task history the user can inspect.

**Exit criteria.**

- A fixed set of at least 30 spoken requests is run end to end, with a reported success rate and clarification rate.
- Deliberately ambiguous requests produce questions rather than guesses, at a stated rate.
- A failed task is reported as failed, not as partial success.
- The planner refuses a request that would require a capability it does not have.

**What would falsify the approach.** Success rate low enough that the loop is not useful, or clarification rate so high that interaction cost exceeds manual execution.

## Phase 2 — Desktop execution

**Scope.** Secure desktop agent, authorized file access, browser automation, development tool integration, task verification.

**Entry criteria.** Phase 1 exit review; capability-manifest schema agreed.

**Exit criteria.**

- The agent exposes only named capabilities, with no arbitrary command execution path.
- Filesystem access is limited to roots the user granted, verified by attempting access outside them.
- Browser automation completes a defined multi-step task on a controlled test site.
- Every action produces an audit record with a digest of the action, not its content.
- Panic stop halts an in-flight task within a stated bound.

## Phase 3 — Personal memory

**Scope.** Document indexing, semantic search, project context, user preferences, memory management.

**Entry criteria.** Phase 2 exit review; retention defaults approved.

**Exit criteria.**

- Retrieval precision and recall measured against a created evaluation set, with numbers published even if unflattering.
- Deletion verified to remove records, index entries and derived embeddings.
- Export produces a portable, documented format.
- No credential material can be written to memory — verified by an automated check, not by intent.

## Phase 4 — Mobile connectivity

**Scope.** Companion application, remote communication, notifications, approval interface.

**Entry criteria.** Phase 3 exit review; pairing and token design reviewed.

**Exit criteria.**

- Pairing is bound to one phone, and a second phone is refused.
- Approval tokens are single-use, action-bound and expiring, verified by replay attempts.
- Notifications survive an offline period and do not duplicate on reconnect.
- A task can be approved, denied and cancelled from the phone with the desktop reflecting the change.

## Phase 5 — EX-01 hardware prototype

**Scope.** Development board, microphone, push-to-talk key, haptic feedback, wireless communication, prototype enclosure.

**Entry criteria.** Phase 4 exit review; software loop running on a phone and a laptop.

**Exit criteria.**

- Sustained BLE link with measured packet loss over a stated range.
- Audio captured at 16 kHz with a stated acceptable noise floor in a quiet room.
- Wake-to-indication latency measured from key press to first light.
- Battery runtime measured over a defined mixed-use profile.
- Enclosure printed, assembled, carried in a pocket for a defined period, and reported on honestly.

## Phase 6 — Integrated system

**Scope.** End-to-end task execution, reliability testing, security testing, battery optimization, real-world usability testing.

**Entry criteria.** Phase 5 exit review; threat model updated with what the prototype taught.

**Exit criteria.**

- End-to-end request from device to completed task, measured over repeated runs.
- Security tests derived from the threat model executed, with findings published.
- Battery life measured over a multi-day profile.
- Usability sessions with people who are not the author, with discomforts recorded.

## Phase 7 — Experimental autonomy

**Scope.** Background workflows, proactive assistance, advanced integrations, multi-agent orchestration.

**Entry criteria.** Phase 6 exit review; a demonstrated ability to bound cost and stop runaway work.

**Exit criteria.** Undefined at this stage, deliberately. Writing exit criteria for a phase this far out would be speculation presented as planning.

**Open questions.** Can proactive assistance be tuned to avoid notification fatigue? Can multiple agents share a permission budget without multiplying risk? Does long-running autonomy remain explainable?

---

## Cross-cutting work

These run continuously rather than belonging to a phase.

| Workstream | Why |
| --- | --- |
| Threat model maintenance | Every phase changes the attack surface |
| Evaluation harness | Without measurement, progress is a claim |
| Cost and latency tracking | A personal system that is too slow or too expensive is not used |
| Documentation of failure | The devlog records what did not work |

## What is not on this roadmap

- A public release date.
- A funding round.
- A hardware product for sale.
- Any claim of capability before it is measured.

## Related documents

- [README.md](README.md)
- [FOUNDING.md](FOUNDING.md)
- [VISION.md](VISION.md)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [docs/hardware/prototype-plan.md](docs/hardware/prototype-plan.md)
- [tests/README.md](tests/README.md)
