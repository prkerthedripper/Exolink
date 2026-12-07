# Everyday Assistance — Planning, Background Work, and Speaking First

> **Status:** Proposed design — not implemented.

This document covers the three everyday behaviors that would make EXOMIND feel like a presence rather than a command interpreter: planning a week, running work in the background after the user has walked away, and — with explicit permission — speaking first. The third is the most dangerous, and most of this document is about containing it.

## Planning the week

A user asks, on a Sunday evening:

> "Look at my week and tell me where the trouble is."

The system would retrieve authorized calendar events, task lists, and deadlines; identify collisions (two events overlapping, a deadline the day after a late event, a day with no gap for lunch); and propose a schedule. The proposal is that the output is a *diff against the current calendar*, not a rewritten calendar. Each change is a separate line: move this, shorten that, add a focus block here. The user accepts or rejects each one.

The reason for a diff rather than a new plan is that a calendar is a record of commitments the user made to other people. An assistant that reorganizes it wholesale has, in effect, cancelled meetings on the user's behalf. Individual changes with individual approval keep the blast radius of a misread request small.

| Step | Subsystem | Action | Permission level |
| --- | --- | --- | --- |
| 1 | Core | Retrieve calendar, tasks, deadlines | 0 |
| 2 | Core | Detect conflicts and gaps | 1 |
| 3 | Executor | Draft proposed changes with rationale per item | 1 |
| 4 | Mobile Bridge | Present changes for individual approval | 2 |
| 5 | Connect | Write only accepted changes to the calendar | 2 |

The conflict *detection* is Level 0 because reading a calendar is not doing anything to it. Writing is Level 2 because other people see the result: a moved meeting sends a notification to attendees, and that is externally visible and socially consequential.

## Background execution

The most useful thing a portable interface can do is start something and then get out of the way.

A user says, while leaving for a meeting:

> "Read these twelve papers and build me a comparison table of their methods and sample sizes. Take your time."

The proposal is that the system responds with a scope statement before starting: what it will do, roughly how many model calls it expects, an estimated cost ceiling, and a maximum run time. The user approves that envelope once, and the task then runs under the Executor without needing the device present.

Three properties make this safe enough to propose:

**The envelope is binding.** When the task reaches its spending ceiling or its run-time limit, it stops and asks. It does not "almost finish" and keep going. A background task that can silently exceed its budget is a background task that can quietly spend a hundred dollars while its owner is in a meeting.

**Progress is checkpointed.** Each completed step writes its intermediate artifact. If the process is interrupted — laptop sleep, network change, cancellation — the task resumes from the last checkpoint rather than restarting, and the user can see which steps are done.

**Cancellation is immediate and available from the phone.** The Executor checks a cancellation flag between steps, not merely between tasks, and releases its sandbox on cancellation. The point of a kill switch is that it works during the step that is currently running, not after it.

Notification on completion is the default. Notification during execution is opt-in, because a task that sends four progress messages while the user is in a meeting has made their day worse regardless of the result.

## Proactive assistance, with permission

Proactivity is where an assistant either becomes trusted or becomes muted. The design position here is that silence is the default and every interruption must justify itself.

Proposed signal classes, each opt-in separately:

| Signal class | Example | Why it might be worth an interruption |
| --- | --- | --- |
| Deadline proximity | A deliverable is due within 72 hours and no work exists in the authorized project folder | The window to act is closing |
| Build failure | A monitored repository's main branch fails after a push | The failure is fresh and cheap to fix now |
| Calendar conflict | Two accepted events overlap tomorrow | Someone needs to be told today |
| Task completion | A background task finished or needs input | The user asked for the result |
| Connected-service expiry | An OAuth token will expire and a task depends on it | Quiet failure later versus a small fix now |

Not proposed as signal classes: news, social activity, market movements, or anything whose relevance cannot be checked against the user's own stated commitments. Those are engagement features, and this system does not need engagement.

Four gates stand between a signal and a notification:

1. **Policy check** — is this class enabled, and has the user opted in for this specific rule?
2. **Relevance filter** — does the signal clear a confidence floor, and has an equivalent notification already fired recently?
3. **Quiet hours and rate limit** — a per-day interruption budget, a focus-mode check, and a configurable silence window.
4. **Content minimization** — the notification states the fact, not the sensitive detail: "a deadline is close," not the document's contents, because phone lock screens are public.

Every interruption would be logged with the reason it fired, and that log would be visible to the user, so a rule that misfires can be identified and turned off rather than merely resented.

## What could go wrong

| Failure | How it would appear | Proposed mitigation |
| --- | --- | --- |
| Notification fatigue | Eleven alerts in an afternoon; the user disables everything | Per-class opt-in, daily interruption budget, deduplication window, and a visible log of why each fired |
| False alarm | A "deadline" is a draft note the user wrote to themselves | Confidence floor plus a requirement that the signal trace to an authorized, dated source |
| Runaway task | A research task recursively spawns follow-up tasks | Task graphs are acyclic and bounded; sub-tasks inherit the parent's budget rather than receiving a new one |
| Cost overrun | Twelve papers become two hundred pages of retrieved text | Envelope approval with a hard ceiling, and a stop-and-ask at eighty percent of budget |
| Wrong context | The week planner assumes the wrong time zone after travel | Show the time zone and data freshness in the proposal; ask rather than guess when the device's location and the calendar disagree |
| Shared-device disclosure | A spoken notification reveals a medical appointment | Notification content is classified before delivery; sensitive classes are delivered as "an item needs your attention" |
| Task abandonment | A background task is forgotten and its output is stale by the time it is read | Each result carries the timestamp and the assumptions it was built on |
| Proactivity as nagging | The system repeats the same reminder daily | Each rule has a cooldown and a "stop reminding me" action that disables the rule rather than the class |

## What would have to exist

- **Executor** — durable task state, checkpoints, cancellation between steps, per-task budgets, and artifact storage.
- **Sentinel** — envelope approval bound to a task digest, per-rule opt-in records, quiet-hours policy, and an interruption log.
- **Mobile Bridge** — reliable delivery, lock-screen minimization, and an approval surface that works with one thumb.
- **Connect** — calendar and task integrations with the scopes needed to read and, separately, to write.
- **Memory** — a record of accepted and rejected proposals, since the rejections are what a planning system learns from.
- **Core** — a planner that can express cost and duration estimates honestly enough for an envelope to mean something.

The honest sequencing is that background execution comes before proactivity, and proactivity comes last of everything in the roadmap — after the system has a track record the user can inspect, not before.

## Related documents

- [Execution engine](../architecture/execution-engine.md)
- [Permission model](../security/permission-model.md)
- [Mobile bridge](../software/mobile-bridge.md)
- [Threat model](../security/threat-model.md)
- [Roadmap](../../ROADMAP.md)
- [Workflow diagrams](../../assets/diagrams/use-case-everyday.svg)
