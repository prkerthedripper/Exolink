# desktop — Desktop Agent and Control Center

> **Status:** Planned. No implementation exists in this directory.

This directory covers the two pieces of EXOMIND that live on a personal computer: the **Desktop Agent**, a local service that acts on the machine, and the **Control Center**, the interface where the user watches tasks, reviews results and grants or denies approvals. They are separate programs with different risk profiles: the Agent is privileged and headless, the Control Center is unprivileged and visual.

Nothing is implemented: no installer, no service definition, no interface code. The dashboard framework candidate is React, recorded as a candidate in [`docs/architecture/system-overview.md`](../docs/architecture/system-overview.md), not a decision.

## What belongs here

**Desktop Agent**

- An out-of-process local service with a narrow, declared capability set rather than ambient authority.
- File access confined to roots the user explicitly grants, resolved and re-checked after symlink expansion.
- Application interaction through platform accessibility APIs where reliable, and Playwright browser automation against a dedicated profile, not the user's daily session.
- Signed local IPC so only the Core service, and only for a live authorized task, can ask for an action.
- A complete local audit log: what was requested, what was done, which paths were touched.
- A panic stop that halts all in-flight work and drops the capability set until the user re-grants it.

**Control Center**

- Active and completed task views, with the plan, the steps taken, and the artifacts produced.
- A pending-approval queue that shows the exact action and its consequences, not a summary the model wrote about it.
- A visible state for the kill switch, and a clear indicator whenever the microphone is live.

## What must not go here

- The reasoning model. Core plans; the Agent executes what was authorized.
- Credentials for third-party services. Those live in the OS keychain or Sentinel's secret store.
- Silent installation of anything, including updates, without the user's knowledge.

## Proposed layout

```
desktop/
├── agent/               privileged local service
│   ├── capabilities/    one module per declared capability
│   ├── fsguard/         root allowlists, path resolution, change detection
│   ├── ipc/             authenticated local channel
│   └── audit/           append-only local log
└── control-center/      desktop interface (React candidate)
```

## Interfaces

The Agent consumes authorized task steps from Core and returns structured results, artifacts and verification evidence. It exposes a capability manifest to the registry so Core can plan against real capabilities rather than assumed ones. The Control Center consumes a local status channel and Sentinel's approval queue; it issues approvals as scoped tokens, never as a blanket "allow this tool" switch. Proposed capability manifest and approval token shapes belong in [`docs/software/desktop-agent.md`](../docs/software/desktop-agent.md).

## Permission levels

The Agent is where Levels 1 through 3 become physical reality, which makes it the highest-risk component in the system.

- **Level 0:** read-only file and document retrieval inside granted roots.
- **Level 1:** drafting, creating new files in a designated workspace, reversible edits with a recorded diff.
- **Level 2:** anything externally visible — sending a message, opening a pull request, publishing — requires an approval token for that action.
- **Level 3:** credential operations, deletion outside a workspace, financial actions and elevation are prohibited in the initial design, or require step-up authentication where a future revision permits them at all.

## Roadmap phase

Work begins in **Phase 2 — Desktop execution**, after the planning loop has been proven. The Control Center's first usable version lands with it, because approving actions requires somewhere to approve them.

## Definition of done for the first milestone

An Agent and Control Center pair that:

1. Reads and summarizes files only inside a granted root, and refuses a path outside it even when a task asks for it.
2. Performs a reversible edit, records a diff, and can undo it byte for byte.
3. Blocks a Level 2 action until an approval token is presented, and rejects a token whose action digest does not match.
4. Produces an audit entry for every action and for every refusal, readable by the user without special tooling.
5. Stops every in-flight task within one second of the kill switch, verified by a recorded test.

Contribution questions are covered in [`CONTRIBUTING.md`](../CONTRIBUTING.md). No open-source license has been selected for this repository.
