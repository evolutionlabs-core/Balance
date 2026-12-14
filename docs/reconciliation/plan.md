# Reconciliation engine: step-by-step plan

This plan builds on [`research.md`](research.md) (how the engine works), [`bank-transactions.md`](bank-transactions.md) (input 1, checked against a live Beerus run) and [`books.md`](books.md) (input 2).

- **Goal:** design a standalone engine: a pure Ruby core inside Balance, shaped like `AccountingEngine`.
- **Source-agnostic:** the core never sees Beerus.
  - Beerus Connect stands in for an open banking aggregator: users link their bank accounts through it, and Balance syncs their transactions.
  - Beerus is the first feed adapter. Another aggregator or a statement file is another adapter producing the same `BankLine`.
  - Anything Beerus-specific (NIP `session_id`, `world_id`, narration layout) stays in its adapter and fills generic fields.
- **Status:** a plan, not a spec. It becomes the starting draft for step 1 of the build process (spec + interview), then the mockups, then the build.
- **Defaults:** where the research left a question open, the plan picks a default and says why (§8). Every default can be overridden in the interview.

---

## 1. The engine in one picture

```
                 ┌────────────────────────── pure core: ReconciliationEngine ──────────────────────────┐
 Beerus / file   │                                                                                       │
 ──► [1 Store raw] ─► [2 Normalise] ─► [3 Group] ─► [4 Cascade: exact → rules → shortlist → score →    │
      (edge, writes)   (pure)           (pure)        assign → combinations] ─► [5 Decide] ─► decisions  │
                 │                         ▲                                                      │      │
                 │      Balance books ─► [Book items adapter] (edge, reads)                        │      │
                 └─────────────────────────────────────────────────────────────────────────────────│──────┘
                                                                                                   ▼
                                    [6 Record] (edge, the only writer; posts through AccountingEngine)
                                                                                                   │
                                    [7 Statement close] (pure check + edge lock) ◄─── cleared state ┘
```

- **Pure core** (`ReconciliationEngine`, no Active Record, no clock, no network):
  - `normalise(raw) → BankLine`
  - `group(lines) → BankEvents`
  - `decide(snapshot) → Decisions`
  - `close(statement) → CloseResult`
- **Edges** (thin, in Balance):
  - **Ingest:** stores raw records and canonical lines. The database unique index does the dedupe.
  - **Book items adapter:** reads invoices, bills, payments, expenses and journals into one `BookItem` shape.
  - **Recorder:** writes matches and events, and posts any entry through `AccountingEngine.post` / `.reverse`.
  - **Close:** writes the period lock.
- **Why this split:**
  - Decisions can be replayed, explained, dry-run and tested on snapshots: same input, same output.
  - Persistence stays transactional and in one place.
  - It mirrors `AccountingEngine`: pure validation, then one writer.

---

## 2. Data contracts (the engine's vocabulary)

All are immutable value objects (`Data.define`), like `AccountingEngine::Command`. Money is integer kobo plus a currency. Amounts are signed from the account's view: money in is positive.

