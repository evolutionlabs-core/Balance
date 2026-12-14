# Reconciliation engine: edge cases

Every case the engine must handle, with the required behaviour. It is source-agnostic: "the feed" means any adapter (Beerus Connect today).

**Outcomes used below**

| Outcome | Meaning |
|---|---|
| **auto** | Matched and recorded with no person |
| **suggest** | Proposal shown to a person, with reasons |
| **open** | No proposal; the line waits in the queue, searchable by hand |
| **self** | Bank lines clear each other; nothing posted to the books |
| **block** | The step refuses and says why; nothing is written |
| **flag** | Recorded, plus a visible warning on the account |

**Rules that apply to every case**
- **R1.** Auto requires: exact amount, one candidate, no tie, no veto, no cap hit.
- **R2.** A wrong match costs more than a missed one. When in doubt: suggest, never auto.
- **R3.** Nothing is edited or deleted. Undo = void event + `AccountingEngine.reverse`.
- **R4.** Every comparison is scoped to one workspace + one bank account + one currency.
- **R5.** Every decision stores its reasons.

---

## A. Feed and ingest

| ID | Case | Required behaviour |
|---|---|---|
| A1 | Same sync page delivered twice | Unique index rejects the repeats. No new rows |
| A2 | Same line arrives in two different syncs | Deduped on `(source, feed_account, external_id)` |
| A3 | Two legitimate identical lines (same amount, date, text, payer) | Two lines, two matches. Never collapsed |
| A4 | File source with no line IDs | Fingerprint + occurrence index; same file re-imported → no new rows |
| A5 | Same statement file imported twice | Rejected at file level by content hash |
| A6 | Cursor reset / feed generation changes (`world_id`) | New generation. Auto off for the account until a person confirms; old matches kept |
| A7 | Line `modified` (description, reference, counterparty) | New line version. Keep the match; re-decide in shadow; flag if the decision would differ |
| A8 | Line `modified` with a new amount | Void the match, back to review |
| A9 | Line `removed`, unmatched | Mark removed; leave the queue |
| A10 | Line `removed`, matched | Void the match (reason `bank_removed`), reverse its postings, back to review |
| A11 | Pending line | Shown, not matched (v1) |
| A12 | Pending → posted, link present | The posted line is new; matched normally |
| A13 | Pending → posted, link missing | Same as A12. The pending line is removed when the feed says so |
| A14 | Pending never posts | Removed by the feed; nothing to undo (v1 never matches pending) |
| A15 | Running-balance gap (`prev + amount ≠ balance_after`) | Flag. Matching continues; month end blocked until the gap is closed |
| A16 | Lines out of order across pages | Order by `sequence`, then booked time. Continuity checked after the sync completes |
| A17 | History window shorter than the books (feed starts mid-period) | First period opens at the feed start date with an opening balance from the feed. Earlier book items stay uncleared, excluded from close |
| A18 | Line dated before the workspace's books start | Shown, never auto. Suggest create in an opening-balance context only |
| A19 | Line dated in a closed ledger period | Matching allowed. Any posting goes to the first open date; reason `period_closed` |
| A20 | Booking time near midnight in another time zone | `booked_on` = date in the bank's time zone, never UTC |
| A21 | Value date ≠ booking date | Close uses booking date. Matching scores both |
| A22 | Weekend or holiday posting | No special case; date windows cover it |
| A23 | Zero-amount line | Stored, excluded from matching and close |
| A24 | Very large amount | Kobo in `bigint`. No floats anywhere |
| A25 | Line currency ≠ bank account currency | Block the line; flag the account |
| A26 | Same bank account linked twice in one workspace | Block the second link |
| A27 | Same bank account linked by two workspaces | Allowed; fully separate lines and matches (R4) |
| A28 | Consent expired / token revoked | Sync stops; flag "reconnect". Nothing deleted. Resync from the cursor on reconnect |
| A29 | Account closed at the bank | Sync stops; account flagged closed; history kept |
| A30 | Access token only in the browser session (Balance today) | Background sync impossible. Token must be stored encrypted per workspace before piece 6 |
| A31 | Sync fails half way | Raw records written so far stay. Cursor saved only after the page is fully stored |

## B. Bank-side structure

