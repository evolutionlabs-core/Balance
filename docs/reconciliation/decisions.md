# Design decisions

Decisions made while reviewing the reports. Each one overrides the reports until they are revised.

## D1. The engine does not deliver results

Decided 2026-12-17.

- The engine has no webhooks, endpoint registration, signing, delivery retries or event feed for clients to poll.
- How results reach the books is the host app's concern.

## D2. The engine is embedded and called in-process

Decided 2026-12-17. Replaces the event log and cursor reads first written under D1.

- The engine is a self-contained library with no dependency on Balance's models. Where it lives is D3.
- It runs inside the host app. No URL, no HTTP, no polling.
- The host passes bank lines and book items in. The engine returns decisions: auto-matches, suggestions and exceptions.
- The host stores the decisions and posts entries. In Balance that is `AccountingEngine.post`, in the same transaction as recording the match.

```
Balance                                   Engine (in-process)
bank lines + open invoices/bills  ──────▶ reconcile
                                  ◀────── decisions
record matches + AccountingEngine.post
(one transaction)
```

Removed from the design:

| Report | Removed |
|---|---|
| Level 1 | Public API, webhook dispatcher, delivery log, HMAC signing, outbox, section 4.3, pipeline step 7 "Deliver", the `pending_confirmation` handshake, client confirm and void calls |
| Level 2 | Requests per second as the load unit, webhook pool and dead-letter queue, ~5,250 deliveries/s, "decision → webhook delivered" target, "client endpoint down" failure, tenant API rate limits |

Why the handshake goes: the host records the match and posts its entries in one transaction, so there is never an engine-side match that the books have not accepted.

Kept: the algorithms, the matching pipeline steps 1 to 5, the rules that must always hold, and the edge case catalogue.

Level 2 changes meaning: the engine scales with the host's workers, measured as bank lines reconciled per second per process.

## D3. Build it as a module inside Balance first

Decided 2026-12-17.

- The engine starts as a namespaced module in Balance, shaped like `AccountingEngine`, not as a separate gem or service.
- Its boundary is kept so it can be split out later: plain data in, decisions out, no Active Record models, no database access, no reference to Balance classes.
- Balance-side code (loading snapshots, recording matches, posting) lives outside that namespace.
- Split it into its own package when a second app needs it.

## D4. Learning, replay, backfill and tolerances

Decided 2026-12-17.

| Topic | Decision |
|---|---|
| Weights | One shipped default set. Each workspace is then fitted on its own matches only. No workspace's data trains another's. |
| Replay | Each match stores the fields it was decided on, its scores, and the engine, model and rule versions. Full input snapshots are not stored. |
| Learning from an accepted suggestion | The payer's account is learned at once. A withholding tax rate is learned only after two consistent payments. |
| 90-day backfill | Suggest only, never auto-match, because some of those periods may be closed. |
| Tolerances | Per workspace, with shipped defaults. Only owners and admins can change them. |

## Deferred

State and candidates. Decided 2026-12-17 to come back to this later.

The question: where rules, learned weights and match history live, and how the engine gets the open items to match against.

A reviewer recommended the following. It is not accepted yet.

- The engine never writes. Balance passes in one snapshot: bank lines, open items fetched in one query, rules, tolerances and a versioned weights model.
- The engine returns decisions, each with the conditions that must still hold when it is recorded.
- Balance records each match in one transaction: lock, re-check the conditions, write the match, post through `AccountingEngine`.
- A batch job rebuilds the weights from Balance's match history as a new version.

Risks the reviewer found, which hold whatever is chosen:

- Two bank accounts can auto-match the same invoice at once. Lock the invoice and re-check before recording.
- `Invoices::Posting#record_payment!` raises `ActiveRecord::Rollback` inside a plain `Invoice.transaction`. Inside an outer transaction that rollback is ignored, so a payment can be saved without its journal entry.
- A retry that creates a new source row is posted twice. Derive the source id from the idempotency key.
