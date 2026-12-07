# Education — Research Assistance for a Student Away from the Desk

> **Status:** Proposed design — not implemented.

This document walks through one proposed use of EXOMIND and states plainly what would have to exist before it could work. Nothing described here has been built. Every capability below depends on components that are still design sketches in this repository.

## The scenario

A student is on a bus at 4:40 in the afternoon. They remember, without having written it down anywhere, that a research assignment is due in three days. They are not carrying a laptop. Opening a laptop on a bus is possible but awkward; what they actually need is to know whether the work is already half done, and to move it forward by one step before they get home.

They hold the EXOMIND Pocket Interface, press the single button, and say:

> "I have that water-treatment assignment due Friday. Find what I already have, check what the assignment actually asks for, and put a draft together so I can fix it tonight."

That sentence contains four different requests with four different risk profiles: locate, read, compare against requirements, and produce new text. A system that treats all four as one action cannot apply a sensible permission policy to any of them. The proposal is that the Core decomposes the sentence into a task graph and assigns each node its own permission level.

## What the system would do

| Step | Subsystem | Action | Permission level | Data touched |
| --- | --- | --- | --- | --- |
| 1 | Pocket Interface | Capture audio after button press, indicate recording with the LED ring | — | Audio, held in a small ring buffer |
| 2 | Mobile Bridge / Core | Transcribe, classify intent, resolve "that water-treatment assignment" against memory | 0 | Transcript, memory index |
| 3 | Memory | Retrieve candidate documents, prior drafts, course syllabus, assignment brief | 0 | Authorized document text |
| 4 | Core | Build a task graph: locate → extract requirements → compare coverage → draft → cite → verify | — | Task graph |
| 5 | Executor | Extract the requirement list from the assignment brief, with page references | 1 | Brief text |
| 6 | Executor | Draft an outline and prose from the student's own notes, marking every claim with its source file | 1 | Notes, draft |
| 7 | Core | Verify: every citation resolves to a file the student actually has; flag unsupported claims | 1 | Draft, sources |
| 8 | Control Center | Present the draft, the requirement checklist, and the list of gaps for review | 1 | Draft |
| 9 | Memory | Record the task outcome and the student's stated deadline, if the student accepts the memory write | — | Task record |

Step 8 is where the proposal deliberately stops. The draft is presented for review, not submitted. Submission to a learning management system would be a Level 2 action — externally visible, attributable to the student, and difficult to reverse — and the design intends it to require an explicit approval on the phone with the exact artifact shown.

## Academic integrity constraints

An assistant that writes a student's essay is a cheating tool with extra steps. The design position taken here is that the useful and honest product is a research and drafting assistant whose output is visibly derived from the student's own material, with provenance attached to every claim.

Three constraints follow:

**Provenance is not optional.** Every paragraph in a draft would carry a reference to the source file and passage it came from, or be explicitly marked as unsourced synthesis. A draft where the model has invented a plausible-sounding citation is worse than no draft, because it survives a casual read. The verification step exists to catch fabricated references before the student sees them, and the interface is proposed to show unsourced sentences in a distinct style rather than hiding them.

**The system does not know the rules of the course.** Academic integrity policies vary by institution, by department, and by assignment. EXOMIND cannot determine whether AI assistance is permitted for a given piece of work. The proposal is that the assignment brief is treated as the authority: if the brief contains a permitted-use statement, the Core can quote it back to the student alongside the draft. If it does not, the system says so rather than assuming.

**Drafting is separated from deciding.** The student decides what to keep, what to rewrite, and how to disclose assistance. The system's contribution is retrieval, structure, and a first pass — the parts that consume time without consuming judgment.

## What could go wrong

| Failure | How it would appear | Proposed mitigation |
| --- | --- | --- |
| Wrong assignment | The phrase "water-treatment assignment" matches a different course from last semester | Retrieval returns ranked candidates with dates and course names; the system asks which one if the margin between the top two is small |
| Stale requirements | The brief in memory is an older revision than the one on the course site | Store retrieval timestamps and flag documents older than the term; offer to re-fetch from the authorized source |
| Fabricated citation | The draft cites a paper that does not exist | Verification resolves every reference against the student's own files or an authorized index; unresolved references are removed, not silently kept |
| Over-confident draft | Fluent prose that asserts more than the notes support | Claims are tagged by evidence strength; the gap list is presented before the draft |
| Scope creep | "Put a draft together" is read as "write the whole paper and submit it" | The task graph caps the draft at an outline plus sections; submission is a separate Level 2 action |
| Privacy leak | Education records are among the most sensitive data a person holds | Document access is limited to user-granted roots; transcripts of the session stay in the local trust domain unless the user opts into cloud inference for that request |
| Shared device | A roommate picks up the phone and reads the draft | Approval prompts and Control Center require device unlock; notifications on the lock screen are summarized, not quoted |

## What would have to exist

- **Pocket Interface** — working audio capture with a recording indicator the user can trust.
- **Mobile Bridge** — pairing, an approval surface, and a notification path that does not leak content on a lock screen.
- **Core** — intent resolution against a personal memory index, task decomposition, and a verification step that can actually check a citation.
- **Memory** — authorized document indexing with timestamps, provenance, and per-document access grants.
- **Desktop Agent** — read access to the folders the student has granted, including whatever sync client holds their course materials.
- **Executor** — a sandboxed drafting worker with a hard token and time budget per task.
- **Sentinel** — permission classification per task node, an approval token for any submission action, and an audit record the student can read afterwards.

None of these exist. The most credible near-term milestone is not the bus scenario; it is a desktop-only prototype where the student is at the keyboard, the retrieval index is small and local, and the approval step is a dialog box rather than a phone notification.

## Related documents

- [System overview](../architecture/system-overview.md)
- [Intelligence core](../architecture/intelligence-core.md)
- [Memory system](../software/memory-system.md)
- [Permission model](../security/permission-model.md)
- [Privacy principles](../security/privacy-principles.md)
- [EX-01 concept](../hardware/ex-01-concept.md)
- [Workflow diagram](../../assets/diagrams/use-case-education.svg)
