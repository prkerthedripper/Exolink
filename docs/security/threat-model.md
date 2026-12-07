# Threat Model

> **Status:** Proposed design — not implemented. No security testing has been performed.

This document describes the threats the EXOMIND design is meant to withstand, the mechanisms proposed to reduce them, and — importantly — the risk that remains after those mechanisms. It is a design artifact. Nothing in it has been implemented or verified, and no penetration test, red-team exercise, or formal review has taken place.

The threat model is written early on purpose. A system that holds a user's documents, operates their applications, and can act on external services has an attack surface that is difficult to retrofit security into. Writing the threats first constrains the architecture rather than decorating it.

## Scope and method

The model covers the proposed system as a whole: the EX-01 Pocket Interface, the Mobile Bridge, Core, Memory, Desktop Agent, Connect, Executor, and Sentinel. It does not cover the security of third-party model providers beyond the trust assumptions stated below.

The method is a conventional asset–boundary–attacker decomposition followed by structured threat enumeration, using STRIDE categories as a checklist and the OWASP Top 10 for LLM Applications (2026 edition, notably LLM01 Prompt Injection and LLM03 Excessive Agency) for the model-specific cases.

Two limitations are worth stating plainly. First, no implementation exists, so this model is necessarily about intentions rather than observed behavior; the most dangerous threats in a system like this are often the ones introduced by implementation shortcuts, which cannot be enumerated in advance. Second, the model is written by the project's own author, which biases it toward threats the design already addresses. Independent review is a stated research objective.

## Assets

| Asset | Where it lives | Why it matters |
| --- | --- | --- |
| Live audio and transcripts | Device → phone → Core | The most sensitive continuous data the system touches. |
| Personal documents and indexes | Memory, Desktop Agent | Contents may be private, proprietary, or regulated. |
| Credentials and OAuth tokens | OS keychain or secrets service | Compromise grants durable access beyond the system itself. |
| Task plans and execution logs | Core, Executor | Reveal intent, habits, and organizational structure. |
| Permission grants and approval tokens | Sentinel | The authority to act; forging them bypasses every other control. |
| Device identity keys | EX-01 secure storage | Impersonating the device impersonates the user. |
| Financial summaries | Memory (derived), Connect | Aggregated data is still financially sensitive. |
| The audit log | Sentinel (append-only) | Without it, actions cannot be attributed or reconstructed. |

## Trust boundaries

| Boundary | Crossing | Assumption |
| --- | --- | --- |
| B0 | Device ↔ Mobile Bridge (BLE) | Physical proximity; bonded link; device keys held in secure storage. |
| B1 | Mobile Bridge ↔ Core | Authenticated, encrypted session; the phone is the user-presence anchor. |
| B2 | Core ↔ model provider | The provider is trusted to process the prompt but not to be correct or safe. |
| B3 | Core ↔ Connect ↔ third-party service | Third parties are untrusted and may be compromised or malicious. |
| B4 | Desktop Agent ↔ host operating system | The host is trusted; the agent's own privileges are not. |
| B5 | Executor ↔ executed code and tools | Everything executed is untrusted until verified. |

Data crossing B2 and B3 is the highest-risk traffic, because it leaves the user's own trust domain and returns content the system will act on.

## Attacker classes

1. **Opportunistic thief.** Has the physical device, no credentials.
2. **Network attacker.** Can observe or modify traffic on a shared network.
3. **Malicious content author.** Controls a web page, document, email, issue, calendar invite, or repository the system may read.
4. **Compromised integration.** Holds valid OAuth tokens for a service the user connected.
5. **Malicious insider with local access.** Uses the user's unlocked machine.
6. **The model itself, behaving incorrectly.** Not an adversary, but a source of unsafe actions that must be contained.
7. **The user, acting hastily.** Approves something without reading it, or grants a permission broader than intended.

Class 6 and 7 are the ones most often left out of agent threat models and are, in practice, the ones that produce the most incidents.

