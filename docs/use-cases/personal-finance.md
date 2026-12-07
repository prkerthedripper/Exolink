# Personal Finance — Read-Only Spending Summaries

> **Status:** Proposed design — not implemented.

This document describes a proposed personal-finance capability and, more importantly, the boundary around it. EXOMIND is not proposed as a payment system. The financial use case exists because "how much did I spend this month" is one of the clearest examples of a question whose answer lives across several applications and takes a person twenty minutes to assemble by hand.

## The scenario

A user is walking to a train. They press the button and ask:

> "How much have I spent this month, and is there anything I am paying for that I forgot about?"

The useful answer is not a single number. It is a total, a breakdown by category, and a short list of recurring charges with their dates and amounts — the sort of answer that requires reading two bank accounts and a credit card and noticing that a subscription renewed on the 3rd for the seventh month in a row.

## The boundary, stated first

Three prohibitions are design requirements rather than implementation details:

1. **EXOMIND does not move money.** No transfers, no bill payments, no trades, no purchases. These are not Level 1 or Level 2 actions with a confirmation dialog. The proposal is that they are absent from the tool surface entirely, because a voice channel that can initiate a payment is a fraud vector that no amount of confirmation dialogue fully closes.
2. **No plaintext banking credentials are stored anywhere in the system.** Where aggregation is used, the user authenticates with the provider directly, and EXOMIND receives a scoped, revocable access token. That token is held by Sentinel in the OS keychain or an equivalent secret store. It is never placed in a prompt, never written to memory, and never logged.
3. **The model does not see account numbers.** Transactions are normalized, and only the fields needed for categorization and summarization are passed to any model. Account identifiers are replaced with local aliases before inference.

If those three constraints make the feature less impressive, that is the intent. A financial assistant that cannot be talked into moving money is a better product than one that can.

## What the system would do

| Step | Subsystem | Action | Permission level | Data touched |
| --- | --- | --- | --- | --- |
| 1 | Pocket Interface | Capture the question | — | Audio |
| 2 | Core | Resolve the request: current calendar month, accounts the user has connected | 0 | Connection list |
| 3 | Connect | Pull transactions through the aggregation provider using a read-only token | 0 | Normalized transactions |
| 4 | Executor | Categorize, deduplicate transfers between owned accounts, total by category | 1 | Local numeric processing |
| 5 | Executor | Detect recurring charges across a rolling twelve-month window | 1 | Historical transactions |
| 6 | Core | Summarize: total, category breakdown, recurring list, notable changes | 1 | Summary text |
| 7 | Mobile Bridge | Speak a short summary; open the detail view in the Control Center | 1 | Result |
| 8 | Memory | Store the summary only, if the user has enabled financial memory | — | Summary, not transactions |

The distinction between steps 3 and 4 matters. Step 3 is where a third party is involved and where a breach of that third party would expose transaction history. Step 4 is local: categorization, arithmetic, and recurrence detection can run on the user's own machine, and the proposal is that they should, because sending a year of transactions to a language model to compute a sum is both expensive and unnecessary.

## Categorization and the honesty problem

Transaction categorization is a classification problem with a long tail. A coffee shop named after its owner may not contain the word "coffee." A refund from a retailer looks like an expense with a positive sign. A transfer between two accounts the user owns looks like both income and spending, and double-counting it is the most common way a spending total is wrong.

The proposal is that categorization uses three layers in order:

1. **Deterministic rules** for exact merchant matches the user has corrected before. Once the user reclassifies a merchant, that decision persists and is applied without model involvement.
2. **Merchant-category hints** from the aggregation provider, where available, treated as suggestions rather than truth.
3. **Model classification** only for what remains, with the model asked to choose from a fixed category list rather than invent one, and with the confidence surfaced in the detail view.

Every total presented to the user would be accompanied by a count of uncategorized transactions and an explicit "estimated" marker when that count is above zero. A summary that hides its own uncertainty turns a helpful number into a misleading one.

Recurring-charge detection is similarly heuristic: group by merchant, look for consistent amounts at roughly monthly or annual intervals, and require at least three occurrences before calling something a subscription. The output is presented as a list of candidates, not a claim.

## What could go wrong

| Failure | How it would appear | Proposed mitigation |
| --- | --- | --- |
| Stale data | The total omits the last four days because the provider syncs nightly | Show the data freshness timestamp with every answer; state the covered range in the spoken summary |
| Mis-categorization | Rent is filed under "shopping" and the total looks alarming | Category corrections persist as rules; uncategorized count is always shown |
| Double counting | A transfer between two owned accounts inflates both spending and income | Account-to-account matching by amount, date, and counterparty before totals are computed |
| Aggregator compromise | A third-party service is breached and reveals account history | Read-only scopes, token revocation, no credential storage by EXOMIND, and a plain statement in the privacy documentation that this risk is transferred, not eliminated |
| False confidence | A near-exact total is presented as exact | Estimated markers, freshness timestamps, and a visible list of what was excluded |
| Credential exposure | A token leaks into a log or a prompt | Tokens held outside model context; log redaction; prompt construction that has no path to secret material |
| Social engineering | Someone asks the device to "just check the balance" and then escalates | No financial action beyond reading exists to escalate to; Level 3 operations are not present |
| Shared-device disclosure | A spoken summary is heard by a passenger | Spoken output is summarized and rounded by default; detail requires unlocking the Control Center |

## A note on advice

The system would not give investment, tax, or credit advice. It reports what the transactions show. The line between "your subscription spending rose 40 percent since March" and "you should cancel these" is the line between an observation and a recommendation, and the proposal keeps the system on the observation side.

## What would have to exist

- **Connect** — a first-party integration with a licensed aggregation provider, OAuth-based, read-only scopes, with token refresh and revocation handled outside the model.
- **Sentinel** — secret storage in the OS keychain, prompt assembly that cannot reach secrets, and an audit log of every data pull with timestamp and scope.
- **Executor** — a local worker for categorization and arithmetic with no network access.
- **Memory** — an optional, clearly labeled summary store with per-record deletion and a default retention measured in months, not years.
- **Core** — a summarizer that is instructed to report uncertainty and the covered date range, and evaluated on whether it does.
- **Control Center** — a transaction detail view where corrections can be made, because the correction loop is what makes the categorization improve.

None of this exists, and the integration in particular is not a weekend project: aggregation providers require agreements, security review, and ongoing maintenance as bank interfaces change.

## Related documents

- [Integrations](../software/integrations.md)
- [Privacy principles](../security/privacy-principles.md)
- [Permission model](../security/permission-model.md)
- [Threat model](../security/threat-model.md)
- [Memory system](../software/memory-system.md)
- [Workflow diagram](../../assets/diagrams/use-case-finance.svg)
