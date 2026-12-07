# Technical Challenges

> **Status:** Research agenda — none of these problems has been solved in this project. This document states them, not solutions to them.

EXOMIND's concept is easy to state and hard to build, and the difficulty is concentrated in a handful of places. This document names them, explains why each is genuinely hard rather than merely unimplemented, describes what research approach is proposed, and states what would count as evidence of progress. A project that cannot say what evidence would change its mind is not doing research.

## 1. The voice round-trip latency budget

**The problem.** A user presses a button, speaks for three seconds, and expects a response that feels like a conversation. The total budget for that response is roughly two seconds before the interaction feels sluggish and roughly four before it feels broken.

Inside that budget sit: audio capture and transport, speech recognition, context assembly, model inference over a plan, tool calls, and speech synthesis. Context assembly alone — retrieving relevant memory, ranking it, and packing it into a prompt — can consume hundreds of milliseconds. A planning step that makes two model calls has spent the budget before any tool runs.

**Why it is hard.** Latency is not additive in the way the diagram suggests. Tool calls have variable duration; a model may decide to call three tools in sequence. Streaming helps perceived latency for text but not for a plan that must complete before acting. And the honest answer to "what is the weather" and "reorganize my week" cannot share one budget.

**Proposed approach.** Classify requests into tiers with different budgets. Tier A (retrieval and simple actions) targets a sub-second first token and a spoken answer within two seconds. Tier B (multi-step planning) is acknowledged immediately with a spoken "working on it" and a haptic pulse, then reports back. Latency is measured end-to-end at the device, not at the API boundary, because the only number that matters is the one the user experiences.

**Evidence of progress.** A measured distribution of end-to-end latency across a fixed benchmark of 200 requests, published with the harness, showing p50 and p95 per tier. Not a claim, a distribution.

## 2. Speech recognition in noise, and personal vocabulary

**The problem.** The device is used in a pocket, on a street, in a car, and in a room with a television. Recognition accuracy degrades exactly where portability matters most. Short requests contain little context to disambiguate from, and personal vocabulary — project names, course codes, people — is systematically misrecognized because it is rare in training data.

**Why it is hard.** The acoustic problem is partially solved by large models, but the *system* problem is not: fixing a misrecognized proper noun requires either a correction loop that the user will actually use or a vocabulary adaptation mechanism that does not require fine-tuning per user.

**Proposed approach.** Bias decoding with a personalized vocabulary list drawn from memory (project names, contacts, calendar titles), which is a well-understood technique in speech systems. Capture corrections in the transcript-editing flow and treat them as vocabulary additions. For the device itself, use a hardware design that puts the microphone port away from the hand and evaluate beamforming options before committing to a single-mic design.

**Evidence of progress.** Word error rate on a self-collected set of 500 real requests recorded in three noise conditions, with and without vocabulary biasing, reported per condition. Self-collected data is the only kind that reflects this use case.

## 3. Wake detection versus cloud dependency

**The problem.** EXOMIND as specified is push-to-talk, not always-listening, which removes the hardest wake-word problem. But push-to-talk has its own tension: the button is the only reliable privacy guarantee, and it is also the thing users will want to avoid pressing.

**Why it is hard.** On-device wake detection on an ESP32-class microcontroller is feasible for a small keyword model, but every always-listening mode weakens the privacy claim that makes the product defensible. There is no technical trick that resolves this; it is a product decision with engineering consequences.

**Proposed approach.** Hold the line at push-to-talk for the first hardware revision, with an optional "follow-up window" of a few seconds after a response during which a second utterance is accepted without a new press. That window is a bounded, visible state — the LED indicates it — rather than an open microphone.

**Evidence of progress.** Measured false-accept rate and user-reported interruption rate for the follow-up window, plus a battery measurement of the idle state with the window enabled. If the window cannot be made both cheap and obvious, it should be cut.

## 4. Tool-use reliability and error recovery

**The problem.** A planner will call tools incorrectly: wrong arguments, wrong order, plausible but nonexistent paths. The failure is not usually dramatic; it is a task that half-succeeds and reports success.

**Why it is hard.** Models are optimized to produce plausible continuations, and "the operation succeeded" is a plausible continuation. Verification therefore cannot be delegated to the same model that performed the action without a structural check — an exit status, a file that exists, a diff that is non-empty, a test that ran.

**Proposed approach.** Every tool declares a postcondition that can be checked mechanically. The Executor checks the postcondition and records the evidence; the Core may explain the result but cannot override a failed postcondition. Retries are bounded, and a retry that repeats the same failing call with the same arguments is treated as a bug in the plan rather than a transient error.