| Contract | Fields | Built by |
|---|---|---|
| `RawRecord` | `source`, `feed_account_id`, `world_id`, `payload` (exact JSON), `content_hash`, `received_at` | Ingest edge |
| `BankLine` | `id`, `source`, `external_id`, `feed_account_id`, `sequence`, `status` (`pending`/`posted`/`removed`), `pending_external_id`, `amount_minor`, `currency`, `booked_on`, `value_on`, `description_raw`, `description_clean`, `counterparty` (`name`, `account_number`, `bank_code`), `references` (`session_id`, `bank_reference`, `tokens[]`), `channel`, `balance_after_minor`, `family_key` | `normalise` |
| `BankEvent` | `key`, `lines[]`, `principal` (one line or none), `charges[]`, `reversals[]`, `net_minor`, `kind` (`payment`/`charge_only`/`self_cancelled`/`transfer_leg`) | `group` |
| `BookItem` | `id`, `kind` (`cash_entry`/`open_invoice`/`open_bill`), `bank_account_id`, `direction`, `amount_open_minor`, `amount_total_minor`, `currency`, `document_date`, `due_date`, `cash_date`, `party` (`id`, `name`), `party_bank_accounts[]`, `references[]`, `group_id`, `status` | Book items adapter |
| `Rule` | `id`, `version`, `conditions` (counterparty / text / amount range / channel), `action` (`suggest_create` / `auto_create`), `target_account_id`, `party_id` | Rules edge |
| `Snapshot` | `workspace_id`, `bank_account_id`, `currency`, `events[]`, `items[]`, `rules[]`, `config`, `model`, `as_of` | Edge job, passed to `decide` |
| `Allocation` | `bank_line_id`, `book_item_id`, `amount_minor` | Core |
| `Proposal` | `allocations[]`, `differences[]` (`account_role`, `amount_minor`), `create` (rule-made entry, if any), `score`, `tier` | Core |
| `Decision` | `event_key`, `outcome` (`auto`/`suggest`/`open`/`self_cleared`), `proposals[]` (best first), `reasons[]`, `engine_version`, `model_version` | `decide` |
| `Reason` | `code` (e.g. `reference_exact`, `payer_account_known`, `amount_diff_is_fee`, `tie`, `capped`), `detail` | Core |

**Invariants the core guarantees**
- Each allocation's line, item and snapshot share a workspace, bank account and currency.
- Within one decision set, no book item and no bank line is allocated beyond its open amount.
- For each proposal, Σ allocations + Σ differences = the event's principal amount.
- `decide` never returns `auto` for a tie, for a capped search, or for rule output unless the rule is `auto_create`.

---

## 3. The pipeline, step by step

### Step 1. Store raw (edge, writes)

- **Input:** one sync page or file.
- **Does:**
  - Saves the exact payload with source, feed account, `world_id`, `content_hash` and received time.
  - File imports are also deduped by file hash.
- **Rules:**
  - Raw records are never updated or deleted.
  - A `world_id` change (Beerus reset) starts a new feed generation. Lines from two worlds are never mixed or matched together.
- **Done when:** re-sending the same page stores nothing new, and the stored payload equals the received payload byte for byte.

### Step 2. Normalise (pure) + dedupe (database)

- **Input:** a raw record. **Output:** canonical `BankLine`s.
- **One parser per source**, starting with Beerus. The rest of the engine never sees source formats.
- **Normalising:**
  - Amount sign and kobo are kept as Beerus sends them.
  - `booked_on` = the date part of `booked_at` in the bank's time zone. `value_on` = `value_date`.
  - `description_clean`: upper-cased, spaces collapsed, NIP boilerplate stripped (`NIP TRF FRM|TO name/bank/last12/`).
- **Extracting references:**
  - Invoice-like tokens `INV[-\s]?\d+` and bill tokens, normalised to `INV1045`.
  - The 12-digit session suffix and NUBANs are never read as references.
  - Same-bank `internal` lines take a second parser path: the payer's NUBAN sits in the narration.
- **`family_key`** (generic: set by the adapter, read by the core):
  - NIP lines: `session_id`.
  - Lines without one: `bank_reference`, scoped to the account and booked date (it is shared within a family).
- **Dedupe key:**
  - API sources: `(source, feed_account, external_id)`.
  - File sources: a fingerprint `(account, booked_on, amount, description_clean, occurrence index)`.
  - Enforced by a **unique index**. Duplicates are rejected, never inserted then deleted.
- **Sync changes:**
  - `modified` lines append a new version of the line; reasons are stored.
  - `removed` lines are marked `removed`, never deleted.
- **Continuity check:** `previous balance_after + amount = balance_after`, in `sequence` order.
  - A gap marks the account **not trusted**: matching still runs, but statement close is blocked until the gap is gone.
- **Done when:** the Beerus samples normalise to the expected lines:
  - The two `Snacks` lines stay two lines.
  - `INV1045 INV1046` gives two tokens.
  - Lines 7–9 share `family_key` with line 6.

