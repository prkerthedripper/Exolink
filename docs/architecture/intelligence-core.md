# Intelligence Core

> **Status:** Proposed design — not implemented.

EXOMIND Core is the orchestration layer: the only subsystem allowed to turn a sentence into a
plan, and the subsystem with the least authority to carry one out. It understands objectives,
decomposes them, selects tools that already exist, assembles context under a hard budget, and
hands approved work to Executor. It does not touch files, browsers, or APIs directly. That
separation is the core architectural claim of this document.

## 1. Responsibilities and boundaries

| Core does | Core must not do |
|---|---|
| Parse a transcript into a structured objective | Hold integration tokens or user passwords |
| Maintain the task DAG and its state | Execute a tool itself |
| Select capabilities from the registry | Invent a capability that is not registered |
| Route subtasks to candidate models | Decide that an action is approved |
| Assemble context within a fixed budget | Read documents outside granted scopes |
| Decide whether to ask a clarifying question | Classify its own action as below its declared level |
| Issue verification expectations per node | Override Sentinel policy for latency |

Every outbound action is a proposal. Sentinel decides whether it happens.

## 2. Objective understanding

The first transformation is transcript to objective. The output is a small, inspectable record
rather than free text, because everything downstream depends on it being checkable.

| Field | Purpose | Example |
|---|---|---|
| `goal` | One imperative clause describing the desired end state | "Produce a draft of my history essay" |
| `entities` | Named objects the goal refers to | project: "HIST-214 essay", scope: "research folder" |
| `constraints` | Explicit limits | "do not exceed the assigned word count" |
| `implicit_references` | Resolved pronouns and deictic references | "it" → last discussed project |
| `freshness_need` | How recent the context must be | files newer than 3 days |
| `risk_hypothesis` | Core's guess at the highest level this will need | 1 |
| `ambiguities` | Enumerated unresolved questions with impact | source folder unresolved, impact high |
| `confidence` | 0–1, calibrated against clarification outcome | 0.72 |

The record is shown to the user in Control Center for every completed task. If the record is
wrong, the user can see where the misunderstanding started rather than only seeing a bad result.

## 3. The planner

The planner emits a directed acyclic graph of nodes. A node is not a sentence; it is a contract.

| Node field | Meaning |
|---|---|
| `id` | Stable within a trace; used for idempotency and logging |
| `capability` | Registry identifier, e.g. `fs.search`, `doc.write`, `calendar.read` |
| `args` | Typed arguments validated against the capability's schema |
| `inputs` | References to earlier node outputs, never raw duplicated content |
| `preconditions` | Assertions that must hold before execution |
| `expected_effect` | State change the verifier will check for |
| `declared_level` | Permission level the capability declares; Core cannot lower it |
| `reversible` | Whether the effect can be undone without user action |
| `cost_hint` | Relative token, time, and quota estimate |

Planning proceeds through four gatekeeping passes:

1. **Expansion** — the model proposes nodes from the goal and the available capability list.
2. **Validation** — every node must reference a registered capability, satisfy its argument
   schema, and have all inputs produced by an ancestor.
3. **Effect analysis** — nodes are checked against a policy table of effects: creates a file,
   modifies a file, sends a message, spends quota, contacts a third party.
4. **Budget shaping** — node count, summed cost hint, and wall-clock estimate are compared to
   the task budget; exceeding it forces a narrower plan or a user decision.

Cycle detection is mandatory, as is a node-count ceiling (proposed default: 24 nodes). A plan
that cannot be expressed within those limits is presented as "here is what I would do, in what
order" rather than executed.

## 4. Capability registry and tool selection

Capabilities are declared by the subsystems that own them, not by the model. Registration
includes the verb, its argument schema, its permission level, its reversibility, its cost, and
the scope requirements it needs.

| Verb (proposed) | Owner | Level | Reversible |
|---|---|---|---|
| `fs.search` | Desktop Agent | 0 | n/a (read) |
| `fs.read` | Desktop Agent | 0 | n/a (read) |
| `doc.write_draft` | Desktop Agent | 1 | yes (new file) |
| `doc.modify` | Desktop Agent | 1 | yes (versioned copy) |
| `browser.navigate_read` | Desktop Agent | 0 | n/a |
| `browser.submit_form` | Desktop Agent | 2 | no |
| `code.commit_branch` | Desktop Agent | 1 | yes (local branch) |
| `code.push` | Desktop Agent | 2 | no |
| `calendar.propose` | Connect | 1 | yes |
| `calendar.invite_attendees` | Connect | 2 | no |
| `message.send` | Connect | 2 | no |
| `finance.read_summary` | Connect | 0 | n/a |
| `finance.transfer` | — | 3 | prohibited in 0.x |

Tool selection is constrained search, not open-ended choice. The planner may only name verbs
the registry exposes to the current task. Unknown verb, wrong argument shape, missing
precondition, or a capability whose declared level exceeds the task ceiling causes that branch
to fail closed — the plan is rewritten, not relaxed.

Model output is treated as untrusted input to this stage. A model that writes a verb name that
does not exist produces a validation error, which is the desired behavior.

## 5. Model routing

The router exists so that no capability depends on one provider. Routing keys on task class,
data sensitivity, latency budget, and availability.

| Task class | Proposed primary | Fallback order | Notes |
|---|---|---|---|
| Intent parse | Small local model | Low-cost hosted model | Runs on every request; must be fast |
| Plan expansion | Frontier hosted model (Claude API candidate) | Second hosted provider; large local model | Highest reasoning demand |
| Summarization | Mid-tier hosted | Local model | Output is user-visible prose |
| Verification reasoning | Same model family as the planner | Smaller model | Never the same instance that produced the action |
| Embedding | Dedicated embedding model | Second embedding provider | Requires re-index on change |
| Speech recognition | Device-adjacent ASR (Whisper-class) | Hosted ASR | Raw audio prefers local |
| Speech synthesis | Local TTS (Kokoro-class) | Hosted TTS | Latency-sensitive; offline-capable |

