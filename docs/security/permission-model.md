# Permission Model

> **Status:** Proposed design — not implemented. No security testing has been performed.

The permission model is the contract between what EXOMIND can do and what the user has agreed to. It is the single most important design surface in the project, because the system's usefulness and its danger come from the same property: it can take real actions on the user's behalf.

The model has four levels, a classification rule, an enforcement point, and an approval mechanism. It is designed to be understandable by a person holding a small device in a pocket, which rules out anything requiring a policy language in the user's head.

## The four levels

**Level 0 — Read-only information retrieval.**
The system reads and reports. Nothing in the user's environment changes, no external service is modified, and no message is sent. Reading is still access: a Level 0 action is limited to sources the user has authorized, and even reading can leak through an outbound channel, which is why egress is controlled separately.

**Level 1 — Reversible local operations and drafting.**
The system makes changes that can be undone, locally, without external visibility. Drafts, notes, indexes, scratch files, a branch in a local repository, a preview of a document. Undo must actually be possible — a "reversible" action with no recovery path is misclassified.

**Level 2 — Externally visible or consequential operations requiring approval.**
The system is about to do something the world can see, or something expensive or awkward to reverse: send an email, post a comment, open a pull request, modify a document in place, delete files beyond the trash window, spend money in a metered service, submit a form, install software. Approval is required at the moment of action, not at the moment of planning.

**Level 3 — Highly sensitive operations requiring strong authentication and explicit confirmation, or prohibited entirely.**
Money movement, credential changes, granting new integrations access to sensitive scopes, deleting memory categories wholesale, disabling the audit log, changing permission grants, exporting the full memory store, or anything the user has marked as restricted. Step-up authentication is required, and some of these are simply not supported at all.

## Classification

Classification is done by the capability, not by the model.

Each tool exposed to the planner ships a manifest that declares its identity, its parameters, its permission level, and the scopes it needs:

```jsonc
// Proposed capability manifest — illustrative, not an existing file format.
{
  "capability": "files.write_text",
  "level": 2,
  "scopes": ["fs:write:/Users/example/Projects/drafts"],
  "reversible": true,
  "approval": { "mode": "preview_and_confirm", "shows": ["diff"] },
  "rate_limit": { "per_minute": 20 }
}
```

Three rules follow from this, and they are the core of the model:

1. **The capability declares its level.** Levels are properties of the tool, reviewed when the tool is added. A tool cannot accept a lower level at call time.
2. **Sentinel enforces the level.** The planner proposes; Sentinel decides. Enforcement happens in a separate process from the model, on the boundary of the action, and fails closed if it cannot determine the level.
3. **The planner cannot lower a level.** There is no instruction, prompt, or parameter that reduces a capability's level. A plan step that claims a lower level than its capability is rejected as a policy violation, and the rejection is audited.

Classification is static per capability and dynamic per invocation where context matters. The same `files.write_text` is Level 1 inside a scratch directory and Level 2 when overwriting a file that is not under a snapshot. Sentinel computes the effective level from the capability's base level raised by context — never lowered.

Reversibility is checked rather than trusted. If a tool declares `reversible: true` but no snapshot, trash, or undo path exists for the target, Sentinel raises the effective level.

## Denied by default

Nothing is permitted because it was not explicitly forbidden. A capability without a grant is denied. A grant without a scope is denied. An ambiguous level is treated as one level higher than declared. An unparseable action is denied. The failure mode of the permission system must be "the assistant did not do the thing", never "the assistant did something unexpected".

## Grants

A grant is the user's decision that a capability may be used within a scope:

| Grant field | Meaning |
| --- | --- |
| `capability` | The exact tool name. Wildcards are not supported. |
| `scope` | The narrowest useful restriction — a directory root, a calendar, a repository, an account. |
| `max_level` | The highest level this grant may authorize. |
| `expires_at` | Mandatory. Grants are time-boxed; the default is 30 days for local scopes and session-length for anything broader. |
| `created_by` | The authentication event that created it, for audit. |

Effective authority is the intersection of the user's grant and the capability's declared scope. A tool that declares access to an entire home directory does not gain it because the user granted one project folder.

## Approval tokens

Approval is a signed object, not a conversational yes.

When the planner reaches a step whose effective level is 2, Sentinel constructs an approval request:

- The exact action, rendered in plain language ("Overwrite 3 files in ~/Projects/engine/src, discarding current contents").
- A preview: diff, file list, outbound message body, form fields, or destination URL.
- The action digest: a hash over capability, parameters, target scope, and the specific task step.
- A nonce, an expiry (60 seconds by default for Level 2), and the requesting device session.

The user approves in the Control Center or on the phone. Approval mints a single-use token bound to that digest. Sentinel verifies digest, nonce, expiry, and session before executing, and consumes the token. A token that does not match the digest is refused; a token presented twice is refused and audited; an expired token is refused and the step returns to `awaiting_approval`.