### Step 3. Group bank lines into events (pure)

The cheapest big win from the Beerus run: collapse each family before matching the books.

| Family shape (by `family_key`) | Event kind | Treatment |
|---|---|---|
| Principal + charges (fee, VAT, stamp duty) | `payment` | The principal is matched to the books. Charges become a **create** proposal (Dr Bank charges / Cr Bank) with reason `charges_of_family` |
| Principal + charges + `REV/` lines netting to 0 | `self_cancelled` | Lines clear **each other**. No book match, no posting. Outcome `self_cleared` |
| Partial reversal (non-zero net) | `payment` | Suggest only, reason `partial_reversal` |
| Charges only (e.g. `charge` channel, no principal) | `charge_only` | Create proposal to bank charges |
| Same `session_id` on two of the workspace's feed accounts, opposite signs, equal principal | `transfer_leg` ×2 | Paired as one own-account transfer (§3 step 4, tier 0) |

- **Done when:**
  - Bank A's 33 lines become 18 events.
  - The failed ₦7,000 fuel transfer (lines 23–25 + 28–30) and the unknown-outcome ₦1,000 water bill (lines 27 + 31) are `self_cancelled`.
  - The ₦50,000 transfer to savings pairs with the Bank B line.

### Step 4. Cascade (pure, inside `decide`)

Each tier sees only the events the earlier tiers left unsettled.

**Book items are loaded once per snapshot** by the adapter (eligibility from `books.md` §5):
- posted, not void, not reversed
- `amount_open > 0`, uncleared
- same workspace and currency
- for cash entries, on the same GL bank account

**Pools are tried in order:**
1. **Pool A:** uncleared cash entries (payments, expenses, journals on the bank account).
2. **Pool B:** open invoices and bills.

Pool A goes first, so an existing payment is cleared rather than a second one created. That avoids the QuickBooks double count.

| Tier | What | Output |
|---|---|---|
| **0. Bank-internal** | Self-cancelled families, own-account transfer pairs (same `session_id`), charges | `self_cleared`, transfer proposal, charge create proposals |
| **1. Exact** | Event principal = item open amount **and** (reference token hits the item's number **or** payer `(bank_code, account_number)` is a known account of the item's party) **and** exactly one such item | Proposal, candidate for `auto` |
| **2. Rules** | User rules on counterparty, text, amount range, channel. They say *how to treat* a line (create an expense to account X), never *which* item it is | Create proposal (`suggest` unless the rule is `auto_create`). Never overrides a tier 1 hit |
| **3. Shortlist** | Union of three indexed passes over the remaining items: (A) same amount, item date in [bank date − 90, bank date + 20]; (B) amount within the fee tolerance, ±30 days; (C) reference token or party name token, ±180 days | ≤ a handful of candidates per event |
| **4. Score** | Per pair, features → summed log-weights (Fellegi-Sunter): amount exact / diff / diff-is-fee; date gap to document and due date; reference exact / fuzzy (edit distance 1); payer account known; name similarity (Jaro-Winkler on normalised names); direction (**veto** on mismatch) | `score` + feature list per pair |
| **5. Assign** | Optimal one-to-one assignment within each block (Hungarian; blocks are small). Then the **tie check**, both ways: an event whose best and second best are within margin `δ`, or an item wanted by two events within `δ` | Non-conflicting pairs; ties marked |
| **6. Combinations** | For events with no 1:1 fit: subsets of **one party's** open items summing to the principal (± fee tolerance), DP over kobo, cap of 25 items and a time budget. More than one fitting subset counts as a tie | 1:n proposals; `capped` reason if the cap was hit |

**Fee tolerance (for B-pass and differences):**
- Matches the bank's fee schedule exactly (₦10.75, ₦53.75, ₦50 stamp duty and their sums), **or** is ≤ ₦2,000 and ≤ 2% of the item.
- The difference becomes a `difference` line to **Bank charges**.
- Larger gaps become **partial** (amount below the item) or **overpayment** (above). Both are suggest only in v1.