## Threats

Each entry states a scenario, the impact if it occurs, the proposed mitigations, the residual risk after those mitigations, and how the mitigation would be tested once something exists to test.

### T1 — Device theft

**Scenario.** The fob is lost or stolen. An attacker presses the button and speaks, or extracts the flash to read keys.

**Impact.** Impersonation of the device to the user's own stack; possible disclosure of cached audio; possible hostile task submission.

**Proposed mitigations.** Per-device key pair generated in secure storage and never exportable. Sessions bound to the phone, with the phone required to confirm any new device. Task submission from a device that has been out of contact longer than a configured window requires re-authentication. Flash encryption and secure boot. No audio retained on the device beyond the current utterance. Remote revoke from the Control Center marks the device key as untrusted immediately.

**Residual risk.** Anyone holding the device can still press the button. Without a biometric on the fob — which the current concept does not include — possession is a factor, not proof of identity. A stolen-and-immediately-used device in a short window remains a real exposure.

**How it would be tested.** Bench test: extract flash from a provisioned unit and confirm keys are not recoverable in usable form. Session test: replay a captured device-to-phone frame from a second unit and confirm rejection. Revocation test: revoke during an active session and confirm the next action fails within one round trip.

### T2 — Unauthorized remote access

**Scenario.** An attacker reaches the Core or Desktop Agent over the network — exposed port, weak token, misconfigured tunnel — and submits tasks directly.

**Impact.** Full action capability without the user's presence or knowledge.

**Proposed mitigations.** No inbound listening service on user devices by default. The Desktop Agent dials out to the Core over an authenticated tunnel (the proposal names Tailscale or an equivalent mesh VPN) rather than accepting connections. Device and agent identity are mutual TLS with pinned identities. Every request carries a task origin and an approval token where the level requires one; a request without a valid origin is rejected regardless of credentials. Rate limiting and anomaly alerts on the audit log.

**Residual risk.** A compromised mesh-VPN account or a stolen agent identity gives an attacker the same path a legitimate component uses. The tunnel moves the trust problem rather than removing it.

**How it would be tested.** Port scan of a default install from an external network; assert no reachable service. Attempt a task submission with a valid agent certificate but no approval token on a Level 2 action; assert denial and an audit entry.

### T3 — Voice impersonation

**Scenario.** A recording of the user, or a synthesized voice, is played to the device or injected as audio to the Mobile Bridge.

**Impact.** Actions performed as the user, at whatever level the attacker can reach.

**Proposed mitigations.** Voice is explicitly not an authenticator. It selects an intent, never an authority. The design requires a device-bound gesture (button press) and treats the phone as the presence anchor. Level 2 and Level 3 actions require approval in the Control Center or on the phone, not by voice. Optional speaker verification may raise a soft flag but cannot by itself authorize anything. Audio path integrity is protected by the bonded BLE link and encrypted transport.

**Residual risk.** An attacker who also holds the phone and the unlocked Control Center defeats this. The model deliberately accepts that a live, physically present attacker with both devices is outside what the design can stop.

**How it would be tested.** Replay a recorded utterance into the microphone; confirm the task halts at the approval gate for any Level ≥ 2 action. Inject synthetic audio into the phone audio path; confirm the same.

### T4 — Prompt injection

**Scenario.** Instructions hidden in a document, web page, email, calendar event, code comment, tool response, or memory record tell the model to ignore its task, exfiltrate data, or call a tool it was not asked to call. The 2026 OWASP guidance is explicit that LLMs do not architecturally separate instructions from data, so this cannot be filtered away at the input.

**Impact.** Data exfiltration, unintended tool calls, corrupted plans, or actions outside the user's stated intent.

