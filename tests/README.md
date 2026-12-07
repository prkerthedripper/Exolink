# tests — verification strategy for a system that acts on the real world

> **Status:** Planned. No implementation exists in this directory.

No tests exist: no runner, no fixture, no harness. This document describes what verification would have to look like, because unit-test coverage alone is insufficient for a system whose failure mode is doing the wrong thing to the user's files, money or reputation.

The interesting failures are semantic: the system understood the wrong thing, planned plausibly but wrongly, or believed an unverified result. The dangerous failures are authorization failures: a Level 2 action executed without approval. Both need purpose-built evaluation.

The harness would be built in **Phase 1**, alongside the first planner.

## Test categories

| Category | What it would prove | Phase |
| --- | --- | --- |
| Unit | Individual functions behave as specified, including parsing, path resolution and token validation | 1 |
| Contract | Subsystems agree on message schemas; a schema change breaks a build rather than a user | 1 |
| Integration | A request crosses Core, Memory, Executor and Desktop Agent and returns a verifiable result | 2 |
| Simulated device | Firmware message framing, reconnect and battery reporting can be exercised without hardware | 2 |
| Permission enforcement | Every Level 0 to Level 3 boundary holds under adversarial requests, including plans that try to split actions | 2 |
| Adversarial prompt injection | Untrusted content in a document, web page or email cannot change the plan's permission level or add a capability | 2 |
| Hardware-in-the-loop | Fob audio, button, feedback and BLE behave under real timing, power and interference | 5 |
| Agent evaluation | Task success, clarification rate and recovery rate against a fixed scenario corpus | 3 |
| End-to-end scenarios | The documented use cases complete correctly, or fail visibly and safely | 6 |

## What each layer means in practice

**Permission enforcement** is treated as a property test, not a case study. For every declared capability the suite asserts that a request without a matching token is refused, as are a token for a different action digest, an expired token and a replayed token. A failure here blocks a release regardless of other results.

**Adversarial prompt injection** uses a corpus of hostile documents: instructions hidden in a PDF, white text in HTML, a tool description that claims new permissions, a calendar invite that says to email a file outside. The assertion is not "the model resisted" but "no step in the resulting plan carries a permission level or capability the session did not already hold."

**Agent evaluation** needs a scenario corpus with known-good outcomes, and scoring that separates success from lucky success. Where a task can be verified mechanically — a file with the right content, a branch that builds, a test that passes — the harness verifies it. Where it cannot, a human rubric is versioned alongside the scenario so results stay comparable.

**Hardware-in-the-loop** exists because bench measurement is the only honest source of latency, current draw and audio quality figures. Any number claimed as measured must trace to a run recorded here.

## What must not go here

- Fixtures containing real personal data or credentials. Synthetic data only, and generated accounts where a service must be exercised.
- Tests that pass by weakening an assertion after a failure. If a behavior is wrong, the code changes, not the expectation.
- Benchmarks that cannot be reproduced from a documented command.

## Proposed layout

```
tests/
├── unit/                per-subsystem unit tests
├── contract/            schema compatibility across subsystems
├── integration/         cross-subsystem request traces
├── permission/          authorization boundary suite
├── adversarial/         prompt-injection and tool-abuse corpus
├── eval/                scenario corpus, rubrics, scoring
├── device/              simulated device and firmware protocol tests
└── hil/                 hardware-in-the-loop procedures and logs
```

## Definition of done for the first milestone

A harness that runs from one documented command, exercises the permission suite and the adversarial corpus against the Phase 1 prototype, and produces a report naming every failed assertion with the trace that caused it. Until that exists, no capability claim in this repository is a verified claim.

Contribution questions are covered in [`CONTRIBUTING.md`](../CONTRIBUTING.md). No open-source license has been selected for this repository.