This design exists to stop three specific failures: approving one action and having a different one execute; approving once and having the approval reused for a loop of similar actions; and approving a plan in the abstract rather than the action in fact.

"What the user saw" and "what executes" must be the same object. Any parameter that changes after approval invalidates the token.

## Step-up authentication for Level 3

Level 3 requires presence plus proof. The proposal is a phishing-resistant authenticator — a platform passkey or a hardware security key using WebAuthn — bound to the user's account, with user verification (biometric or device PIN) performed at the moment of approval. The approval UI displays the action digest prefix so the user can confirm the authenticator is signing the action they are looking at.

The device button is not an authenticator. Voice is not an authenticator. A phone notification tap is not sufficient on its own for Level 3, because notification content can be spoofed and taps can be reflexive.

Some operations are prohibited outright regardless of authentication: unrestricted bank account access, plaintext password storage or retrieval, arbitrary privileged shell command execution, silent financial transfers, and always-on recording without a visible indicator.

## The approval experience

Approvals fail when they are frequent, vague, or interruptive; users learn to dismiss them. The design therefore:

- **Batches where safe.** Ten file writes in one draft become one approval with a single preview, not ten prompts.
- **Never approves in the background.** A Level 2 action cannot be auto-approved by policy except through a grant the user created explicitly, in advance, with a scope and an expiry.
- **Shows the action, not the plan.** Language describes the consequence: "Send this message to 14 recipients", not "Execute step 7 of 12".
- **Makes denial cheap.** Denying returns a task to `needs_input` with the reason, rather than discarding work.
- **Speaks on the device.** A short haptic pattern and status color signal that approval is pending, so the user is not required to watch a screen.

## The kill switch

A physical or on-screen action revokes every active device session, terminates all Executor workers, invalidates outstanding approval tokens, and marks the device key untrusted. It does not delete data and does not require a network round trip to take local effect: the Desktop Agent stops executing immediately, and remote revocation propagates.

## Example actions

| Action | Subsystem | Level | Why |
| --- | --- | --- | --- |
| Search indexed documents for a phrase | Memory | 0 | Reads local, authorized content. |
| Summarize an authorized email thread | Mobile Bridge / Connect | 0 | Read-only external scope. |
| Retrieve a file's contents for a draft | Desktop Agent | 0 | No mutation. |
| Create a draft document in a scratch folder | Desktop Agent | 1 | Reversible, invisible externally. |
| Stage changes on a new local git branch | Desktop Agent | 1 | Reversible; no push. |
| Add an entry to the task history log | Memory | 1 | System-internal, append-only. |
| Overwrite an existing project file | Desktop Agent | 2 | Consequential; snapshot or approval required. |
| Send an email or chat message | Connect | 2 | Externally visible. |
| Open a pull request on a public repository | Connect | 2 | Externally visible. |
| Submit a web form or make a purchase | Connect | 2 | Consequential; preview of exact fields required. |
| Delete a directory beyond the trash window | Desktop Agent | 2 | Destructive and hard to reverse. |
| Install a package or application | Desktop Agent | 2 | Changes the host environment. |
| Run a scheduled background task while disconnected | Executor | 2 | Acts without present supervision. |
| Grant a new integration read access to email | Connect | 3 | Expands the authority surface. |
| Move money between accounts | Connect | 3 | Financial; step-up required. |
| Change a password or rotate a credential | Sentinel | 3 | Account security; step-up required. |
| Delete a memory category and its embeddings | Memory | 3 | Irreversible loss of personal context. |
| Disable the audit log | Sentinel | 3 | Prohibited. |
| Execute an arbitrary privileged shell command | Desktop Agent | 3 | Prohibited. |
| Retrieve a stored plaintext password | Sentinel | 3 | Prohibited. |

## Audit

Every decision is recorded: capability, digest, effective level, grant that authorized it, approval token identity, outcome, duration, and the task that requested it. The log is append-only and exportable. It records denials with the same fidelity as approvals, because the interesting events in a permission system are usually the ones that did not happen.

## What this model does not solve

It does not stop a user from granting broad authority, and it cannot make an over-powerful tool safe. It does not prevent prompt injection from producing a permitted-but-wrong action; it bounds the damage. It does not defend against an attacker who holds both the phone and the unlocked Control Center. And it depends on approvals being read, which is a human-factors problem no schema solves.

## Related documents

- [../../SECURITY.md](../../SECURITY.md) — reporting and scope.
- [threat-model.md](threat-model.md) — threats this model mitigates.
- [privacy-principles.md](privacy-principles.md) — data handling commitments.
- [../architecture/system-overview.md](../architecture/system-overview.md) — where Sentinel sits.
- [../software/desktop-agent.md](../software/desktop-agent.md) — capability manifests in practice.
- [../../assets/diagrams/permission-model.svg](../../assets/diagrams/permission-model.svg) — diagram of this model.