**Evidence of progress.** A task suite with injected failures (permission denied, file missing, network timeout, stale state) and a measured recovery rate — the fraction of injected failures the system detects and handles without producing a false success.

## 5. Long-horizon task state

**The problem.** A task that runs for forty minutes across dozens of steps must survive interruption. Laptop sleep, a network change, a phone reboot, or a user cancellation at step thirty all require the system to know exactly where it was.

**Why it is hard.** Partial progress is the normal case, and the state that matters is not just "which step" but "what has been written, and is it consistent." A half-written file is worse than no file.

**Proposed approach.** An explicit task state machine with checkpoints that write artifacts atomically (write to a temporary path, then rename), an idempotency key per step so a retried step does not duplicate its effect, and a resume path that re-validates preconditions before continuing rather than trusting the log.

**Evidence of progress.** A fault-injection harness that kills the worker at randomized points across a long task and measures how often the resume produces a correct final artifact with no duplication. This is testable without any hardware.

## 6. Memory retrieval against a context budget

**The problem.** A personal memory of a hundred thousand chunks cannot be pasted into a prompt. Retrieval must select a few thousand tokens that are actually relevant, and relevance is often not semantic similarity: "that assignment" may be most reliably identified by recency and by the fact that the user was working on it yesterday.

**Why it is hard.** Vector search rewards topical similarity, which is not the same as usefulness. A chunk that discusses water treatment in general may outrank the user's own assignment brief. Chunking decisions made at ingestion time constrain what can be retrieved later, and embeddings must be recomputed when the embedding model changes — which is a data migration, not a config change.

**Proposed approach.** Hybrid retrieval combining lexical match, vector similarity, recency, and explicit entity links (the same assignment appears in the calendar, the notes folder, and an email thread). A reranking step with a budget, plus a visible "sources used" list so a wrong retrieval is diagnosable rather than mysterious. Chunk boundaries aligned to document structure rather than fixed token windows.

**Evidence of progress.** Precision and recall on a hand-labeled set of real queries against a real personal corpus, reported alongside the token cost of the retrieved context. Retrieval quality that improves while context size stays flat is the meaningful result.

## 7. Evaluating whether the agent succeeded

**The problem.** Success is not binary and not self-reported. A draft that is fluent but wrong is a failure that looks like a success.

**Why it is hard.** The ground truth for "organize my week" is the user's judgment, which is expensive to collect and varies between users. Automatic metrics (BLEU-style similarity, LLM-as-judge) correlate imperfectly with what people actually want, and a judge model drawn from the same family as the system under test is a biased instrument.

**Proposed approach.** Three layers: mechanical checks where ground truth exists (did the file appear, did the test pass), rubric-based human review on a sampled subset, and task-specific automated checks (does every citation resolve). Judge models may be used for triage but not as the primary metric, and inter-rater agreement is reported.

**Evidence of progress.** A public evaluation harness with a versioned task set, reported per-task success with confidence intervals, and a published disagreement analysis between the automated and human ratings.

## 8. Cost per task

**The problem.** A planning agent that makes fifteen model calls to answer one question is not a product. The cost of a task is dominated by context size times the number of turns, and multi-agent designs multiply both.

**Why it is hard.** Cost and quality pull in opposite directions, and the right trade depends on the task. A routing model that uses a small model for classification and a large model only for planning is a real engineering answer, but it doubles the number of models to evaluate.

**Proposed approach.** Model routing with an explicit cost budget per task tier, caching of stable context, and a measured cost distribution per task type. The design target — not a measured result — is that a routine retrieval task costs a fraction of a cent and a long research task is bounded by an approved envelope.

**Evidence of progress.** A cost-per-successful-task figure for each task class, reported with the quality metric so that cheaper is only called better when quality holds.

## 9. Battery and thermal limits of a fob

**The problem.** The enclosure volume bounds the battery, and the battery bounds everything else. A device that streams audio over Wi-Fi is drawing tens to hundreds of milliwatts; a device that must last a week in a pocket has a budget in the low single-digit milliwatt-hours per hour.

**Why it is hard.** Peak current during transmission is far above average, so the battery must be sized for peaks while the thermal design must handle them in a sealed plastic case with no fan. Charging a small cell quickly generates heat next to the user's hand.

**Proposed approach.** Make the phone the radio: BLE to the phone, and let the phone handle Wi-Fi and cellular. This is the single largest power decision available, and it is why the Mobile Bridge exists as a required component rather than an optional one. Define a target of several days of mixed use per charge, then measure idle, listening, and transmitting current separately.

**Evidence of progress.** Measured current draw in each state from a bench supply, an idle-drain measurement over 72 hours, and a thermal image of the device during sustained use and charging. Numbers from a real board, not a datasheet.