### Step 5. Decide (pure)

| Condition | Outcome |
|---|---|
| Tier 0 self-cancel | `self_cleared` |
| Tier 1, unique, no veto, no difference | `auto` |
| Tier 1 with a fee difference | `suggest` in v1. Can become `auto` once measured (§6) |
| Tier 2 `auto_create` rule, no tier 1 hit | `auto` |
| Scored pair with calibrated probability ≥ `T_auto`, unique, not capped | `auto`. **Off in v1:** `T_auto` stays unset until labels exist |
| Scored pair ≥ `T_suggest`, or any combination | `suggest` |
| Otherwise | `open` (still searchable by hand) |

- **Every decision carries reasons:** tier, rule ID and version, top features with their weights, runner-up gap, `capped` if relevant, engine and model version.
- **Done when** the Beerus month gives these outcomes:

| Beerus line | Expected outcome |
|---|---|
| 2: ₦250,000 `INV-1042` | `auto` (reference + exact amount) |
| 3: ₦75,000 `INV 1044`, same bank | `auto` (internal-line parser) |
| 4: ₦180,000 `INV1045 INV1046` | `suggest`, 1:n over two invoices |
| 5: ₦50,000 from Ada, no narration | `suggest` if one ₦50,000 Ada invoice is open; `open` if there are two (tie) |
| 32: ₦98,500 `INV 1043` | `suggest`, ₦1,500 difference to Bank charges |
| 6–9: fuel + charges | Pool A expense if recorded, else rule or `open`; charges → create |
| 23–25 + 28–30 and 27 + 31: failed and unknown transfers | `self_cleared` |
| 14–17 and 22, with their Bank B lines | Transfer pairs (+ charges create) |
| 19 and 20: `Snacks` ×2 | Two separate events and matches; never collapsed |

### Step 6. Record (edge, the only writer)

- **One writer per bank account:** an advisory lock on the account id. Steps 2–5 can run in parallel.
- **Inside one transaction:**
  1. Re-check: lines unmatched, items still open with the same open amounts. On a change, drop the decision and re-run that event.
  2. Insert the `match` and its `allocations`, plus a `matched` event (actor = system or user, decision snapshot as JSON).
  3. **Kind B allocation:** post the payment through the existing builders (`InvoicePayment`, `BillPayment`) with the bank's GL account as the deposit account and the bank's booked date.
  4. **Differences and creates:** post through new `AccountingEngine` builders (`BankCharge`, `BankCreate`, `Transfer`). Never written directly.
  5. Mark the cleared state on the book items the match touches.
- **Idempotency key:** `(event key, item ids, decision id)`. A retry posts nothing twice.
- **Undo:** append a `voided` event, reverse every entry the match posted with `AccountingEngine.reverse`, clear the cleared state, and send the event back to the queue. Blocked if a touched item is in a reconciled period: the fix goes in the open period.
- **Done when** recording tests assert the accounts, debit and credit amounts, workspace, persistence result and reversal behaviour (STYLE.md, Tests).

### Step 7. Bank changes its mind

Beerus never emits these today (`bank-transactions.md` finding 14), so they are built against synthetic fixtures.

| Change | Handling |
|---|---|
| Pending line matched, then posted (`pending_external_id` set) | Move the match to the posted line. Same amount → keep; changed → void + back to review |
| Pending line removed, no successor | Void the match, back to review, with reason `bank_removed` |
| Posted line `modified` (description, reference, counterparty) | Keep the match; re-run the decision in shadow; flag for review if it would now differ |
| `world_id` changed | Freeze all matches on the old world; nothing auto until a person confirms the new feed |

- **v1:** pending lines are shown, never matched. Tentative matching comes after the posted path is proven.

### Step 8. Statement close (pure check, edge lock)

