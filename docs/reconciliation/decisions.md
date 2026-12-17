# Design decisions

Decisions made while reviewing the reports. Each one overrides the reports until they are revised.

## D1. The engine does not deliver results

Decided 2026-12-17.

- The engine reconciles and records its decisions. It does not push them anywhere: no webhooks, no endpoint registration, no signing, no delivery retries.
- Every decision is appended to the engine's own ordered event log, in the same transaction as the match.
- Clients read that log by cursor ("everything after event N") and call back to confirm or void a match.
- Getting results into a client's books is the client's concern. For Balance, a job reads the log and posts through `AccountingEngine`.

Removed from the design:

| Report | Removed |
|---|---|
| Level 1 | Webhook dispatcher, delivery log, HMAC signing, section 4.3, pipeline step 7 "Deliver" |
| Level 2 | Webhook dispatcher pool, dead-letter queue for webhooks, ~5,250 deliveries/s, "decision → webhook delivered" target, "client endpoint down" failure |

Kept:

- The two-phase handshake: a match stays `pending_confirmation` until the client confirms or voids it.
- Idempotency keys on every write.
- The event log, now read by clients instead of feeding a dispatcher.

Trade-off: a result reaches the client only as fast as the client reads, so latency is set by the client's poll interval.

Open: does a client call the engine over HTTP, or load it in-process as a library?
