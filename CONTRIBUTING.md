# CONTRIBUTING

## Where the project is

EXOMIND is at documentation stage. There is no source code, no firmware, no test suite and no build system, because none of those things should exist before the design has been read by someone other than its author.

That means the most useful contribution right now is not a pull request. It is a well-argued objection.

## What is most valuable right now

**1. Adversarial review of the security design.**
Read [SECURITY.md](SECURITY.md) and [docs/security/threat-model.md](docs/security/threat-model.md). If you can describe a realistic attack that the proposed mitigations do not cover, or a mitigation that would not survive contact with a real implementation, that is worth more than any amount of code.

**2. Corrections to the research survey.**
[docs/research/related-technologies.md](docs/research/related-technologies.md) cites external work. If a citation is wrong, misattributed, outdated, or if significant prior art is missing, open an issue with the correct source.

**3. Challenges to the architecture.**
The design assumes certain things are separable — planning from execution, memory from credentials, approval from action. If one of those separations does not hold in practice, the architecture is wrong and should be told so early. Start from [ARCHITECTURE.md](ARCHITECTURE.md).

**4. Prior art you know about.**
If something here has been done before, better, the project should know. It has not claimed novelty, and it would rather be corrected than flattered.

## What is not wanted yet

- Large code contributions. There is no architecture-stable surface to contribute against, and accepting code now would create an implicit design by accident.
- Renaming, reorganizing or restyling the repository. The structure is intentional.
- Marketing copy, badges, or claims about the project's importance.
- Generated documentation that restates what is already written in more words.

Small documentation fixes — typos, broken links, a wrong dimension, a contradiction between two documents — are welcome as direct pull requests.

## How to raise something

Open an issue. A useful issue states:

1. **What you read** — file and section.
2. **What you think is wrong** — a specific claim, not a general discomfort.
3. **Why** — a scenario, a source, or a mechanism.
4. **What would fix it** — optional, but it speeds things up.

Issues that propose a feature without a failure analysis will be answered, but they will not become part of the design until the failure analysis exists. That is the house rule: **every capability arrives with its failure mode.**

## Style for documentation changes

- American English.
- Prose over bullet fragments, except in tables and lists where fragments are clearer.
- Every document that describes unbuilt behaviour says so, near the top, in a status line.
- Numbers are design targets or datasheet values unless they are cited measurements. Mark which.
- No emoji. No exclamation marks. No marketing superlatives.
- Keep the plain-language register: a capable reader outside the field should be able to follow the argument.

## Licensing and contribution terms

**No license has been selected for this repository.** See the licensing note in [README.md](README.md).

Until a licensing decision is made:

- Do not assume permission to reuse, redistribute or build on this material.
- Do not submit substantial original content expecting it to be merged under an open license, because there is no license to merge it under.
- If you want to build something derived from this work, ask first.

This is a provisional position, not a permanent one. When the founder settles the licensing strategy, this section will be replaced and the change recorded in [CHANGELOG.md](CHANGELOG.md).

No Contributor License Agreement exists, and none is being requested.

## Security issues

Do not open a public issue for a security problem. Follow [SECURITY.md](SECURITY.md), which uses GitHub's private vulnerability reporting.

At documentation stage there is no running service to attack. The relevant class of report is a flaw in the *proposed* design: a threat the model misses, a permission level that can be circumvented on paper, or an assumption that would not survive implementation.

## Conduct

Argue about the design, not the person. Technical disagreement is the point of the project; contempt is not. Contributions that are dismissive, harassing, or aimed at the founder personally will be closed without discussion.

## Related documents

- [README.md](README.md)
- [SECURITY.md](SECURITY.md)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [ROADMAP.md](ROADMAP.md)
- [CHANGELOG.md](CHANGELOG.md)