- **Input:** bank account, period end, statement closing balance. Beerus gives end-of-day balances for completed days only, so the latest closable date is yesterday.
- **Check:** `opening (last close) + Σ cleared in period = statement closing`, plus the continuity check from step 2.
- **Can't reach zero:** post a flagged adjustment to **Reconciliation adjustments** through `AccountingEngine`, or leave the period open.
- **Finish:** cleared items become `reconciled` and locked. A close record stores who, when, balances and the item set.
- **Undo:** the latest close only, with a reason. The lock can sit beside `ledgers.closed_through` or advance it; the spec decides which.

### Step 9. Learning loop (later phase)

- **Labels:** every accept, reject, undo and "find other match" is a label. They are stored with the decision snapshot.
- **What is learned:**
  1. **Payer accounts:** an accepted match teaches `party ↔ (bank_code, account_number)`. This feeds tier 1 straight away and needs no model.
  2. **Rule suggestions:** repeated creates with the same counterparty and account prompt "save as rule?".
  3. **Weights:** re-estimate m/u from labels (then EM on unlabelled pairs). Calibrate (Platt first) and set `T_auto` where held-out precision ≥ 0.99.
- **Audits:** a sample of auto matches is shown for review, to measure live precision.

---

## 4. Where it lives in Balance (shape only)

| Piece | Location | Follows |
|---|---|---|
| Pure core | `app/services/reconciliation_engine/` (`normalise`, `group`, `decide`, `close`, `tiers/`, `features/`, value objects) | `AccountingEngine` module layout |
| Parsers | `reconciliation_engine/parsers/beerus.rb` | One class per source |
| New posting builders | `accounting_engine/builders/bank_charge.rb`, `bank_create.rb`, `transfer.rb` | `Builders::Base` |
| Tables | `bank_raw_records`, `bank_lines`, `bank_line_versions`, `reconciliation_matches`, `reconciliation_allocations`, `reconciliation_match_events`, `reconciliation_rules`, `statement_closes`, `party_bank_accounts`, `bank_feed_accounts` (GL account ↔ `acc_…`) | Existing kobo and reversal columns |
| Jobs | `BankSyncJob` → ingest; `ReconcileAccountJob` → snapshot, `decide`, record auto outcomes | Shallow jobs, `_later` / `_now` |
| HTTP | Resources, not verbs: `matches` (create = accept, destroy = undo), `suggestions`, `statement_closes`, `rules` | STYLE.md, Rails resources |

Two Balance gaps (`books.md` §6) must be filled before the books side works end to end:
- the GL account ↔ feed account link
- cleared state on book items

Payer bank accounts, credits and transfers come in later pieces.

---

## 5. Build order (pieces)

Each piece is small, ships with its tests, and leaves the app working. The pure core comes first, tested on Beerus fixtures, before any table or screen.

| # | Piece | Depends on | Done when |
|---|---|---|---|
| 1 | Value objects + `normalise` (Beerus parser, reference extraction, `family_key`) | — | Beerus samples → expected `BankLine`s (§3 step 2) |
| 2 | `group` (families, self-cancel, charges, transfer pairing) | 1 | 33 + 5 lines → expected events (§3 step 3) |
| 3 | Book item contract + fixtures; `decide` tiers 0–1 + decide step | 2 | Lines 2, 3, 14–17, 22, 23–31 decided as in §3 step 5 |
| 4 | Shortlist + score + assign + tie check | 3 | Line 5 tie case; property tests (no double use; same input → same output; no cross-scope pairs) |
| 5 | Combinations + fee tolerance + differences | 4 | Lines 4 and 32 as in §3 step 5; cap reported as `capped` |
| 6 | Ingest edge: raw + lines tables, unique index, versions, continuity, feed-account link | 1 | Re-sync stores nothing new; `Snacks` stays two rows; gap blocks close |
| 7 | Book items adapter + cleared state on book items | 3 | Adapter output equals fixtures built from real invoices, bills, payments, expenses and journals |
| 8 | Recorder + new builders + undo by reversal | 5, 6, 7 | Accounting tests: accounts, amounts, workspace, reversal; idempotent retry |
| 9 | `ReconcileAccountJob` (auto outcomes only), per-account lock | 8 | Full Beerus month runs end to end in test |
| 10 | Review queue screens (after mockups): suggestions, accept/reject, find other, create, transfer, exclude | 9 | System tests on the mocked flows |
| 11 | Rules (suggest by default) | 10 | Rule never beats a tier 1 hit |
| 12 | Statement close + lock + undo latest | 8 | Beerus end-of-day balance closes to zero |
| 13 | Learning: payer accounts, rule prompts, labels store | 10 | A second payment from Ada's account goes tier 1 |
| 14 | Pending / modified / removed handling | 8 | Synthetic fixtures for each row of §3 step 7 |
| 15 | Calibration + `T_auto` for scored matches; audit sampling | 13 | Held-out precision ≥ 0.99 on accumulated labels |

