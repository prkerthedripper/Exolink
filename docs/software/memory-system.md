# EXOMIND Memory

> **Status:** Proposed design — not implemented.

The memory system is what separates a persistent assistant from a query box. EXOMIND proposes to remember a person's projects, preferences, documents, and prior work so that an instruction issued in a parking lot at 19:40 can be acted on with the context that person had at their desk at 09:15.

It is also the subsystem where a design mistake is least reversible. A misrouted task can be undone; a fact learned about a person and embedded into a vector index is much harder to take back. The proposed design therefore treats memory as an explicitly curated store rather than a transcript archive, and gives the user final authority over what is written.

![Proposed memory lifecycle: ingestion, classification, retrieval, retention, correction, deletion](../../assets/diagrams/memory-lifecycle.svg)

*Proposed lifecycle illustration. Not a screenshot of an existing system.*

## The ten memory categories

| Category | What is stored | Primary source | Default retention | Sensitivity |
| --- | --- | --- | --- | --- |
| Personal preferences | Output style, tone, tooling choices, formatting habits | Stated by the user, or confirmed after repeated corrections | Until deleted | Personal |
| Active projects | Project names, goals, key paths, current state, open decisions | Explicit user declaration, Desktop Agent observations | Until project closed, then archived 90 days | Personal |
| Education and assignments | Courses, assignment requirements, deadlines, drafts | User-provided documents | Term end plus 1 year | Personal, elevated if grades present |
| Authorized documents | Extracted text, summaries, and citations from indexed files | Explicitly indexed folders only | Mirrors the source file | Inherits source classification |
| Development environments | Repos, branches, toolchains, test commands, conventions | Desktop Agent with granted roots | Until deleted | Personal |
| Previous conversations | Summarized turns, not raw audio | Core, after a session ends | 90 days default, user adjustable | Personal |
| Task history | Task, plan, approval, outcome, artifacts, duration | Executor and Sentinel | 1 year | Personal |
| Scheduling information | Recurring commitments, working hours, quiet hours | Calendar integration, explicit statement | Until deleted | Personal |
| Authorized financial summaries | Category totals and recurring subscription names only | Read-only aggregator, computed locally | 12 rolling months | Sensitive |
| User-defined routines | Named multi-step procedures the user asked to be able to invoke | Explicit user instruction | Until deleted | Personal |

Two categories are conspicuously absent from this list: credentials and raw audio. Credentials live in the OS keychain or a secrets service and are never written to memory, referenced by pointer only. Raw audio is not retained at all by default; the transcript, or a summary of it, is what persists.

## Write path

A memory write is proposed to pass through five stages, and it may be rejected at any of them.

1. **Candidate extraction.** After a session, Core proposes candidate facts — "the user's thesis repository is at a granted root named `thesis`", "the user prefers bullet summaries under 120 words". Candidates are short, atomic, and attributed to their source.
2. **Sensitivity classification.** Each candidate is classified as public, personal, sensitive, or restricted. Classification is rule-based first (an amount, a diagnosis keyword, an identifier pattern), model-assisted second, and always overridable by the user. Restricted items are never written.
3. **Deduplication and contradiction check.** A candidate that duplicates an existing fact updates its `last_confirmed_at` instead of inserting a second row. A candidate that contradicts an existing fact does not silently overwrite it: both are kept with the newer marked `superseded` pending confirmation, and the user is shown the conflict.
4. **User-visible commit.** New candidates of personal sensitivity or above are presented for confirmation in the Control Center, batched into a short review. The user can accept, edit, or discard each one. A "remember without asking" mode exists per category and is off by default for education, financial, and conversation memory.
5. **Indexing.** Accepted items are embedded and indexed. The embedding model identifier is stored with the vector so that a model change can trigger a background re-embed rather than silently mixing incompatible spaces.

Write latency is not on the critical path of a task: a memory write that would slow a response is queued, and if it is lost to a crash, it is lost. Memory is not a system of record for anything the user cannot reconstruct.

## Read path

Retrieval is hybrid, because neither lexical nor vector search alone is adequate for personal context. Names of projects and files are best matched lexically; "the thing I was working on before the break" is best matched semantically.

