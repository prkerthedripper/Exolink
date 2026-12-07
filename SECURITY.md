# Security Policy

> **Status:** Proposed design — not implemented. No security testing has been performed.

EXOMIND is a proposed portable personal intelligence system. This repository currently contains founding documentation, architecture proposals, and conceptual design assets. It does not contain source code, firmware, binaries, services, or a deployed system.

That distinction matters for this policy. The statements below describe two different things at once: how to report a problem in this repository today, and the security posture the project intends to hold itself to once implementation begins. The first is operational now. The second is a design commitment, not a verified property.

Security is treated as a foundational requirement of the project rather than a later feature. An assistant that reads personal documents, operates applications, and executes multi-step tasks on a user's behalf concentrates risk in a way that ordinary software does not. The permission model in [docs/security/permission-model.md](docs/security/permission-model.md) and the threat analysis in [docs/security/threat-model.md](docs/security/threat-model.md) exist because that concentration of capability is the central engineering problem, not an afterthought.

## Supported versions

| Version | Supported | Notes |
| --- | --- | --- |
| 0.1.x | Yes | Founding documentation only. Corrections and clarifications are accepted. |
| < 0.1.0 | No | Pre-release working material; not published. |

Documentation releases are versioned separately from any future software release. A documentation version number does not indicate that a corresponding implementation exists.

## Scope

**In scope for reporting:**

- Factual errors in the security documentation that would mislead a reader about the system's protections.
- Gaps or contradictions in the proposed permission model that would allow an action to be classified lower than it should be, or that leave an action unclassified.
- Design flaws in the proposed architecture that create a security weakness if implemented as written — for example, an authority path that bypasses Sentinel enforcement, an approval mechanism that can be replayed, or a stated guarantee that the described design cannot actually provide.
- Leaked credentials, personal information, or private identifiers committed to this repository.
- Malicious content in the repository itself: prompt-injection text embedded in documentation or assets that targets AI systems reading the repository, suspicious links, or tampered assets.

**Out of scope:**

- Vulnerabilities in third-party software named as candidate technologies. Report those to the relevant upstream project.
- Requests to test the system's behavior. There is no system to test.
- Disagreement with the project's ambition or with the inclusion of a named commercial provider.
- Hypothetical attacks against hardware that has not been built, where the report describes a generic class of attack already covered in the threat model and proposes no specific change.

If a report concerns a design proposal, the most useful form is a concrete counterexample: a sequence of steps that the proposed design permits and that the documentation claims it prevents.

## Reporting a vulnerability

Do not open a public issue for a security problem, and do not include exploit detail in a pull request.

Use GitHub's private vulnerability reporting for this repository: open the **Security** tab and select **Report a vulnerability**. This creates a private advisory visible only to the repository maintainer. The repository does not publish a security email address, and no personal contact information is included here by design.

A useful report includes:

1. A short description of the issue and the affected document, section, or asset path.
2. Why it matters — the harm that follows if it is left unaddressed.
3. Reproduction steps or a concrete scenario, including the specific permission level and subsystem involved where relevant.
4. Any suggested mitigation.
5. Whether you intend to disclose publicly, and on what timeline.

The founder and original project developer is the sole current maintainer and reviews reports directly. Because this is an unfunded independent research project, no response-time guarantee is offered. The intent is to acknowledge a complete report within a reasonable period and to state plainly whether it is accepted, disputed, or out of scope. Acknowledgment is not a promise of a fix timeline.

## Coordinated disclosure

The project follows coordinated disclosure:

- Report privately first.
- Allow a reasonable period for assessment and correction before public discussion.
- Do not access, modify, or exfiltrate data that is not yours; none should be present in this repository.
- Do not run automated scanning against infrastructure you do not own. There is no project-operated service to scan.
- Do not use a finding to pressure the project for payment. No bounty program exists, and none is implied. Credit in the advisory and changelog is offered where the reporter wants it.

Good-faith security research conducted under these terms is welcome, and the project does not intend to pursue action against researchers who follow them. This paragraph describes the project's intent; it is not a legal safe-harbor agreement, and nothing here overrides applicable law.

## What the documentation promises, and what it does not

The design documents make claims that are deliberately bounded:

- **No unrestricted access to bank accounts.** Financial data is read through authorized aggregation with read-only scopes. Transfers and purchases are prohibited without step-up authorization, and are treated as Level 3 in the permission model.
- **No plaintext password storage or retrieval.** Credentials belong in an operating-system keychain or a dedicated secrets service. They are never written to the memory system and never passed through a language model's context.
- **No arbitrary privileged shell commands.** The Desktop Agent exposes a capability manifest of specific, declared tools. A general-purpose shell is not part of the proposal.
- **No silent financial transfers.** Any action that moves money requires explicit, in-the-moment confirmation.
- **No always-on recording.** Capture is initiated by a physical button press and is indicated by a visible status light. The proposed hardware includes a privacy switch that electrically disables the microphone.

These are design positions, not implemented controls. Every one of them would need to be demonstrated by tests before it could be described as a property of a working system. The verification strategy that would be required is outlined in [tests/README.md](tests/README.md).

## Reporting a documentation or privacy problem

Non-security corrections belong in a normal issue or pull request. If a document contains personal information that should not be public, report it through private vulnerability reporting so it can be removed without drawing further attention to it.

## Related documents

- [docs/security/threat-model.md](docs/security/threat-model.md) — the proposed threat model.
- [docs/security/permission-model.md](docs/security/permission-model.md) — the four permission levels and enforcement.
- [docs/security/privacy-principles.md](docs/security/privacy-principles.md) — privacy commitments.
- [ARCHITECTURE.md](ARCHITECTURE.md) — subsystem responsibilities, including Sentinel.
- [CONTRIBUTING.md](CONTRIBUTING.md) — contribution process.