**Gaps in Beerus to test synthetically, or to ask the Beerus authors for:**
- pending lines
- modified and removed lines
- value-date drift
- batched settlements
- multi-currency
- stamp duty charged to the receiver (EMTL)

---

## 6. How we will know it works

- **Golden month:**
  - The Beerus run in `samples/beerus/`, plus a matching set of invoices and bills (INV-1042 … INV-1046, rent, fuel).
  - Every piece replays it and diffs the decisions.
- **Property tests:**
  - No item or line over-allocated.
  - Σ allocations + differences = principal.
  - Deterministic.
  - Nothing crosses workspace, account or currency.
- **Metrics** (logged per run from piece 9): auto rate, suggestion acceptance, undo rate of auto matches (a precision proxy), open queue size, time to clear.
- **Gate for widening `auto`:** measured precision ≥ 0.99 on audits and labels for that tier.

---

## 7. Flows to mock next (build process, step 2)

1. **Bank feed queue:** events with outcome, reasons and best proposal. Accept, reject, find other.
2. **Fee-short match:** ₦98,500 against INV 1043, with the ₦1,500 difference shown and editable.
3. **One payment, many invoices:** ₦180,000 across INV 1045 + 1046, allocation editable.
4. **Nothing to match:** create an expense (and save it as a rule), transfer, or exclude.
5. **Transfer pair** across Bank A and Bank B.
6. **Undo a match:** what gets reversed is shown before confirming.
7. **Statement close:** opening, cleared, closing, difference → finish and lock.
8. **Connect a feed to a GL bank account.**

---

## 8. Defaults chosen (open questions from `research.md` §16)

| Question | Default | Why |
|---|---|---|
| Engine boundary | Pure core = normalise (2), group, cascade and decide (3–6), close check. Writes at the edges (1, 7, lock) | Replayable and testable. Same split as `AccountingEngine` |
| Who owns dedupe | Core computes the key; the database unique index enforces it | Deck decision 3 |
| v1 book items | Pool A: invoice payments, bill payments, expenses, journal lines on bank accounts. Pool B: open invoices and bills | What Balance has today. Credits and deposit groups come later |
| Starting weights | Hand-set m/u priors; scoring is **suggest only** | No labels yet. "Automatic" must be a measured promise |
| `auto` in v1 | Tier 0, tier 1 (unique, exact amount), `auto_create` rules | Deterministic, explainable |
| Fee tolerance | Exact bank fee sums, or ≤ ₦2,000 and ≤ 2%; difference to Bank charges | Covers observed NIP fees and the ₦1,500 case |
| Difference accounts | Bank charges, Reconciliation adjustments; FX later | NGN only in v1 |
| Combination cap | 25 items, one party, 200 ms budget; multiple fits = tie | Deck decision 9 |
| Rules | After exact, before scoring; suggest by default | Deck decision 12 |
| Pending lines | Shown, not matched, in v1 | Beerus never emits them; prove the posted path first |
| Close | Latest period undo only; adjustments flagged | Zoho/QuickBooks practice; deck decision 14 |
| Explanation | Decision snapshot JSON on every match event, kept forever | Audit and learning labels |
| Tie margin `δ` | 2 log-weight points (about 4× likelihood) | Conservative start; tune on labels |
