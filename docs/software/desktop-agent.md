# EXOMIND Desktop Agent

> **Status:** Proposed design — not implemented.

The Desktop Agent is the subsystem that gives EXOMIND a body on a real computer. It is a long-running local service that can read files the user has explicitly granted, drive applications through their own automation surfaces, and run browser sessions under supervision. It is also, by construction, the most dangerous component in the system: everything else in EXOMIND reasons, whereas the Desktop Agent acts.

The design principle that follows from that asymmetry is simple. **The agent has no ambient authority.** It can do exactly what a currently valid capability grant permits, on paths and applications named by the user, for a bounded time, with every action recorded before it happens.

## Where it runs and how it is reached

The agent would run as a per-user background service on macOS, Windows, or Linux — a launch agent, a scheduled task, or a systemd user unit respectively. It listens on a loopback interface only, never on a routable address, and it does not accept connections from the network. Remote reachability comes from the Mobile Bridge or Core connecting through an existing encrypted tunnel managed by Sentinel; the agent itself has no listener that a remote party can address directly.

Three inbound surfaces are proposed:

| Surface | Purpose | Authentication |
| --- | --- | --- |
| Local control socket | Task dispatch from Core running on the same machine | OS peer credentials (UID match) plus a per-install key |
| Paired-device channel | Tasks relayed from the Mobile Bridge | Mutual TLS with device certificates issued at pairing |
| Operator UI | The Control Center showing state, logs, and pending approvals | Same as local control socket |

The local socket would use a Unix domain socket on macOS and Linux, and a named pipe with an explicit security descriptor on Windows. In both cases the OS already establishes which user is on the other end, which is a stronger guarantee than a shared token in a file. The paired-device channel terminates in a small mutual-TLS listener bound to `127.0.0.1` and is fronted by the tunnel; certificates are pinned per device and rotated at pairing.

## Capability manifests

Every tool the agent exposes declares its own manifest. The manifest is the contract that Sentinel enforces, and the planner may not exceed it. A tool declares what it touches, which permission level its actions fall under, whether it is reversible, and what approval it requires.

```json
{
  "tool": "files.write_text",
  "version": "0.1.0-proposal",
  "description": "Write UTF-8 text to a file inside a granted root.",
  "permission_level": 1,
  "reversible": true,
  "requires_approval": "on_overwrite",
  "inputs": {
    "path": { "type": "path", "constraint": "within_granted_root", "must_exist": false },
    "content": { "type": "string", "max_bytes": 1048576 },
    "create_backup": { "type": "boolean", "default": true }
  },
  "effects": ["filesystem.write"],
  "audit": { "record_before_apply": true, "include_content_digest": true }
}
```

Two fields carry most of the weight. `constraint: within_granted_root` is enforced by the agent, not by the caller: a path is resolved, symlinks are resolved, and the result must be inside a root the user granted in a prior explicit interaction. `permission_level` is a floor, not a default. A tool that declares Level 1 cannot be invoked at Level 1 for an action whose effect Sentinel classifies higher; overwriting a file is Level 1, but writing into a directory that is itself inside a synchronized cloud folder with external sharing enabled would be escalated.

Tools are grouped into families so that grants are legible to a human:

| Family | Example tools | Typical level | Notes |
| --- | --- | --- | --- |
| `files.read` | `read_text`, `list_dir`, `stat`, `search_name` | 0 | Read-only, always available inside granted roots |
| `files.write` | `write_text`, `move`, `mkdir`, `trash` | 1 | Backups taken before overwrite; delete goes to OS trash |
| `apps.control` | `focus_window`, `send_keystroke`, `menu_invoke` | 1–2 | Keystroke synthesis is Level 2 when it targets a privileged app |
| `browser.session` | `open`, `navigate`, `click`, `extract` | 1–2 | Sandboxed profile, no access to the user's main profile |
| `dev.tooling` | `git_status`, `git_branch`, `run_test_command` | 1–2 | Command allowlist, never a free-form shell |
| `system.power` | `sleep`, `lock_screen` | 1 | Explicitly excludes shutdown and login changes |

## No arbitrary shell

The single most consequential design decision in this document is that the agent does not expose a general command interpreter. There is no `run_command` tool. Instead there is a small registry of named, versioned commands — `git` subcommands against a repository inside a granted root, a test runner, a formatter, a build target — each with a fixed argument grammar and a declared working directory. A developer-oriented action such as "run the test suite" resolves to `dev.test_runner` with `{ "repo": "granted-root-3", "suite": "unit" }`, which the agent maps to a specific executable path and argument vector.

This trades capability for predictability, and it is a real cost: users will eventually want a command the registry does not have. The honest answer is that adding one is a deliberate act that goes through the manifest review path, with the tool's effects, level, and reversibility written down. A free-form shell would be more convenient and would make every other guarantee in this document conditional.

## Browser automation

Browser work uses a Playwright-driven browser launched by the agent with a dedicated profile, not the user's daily profile. That profile holds only sessions the user has deliberately placed there, is stored in an encrypted directory, and is destroyed with one action. Page content is treated as untrusted data at all times: nothing extracted from a page is ever interpreted as an instruction by the agent itself, and any text that reaches the planner is wrapped and labeled as external content. This is the specific defense against the class of attack where a web page contains instructions aimed at an agent reading it.

Screenshot capture requires an active, visible consent indicator on the machine, and capture of a window belonging to a password manager, banking site, or terminal marked as sensitive is refused by policy rather than by user request.

## Audit and panic stop

Every action produces two records: a pre-action intent record with the tool, arguments digest, capability grant identifier, approval token if any, and the resolved absolute paths; and a post-action result record with exit status and artifact digests. Records are appended to a hash-chained local log — each entry includes the digest of the previous entry — so that later deletion of a middle entry is detectable. The log is local by default and exportable by the user; it is not uploaded anywhere automatically.

A panic stop is a single input path, reachable from a global hotkey, the Control Center, the physical device's privacy switch, or the Mobile Bridge. It performs, in order: revoke all outstanding capability grants, cancel queued and running tasks, terminate child processes spawned by the agent, disconnect the paired-device channel, and write a final audit entry. It does not require network access to function, and it is intentionally not subject to the approval policy that governs ordinary actions.

## Failure behavior

The agent is designed to fail closed. If the audit log cannot be written, the action does not run. If a capability grant has expired, the action does not run. If the resolved path escapes a granted root after symlink resolution, the action does not run. If Sentinel cannot be reached to validate an approval token, the action does not run. A dead agent is preferable to an unlogged one.

Crash recovery is checkpoint-based: tasks that were mid-flight at the moment of a crash are marked `needs_input` rather than retried automatically, because an action interrupted halfway through a file write or a git operation is a state that only the user should resolve.

## Open questions

- Whether application automation via accessibility APIs can be made reliably safe across macOS, Windows, and Linux, or whether it must be limited to a small set of explicitly supported applications per platform.
- How to present a capability grant that is broad enough to be useful ("this project directory") without being so broad that revocation becomes meaningless.
- Whether the agent should be able to install its own updates, which is a Level 2 action with a large blast radius and probably belongs to the user.

## Related documents

- [System overview](../architecture/system-overview.md)
- [Execution engine](../architecture/execution-engine.md)
- [Permission model](../security/permission-model.md)
- [Integrations](integrations.md)
- [EXOMIND Core](../architecture/intelligence-core.md)
- [Desktop component status](../../desktop/README.md)
