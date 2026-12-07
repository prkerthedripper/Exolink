# Software Development — Supervised Changes to an Existing Project

> **Status:** Proposed design — not implemented.

This document describes a proposed development workflow in which a developer asks EXOMIND to make a change to an existing project while away from the workstation, and the system prepares a reviewable change rather than a fait accompli. No part of this workflow exists. The design decisions below are arguments about how such a system should behave, not descriptions of behavior that has been observed.

## The scenario

A developer is at dinner. They remember that the pause menu in their game project has a bug: pausing during a scene transition leaves the input map in a state where the menu cannot be dismissed. They know roughly where the code is. They do not want to open a laptop, and they do not want an agent pushing commits to their repository while they are not looking.

They press the button and say:

> "The pause menu gets stuck if you pause during a scene transition. Find it, fix it on a new branch, run the tests, and tell me what you changed."

The request has an implicit boundary that matters more than the explicit one: *on a new branch* and *tell me what you changed*. The developer is asking for a proposal, not a deployment.

## What the system would do

| Step | Subsystem | Action | Permission level | Notes |
| --- | --- | --- | --- | --- |
| 1 | Pocket Interface | Capture the request | — | Audio |
| 2 | Core | Resolve "the game project" against registered development environments | 0 | Memory: project registry |
| 3 | Desktop Agent | Report repository path, branch, working-tree cleanliness, available toolchain | 0 | Read-only inspection |
| 4 | Core | Plan: locate transition and pause code, read input-map handling, propose a minimal patch, run tests | — | Task graph |
| 5 | Sentinel | Classify the plan: local branch + test run is Level 1; any push, force-push, or dependency change is Level 2 | — | Policy decision |
| 6 | Executor | Create a worktree or branch, apply the patch in the sandbox | 1 | Source files |
| 7 | Executor | Run the project's configured test command and capture output | 1 | Build artifacts, logs |
| 8 | Core | Verify: does the patch address the described symptom, and do the tests pass for the original reason rather than because they were skipped | 1 | Diff, test output |
| 9 | Mobile Bridge / Control Center | Deliver a diff summary, the failing or passing test list, and a one-paragraph explanation | 1 | Result |
| 10 | Sentinel | Record the change in the audit log with the exact patch digest | — | Audit record |

A push does not appear in this table because the proposal is that it does not happen without a separate approval. The system's job ends at a reviewable branch and an explanation.

## Branch isolation and the shape of the change

Three mechanisms are proposed to keep an autonomous change reviewable:

**A branch, never the working tree.** The patch is applied on a new branch created from the current HEAD, or in a separate worktree. If the working tree is dirty, the system reports that and stops rather than stashing someone's uncommitted work. A stash that the user does not know about is a data-loss incident waiting for a distracted evening.

**A patch, not a rewrite.** The diff is expected to be small and local. A change that touches forty files to fix an input-map bug is a signal that the system has misread the problem, and the proposal is that the Executor's budget includes a file-touch ceiling that triggers a stop-and-ask rather than continuing.

**Tests run in the sandbox, on the patch's branch.** Test execution is where an agent can quietly do damage: install scripts, network fetches, database migrations against a real database. The proposal is that test runs happen inside the Executor's sandbox with the project's declared dependencies, network access denied by default, and the exact command recorded. If the project's tests require credentials or a live service, the correct outcome is "tests could not run here," reported as a limitation, not a pass.

## Verification is the hard part

An agent that says "tests pass" is making a claim that is easy to check and easy to fake accidentally. The verification step is proposed to require three separate pieces of evidence:

1. **The command that ran**, verbatim, and its exit status.
2. **The test count**, before and after, so that deleting a failing test shows up as a change in the numbers.
3. **The traceback or diff of the failure**, when the result is a failure, so the user reads the actual error rather than a summary of it.

If any of those three is missing, the result is reported as unverified. This is deliberately unglamorous. The failure mode it prevents — an agent that "fixes" a build by weakening an assertion — is common enough in practice that any design which does not actively resist it will eventually produce it.

## What could go wrong

| Failure | How it would appear | Proposed mitigation |
| --- | --- | --- |
| Wrong diagnosis | The patch changes pause-menu rendering, but the bug is in the transition state machine | Require the system to state its hypothesis and the code path that supports it before patching; a hypothesis that names no file is a guess |
| Broken build | The patch compiles locally but breaks an unrelated target | Run the project's full configured test command, not a subset the agent chose; report any target that could not run |
| Tests weakened | A failing assertion is loosened to make the suite green | Diff review flags changes to test files as a separate category requiring explicit user acknowledgment |
| Secret in logs | The build prints an environment variable into the captured output | Redact known secret patterns before the log leaves the sandbox; rotate on any suspected exposure |
| Dependency drift | The agent updates a library to make a test pass | Dependency changes are outside Level 1; the plan stops and requests approval |
| Scope creep | "Run the tests" becomes "refactor the input system" | File-touch ceiling and a stated patch budget checked between steps |
| Silent push | A tool with repository credentials acts outside the sandbox | Credentials are held by Sentinel and never exposed to the Executor; push is a distinct, approved action |
| Recursive damage | A retry loop keeps re-applying a bad patch | Retries are bounded and each attempt is a separate, visible attempt rather than a hidden loop |

## What would have to exist

- **Desktop Agent** — read access to the repository, the ability to create branches and worktrees, and a capability manifest that explicitly excludes push credentials.
- **Executor** — sandboxed process execution with dependency resolution, network denial by default, output redaction, and per-task time and token budgets.
- **Sentinel** — action classification that distinguishes a local branch from a push, and an approval token for anything that leaves the machine.
- **Core** — a planner that can express a hypothesis and a verification criterion, not just a list of commands.
- **Memory** — a project registry the user has granted, including each project's test command and branch conventions.
- **Control Center** — a diff view that is readable on a phone, because the user is at dinner and the whole point is that they can judge the change in ninety seconds.

The minimum honest prototype is smaller: a local CLI that takes a request, produces a branch and a diff, runs the test command, and prints evidence. That prototype would be worth building first because it tests the verification design — the only part that is genuinely difficult — without any hardware.

## Related documents

- [Desktop agent](../software/desktop-agent.md)
- [Execution engine](../architecture/execution-engine.md)
- [Intelligence core](../architecture/intelligence-core.md)
- [Permission model](../security/permission-model.md)
- [Data flow](../architecture/data-flow.md)
- [Workflow diagram](../../assets/diagrams/use-case-software-development.svg)
