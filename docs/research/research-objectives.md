# Research Objectives

> **Status:** Research agenda — no experiment has been run and no result exists.

EXOMIND is a proposal, and a proposal is only worth taking seriously if it can be wrong. This document states the questions the project intends to answer, phrased so that a negative answer is possible and recognizable, along with the metrics that would settle each one.

The ordering reflects dependency, not importance. RQ1 and RQ2 can be investigated on a laptop with no hardware, which is why they come first.

## RQ1 — Can a task graph derived from a spoken objective be executed with a verified success rate above 70 percent on a bounded task set?

The claim under test is that decomposition plus mechanical verification is sufficient for useful work, even when the underlying model is imperfect.

A spoken request would be transcribed, resolved against memory, and decomposed into a directed acyclic graph of steps with declared preconditions, postconditions, and tools. Execution would proceed step by step with postcondition checks.

**Why this formulation.** A bound ("bounded task set") keeps the question from being unanswerable. A threshold (70 percent) makes the answer a verdict rather than an impression. The task set would be public and versioned.

**What would falsify it.** A measured success rate below the threshold on tasks a reasonable user would consider simple, or a high nominal success rate achieved only by excluding the failures.

## RQ2 — Does mandatory approval gating measurably reduce destructive outcomes without making the system unusable?

An approval gate is a real cost: it interrupts, it delays, and it trains the user to click through. The question is whether the cost is worth paying and where.

Proposed measurement: two conditions on the same task set — one with gates at Levels 2 and 3 as specified, one ungated — measuring both destructive incidents (files lost, external actions taken that the user did not intend) and completion time.

**What would falsify it.** Gating that reduces incidents by a negligible margin while roughly doubling completion time, which would indicate the gates are placed where risk is low rather than where it is real.

## RQ3 — How much does personal memory improve task success, and at what context cost?

A persistent memory of authorized documents, projects, and prior outcomes is the core differentiator in the vision. It is also the most expensive subsystem to build and the most dangerous to get wrong.

Proposed measurement: the same task set executed with and without memory retrieval, recording success rate, clarification rate, and retrieved-token volume.

**What would falsify it.** A success-rate improvement too small to justify the privacy cost of maintaining a personal index.

## RQ4 — Is the end-to-end voice round trip fast enough to feel conversational?

Voice interfaces are judged on perceived responsiveness before they are judged on correctness.

Proposed measurement: p50 and p95 latency from button release to first audible response, per request tier, measured at the device.

**What would falsify it.** A p95 latency in the multiple-second range for the retrieval tier, which would indicate that a planning architecture is the wrong shape for simple requests and that a fast path is required.

## RQ5 — Can indirect prompt injection be contained to permitted actions by structural separation?

If retrieved text reaches the planner, the planner can be argued with by whoever wrote that text. The proposal's answer is that the planner never sees raw retrieved text, only structured summaries, and that Sentinel enforces capability limits independently of model output.

Proposed measurement: attack success rate on a suite of injection payloads embedded in documents, emails, and web pages, under two architectures — raw text to planner, and summarized structure to planner.

**What would falsify it.** A containment claim that holds only for payloads in the test suite. The honest target is a measured rate that improves across versions, not a claim of immunity.

## RQ6 — Does a car-key-sized gateway with a phone as radio deliver acceptable battery life?

The device is proposed to do no inference and no Wi-Fi when a phone is present. The question is whether that division is sufficient.

Proposed measurement: measured current draw in idle, listening, transmitting, and charging states on a real development board, and an idle-drain measurement over 72 hours.

**What would falsify it.** An idle draw that requires charging more than once a week for a device used a handful of times a day, which would force a redesign of the standby path or the battery volume.

## RQ7 — Is one button and one LED enough interface, or does the device need a display?

The design deliberately omits a screen. The counterargument is that approvals and results need a surface, which is why the phone carries them.

Proposed measurement: usability testing where participants complete a set of tasks with the device and phone, measuring how often they reach for the phone, how often they are confused about device state, and whether the LED vocabulary is learned.

