# integrations — EXOMIND Connect, the external service integration layer

> **Status:** Planned. No implementation exists in this directory.

EXOMIND Connect is the boundary between the system and everything it does not own: calendars, mail, chat, code hosting, file stores, notes, and finance aggregators. Every integration is an attack surface and a privacy decision, so the layer is built around explicit manifests, minimum scopes and revocation rather than a single "connect everything" switch.

No adapter exists. There is no OAuth client, no token store, no MCP client. Which services are worth supporting is still an open question, and the table in [`docs/software/integrations.md`](../docs/software/integrations.md) is a candidate list, not a roadmap commitment.

## What belongs here

- One adapter per service, each with a manifest declaring the scopes it needs, the operations it exposes, the permission level of each operation, its rate limits and its failure modes.
- OAuth flows with the narrowest scopes that satisfy a declared operation, plus a documented path for the user to revoke access and for the system to detect that revocation.
- Token handling: storage in the OS keychain or Sentinel's secret store, refresh with rotation, and per-adapter isolation so a compromise of one service cannot read another's tokens.
- MCP-compatible tool exposure, treated with the same suspicion as any third-party code: a tool server's description of itself is not a guarantee, and its output is untrusted content.
- Normalization: mapping each service's data shape into the internal contract, so the planner reasons about operations rather than vendor APIs.

## What must not go here

- Credentials in plaintext, in configuration files, in logs, or in any artifact handed to a model.
- Silent scope expansion. An adapter requesting a new scope is a user-visible event, not an update note.
- Write operations that bypass the permission model. A Level 2 operation stays Level 2 regardless of which adapter implements it.
- Financial transfers and payments. Read-only summaries are in scope; moving money is not.

## Proposed layout

```
integrations/
├── contracts/           integration manifest schema, normalized operations
├── adapters/
│   ├── calendar/
│   ├── mail/
│   ├── code-hosting/
│   └── finance-readonly/
├── mcp/                 MCP client and tool-server allowlist
└── auth/                OAuth flows, token store interface, revocation
```

## Interfaces

Each adapter exposes declared operations to Core's capability registry through the normalized contract, and consumes a scoped credential handle from Sentinel. Adapters never receive raw tokens from the planner. Proposed manifest and operation schemas belong in `docs/software/integrations.md`; unknown fields, undeclared operations and unrecognized scopes must cause a refusal at load time rather than a warning.

## Permission levels

Level assignment is per operation, not per service, because the same account contains both.

| Operation class | Example | Level |
| --- | --- | --- |
| Read-only retrieval | list calendar events for a date range | 0 |
| Local drafting | compose a message without sending | 1 |
| Externally visible write | send a mail, comment on an issue, create a calendar event | 2 |
| Account or permission change | grant a new scope, add a collaborator, change credentials | 3 |
| Financial movement | transfer, purchase, trade | Prohibited |

## Roadmap phase

Work begins in **Phase 2 — Desktop execution** for the first read-only adapters, and expands in **Phase 7 — Experimental autonomy** where proactive assistance needs them. The MCP client is expected early in Phase 2 because it is the cheapest way to test the registry contract against real tools.

## Definition of done for the first milestone

A Connect layer that:

1. Loads a manifest, resolves its scopes, and completes an authorization flow against a test tenant with a recorded minimum scope set.
2. Exposes exactly the operations the manifest declares and refuses an undeclared one.
3. Blocks a Level 2 operation until an approval token is presented and logs the refusal path when one is not.
4. Detects a revoked token and reports a clear, actionable state instead of retrying forever.
5. Refuses a manifest with an unknown field or an unrecognized scope, with a message naming the field.

Contribution questions are covered in [`CONTRIBUTING.md`](../CONTRIBUTING.md). No open-source license has been selected for this repository.