| ID | Case | Required behaviour |
|---|---|---|
| B1 | Transfer with separate fee, VAT, stamp duty lines | Grouped by `family_key`. Principal matched to the books; charges → suggest create to Bank charges |
| B2 | Fee netted into the amount (no separate line) | Principal ≠ invoice. Difference rule (C8) applies |
| B3 | Failed transfer + full reversal, same period | **self**. Nothing posted |
| B4 | Failed transfer + reversal in a later period | **self** once both exist. Until then the debit is open. Close of the first period counts the debit as an uncleared bank line (timing difference) |
| B5 | Reversal whose original is before the feed history | Open, reason `original_not_in_feed`; person decides |
| B6 | Partial reversal (net ≠ 0) | Suggest, reason `partial_reversal` |
| B7 | Fees reversed but principal not | Charges family nets to zero → **self** for the fee lines; principal matched normally |
| B8 | Timeout, outcome credited (no reversal) | Normal debit. If the books hold the payment as "failed", suggest only |
| B9 | Refused transfer (no line at all) | Nothing to reconcile. A book payment for it stays uncleared and shows at close |
| B10 | Own transfer, both accounts linked | Pair on `family_key` + opposite signs + equal principal. Suggest create one transfer entry; both lines clear against it. Auto once proven |
| B11 | Own transfer, other account not linked | One line. Suggest create transfer to the chosen GL account |
| B12 | Own transfer, legs on different days | Pair within ±5 days on amount + key; suggest |
| B13 | Transfer between two workspaces' accounts | Never paired across workspaces (R4). Each side matched in its own books |
| B14 | Stamp duty / EMTL charged on an inflow (receiver) | Charge line → suggest create to Bank charges; principal matched normally |
| B15 | Interest credit | Rule-driven create to Interest income |
| B16 | Withholding tax on interest | Separate charge line → create to WHT receivable |
| B17 | Card / POS settlement batch net of fees | One line for many sales. v1: suggest create to Clearing; later: ingest the settlement report as its own source |
| B18 | Cash deposit / withdrawal, no counterparty | Matched on amount + date only; never auto |
| B19 | Cheque | Matched on amount + cheque number token |
| B20 | Direct debit / standing order | Same amount monthly → rule suggest; tie if two open bills match |
| B21 | Loan disbursement / repayment | Rule-driven create to the loan account |
| B22 | Chargeback / bank recall weeks later | New debit line. Suggest: reverse the original match, or create to Disputes |
| B23 | Bank error, later corrected by the bank | Both lines → **self** when they net to zero within a window |

## C. Books side

| ID | Case | Required behaviour |
|---|---|---|
| C1 | Payment already recorded by hand (pool A) | Clear it. Never create a second payment |
| C2 | Recorded payment with wrong amount | Suggest, showing the difference. Person corrects by reversal |
| C3 | Recorded payment with wrong date (outside window) | Pass C (reference/party) finds it; suggest |
| C4 | Recorded payment on the wrong bank account | Not a candidate (R4). Line stays open; "find other" searches all bank accounts and offers a move by reversal |
| C5 | Partial payment | Allocate the line amount; invoice stays open with the residual. Suggest |
| C6 | Second partial payment | Compared against the residual, never the original total |
| C7 | Overpayment | Apply the invoice in full; excess → customer credit. Suggest |
| C8 | Short payment, gap within fee tolerance | Apply in full; gap → Bank charges. Suggest (auto once measured) |
| C9 | Short payment, customer deducted withholding tax | Gap = the customer's WHT rate × invoice → WHT receivable, not Bank charges. Suggest; rate learned per customer |
| C10 | Short payment, unexplained | Partial (C5). Never written off silently |
| C11 | Money before any invoice (prepayment) | Suggest create customer credit. Applied when the invoice exists |
| C12 | One payment, several invoices, reference names them | Allocate per reference; amounts must sum. Suggest |
| C13 | One payment, several invoices, no reference | Combination search on that customer only, cap 25; one fitting subset → suggest; several → open (tie) |
| C14 | Several payments, one invoice | Each line allocates part; residual tracked. Suggest |
| C15 | Invoice net of a credit note | Combine invoice + credit note as one candidate set. Suggest |
| C16 | Refund to a customer | Outflow matched to customer credit or credit note; never to a bill |
| C17 | Bill paid in instalments | As C14, outflow side |
| C18 | Two open invoices, same customer, same amount (retainer) | Tie → open, unless a reference picks one. Opt-in rule "oldest first" may suggest |
| C19 | Same amount, same day, two customers | Payer account or name decides; else tie → open |
| C20 | Third party pays (director, parent company, agent) | Name mismatch. Reference hit → suggest. Accepting teaches the payer account for that customer |
| C21 | One payer account pays for many customers (agent, POS operator) | Payer account maps to several parties → not used as an exact key; reference or amount needed |
| C22 | Reference points to the wrong invoice (typo) | Amount disagrees → suggest the reference's invoice and the amount's invoice; never auto |
| C23 | Reference to an already paid invoice | Not a candidate. Suggest customer credit (possible duplicate payment) |
| C24 | Reference to a draft invoice | Not a candidate. Open, reason `draft_referenced` |
| C25 | Invoice voided after match | Void blocked while matched; person undoes the match first |
| C26 | Invoice amount edited after a partial match | Residual recomputed; existing allocations kept; over-allocation blocked |
| C27 | Item in a locked period | Can be cleared. Corrections post in the open period |
| C28 | Expense entered against the wrong payment account | Not a candidate (R4). Person reverses and re-enters |
| C29 | Payroll: one debit, many employees | Match to one payroll journal on the bank account (pool A) |
| C30 | Tax remittance (VAT, PAYE) | Rule-driven create to the tax liability |
| C31 | Owner's drawings / personal spend on a business account | Create to Drawings, or exclude |
| C32 | Foreign-currency invoice, NGN payment | v1: open, reason `currency`. Later: apply at the bank rate, difference to FX gain/loss |
| C33 | First-time payer, no reference | Amount + date + name only. Suggest at best |
| C34 | Customer pays from a new bank account | Name + reference decide; accepting adds the account |
| C35 | Duplicate invoice raised by mistake | Tie (C18). Person picks; the other is voided by the user |