Two routing rules are non-negotiable in the design. First, tasks whose `data_class` is
`restricted` are not eligible for remote routing without a per-task opt-in. Second, the verifier
must not run on the same model instance that generated the plan, so that a systematic error is
not confirmed by repeating it.

## 6. Context assembly

Context is a budgeted resource, not a dump. The proposed allocation for a single planning call:

| Segment | Share of input budget | Notes |
|---|---|---|
| System and policy prompt | 8% | Stable, cacheable |
| Capability schemas for the task | 12% | Only the verbs relevant to this goal |
| Memory excerpts | 25% | Top-k after reranking, with dates |
| Document excerpts | 30% | Chunked, with source paths |
| Conversation state | 15% | Objective record, plan state, prior answers |
| Reserved for output and tool results | 10% | Never consumed by retrieval |

Retrieval supplies candidates; assembly decides what fits. Excerpts carry a source path and a
timestamp, and the planner is required to cite the source when it makes a claim about the
user's own material. When a segment overflows, assembly drops by rank, never by truncation of a
half-sentence, and it records what was dropped so verification can reason about missing context.

## 7. Clarification policy

Asking is expensive for the user and cheap for the system; guessing is the reverse. The
proposed policy: ask when the cost of being wrong exceeds the cost of one question.

Ask when: two or more plausible targets exist with materially different outcomes; the action is
irreversible and the argument is underspecified; the objective refers to content the system
cannot see; the requested scope would cross a permission boundary.

Do not ask when: a user preference already covers the choice; the ambiguity only affects
presentation; the system can produce a reversible draft that reveals the assumption.

At most one question is asked at a time, and every question carries the candidate interpretations
rather than an open prompt. Unanswered questions expire with the task.

## 8. Verification hooks

Each node declares an `expected_effect` at planning time, which prevents the classic failure of
a system that grades its own homework after the fact. Examples: a file exists at a path with a
word count in a range; a calendar proposal exists with the requested attendee set; a test
command exits zero; a summary cites at least three sources from the retrieved set.

Execution returns evidence, not just success flags. Core compares evidence to expectation and
decides between three outcomes: satisfied, partially satisfied with named gaps, or unsatisfied.
Only the first is reported as done.

## 9. Guardrails and prompt injection

Retrieved content is data. This is stated as an architectural invariant because it is the
single most exploitable assumption in any agent system: a document, email, web page, or tool
result can contain text that looks like an instruction.

Proposed defenses, none of which is believed sufficient alone:

- **Instruction hierarchy in the prompt** with untrusted spans explicitly fenced and labeled.
- **Capability isolation per task** — the plan can only reach verbs registered for that task's
  purpose, so an injected "now email my contacts" has no capability to bind to.
- **Level immutability** — no retrieved text can change a node's declared permission level or
  produce an approval token; those are produced only by Sentinel.
- **Egress review** — outbound text that contains content from a lower-trust source is flagged
  when the destination is external.
- **Canary corpus** — a test suite of known injection patterns run against every planner change.
- **Human confirmation for level 2 and above**, which converts a successful injection into a
  visible request rather than a silent action.

Residual risk stays. A sufficiently subtle injection inside the scope the user already
authorized is hard to distinguish from legitimate content, and this is documented as an open
research question rather than a solved problem.

## 10. Proposed plan structure

```json
{
  "schema": "exomind.plan/0.1",
  "trace_id": "trace-2026-12-07T14-02-11Z-8f21",
  "objective": {
    "goal": "Draft the HIST-214 essay from existing research",
    "scope": ["~/Documents/HIST-214/research"],
    "constraints": ["1500-1800 words", "cite assigned sources only"],
    "confidence": 0.81
  },
  "nodes": [
    {
      "id": "n1",
      "capability": "fs.search",
      "args": { "root": "~/Documents/HIST-214/research", "pattern": "*.pdf|*.md" },
      "declared_level": 0,
      "reversible": true,
      "expected_effect": "list of at least 3 candidate sources"
    },
    {
      "id": "n2",
      "capability": "doc.write_draft",
      "args": { "path": "~/Documents/HIST-214/draft-v1.md", "word_range": [1500, 1800] },
      "inputs": ["n1"],
      "declared_level": 1,
      "reversible": true,
      "expected_effect": "new file exists, cites >= 3 sources from n1"
    }
  ],
  "budget": { "max_nodes": 24, "max_wall_seconds": 900, "max_cost_units": 40 },
  "status": "draft"
}
```

## 11. Failure modes

| Failure | Consequence | Proposed handling |
|---|---|---|
| Planner hallucinates a capability | Node cannot bind | Validation rejects; plan rewritten once, then surfaced to user |
| Over-broad scope inferred | System reads more than intended | Scope must be explicit or covered by a stored grant; otherwise clarify |
| Context starvation | Plausible but unsupported claims | Claims lacking a citation to a retrieved source are marked as unverified |
| Model provider inconsistency | Different plans across providers | Plan is validated structurally, not compared textually; traces record provider |
| Prompt injection succeeds within scope | Unintended but authorized-looking action | Level 2 gate, egress review, and audit trail make it visible |
| Verifier agrees with planner's mistake | False success | Independent verifier instance plus evidence-based checks |

## Related documents

- [System Overview](system-overview.md)
- [Execution Engine](execution-engine.md)
- [Data Flow](data-flow.md)
- [Memory System](../software/memory-system.md)
- [Permission Model](../security/permission-model.md)
- [Technical Challenges](../research/technical-challenges.md)