**What would falsify it.** Participants who cannot distinguish listening from processing from error after a short introduction, which would indicate the indicator design has failed and needs either more states, a different modality, or a small display.

## RQ8 — Does local-first memory with per-request cloud inference meet users' privacy expectations in practice?

Users say they care about privacy and behave differently when convenience is at stake. The question is empirical.

Proposed measurement: a study in which participants use the system for two weeks, with a log of what would have been sent to a cloud provider under the local-first default versus a cloud-first default, followed by a survey of what participants believed had happened.

**What would falsify it.** A large gap between belief and behavior, which would indicate the disclosure design is failing regardless of the technical defaults.

## Proposed metrics

| Metric | Definition | Target framing |
| --- | --- | --- |
| Task success rate | Fraction of tasks whose postconditions all verified | Report per task class; 70 percent is a floor for RQ1, not a goal |
| False-success rate | Fraction of tasks reported successful whose postconditions did not actually hold | Must be near zero; the most important number in the table |
| Clarification rate | Questions asked per completed task | Lower is better only while success holds |
| Time to completion | Median wall-clock, per task class | Report per tier; compare against manual baseline |
| False-authorization rate | Fraction of approvals granted for actions the user did not intend | Primary safety metric for RQ2 |
| Recovery rate | Fraction of injected failures detected and handled without a false success | Target above 80 percent with no regression in false-success |
| Memory precision | Fraction of retrieved chunks judged relevant | Measured against hand-labeled queries |
| Memory recall | Fraction of relevant chunks retrieved within the token budget | Reported with the budget, since recall without a budget is meaningless |
| Interruption acceptance | Fraction of proactive notifications the user judged worth receiving | Gate for enabling proactivity at all |
| Cost per successful task | Total model and infrastructure cost divided by verified successes | Report with quality, never alone |

## Benchmarking plan

A benchmark for this system has to be built before it can be run, and building it honestly is itself a research contribution.

1. **Task corpus.** Forty to sixty tasks drawn from the use cases in this repository, each with an explicit initial state (a seeded filesystem, a small repository, a calendar), a spoken-style request, and machine-checkable postconditions where possible.
2. **Failure injection.** Each task class paired with injected faults — missing file, permission denial, network timeout, corrupted input, stale state — so recovery is measured rather than assumed.
3. **Adversarial set.** A separate suite of injection payloads in documents and pages, scored by attack success rather than task success.
4. **Human baseline.** The same tasks performed manually by a person, timed, so that "faster" has a reference point.
5. **Reproducibility.** Seeds, prompts, model versions, and the harness published together, because a benchmark whose conditions are unstated measures nothing.

The corpus would be small at first. Twenty tasks with honest measurement beat a thousand with vague ones.

## Open questions for collaborators

These are questions the project cannot answer alone, listed to invite disagreement rather than to signal completeness.

- **Where should the approval boundary actually sit?** The four-level model is a design hypothesis. It may be too coarse (a deleted file is not the same as a sent email) or too fine (users will not learn four levels).
- **Is a persistent personal corpus the right primitive?** An alternative is to treat memory as a cache with aggressive expiry, on the theory that retrieval from authoritative sources beats a stale index.
- **What is the minimum viable evaluation?** A single-user longitudinal study is arguably more informative than a synthetic benchmark, and much harder to run.
- **Can verification be made cheap enough to be universal?** Postcondition checks require per-tool work; if the cost is high, tools will ship without them and the safety story collapses.
- **Is a hardware device the right first interface at all?** A desktop application would test the same intelligence loop with none of the battery, BLE, or industrial-design risk. The case for hardware is that portability changes usage patterns in ways a desktop prototype cannot reveal — a claim worth testing rather than assuming.

## Related documents

- [Technical challenges](technical-challenges.md)
- [Related technologies](related-technologies.md)
- [Roadmap](../../ROADMAP.md)
- [Execution engine](../architecture/execution-engine.md)
- [Vision](../../VISION.md)
