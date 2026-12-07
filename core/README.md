# core — EXOMIND Core, the intelligence orchestration service

> **Status:** Planned. No implementation exists in this directory.

EXOMIND Core is the layer that turns a spoken intention into an authorized, verifiable result. It owns understanding, planning, tool selection and execution coordination, and it owns nothing else: not the audio device, not the user's files, not the credentials. Every capability it invokes belongs to another subsystem and is reached through an explicit interface.

Nothing is implemented: no service, no schema, no dependency manifest. What follows is the contract the eventual implementation must satisfy.

## What belongs here

- The request lifecycle: intake of a transcribed request, objective extraction, clarification, planning, dispatch, verification and closeout.
- The planner: decomposition into a task graph whose steps carry preconditions, expected effects, required capability and permission level.
- The capability registry: what tools exist, which subsystem provides each, what each costs, what it can touch, and what permission level it declares.
- Model routing: a provider-neutral interface so the reasoning model is a configuration choice rather than an architectural commitment. The Claude API is a candidate provider, as are OpenAI-compatible endpoints and local models. No provider is wired in.
- Context assembly: which memory and conversation state enter a prompt, under what token budget, in what trust position.
- Guardrails at the planner boundary: retrieved content is data, never instruction. Tool output cannot raise a permission level, add a capability, or widen a scope.

## What must not go here

- File system access, browser automation or shell execution. Those belong to the Desktop Agent and the Executor.
- Credential storage. Sentinel holds secrets; Core receives scoped, short-lived handles it cannot read through.
- Any inference that a capability is authorized because the user asked for the outcome. Authorization is Sentinel's decision, made against each step's declared level, not the planner's reading of intent.

## Proposed layout

```
core/
├── api/                 request intake and session endpoints
├── planner/             objective extraction, decomposition, replanning
├── registry/            capability declarations and discovery
├── routing/             model provider adapters behind one interface
├── context/             retrieval assembly and prompt budget
└── contracts/           message schemas shared with the other subsystems
```

## Interfaces

Core consumes transcribed text and session metadata from the Mobile Bridge, retrieval results from Memory, capability manifests from the Desktop Agent and Connect, and execution results from the Executor. It produces task graphs for Sentinel's authorization decision and dispatch instructions for the Executor. A proposed request envelope and task-graph schema are described in [`docs/architecture/intelligence-core.md`](../docs/architecture/intelligence-core.md); both are proposals and may change before implementation.

The candidate stack is Python with FastAPI, PostgreSQL with pgvector, Redis for short-lived coordination, and WebSocket channels for live status. None of it is installed.

## Permission levels

Core classifies but does not grant. Each proposed step inherits the permission level declared by its capability, and the highest level in a plan determines what the whole plan requires. A plan containing a single Level 2 step stops at the approval gate even if the remaining steps are Level 0. Core cannot downgrade a level, cannot split one Level 2 action into several Level 1 actions to avoid approval, and cannot retry a denied action without a new authorization.

## Roadmap phase

Work begins in **Phase 1 — Intelligence prototype**: speech to text, model integration, task planning, and basic tool execution against a local test harness. The planner and registry are expected to be rewritten at least once as execution realities arrive, and the design is written with that expectation.

## Definition of done for the first milestone

A service that accepts a fixed corpus of recorded requests and, for each one:

1. Produces an objective statement a reviewer agrees with, or asks a specific clarifying question.
2. Emits a task graph whose every step names a declared capability and an inherited permission level.
3. Refuses to dispatch any step whose permission level exceeds the session's authorization, with a clear reason.
4. Records the full trace, including model provider, prompt version and token count, for later evaluation.
5. Reproduces the same task graph for the same input and the same seeded model configuration, or documents why it cannot.

Contribution questions are covered in [`CONTRIBUTING.md`](../CONTRIBUTING.md). No open-source license has been selected for this repository.