## 10. BLE and Wi-Fi handoff

**The problem.** Pairing, bonding, reconnection after sleep, and audio routing over BLE are each individually fiddly and collectively the source of most "it just stopped working" reports for small devices.

**Why it is hard.** Bluetooth stacks differ across phone operating systems, reconnection behavior is power-managed in ways the application cannot control, and audio over BLE has multiple incompatible profiles with different latency and quality.

**Proposed approach.** Treat the phone as the audio endpoint and the device as a controller that streams compressed audio over a custom characteristic only when needed, falling back to recording locally to flash and syncing later if the link drops. Test the reconnect path as a first-class scenario, because it is the path users will hit most.

**Evidence of progress.** A reconnect test matrix across at least two phone platforms and several OS versions, with measured time-to-reconnect and a failure rate over a hundred cycles.

## 11. Privacy-preserving inference

**The problem.** The most useful features require sending personal context to a model that may run on someone else's hardware.

**Why it is hard.** Local models good enough for planning require hardware the fob does not have; a laptop can run a capable small model but not the best one. Redaction before transmission helps and is imperfect — names, dates, and project details are often exactly the information that makes a request intelligible.

**Proposed approach.** Per-request disclosure with a visible indicator of which provider received what; a strict local default for retrieval and summarization; cloud inference for planning only when the user has allowed it for that class of request; and a documented inventory of what each provider retains. No training on user data without explicit opt-in.

**Evidence of progress.** A working implementation where the user can complete the ten most common tasks entirely locally at acceptable quality, and a measurement of the quality gap between local and cloud paths so the trade is visible rather than assumed.

## 12. Prompt-injection resistance

**The problem.** Retrieved content — a web page, a PDF, an email — may contain instructions. The system is designed to act on retrieved content, which is precisely the condition that makes indirect injection effective [1].

**Why it is hard.** There is no known general defense. Instruction hierarchy, delimiting untrusted content, and policy checks reduce the attack surface; none eliminates it. A system that plans over untrusted text is a system whose planner can be argued with by an attacker.

**Proposed approach.** Structural separation rather than hopeful prompting: retrieved content is passed to a *summarizer* that produces structured data, and only that structured data reaches the planner. Capabilities are constrained by Sentinel independently of anything the model says, so a successful injection can at most cause a permitted action to be attempted. Actions with external effects require approval that includes the source of the instruction.

**Evidence of progress.** A published adversarial test suite of injection payloads embedded in realistic documents, with a measured attack success rate for each payload class, tracked across versions. The target is not zero; it is a documented, improving number.

## 13. Permission UX

**The problem.** A permission model that asks too often gets clicked through; one that asks too rarely gets someone's files deleted. The security of the system is bounded by the quality of that dialog.

**Why it is hard.** Approval prompts are a security control and a user-experience problem at the same time, and they pull in opposite directions. The prompt must communicate what will happen, to what, and why — on a phone, in one thumb-reach, in under five seconds.

**Proposed approach.** Scope approvals to a specific action digest rather than a category ("allow file deletion" is a permanent grant; "delete these three files" is a decision). Show the concrete objects affected, not the capability name. Make the default the safe option. Keep an audit log the user can actually read, because approvals are only meaningful if the user can later check what was approved.

**Evidence of progress.** Measured comprehension and decision time on a set of realistic approval prompts, plus a measured rate of "approve without reading" in a study. A permission system nobody reads is not a permission system.

## 14. The fragility of desktop automation

**The problem.** Screen-based automation breaks when a window moves, an application updates, or a UI is localized. It is also the only way to reach software that has no API.

**Why it is hard.** The brittleness is inherent to the interface being automated, not to the model doing the automating. A better model clicks the wrong button more confidently.

**Proposed approach.** Prefer declared APIs and application scripting interfaces; reserve visual automation for tasks with no alternative; run it in a controlled environment where the window geometry is known; require a verification step after each automation sequence; and treat repeated failure of the same visual automation as a signal to stop rather than to retry.

**Evidence of progress.** A reliability table per automated surface — success rate over repeated runs, with the failure modes classified — so that the decision to automate a given application is made from data.

## Related documents

- [Related technologies](related-technologies.md)
- [Research objectives](research-objectives.md)
- [Intelligence core](../architecture/intelligence-core.md)
- [Execution engine](../architecture/execution-engine.md)
- [Threat model](../security/threat-model.md)
- [Roadmap](../../ROADMAP.md)

## References

1. Kai Greshake et al., "Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection," arXiv:2302.12173, 2023. <https://arxiv.org/abs/2302.12173>