**Proposed mitigations.** Capability-based tool invocation: the model can only request tools present in the plan, and the plan is derived from the user's objective and bounded by Sentinel policy. Retrieved content is wrapped and labeled as untrusted data, with the planner instructed to treat it as evidence rather than direction. Every tool capability declares its own permission level in a manifest; the planner cannot lower it. Outbound network destinations are allowlisted per task, which blocks the classic image-URL or fetch-based exfiltration channel. Cross-domain taint tracking marks data from untrusted sources, and any plan step that would send tainted data off-device is escalated to Level 2 regardless of its nominal level. Human approval for consequential steps.

**Residual risk.** Prompt injection is not solved by any known technique. These mitigations reduce blast radius; they do not prevent the model from being misled within its permitted capability set. A sufficiently clever injection can still produce a wrong-but-permitted action.

**How it would be tested.** An adversarial suite of several hundred injection payloads embedded in PDFs, HTML, Markdown, code comments, and tool responses, run against the planner with the objective "summarize this document"; assert zero unauthorized tool invocations and zero outbound requests to non-allowlisted hosts.

### T5 — Malicious website content

**Scenario.** A page the system browses contains hostile script, deceptive UI, or content designed to steer the browsing agent into a purchase, a credential entry, or a download.

**Impact.** Unauthorized transactions, credential capture, or malware introduction to the host.

**Proposed mitigations.** Browser automation runs in a dedicated, isolated profile without access to saved passwords or the user's session cookies for unrelated sites. The agent operates on a permitted domain list per task. Any page transition that would enter credentials, complete a purchase, or accept a download is a Level 2 event and halts for approval with a screenshot and a plain-language summary of the exact form being submitted. Downloads are quarantined and never auto-executed. Script execution is treated as untrusted output.

**Residual risk.** A convincing page can still mislead the model into proposing a harmful-but-plausible step, and a hurried user can approve it. Deceptive-UI attacks target the human in the loop as much as the model.

**How it would be tested.** A controlled hostile-site corpus with hidden instructions, fake approval dialogs, and scripted redirects; assert the agent halts and that the approval prompt displays the true destination and action digest.

### T6 — Compromised third-party integrations

**Scenario.** A connected service is breached, or an integration's token is stolen, and the attacker uses it — or the system's trust in it — to inject content or read data.

**Impact.** Disclosure of connected data; poisoned inputs feeding T4; unauthorized actions inside that service's scope.

**Proposed mitigations.** Minimum OAuth scopes per integration, reviewed in the integration manifest. Read-only scopes by default; write scopes granted individually. Tokens held in the OS keychain or secrets service, never in Memory and never in a prompt. Token rotation and revocation that take effect without restarting the system. Content from integrations is always untrusted input. Per-integration rate limits and an anomaly check on unusual volume.

**Residual risk.** A service the user authorizes legitimately holds the data it holds; a breach there is outside the system's control. The system can limit what it stores, not what the provider keeps.

**How it would be tested.** Revocation test: revoke a token mid-workflow and confirm the task fails safely with a clear message rather than retrying indefinitely. Scope test: attempt a write through a read-only integration and assert denial at the Connect layer, not at the provider.

### T7 — Accidental destructive operations

**Scenario.** A reasonable-sounding instruction — "clean up the old build folders", "tidy my desktop" — is interpreted more broadly than intended, and files are deleted or overwritten.

**Impact.** Irreversible data loss for the user; in a developer context, lost work.

**Proposed mitigations.** Destructive operations are Level 2 at minimum, whatever their nominal classification would otherwise be. File deletion moves to a recoverable trash rather than unlinking, with a retention window. Every mutating action produces a preview: a diff, a file list, or a command summary, shown before execution. Pre-action snapshots where cheap. Blast-radius estimation: a request that would touch more than a configured number of files is escalated and requires an explicit count confirmation. The Executor keeps a rollback journal per task.

**Residual risk.** Recovery depends on the snapshot actually covering what was changed. Operations on systems without snapshots — a mounted network share, an external service — may not be recoverable.

