# EXOMIND Connect — Integrations

> **Status:** Proposed design — not implemented. No integration exists, no OAuth client has been registered, and no third-party account has been connected.

EXOMIND Connect is the boundary between the assistant and everything that is not the user's own computer. Its job is to turn a heterogeneous set of services — calendars, mail, chat, code hosting, files, finance aggregation, notes — into a uniform set of typed capabilities that the planner can select, while ensuring that each capability is narrow, revocable, and attributable.

The guiding rule is that **an integration is a set of named operations, not a credential with a service attached.** A connected calendar does not grant "access to Google"; it grants `calendar.list_events` for a chosen calendar, in a chosen time window, at Level 0.

## Integration manifest

Each integration ships a manifest describing the operations it exposes, the exact scopes it requests, the permission level of each operation, and its data handling posture. Sentinel compiles these manifests into the tool registry that the planner is allowed to see; an operation absent from a manifest cannot be selected.

```yaml
# proposal only
id: calendar.core
display_name: Calendar
version: 0.1.0-proposal
auth:
  kind: oauth2_authorization_code_pkce
  scopes_requested:
    - calendar.readonly        # read events and calendars
  scopes_optional:
    - calendar.events          # create and modify events, Level 2 only
  token_storage: os_keychain
operations:
  - name: list_events
    permission_level: 0
    inputs:  { calendar_id: string, start: datetime, end: datetime, limit: int }
    returns: { events: array, truncated: bool }
    rate_limit: { per_minute: 30, per_day: 500 }
  - name: create_event
    permission_level: 2
    requires_approval: always
    reversible: true
    inputs: { calendar_id: string, title: string, start: datetime, end: datetime, attendees: array }
    rate_limit: { per_minute: 5, per_day: 50 }
  - name: delete_event
    permission_level: 3
    requires_approval: always
    reversible: false
    prohibited_by_default: true
```

`scopes_optional` is significant. The proposed pattern is to request read scope at connect time and to request a write scope only when the user first asks for something that needs it, so that the initial grant is as small as the service permits. A user who never asks EXOMIND to create an event never grants event creation.

## Token handling

Access and refresh tokens live in the OS keychain (macOS Keychain, Windows Credential Manager, libsecret on Linux) or in a dedicated local secrets service, never in a configuration file, an environment variable, a database row, or the memory system. The app holds a handle to the secret, not the secret. Tokens are encrypted at rest by the platform, are scoped to the integration, and are revoked — not merely deleted — on disconnect.

A token is never passed to a language model. When an operation needs a credential, the integration adapter attaches it inside a controlled execution context; the planner sees only the operation name and its arguments. This is deliberate: prompt-injected text that reaches the planner must not be able to exfiltrate a bearer token it can name.

## MCP exposure

Model Context Protocol servers are the proposed mechanism for exposing third-party tool surfaces to the reasoning layer in a uniform way. MCP is attractive because it standardizes tool description, invocation, and result shape across otherwise unrelated tools. It is also the sharpest edge in the design, for three reasons:

1. **Tool descriptions are untrusted text.** A malicious or compromised MCP server can write a tool description that instructs the model to take actions outside the user's intent. Descriptions are therefore treated as data, are displayed to the user on install, and are re-displayed whenever they change.
2. **The server may be remote.** An MCP server run by a third party sees every argument the planner sends it. Integrations that handle sensitive data are therefore preferred in local form, and remote MCP servers must declare that they are remote.
3. **Capability surfaces are broad.** An MCP server often exposes dozens of operations with a single install. EXOMIND would not accept the server's own level annotation; Sentinel classifies each operation locally and defaults unknown operations to Level 2.

MCP servers would be installed explicitly, pinned by version, and sandboxed with the same isolation the Executor applies to any other untrusted code. An MCP server would not be able to escalate the permission level of an operation by describing itself as safe.

## Candidate integrations

Every row is a candidate, not a commitment. The permission level is the level of the operation that changes state; read operations on the same integration are Level 0 unless noted.

| Integration | Minimum read scope | Minimum write operation | Write level | Notes |
| --- | --- | --- | --- | --- |
| Calendar | `calendar.readonly` | Create or modify an event | 2 | Delete is Level 3, prohibited by default |
| Email | `gmail.readonly` / `Mail.Read` | Send a message | 2 | Sending is externally visible and irreversible |
| Email | — | Create a draft | 1 | Drafting is reversible and stays local until sent |
| Files (cloud) | Per-folder read scope | Upload or replace a file | 2 | Sharing changes are Level 3 |
| Files (local) | Granted root | Write inside root | 1 | Handled by the Desktop Agent, not Connect |
| Chat | Read channel history for named channels | Post a message | 2 | Never post as the user without approval |
| Code hosting | Repository read | Open a pull request | 2 | Push to a protected branch is Level 3 |
| Finance aggregation | Transaction read | *(none)* | — | Read-only by design; no payment rail is integrated |
| Notes | Notebook read | Append to a note | 1 | Deletion is Level 2 and recoverable from trash |
| Maps and travel | Location search | — | — | Level 0 only |

Two absences are intentional. There is no payment or transfer integration, and there is no password manager integration that returns plaintext credentials. A financial overview can be produced from read-only transaction data; moving money is out of scope for the proposed system, not merely gated behind approval.

## Rate limits and quotas

Rate limits are enforced locally before a request leaves the machine, so that a runaway agent cannot exhaust a user's API quota or trip a provider's abuse detection. Limits are declared per operation in the manifest, tracked in Redis with a sliding window, and surfaced in the Control Center when an integration is throttled. When a limit is reached the operation fails with a distinct error class (`rate_limited`) rather than retrying silently, so that the planner can choose a different approach instead of waiting in a loop.

## Revocation

Disconnecting an integration performs, in order: revoke the token at the provider where the provider supports revocation, delete the token from the keychain, delete cached data derived from that integration, mark memory records sourced from that integration as orphaned (they remain, flagged, until the user decides whether to delete them), and remove the integration's operations from the planner's registry. Derived memory is not silently deleted, because a user may value a note they asked EXOMIND to remember more than they value the connection that produced it — but they are shown exactly what remains.

## What is deliberately not here

- **No scraping as a fallback.** If a service has no API and no user-authorized export, EXOMIND Connect does not read it by simulating a browser. Browser automation belongs to the Desktop Agent, under its own grants, and is never used to bypass an access control.
- **No shared service account.** Every integration is per-user. There is no EXOMIND-operated account that can read many users' data.
- **No silent re-consent.** When a provider adds a scope, the integration must be re-approved rather than upgraded in place.

## Open questions

- Whether a local-first model can make per-integration adapters cheap enough that a small team can maintain a useful set, or whether MCP servers will carry most of the long tail.
- How to represent an integration's data provenance in memory so that deleting the integration does not orphan facts a user still depends on.
- Whether provider-side audit logs are sufficient evidence for the user, or whether EXOMIND should maintain its own signed record of every outbound call.

## Related documents

- [Permission model](../security/permission-model.md)
- [Threat model](../security/threat-model.md)
- [Privacy principles](../security/privacy-principles.md)
- [Memory system](memory-system.md)
- [Execution engine](../architecture/execution-engine.md)
- [Integrations component status](../../integrations/README.md)
