# Changelog

All notable changes to this repository are documented in this file.

This changelog follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html) for its **documentation** releases. Version numbers describe the state of the design record, not the maturity of software. A 0.x version means the design is still open to structural change; a 1.0 version would mean the architecture is stable enough to build against.

Because this repository currently contains no software, version numbers must not be read as product readiness. Every release up to and including 0.1.0 contains documentation and original vector illustration only.

## [Unreleased]

No changes have been made since the 0.1.0 release.

## [0.1.0] - 2026-12-07

The founding documentation release. Published as **EXOMIND v0.1.0 — Founding Concept**, tag `v0.1.0-concept`. This is the first public record of the project's vision and proposed architecture. It is not a hardware or software product release, and nothing described in it has been built.

### Added

- **Founding record.** `FOUNDING.md` and `docs/founding/concept-v1.0.md` preserve the original vision, the founder-stated concept initiation date of December 6, 2026, the motivation, the initial technical proposal, known limitations and the initial roadmap. `docs/founding/project-history.md` records how the repository came to exist.
- **Vision and direction.** `VISION.md` states the long-term objective and the boundaries the project will not cross. `ROADMAP.md` sets out Phase 0 through Phase 7 with entry and exit criteria that are not marked complete.
- **Architecture.** `ARCHITECTURE.md` and `docs/architecture/` describe nine subsystems — Pocket Interface, Mobile Bridge, Core, Memory, Desktop Agent, Connect, Executor, Sentinel and Control Center — including the intelligence core, the execution engine and one end-to-end data-flow trace.
- **Hardware concept.** `docs/hardware/` documents the EX-01 Pocket Interface: intent, candidate components, design tensions and a staged prototype plan. Nothing has been designed, ordered or assembled.
- **Software design.** `docs/software/` covers the Desktop Agent, the Mobile Bridge, the personal memory system and the integration layer as proposals with stated open problems.
- **Security and privacy.** `SECURITY.md` and `docs/security/` include a threat model covering twelve named threats, the four-level permission model, and the privacy principles the design is intended to satisfy. No security testing has been performed, because there is nothing to test.
- **Research.** `docs/research/` surveys related technology with sources, states the technical challenges, and defines research objectives and evaluation metrics. The survey explicitly does not claim novelty.
- **Use cases.** `docs/use-cases/` documents six proposed scenarios — education, software development, personal finance, everyday assistance, background execution and proactive assistance — each labeled as future functionality with its failure modes.
- **Visual identity.** Original vector marks, a repository banner, a social preview image and technical diagrams in `assets/`. All are labeled as concept illustration or proposed design. No photographic or generated imagery is used to represent a device that does not exist.
- **Repository scaffolding.** Component directories for hardware, firmware, core, desktop, mobile, integrations and tests, each documenting its planned purpose and its current empty state. `devlogs/0001-project-inception.md` records the inception session.
- **Citation metadata.** `CITATION.cff` identifies Parker Widner as founder and author of this documentation release, at version 0.1.0, with no DOI.

### Security

- Published the proposed threat model, permission levels 0 through 3, the approval-token concept and the emergency kill switch as design positions, with residual risk stated for each threat.
- Stated hard prohibitions: no unrestricted bank account access, no plaintext password storage or retrieval, no arbitrary privileged shell execution, no silent financial transfers, and no always-on recording without a visible indicator.
- Confirmed that the repository contains no credentials, tokens, personal data or telemetry, and added an ignore ruleset intended to keep it that way.

### Notes

- No open-source license has been selected. Absence of a license means the default rules apply; the licensing decision is pending and is documented in `CONTRIBUTING.md` and `FOUNDING.md`.
- No dependency, build step or test suite exists in this repository, so there is no build to reproduce.
- Every capability described is proposed. Where a document uses the present tense about the system's behavior, it describes intended design, not observed behavior.