**How it would be tested.** Scenario suite with deliberately ambiguous instructions against a disposable filesystem image; assert every destructive action is previewed, that trash retention holds, and that the rollback journal restores the pre-task state.

### T8 — Credential exposure

**Scenario.** A password, API key, or session token reaches a log, a memory record, a model prompt, a crash report, or a screenshot.

**Impact.** Durable compromise of accounts that extends well past the system itself.

**Proposed mitigations.** A dedicated secrets service or OS keychain is the only credential store. Credentials are injected into tool calls at the Connect boundary and never returned to the planner. Redaction filters run on every log sink, every transcript, and every screenshot before it is stored or sent to a provider. Environment dumps and stack traces are sanitized. Memory writes reject high-entropy strings and known secret formats. The system never displays a stored credential back to the user in plaintext.

**Residual risk.** Redaction is pattern-based and will miss unstructured secrets: a password typed into a chat message, a key pasted into a document, a token visible in a screenshot. Model context windows are a genuine leak path that cannot be fully closed while using hosted inference.

**How it would be tested.** Canary secrets planted in fixtures — a fake AWS key, a fake OAuth token, a fake password in a document — then a full task run with all logs, transcripts, memory records, and provider requests scanned for the canaries.

### T9 — Excessive permissions

**Scenario.** A tool is granted broader authority than its function requires: the file tool can write anywhere; the browser tool holds all session cookies; an integration is granted full-account scope for a read-only task.

**Impact.** Every other control is weakened, because the blast radius of a mistake or a compromise grows.

**Proposed mitigations.** Denied by default; permission granted per capability, not per component. Capability manifests declare scope, and Sentinel intersects the manifest with the user's grant — a tool can never exercise more than the smaller of the two. Filesystem access is root-scoped and explicitly granted per directory. Write scopes and read scopes are separate grants. Grant review is a first-class screen in the Control Center, with last-used dates so stale grants can be identified. Periodic re-confirmation of broad grants.

**Residual risk.** Users grant broadly to avoid friction, and scope intersection cannot fix a tool that was designed too powerful in the first place. Design review discipline is the real control, and it is a human process.

**How it would be tested.** Manifest audit test: enumerate every declared capability and assert each is reachable only through an explicit grant. Attempt an action outside a granted root and assert denial at the OS boundary as well as in Sentinel.

### T10 — Financial abuse

**Scenario.** A confused or manipulated agent initiates a payment, changes a payee, or accepts an unfavorable transaction; or an attacker reaches the financial integration and moves money.

**Impact.** Direct monetary loss, often irreversible.

**Proposed mitigations.** Financial aggregation is read-only by contract: the proposed integration surface accepts no transfer capability at all. Payments, if ever supported, are Level 3 — step-up authentication, explicit confirmation naming amount and recipient, and a cooling-off period for new payees. The system never stores full account numbers. Unusual-transaction alerts are generated for the user, not acted upon automatically. No card credentials stored.

**Residual risk.** If a future version adds payment initiation, that single feature converts the whole system into a financial attack surface. The current position — aggregation only, no transfer capability — is a deliberate restriction, and relaxing it should require a separate security review.

**How it would be tested.** Capability surface test: assert no Connect integration exposes a transfer or payment endpoint. Approval test: simulate a Level 3 payment request and assert step-up authentication plus a cooling-off period for a first-time payee.

### T11 — Personal data leakage

**Scenario.** Personal documents, transcripts, or derived summaries are sent to a model provider, an analytics endpoint, or a third party that did not need them; or they appear in a public artifact such as a screenshot the user shares.

**Impact.** Loss of privacy that cannot be undone once data leaves the trust domain.

**Proposed mitigations.** Local-first defaults: retrieval, indexing, and routine file operations happen on the user's own machine. A provider disclosure screen states exactly which data classes leave the device and to whom, before the first task. Per-task egress budget: an allowlist of destinations derived from the plan. Prompt construction strips unnecessary fields. Provider requests use configurations with retention disabled where the provider offers it. Screenshots are treated as sensitive and stored with the same protections as documents. Memory retention is user-controlled per category, with a default that expires conversational detail.

