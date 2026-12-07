# VISION

> **Status:** Aspirational. This document describes intent, not achieved capability.

## The sentence

EXOMIND exists to shorten the distance between a person's intention and its execution in the digital world.

Today that distance is measured in interface labour: windows, paths, menus, logins, copy-paste, and the mental reload cost of returning to a task after every context switch. The intention takes a second. The execution takes an hour. Almost none of that hour is thinking.

The long-term objective is a **persistent personal intelligence layer**: one system that holds a person's context, understands what they meant, acts inside the environment they actually use, asks before doing anything consequential, verifies what it did, and remembers only what it was permitted to remember.

## What that looks like when it works

- A person speaks for four seconds and gets a finished, reviewable result later — not a transcript, not a link, not a suggestion.
- Work continues after the person walks away, and reports back when it finishes or needs a decision.
- The system knows which project is active, which document matters, which folder is off limits, and which of those facts changed last week.
- Nothing irreversible happens without a specific, scoped, expiring approval.
- Any action can be explained after the fact: what ran, on what, why it was allowed, and who approved it.
- The intelligence is replaceable. A better model next year is a routing change, not a migration of the user's life.

## Principles

**1. Non-invasive by construction.**
No implant, no neural interface, no surgery, no wearable that reads the body. EXOMIND extends a person's digital reach from the outside. This is a founding constraint, not a technical limitation to be engineered away later.

**2. Action over conversation.**
A response that ends in text has not finished the job if the job was to change something. The system is judged by completed work, not by the quality of its prose.

**3. Authorization before execution.**
The most important ordering decision in the architecture. Consequence is disclosed before it happens, in specific terms: what, to what, with what effect, reversible or not, expiring when.

**4. Least privilege as the default posture.**
A capability declares its permission level; Sentinel enforces it; the planner cannot lower it. Nothing is allowed because it would be convenient.

**5. Visible memory, deletable memory.**
No silent memorization. Deletion reaches derived embeddings, not just the record. Credentials are never memory.

**6. Model agnosticism.**
No single provider sits on the critical path of a person's life. Local-only operation is a reduced-capability mode, not a broken mode.

**7. Honest failure.**
A system that hides failure is worse than one that does less. Silent partial success is the failure mode this project is most determined to avoid.

**8. The record matters.**
Decisions are logged with the digest of what happened. The project's own history is preserved rather than rewritten.

## What EXOMIND must never become

- An always-listening device that records without a visible, physical indication.
- A system with standing authority to move money.
- A password vault with a conversational front end.
- A remote shell with natural-language sugar.
- A black box that acts and cannot explain itself.
- A product that depends on one vendor's model for basic function.
- A collection of claims that outrun the evidence behind them.

Each of these is a design decision recorded elsewhere in this repository, not a slogan. See [SECURITY.md](SECURITY.md) and [docs/security/privacy-principles.md](docs/security/privacy-principles.md).

## Horizons

**Near horizon — the loop exists.**
A spoken request becomes a plan, the plan runs one real tool against the user's own files, the result is verified, and the user can see exactly what happened. Success is measured, not demonstrated once.

**Middle horizon — the loop is useful.**
Desktop execution, personal memory, and mobile approvals are connected. A person can leave the desk and come back to completed work. The permission model is exercised by real operations rather than examples.

**Long horizon — the loop is ambient.**
Background workflows run for hours. Proactive assistance surfaces what matters without becoming noise. The device is boring, reliable, and always available. Multiple agents coordinate without multiplying risk.

**Explicitly out of scope at every horizon:** implants, neural interfaces, unrestricted financial authority, and any capability whose failure mode cannot be bounded.

## How the vision would be judged

Not by followers, stars, or announcements. By whether these statements become true, with evidence:

1. A fixed test set of spoken requests produces completed tasks at a measured success rate.
2. Authorization decisions are enforced by code, and deliberately malformed requests are refused in testing.
3. A user can state, from reading the Control Center alone, what the system did in the last hour.
4. Deletion removes a fact and everything derived from it, verified by inspection.
5. The system works with a different model provider in a routing change.
6. The device survives a day of intermittent use, measured rather than estimated.
7. A failed task is visibly failed.

## Relationship to the founding record

This document describes where the project is going. [FOUNDING.md](FOUNDING.md) records where it started, including the parts that turned out to be wrong. When the vision changes, the change is written here and the founding record is left intact.

## Related documents

- [README.md](README.md)
- [FOUNDING.md](FOUNDING.md)
- [ROADMAP.md](ROADMAP.md)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [docs/research/research-objectives.md](docs/research/research-objectives.md)
