# Privacy Principles

> **Status:** Proposed design — not implemented. No privacy review or audit has been performed.

EXOMIND is intended to sit close to a person's daily life: their messages, their documents, their calendar, their work, their money, and the sound of their voice. That position is only defensible if privacy is treated as an architectural constraint rather than a settings page.

These principles are written as commitments the design must satisfy. They are not claims about a working system, because there is no working system.

## 1. Data minimization

Collect what the task requires and nothing adjacent. A request to check a calendar conflict does not justify reading a year of calendar history; a request to summarize a document does not justify indexing the whole folder. Each capability declares the narrowest scope it needs, and Sentinel intersects that with what the user granted.

Minimization applies to retention as much as collection. Raw audio is the clearest example: the device captures an utterance, the transcript is produced, and the audio is discarded by default once the transcript is confirmed. Keeping raw audio is opt-in, never default.

## 2. Local-first by default

Anything that can be done on the user's own machine is done there. Indexing, retrieval, file operations, calendar parsing, and routine automation run locally. Cloud inference is a per-provider choice with a stated trade-off, not a silent default.

The architecture reflects this: the Desktop Agent and Memory can run entirely on a personal computer, with the phone as an approval surface. A user who configures a local model can operate with no outbound inference traffic at all, at the cost of capability. That trade-off should be visible, not implied.

## 3. Purpose limitation

Data gathered for one purpose is not silently reused for another. A document indexed to answer a question about a project is not available as training material, not offered to a different integration, and not included in an unrelated task's context. Context assembly is scoped to the task, and the Context assembly log records which items were used for which request.

## 4. Retention and deletion

Every memory category has a retention default, and the user can change it. Deletion is real: deleting a memory record removes the source text, the derived embeddings, cached summaries, and any task-history references that quote it. Because embeddings are derived data that can leak content through reconstruction, deleting a record without deleting its vectors would be a false deletion.

| Category | Default retention | Notes |
| --- | --- | --- |
| Transient audio | Discarded after transcription | Opt-in retention only. |
| Task transcripts | 30 days | Summaries may outlive transcripts. |
| Task history and outcomes | 180 days | User-editable per task. |
| Personal preferences | Until changed or deleted | Explicitly user-authored or confirmed. |
| Active projects | Until archived | Archiving is reversible. |
| Authorized document index | Until the source is removed | Index entries follow source lifetime. |
| Financial summaries | 90 days rolling | Derived, not raw transactions. |
| Conversation context | 30 days | Configurable down to session-only. |

Deletion is immediate for local stores and best-effort for anything already sent to a third-party provider. The honest statement is that data which left the device cannot be recalled by the system; the disclosure step exists so the user knows that before it happens.

## 5. Visibility and export

The user can see what is remembered. The Control Center exposes the memory store as a browsable, searchable list with provenance ("learned from this document on this date, during this task"), and every write to memory is attributable to a specific task. Memory the user cannot inspect is memory the user cannot correct.

Export produces a portable archive: records, categories, timestamps, provenance, and a human-readable index. Export of the full store is a Level 3 action, because a complete personal context archive is the most sensitive artifact the system can produce.

Correction is first class. A wrong memory is worse than a missing one, because it silently shapes future answers. Users can edit or delete any record, and corrections are recorded so that derived summaries can be invalidated rather than left inconsistent.

## 6. Disclosure of on-device versus cloud processing

Before the first task, and whenever a provider changes, the user is shown what leaves the device: which data classes, to which provider, under what retention terms. This is not a paragraph in a policy document buried in a menu; it is a screen reached during setup, and it is reviewable afterwards.

The per-task egress view answers a specific question: "for this task, what was sent where?" It lists destinations and data classes, not just a byte count.

## 7. Microphone indicator and physical privacy switch

Capture begins with a deliberate physical action — holding the push-to-talk button — and is indicated visually on the device with a distinct state, and audibly where the user enables it. There is no always-on listening mode in the design. Wake-word operation is not proposed for the initial device, precisely because a device that listens continuously needs an argument the current concept cannot make.

The proposed hardware includes a physical privacy switch that electrically disables the microphone rather than merely instructing software to ignore it. A software-only mute is a promise; a switch that breaks the circuit is a property. When the switch is engaged, the device reports itself as muted at the hardware level, and the system treats any audio arriving from that device as a fault rather than a command.

## 8. No training on user data without explicit opt-in

User content, transcripts, task traces, and memory are not used to train models, fine-tune adapters, or improve the product unless the user explicitly opts in, per data class, with the ability to withdraw. Opt-in is not bundled with terms acceptance, and declining does not degrade the product's core function.

Where a third-party provider is used, the design selects configurations with training and retention disabled where the provider offers them, and says which providers do not.

## 9. Third-party processor transparency

The system names its processors. A list of the providers that may receive user data — inference, speech recognition, speech synthesis, embeddings, financial aggregation — is published and maintained, with what each receives and under which configuration. Adding a processor is a user-visible change, not a silent dependency update.

## 10. Sensitive data

Some categories warrant stricter handling than the default: health information, financial account data, government identifiers, legal documents, and anything concerning minors. These are classified at ingestion, stored in a restricted partition, excluded from retrieval into unrelated tasks, and never included in a summarization request to a provider without explicit per-task permission. Credentials are never memory at all — they belong in a secrets service, and are injected at the tool boundary rather than recalled.

## What we would never do

- Store or retrieve plaintext passwords, or display a stored credential back to the user.
- Record continuously without a visible, hardware-backed indicator.
- Sell, rent, or share personal data with advertisers or data brokers.
- Train models on user data without explicit, per-category opt-in.
- Grant an integration broader scopes than its function requires.
- Move money silently, or treat a notification tap as sufficient authorization for a financial action.
- Present an irreversible action as reversible to make approval easier.
- Use dark patterns to obtain broader permissions, or make denial harder than approval.
- Retain deleted memory as embeddings or summaries after the record is deleted.
- Claim a privacy property the implementation cannot demonstrate with a test.

That last point is a commitment about honesty as much as engineering: a privacy claim that cannot be verified is worse than no claim, because it transfers risk to the user without their knowledge.

## Open questions

1. **Deletion from a model provider.** The system can stop sending data and can request deletion where an API supports it, but cannot verify deletion. This limit should be stated wherever retention is discussed.
2. **Embedding inversion.** Vector stores are not anonymous. The design must treat embeddings as sensitive data, and the minimum viable retention for an index that is rebuilt on demand is an open design question.
3. **Household and shared devices.** A phone is often shared. Per-user partitions on a shared approval surface are unresolved.
4. **Local model degradation.** Privacy-preserving configurations reduce capability, and the resulting failures may push users toward broader data sharing. Designing against that pressure is a product problem, not only a technical one.

## Related documents

- [../../SECURITY.md](../../SECURITY.md) — reporting and scope.
- [threat-model.md](threat-model.md) — data-leakage and credential threats.
- [permission-model.md](permission-model.md) — levels and approval mechanics.
- [../software/memory-system.md](../software/memory-system.md) — memory implementation proposal.
- [../software/integrations.md](../software/integrations.md) — scopes and third parties.
- [../../assets/diagrams/memory-lifecycle.svg](../../assets/diagrams/memory-lifecycle.svg) — memory lifecycle diagram.