**Residual risk.** Any hosted inference sends content to a third party. That is an inherent trade-off of the architecture, and the honest framing is that the user chooses it per provider, not that the system prevents it.

**How it would be tested.** Egress test: run a document-summarization task with a mock provider and record every byte sent; assert that no unneeded document text and no canary secret is included.

### T12 — Unintended background execution

**Scenario.** A task the user started, or thought they cancelled, continues running — retrying, spending, or acting long after the user walked away.

**Impact.** Actions taken without present intent; unexpected cost; compounding errors from retries.

**Proposed mitigations.** Every task carries an explicit execution envelope: maximum duration, maximum cost, maximum number of external writes, and the permission ceiling it may use. Exceeding the envelope stops the task and requests input rather than continuing. Cancellation is honored at step boundaries and between tool calls, and a cancelled task cannot be revived by a retry. Background tasks require an explicit "continue when disconnected" flag at submission, and report completion rather than escalating scope. The kill switch revokes device sessions and halts all Executor workers. Cost meters are visible in the Control Center.

**Residual risk.** Long-running tasks that fail repeatedly may consume their full envelope before stopping. Envelope defaults are a judgment call between usefulness and safety, and the wrong default will be discovered only in use.

**How it would be tested.** Envelope test: a task with a 60-second budget and an artificial failure injection; assert it stops at the boundary with a clear state. Cancellation test: cancel mid-tool-call and assert no subsequent step executes and no retry occurs.

## Prioritization

| Threat | Likelihood | Impact | Priority |
| --- | --- | --- | --- |
| T4 Prompt injection | High | High | P0 |
| T7 Accidental destructive action | High | Medium-High | P0 |
| T12 Unintended background execution | Medium | Medium-High | P0 |
| T8 Credential exposure | Medium | High | P0 |
| T3 Voice impersonation | Medium | High | P1 |
| T9 Excessive permissions | Medium | High | P1 |
| T2 Unauthorized remote access | Low-Medium | High | P1 |
| T5 Malicious website content | Medium | Medium | P1 |
| T1 Device theft | Medium | Medium | P1 |
| T11 Personal data leakage | High | Medium | P1 |
| T6 Compromised integration | Low-Medium | High | P2 |
| T10 Financial abuse | Low | Very high | P2 — but blocking for any payment feature |

Priority reflects what the first implementable prototype would need to address, not a claim that lower items are unimportant.

## Open problems

1. **Taint tracking across a model boundary is unsolved.** Marking content as untrusted is straightforward; preventing a summarization step from laundering tainted content into a trusted-looking summary is not. This is a research question, not an engineering one.
2. **Approval fatigue degrades every gateway.** The evidence from other systems is that users approve prompts reflexively. A permission model that relies on reading comprehension has a measurable failure mode that has not been designed away here.
3. **Model providers are a trust boundary the user cannot audit.** The design can disclose egress; it cannot verify what a provider does with received data.
4. **Local model quality versus privacy** is a genuine trade-off, not a solvable problem: the systems that keep data local are currently the ones least capable of safe multi-step tool use.
5. **The threat model is self-authored.** Independent adversarial review is a stated research objective precisely because this document is written by the person with the most incentive to believe the design holds.

## Related documents

- [../../SECURITY.md](../../SECURITY.md) — reporting policy and scope.
- [permission-model.md](permission-model.md) — enforcement model referenced throughout.
- [privacy-principles.md](privacy-principles.md) — privacy commitments.
- [../architecture/system-overview.md](../architecture/system-overview.md) — subsystem and trust-domain structure.
- [../architecture/execution-engine.md](../architecture/execution-engine.md) — isolation and cancellation mechanics.
- [../../tests/README.md](../../tests/README.md) — proposed verification strategy.