## D. Matching and decision

| ID | Case | Required behaviour |
|---|---|---|
| D1 | Direction mismatch (inflow vs bill) | Hard veto. Never a candidate |
| D2 | Best and second best within margin δ | Tie → open with both shown |
| D3 | One item wanted by two lines | Neither auto; both suggest with reason `contested` |
| D4 | Combination search hits the cap or time budget | Open, reason `capped`. Never shown as "no match" |
| D5 | Several subsets fit | Tie → open |
| D6 | Rule says create, but an exact match exists | Exact wins. Rule ignored for that line |
| D7 | Two rules match one line | Lower priority number wins; equal priority → suggest both |
| D8 | Rule edited after it fired | New rule version. Past matches keep the old version ID |
| D9 | Rule never fires for 90 days | Flag as stale |
| D10 | Amount within tolerance but reference strong | Suggest with the difference line |
| D11 | Reference token inside a NUBAN or session ID | Not a reference (adapter strips them first) |
| D12 | Reference variants (`INV-1042`, `INV 1042`, `inv1042`) | Normalised to one token |
| D13 | New book item arrives after the line (invoice raised late) | Re-run open lines in that block only |
| D14 | Same input run twice | Same decisions (deterministic) |
| D15 | Model or weights changed | Never re-decides recorded matches. Applies to open lines only |

## E. Recording and concurrency

| ID | Case | Required behaviour |
|---|---|---|
| E1 | Engine auto-matches while a person accepts the same line | Per-account lock; second writer re-checks and fails cleanly; UI shows the current state |
| E2 | Item paid elsewhere between decide and record | Re-check fails; decision dropped; line re-decided |
| E3 | Crash mid-record | One transaction: all or nothing |
| E4 | Retry of a recorded decision | Idempotency key → no second posting |
| E5 | Posting rejected (missing account, closed period) | Match not recorded; line open with the rejection reason |
| E6 | Undo a match | Void event, reverse every posting, clear state removed, line back to the queue |
| E7 | Undo a match that a later partial depends on | Undo allowed; later allocations keep their amounts; residual recomputed |
| E8 | Undo a match inside a reconciled period | Block. Fix in the open period |
| E9 | Re-match after undo | New match row; history shows both |
| E10 | User excludes a line | Recorded as an exclusion with a reason; reversible; excluded lines are not in close |

## F. Month end

| ID | Case | Required behaviour |
|---|---|---|
| F1 | Statement balance for today requested | Block. Only completed days |
| F2 | Difference ≠ 0 | Cannot lock. Options: find the item, or post a flagged adjustment |
| F3 | Continuity gap in the period (A15) | Block close |
| F4 | Book items cleared but booked in another period | Counted by clear date ≤ period end; listed as timing differences |
| F5 | Outstanding cheques / deposits in transit | Uncleared items listed; they don't block the lock when the difference is 0 |
| F6 | Bank line in the period still open (unmatched) | Shown; the difference reveals it; close blocked unless matched, created or adjusted |
| F7 | Late bank line dated inside a locked period | Accepted. Its posting goes to the open period; flag on the locked period |
| F8 | Undo a close | Latest close only, with a reason |
| F9 | First close after linking mid-month | Opening balance = feed balance at the start date (A17) |

## G. Safety and tenancy

| ID | Case | Required behaviour |
|---|---|---|
| G1 | Candidate from another workspace | Impossible by query scope (R4); property-tested |
| G2 | Feed account not linked to a GL bank account | Lines stored; matching blocked until linked |
| G3 | GL bank account changed for a feed | Applies to new matches only; old matches unchanged |
| G4 | User without permission accepts a match | Block (authorisation at the controller) |
| G5 | Audit of an auto match | Decision snapshot shows tier, reasons, versions and actor |

---

## Open for the interview

These need a business answer, not an engineering one:
1. Fee tolerance values (C8): ₦2,000 / 2% default.
2. WHT handling (C9): per-customer rate, and which account.
3. Retainers (C18): allow the opt-in "oldest first" rule?
4. Card/POS settlements (B17): in scope for v1?
5. Foreign currency (C32): v1 or later?
6. Opening balance when linking mid-period (A17, F9): from the feed or from the user?