1. **Scope selection.** The planner requests memory by category and time window. A task about a code repository does not query financial memory.
2. **Candidate generation.** A Postgres full-text query and an approximate-nearest-neighbor vector query each return up to 50 candidates, with sensitivity filters applied in the database rather than in the application.
3. **Reranking.** Candidates are reranked by recency, category relevance, and an explicit relevance score, then trimmed to a token budget the planner declares (proposed default: 4,000 tokens of memory context for a routine task, 12,000 for a research task).
4. **Assembly.** Injected context is labeled by category and source, with a timestamp, so the model can reason about staleness. Memory text is wrapped as data, never concatenated as instruction — the same defense applied to retrieved web content.
5. **Citation.** Every memory item used in a task is recorded against that task, so the user can later ask "why did you do that" and receive the actual sources.

## Proposed schema

```sql
-- Proposal only. PostgreSQL 16+ with pgvector.
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE memory_item (
    id              uuid PRIMARY KEY,
    user_id         uuid NOT NULL,
    category        text NOT NULL CHECK (category IN (
                      'preference','project','education','document',
                      'dev_environment','conversation','task',
                      'schedule','finance_summary','routine')),
    content         text NOT NULL,
    sensitivity     text NOT NULL CHECK (sensitivity IN ('public','personal','sensitive','restricted')),
    source_kind     text NOT NULL,          -- 'user_stated' | 'document' | 'integration' | 'inferred'
    source_ref      text,
    confidence      real NOT NULL DEFAULT 1.0,
    superseded_by   uuid REFERENCES memory_item(id),
    created_at      timestamptz NOT NULL DEFAULT now(),
    last_confirmed_at timestamptz,
    retention_until date
);

CREATE TABLE memory_embedding (
    memory_id  uuid NOT NULL REFERENCES memory_item(id) ON DELETE CASCADE,
    model      text NOT NULL,
    embedding  vector(768) NOT NULL,
    PRIMARY KEY (memory_id, model)
);

CREATE INDEX memory_embedding_hnsw
    ON memory_embedding USING hnsw (embedding vector_cosine_ops);

CREATE INDEX memory_item_scope
    ON memory_item (user_id, category, sensitivity);
```

A single memory record, as it would appear in an export:

```json
{
  "id": "mem_01J8Z4T2",
  "category": "project",
  "content": "The user's game project 'nightfall' uses a custom ECS and runs its test suite with `make check`.",
  "sensitivity": "personal",
  "source_kind": "document",
  "source_ref": "granted-root-3/README.md",
  "confidence": 0.9,
  "created_at": "2026-12-07T02:14:00Z",
  "last_confirmed_at": "2026-12-07T02:14:00Z",
  "retention_until": null
}
```

`ON DELETE CASCADE` on the embedding table is the mechanism that makes deletion real: removing a memory item removes its vectors in the same transaction, so there is no residue in the index that a later query could surface.

## Correction and deletion

- **Correction** edits the content in place, marks prior versions as superseded, re-embeds, and records the edit in the audit log. The user can see the previous value.
- **Deletion** removes the row, cascades to embeddings, and removes any cached summaries in Core. A deleted item cannot be recovered, which is the point; export exists so users can delete confidently.
- **Category purge** deletes an entire category, useful when someone decides conversation summaries are not for them.
- **Full export** produces a single JSON Lines archive with all categories, sources, and timestamps, plus a Markdown rendering for readability. It contains no secrets, because secrets are not in memory.
- **Account deletion** removes the database, the vectors, and the backups within a stated window, with a written confirmation.

## Evaluation

Memory quality is not self-evident, so the proposal includes measurable criteria. On a seeded personal corpus, retrieval precision at k=10 should exceed 0.8 for category-scoped queries; contradiction detection should catch more than 90% of injected conflicts; and the deletion test should confirm zero rows in both tables and zero references in any cached summary after a purge. None of these measurements exist yet.

## Related documents

- [System overview](../architecture/system-overview.md)
- [Intelligence core](../architecture/intelligence-core.md)
- [Privacy principles](../security/privacy-principles.md)
- [Permission model](../security/permission-model.md)
- [Integrations](integrations.md)
- [Data flow](../architecture/data-flow.md)
