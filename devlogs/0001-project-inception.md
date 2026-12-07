# Engineering log 0001 — Project inception

**Dates covered:** December 6 – 7, 2026
**Author:** Parker Widner
**Status at close of entry:** Concept and research. No software, firmware or hardware exists.

## Context

EXOMIND began as a single question about distance. The gap between deciding to do something on a computer and actually doing it is small in seconds and large in friction: find the laptop, open the right application, remember where the file lives, reconstruct the steps. Voice assistants close the first inch of that gap and stop — they answer questions. They do not finish work.

The project starts from the position that the interesting problem is not conversation. It is authorized execution: an intention spoken anywhere, understood with real personal context, planned into steps, executed against the user's actual digital environment, verified, and reported back.

The codename JARVIS is a reference point for the shape of the interaction, not a claim about capability. The device is a fob with a button, not a suit of armor.

## Decisions taken

1. **Non-invasive, explicitly.** No implant, no neural interface, no claim of reading intention from physiology. The input is speech and the output is a distributed software system. This is stated in the founding documents specifically so the project cannot drift into implying otherwise.
2. **The fob is a peripheral.** It captures audio and provides feedback. It runs no model. It keeps the battery plausible, the security model small, and the device replaceable without losing the user's context.
3. **The phone is the trust anchor.** Pairing keys and approvals live on the phone, not on the fob. Losing the fob loses a microphone; it does not lose an identity.
4. **Permissions are a first-class type, not a prompt.** Four levels were fixed — read-only, reversible local, externally visible, highly sensitive — and the rule that a capability declares its level, Sentinel enforces it, and the planner cannot lower it. This came out of thinking about what a bad plan looks like, not what a good one does.
5. **Provider-neutral reasoning.** The architecture assumes more than one model provider and a routing layer between the planner and any single API. Naming a candidate provider is not the same as depending on it.
6. **Documentation before code.** Nothing was written except documentation and original vector illustration. The repository is public at version 0.1.0 as a concept record, not as a product.

## Deferred

- **Any code.** Deliberate. A planner written before the permission model would have to be rewritten after it.
- **A license.** Not chosen yet. Public disclosure affects patent options, and that decision is the founder's, not a default to MIT.
- **A cost model.** A credible per-task estimate needs measured runs, and there are none.
- **Android parity.** The first mobile work assumes one platform. Cross-platform is a later decision with real tradeoffs in BLE reliability and background execution.
- **A hardware bill of materials with prices.** Part families are named as candidates; nothing was quoted, ordered or measured.

## Open questions

1. What is the minimum useful memory? A system that remembers nothing is a voice shell; a system that remembers everything is a liability. The boundary is not yet known.
2. How should a spoken request be presented for confirmation before irreversible work, without turning the fob into a phone screen?
3. Is the phone the right trust anchor, or does that just relocate the problem to a device that is unlocked most of the day?
4. How does the system recover when a desktop automation silently does half of a step?
5. Can permission levels survive contact with real integrations, where vendors bundle read and write scopes?
6. What does honest proactive assistance look like at a notification volume a person will tolerate?

## Next

Phase 0 closes with this entry: founding documents, architecture, threat model and roadmap. Phase 1 begins with a transcription-to-plan loop running on a development machine, a fixed scenario corpus, and the permission suite from `tests/README.md` written before the capabilities it guards. The first devlog entry that reports a measurement will report the instrument and the setup with it.

No part of this entry describes work that was performed. It records what was decided and what remains unknown.
