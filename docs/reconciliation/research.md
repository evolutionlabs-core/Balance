# How to build a reconciliation engine

Research notes, independent of Balance. Grounded in the December 2026 deck
"A reconciliation engine" and checked against public sources (listed at the end).
Purpose: a full mental model of the engine and its flows before any planning.

---

## 1. What the engine does

- **Job:** link every bank line to the books.
  - Sure → match automatically.
  - Likely → suggest to a person, with reasons.
  - Unclear → leave open, still searchable.
- **Two separate jobs** (deck decision 1; QuickBooks, Zoho, NetSuite, Xero all separate them):
  - **Feed matching** (daily, one bank line at a time): clears items.
  - **Statement close** (monthly, one statement at a time): proves opening + cleared = statement closing, then locks.
  - A match *clears* a ledger item; the close only reads cleared state. Close never matches.
- **Core asymmetry:** a wrong match costs more than a missed one. Every design choice leans towards precision.
- **Same shape as record linkage** in statistics (Fellegi & Sunter 1969): *block → compare → decide*. Most of the theory transfers directly.

---

## 2. Vocabulary and data model

### Entities

| Entity | What it is | Mutable? |
|---|---|---|
| **Raw bank record** | Exactly what the bank/aggregator sent (payload, source, received_at) | Never |
| **Bank line** | Cleaned, one canonical format, derived from raw record(s) | Status only |
| **Open item** | Something in the books expecting cash: invoice, bill, payment, journal line on the bank account, transfer leg | Owned by the books |
| **Candidate** | A (bank line, open item) pair surfaced by blocking | Ephemeral |
| **Proposal** | Engine output: one bank line set ↔ one item set, score, tier, reasons | Ephemeral until recorded |
| **Match** | Recorded link between ≥1 bank lines and ≥1 items, plus any difference entries | Append-only |
| **Match event** | `matched`, `voided`, `moved`, `released`: the history of a match | Append-only |
| **Difference** | Residual amount (fee, FX, rounding, unknown), posted to a named account | Posted entry; fixed by reversal |
| **Rule** | User-defined condition → action (suggest/auto, target account/contact) | Versioned |
| **Statement / period** | Account, date range, opening and closing balance, state | Locked when finished |

### Money and time

- Money in **integer minor units** plus a currency code. Never floats (Stripe, TigerBeetle, Square).
- **Signed amounts from the account's view:** money in is positive, money out negative. Normalise every source to this.
- **Two dates per line:**
  - **booking date:** when the bank posted it. Used for statements and close.
  - **value date:** when funds were available. Often better for matching.

### Bank line lifecycle (feed matching)

```
            ┌──────────── undo ────────────┐
            ▼                              │
 new ──► suggested ──► matched ────────────┤
  │          │     ├─► created (new entry) ┤
  │          │     ├─► transfer            ┤
  │          │     └─► excluded ───────────┘
  └──────────┴──► open (no confident candidate, still searchable)
```

### Ledger item lifecycle (statement close)

```
 uncleared ──(a match clears it)──► cleared ──(period finished)──► reconciled 🔒
```

### Pending lines (deck decision 4)

```
 pending P1 ──(tentative match)──► item
    │
    ├─ bank posts it as T9 ──► match moves to T9 ──► re-checked
    │                                   └─ amount changed? ──► back to review
    └─ bank removes it ──► match released to the review queue (never silently deleted)
```

---

## 3. The pipeline

Every bank line takes the same seven steps (deck p.4).

| # | Step | Writes? | Output |
|---|---|---|---|
| 1 | **Store raw** | yes (ingest) | Immutable raw record |
| 2 | **Clean up** | yes (ingest) | Canonical bank line, deduplicated |
| 3 | **Shortlist** (blocking) | no | Candidates per line |
| 4 | **Score** (compare) | no | Feature vector + score per pair |
| 5 | **Pick best** (assignment) | no | Non-conflicting proposals |
| 6 | **Decide** | no | auto / suggest / open, with reasons |
| 7 | **Record** | yes (only writer) | Match + events + difference entries |

- **Steps 3–6 are a pure function:** `(bank lines, open items, rules, model, config) → decisions`.
  - Deterministic: same inputs give same outputs. Results can be replayed, explained, tested on snapshots and dry-run (Blnk offers `is_dry_run`).
- **Step 7 is the only writer.** It re-checks state inside a transaction: the line is still unmatched and the items still open (optimistic check). It also writes an explanation record.
- **Run triggers:** new or changed lines (incremental), new or changed open items, a rule change, a manual "rerun".
  - Only open lines are reconsidered.
  - Recorded matches are never re-decided by the engine. Only a person or a bank change undoes them.

---

## 4. Ingest: store raw, then clean up (steps 1–2)

### Sources

- **Aggregator APIs** (Plaid-style): cursor sync with `added / modified / removed`, plus a pending/posted status.
- **Bank files:**
  - ISO 20022 **CAMT.053** (statement) and **CAMT.052/054** (intraday and notifications)
  - SWIFT **MT940/942**
  - **BAI2** (US)
  - **OFX/QFX**
  - **CSV**
- Each source gets its own **parser**, which outputs canonical lines. The engine never sees source formats.

### Store raw (decision 2)

- Persist the exact payload, source, account, received_at, and a content hash.
- This lets you re-parse after fixing a parser, audit what the bank said, and debug disputes.

### Canonical bank line fields

- **Identity:** `account_id`, `source`, `external_id`, `pending_external_id`
- **Status:** `pending | posted | removed`
- **Money and dates:** `amount_minor` (signed), `currency`, `booked_on`, `value_on`
- **Text:**
  - `description_raw`
  - `description_clean`: upper-cased, whitespace-collapsed, bank boilerplate stripped
  - `counterparty_name`, `counterparty_account`
- **References:** `references[]`, extracted tokens such as invoice numbers, end-to-end IDs and `AcctSvcrRef`
- **Lineage:** `raw_record_id`

### Deduplication (decision 3: blocked by the database, never deleted)

- **Unique key, in priority order:**
  1. The provider's stable transaction ID.
  2. A bank reference such as CAMT `AcctSvcrRef`. It is *optional and not guaranteed unique* in the standard (SAP), so trust it per bank only.
  3. A fingerprint: `(account, booked_on, amount, normalised description, occurrence index)`.
- The **occurrence index** matters: two identical coffees on one day are two real lines.
  - Number the identical lines within a single import, so that re-importing the same file produces the same keys.
- **Re-importing a whole statement file** is a known failure (Oracle community). Dedupe at file level by hash and statement ID, as well as at line level.
- **Duplicates are rejected by a unique index**, never inserted and then deleted.

### Pending → posted (decision 4)

- The Plaid model: the pending ID arrives in `removed`, and the posted line arrives in `added` with `pending_transaction_id`, possibly on a different page of the same sync.
- **Engine rules:**
  - Apply `removed` and `added` together.
  - If the posted line names a pending line with a match, **move the match** to the posted line and re-check it. A changed amount sends it back to review.
  - If the pending line vanishes with no successor, **release the match to the review queue**. Never delete silently.
  - The link can be missing (Plaid: "rare cases"). Fall back to fuzzy re-pairing by amount, date and description. A re-pair is never automatic if ambiguous.
- Pending lines usually last 1–5 business days, rarely up to 14.
- **Only posted lines count at statement close.**
- Modern Treasury calls this **tentative reconciliation**:
  - Matching to pending lines gives intraday visibility.
  - The item isn't *completed* until the line posts.

---

## 5. Matching: sure things first (deck decision 5)

A **cascade**. Each tier only sees what earlier tiers could not settle. Cheap and certain runs first; uncertain and costly runs last.

| Tier | Method | Default action |
|---|---|---|
| 1 | Same reference **and** same amount (exact keys) | Auto, if unique |
| 2 | User's bank rules | Suggest (auto only if the user opts in) |
| 3 | Scored similarity per pair | Auto / suggest / open by calibrated score |
| 4 | Best overall fit across all lines (assignment) | Resolves conflicts from tier 3 |
| 5 | Combinations: one payment ↔ many items, and the reverse | Suggest, or auto if unique and within the cap |
| 6 | A person decides | Review queue |

**Evidence for the cascade:**
- **NetSuite:**
  - It runs fixed system rules in order: transaction number + amount, then a 3-day rule, then a 90-day amount/date rule.
  - Custom rules are user-orderable.
  - Ambiguity means "cannot choose", so the line is matched manually.
- **Xero:** bank rules, matching logic and memorisation come first. Its ML predicts contact and account only for what's left.

**Rules (decision 12):**
- Rules **suggest by default** and **never beat an exact match**.
- A rule says *how to treat* a line, for example "Fuel station → Expense: Fuel". It does not say *which* open item the line is.
- A rule that hasn't fired in a long time is a smell. Modern Treasury auto-deactivates rules with no matches for 90+ days.

---

## 6. Shortlist / blocking (deck decision 6)

- **The problem:** comparing every pair is O(n·m). 10k × 10k = 100M comparisons.
- **The fix:** several **narrow passes**, unioned. Several narrow passes beat one wide one (Hernández & Stolfo; Christen 2012).

| Pass | Key | Window |
|---|---|---|
| A | Same amount | 90 days before → 20 days after the bank date (QuickBooks' documented window) |
| B | Close amount (fees, FX tolerance) | Shorter window |
| C | Same reference, invoice number or customer name token | Wide window |

- **Hard scope for every pass:** same tenant, bank account and currency, and **open items only**.
  - These are filters, not scores. A cross-tenant pair must be impossible, not merely low-scoring.
- Implement each pass as an indexed query, e.g. `(account, currency, amount, date)` and a reference token index. The output is a small candidate set per line (a handful).
- **Asymmetric windows:** payments usually land *after* the invoice date and before or around the due date. Bills paid by card can precede entry in the books, hence the +20 days.

---

## 7. Scoring: how alike is each pair? (decisions 7 and 10)

### Comparison features (per pair)

- **Amount:**
  - exact, abs diff, relative diff
  - diff equals a known fee pattern (e.g. 1.5% card fee)
  - FX-plausible diff
- **Date:** gap in days from the bank date to the item date and to the due date, signed.
- **Reference:**
  - exact token hit, or partial or fuzzy (edit distance ≤ 1 catches typos)
  - Czekaj et al. found IDs in only ~65% of transfers, with 4% malformed.
- **Name:** counterparty vs customer or vendor name (Jaro-Winkler, token overlap after normalising "LTD", "PLC", etc.).
- **Direction:** inflow vs receivable, outflow vs payable. A sign mismatch is a hard veto.
- **History:** this counterparty string matched this customer before (memorisation).
- **Competition:** the number of candidates and the gap to the next best. Used by the decision step, not the score.

### Score model, in stages ("simple statistics first, trained model later")

1. **Hand-weighted Fellegi-Sunter.** Each feature agreement adds `log2(m/u)`, disagreement adds `log2((1−m)/(1−u))`. The total is the weight.
   - `m` = P(agree | true match), `u` = P(agree | non-match).
   - Interpretable, and every point in the score is explainable.
2. **Estimate m/u with EM** on unlabeled pairs (Winkler). This is standard at ABS and Census. Fall back to priors when EM doesn't converge.
3. **A supervised model** (logistic regression → gradient boosting) once you have labels from user accepts and rejects.
4. **Calibrate** raw scores into probabilities on held-out labelled data.
   - **Platt** (sigmoid) is better when data is scarce. **Isotonic** is better with more data and has finite-sample guarantees at decision cutoffs.
   - Compare both, and pick thresholds on held-out data.

### Where an LLM fits (optional, outside the core)

- Reasonable uses:
  - extracting references and counterparty names from messy descriptions (pre-processing)
  - explaining suggestions in words
  - proposing rules
- Not as the matching or decision step: it is non-deterministic and uncalibrated. Modern Treasury's framing: deterministic math for matching, AI inside human-overseen workflows.

---

## 8. Pick best: one-to-one assignment (decision 8)

- **The issue:** pairwise scores ignore the constraint that *each item can be used once*. Two bank lines may both like invoice 1043.
- **Options:**
  - **Greedy:** take pairs in descending score and skip used ones. Simple, and fine when conflicts are rare.
  - **Optimal assignment (Hungarian, Kuhn 1955)** over a block's score matrix maximises the total fit.
    - Blocks are small after blocking, so this is cheap.
- **Rejection option (Sadinle 2017):** the best estimator leaves *uncertain parts undeclared* rather than forcing a link. In our terms:
  - **Ties go to people.** If the best and second best are within a margin, never auto-match. NetSuite does the same.
  - The ambiguity check covers both directions: one line with two near-equal items, and one item wanted by two lines.

---

## 9. Combinations: one payment, many invoices (decision 9)

- **Shapes:**
  - 1:1
  - **1:n**: one deposit pays three invoices, or a card payout bundles many sales.
  - **n:1**: instalments, or many payouts for one invoice. Xero users have asked for this since 2012.
  - **n:m**: rare. Suggest only.
- **Hardness:**
  - "Which items sum to this amount?" is **subset-sum**, which is NP-complete.
  - Modern Treasury: "reconciliation is a knapsack problem". 10 payments and 3 deposits give 302,400 possible answers.
  - J.P. Morgan formalised it as the Subset Sum Matching Problem (ECAI 2025) and found dynamic programming best at scale.
- **Make it tractable:**
  - **Constrain first:** same customer or vendor only, open items only, inside the date window.
  - **Cap:** search at most ~25 open items per line, plus a time budget.
  - **DP over minor units**, with tolerance for a fee: target ± allowed difference.
  - **Uniqueness check:** if two different subsets fit, **ask a person**.
  - Report "search stopped at the cap" as a reason. Never present a capped search as "no match".
- **Bulk payouts** (card processors, Stripe/Paystack-style) are better handled by ingesting the **payout report** as its own source. That turns the 1:n problem into exact joins.

---

## 10. Decide: confidence you can measure (decision 10)

- **Three-way decision** (Fellegi-Sunter's link / possible link / non-link):
  - `score ≥ T_auto` **and** unique **and** no veto → **match automatically**
  - `T_suggest ≤ score < T_auto` → **suggest**, showing why
  - below → **leave open**
- **"Automatic" is a promise:** at least 99 of every 100 automatic matches are right.
  - Set `T_auto` on calibrated, held-out data so that precision ≥ 0.99.
  - Czekaj et al. reached >90% recall at 99% precision on real receivables data. That is the one published benchmark, and a preprint, so treat it as indicative.
- **Every match says why:** the tier, rule ID or model version, top features, score, and who reviewed it (the system or a user). Xero users asked for auto-matches to be marked as reviewed.
- **It learns from you:**
  - Every accept and reject is a label.
  - **Active learning** (Arasu et al. 2010; Settles 2010): the most informative labels sit near the threshold.
  - **Sample audits:** periodically show a random sample of auto-matches to a person to *measure* live precision, and alert on drift.
- **Thresholds per tenant** can start global. Raise `T_auto` for a tenant if its audits disagree.

---

## 11. Record: never edit, append (decision 11)

- A match is a row plus events. **Undo = a `voided` event plus the reversal of any entries it posted.**
  - The history keeps every row: matched → voided (by whom, why) → matched again to another item.
- **Differences get their own entry**, so the books always equal the bank:
  - Example: invoice 1043 is 100,000 and the deposit is 98,500, so 1,500 is posted to **Bank fees**.
  - Named accounts: **Bank fee, FX gain/loss, Rounding, Suspense**.
  - Suspense is the last resort, and it is reported.
- **"Create" outcomes** (a line with no item, e.g. "Fuel station → new expense") post a new entry through the normal ledger path, then match the line to it.
- **Transfers** between own accounts match two bank lines (or a line and a transfer entry). Each side clears independently.
- **Idempotency:**
  - Recording is keyed by `(line ids, item ids, decision id)`, so retries can't double-post.
  - Use a **transactional outbox** (Richardson) for downstream events, and **idempotent workers** (Kafka-style exactly-once effects).
- Stripe, Uber, Square and TigerBeetle all keep financial records **append-only**. Stripe's Ledger reports >99.9999% explainability on that basis.

---

## 12. Statement close: month end in one screen (decision 14)

- **Inputs:**
  - opening balance (= last finished period's closing)
  - statement closing balance (from the bank)
  - date range
- **Formula:** `difference = opening + Σ cleared(period) − statement closing`.
  - Matched items arrive **already ticked**. The user unticks or ticks the remainder.
- **Can't reach zero?** Post an adjustment to a named account, flagged.
- **Finish & lock** when the difference is 0. Cleared items become **reconciled**, and edits to them are blocked.
- **Undo:** the **latest period only**, recording who and why (Zoho).
- **A mistake found later:** fix it in the **open** period with a reversal. Never reopen history.
- **Market signal:** Xero only added "reconcile period" (balance against statement, save or lock) in **March 2025**, US/CA first. Users had been asking for auto-lock (Intuit ideas).

---

## 13. Concurrency and scale (decision 13)

- **Natural partition:** a line can only match inside its own **tenant + bank account + currency**. Work splits cleanly by tenant (shard key, as in Citus's multi-tenant model) and by account.
- **One writer per account:** serialise step 7 per bank account (advisory lock or a single queue partition). Steps 3–6 can run in parallel, since they are pure.
- Step 7's **optimistic re-check** catches anything that changed in between.
- **Honest limits:**
  - one account is matched one change at a time
  - combination search stops at a cap
  - cross-tenant reports come from a warehouse
  - banks set the pace (pending up to 14 days)

---

## 14. End-to-end flows

**A. New posted line arrives**
1. Store raw, then clean up. Dedupe, or reject as a duplicate.
2. If it is the successor of a pending line with a match, move the match and re-check (flow F).
3. Run the cascade: exact → rules → shortlist → score → assignment → combinations.
4. Decide:
   - **auto**: record the match, post any difference, clear the item(s)
   - **suggest**: show it in the queue with reasons
   - **open**: show it in the queue as unmatched

**B. Person reviews a suggestion**
- **Accept:** record the match (reviewer = user) and log a positive label.
- **Reject:** log a negative label. Show the next candidate or leave the line open.
- **Find other match:** manual search with filters (QuickBooks' hidden date filter is a known pain).

**C. Line with nothing to match**
- **Create:** a new expense or income entry. Optionally save it as a rule.
- **Transfer:** pick the other account and match the counter-line.
- **Exclude:** a duplicate or personal item. Recorded, and reversible.

**D. Undo a match**
- Append a `voided` event, reverse any posted entries, and the line returns to `new` → re-run.
- Blocked if the item sits in a locked period (fix via the open period instead).

**E. New open item appears** (e.g. an invoice raised after the payment landed)
- Re-run tiers 1–5 for open lines in its block only.

**F. Bank changes its mind**
- **Pending → posted:**
  - same amount → keep the match
  - changed amount → back to review
- **Removed:** the match is released to the queue.

**G. Month end**
- Open the period and enter the statement closing balance.
- Matched items are pre-ticked. Resolve the difference.
- Finish & lock, or post a flagged adjustment.

**H. Learning loop**
- Labels from B, C and D, plus sample audits → retrain or re-estimate weights → recalibrate → re-check that `T_auto` still gives ≥99% precision → ship a new model version. Matches record the version.

---

## 15. Testing and measuring

- **Unit:** each parser, normaliser, blocking pass, feature and decision rule. The pure core makes this cheap.
- **Properties (fuzz):**
  - no item used twice
  - Σ matched + differences = bank amount
  - same input gives same decisions
  - cross-tenant pairs are never produced
- **Golden datasets:** anonymised real feeds with known answers, replayed on every change. Track:
  - **auto-rate** (share matched with no person)
  - **precision of auto** (target ≥ 0.99)
  - **suggestion acceptance rate**
  - **recall** (true matches found at any tier)
  - **time to clear**, and **queue size**
- **Shadow mode:** run a new model alongside the old one, compare decisions, and switch when it's better.

---

## 16. Questions to settle when we plan

1. Engine boundary: steps 2–6 or 3–6 inside the pure core? Who owns dedupe?
2. Which open item types exist in v1, and how they are presented to the engine as one shape.
3. Starting weights, and what labelled data we have to calibrate `T_auto`.
4. Tolerances: fee patterns and FX. Which difference accounts exist.
5. Combination cap and time budget.
6. Where rules sit: before or after scoring, suggest vs auto.
7. Pending lines: match them tentatively, or wait for posted?
8. Statement close: lock semantics and undo window.
9. Explanation record: its schema and retention.
10. Metrics and audit sampling rate.

---

## Sources

*Modern Treasury and Blnk pages could not be opened from this environment (network allowlist). Their points come from search-result summaries and the deck.*

- **Record linkage:**
  - Fellegi & Sunter (1969); Fellegi tutorial: <https://irs.gov/pub/irs-soi/1985preprintar31.pdf>
  - Winkler, EM for Fellegi-Sunter weights: <https://census.gov/library/working-papers/2000/adrm/rr2000-05.html>
  - ABS linkage practice (m/u, blocking passes, EM): <https://www.abs.gov.au/AUSSTATS/abs@.nsf/2f762f95845417aeca25706c00834efa/93275A3BB3B61601CA257BE900110E67>
  - Sadinle, Bayesian bipartite matchings: <https://arxiv.org/abs/1601.06630>
  - McVeigh & Murray, practical Bayesian linkage: <https://arxiv.org/pdf/1710.10558>
- **Matching receivables:** Czekaj et al. 2022: <https://arxiv.org/abs/2205.10678>
- **Subset-sum matching:**
  - Wu et al., ECAI 2025: <https://arxiv.org/abs/2508.19218>
  - Modern Treasury, knapsack: <https://moderntreasury.com/journal/reconciliation-is-a-knapsack-problem>
- **Calibration:**
  - Niculescu-Mizil & Caruana: <https://arxiv.org/pdf/1207.1403>
  - Cutoff calibration: <https://arxiv.org/html/2502.19851v2>
- **QuickBooks:**
  - matching window: <https://quickbooks.intuit.com/learn-support/en-us/help-article/bank-feeds/match-online-bank-transactions-quickbooks-online/L6qyw0PvP_US_en_US>
  - date range community: <https://quickbooks.intuit.com/community/banking-4/matching-transactions-default-date-range-23157>
- **NetSuite:**
  - system rules: <https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_160374863744.html>
  - ITM: <https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_N1551275.html>
  - many-to-one: <https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_4737866666.html>
- **Xero:**
  - ML predictions: <https://blog.xero.com/2021/11/behind-the-tech-bank-rec-predictions/>
  - reconcile period: <https://blog.xero.com/news-events/introducing-reconcile-period/>
- **Modern Treasury:**
  - tentative reconciliation: <https://moderntreasury.com/journal/tentative-reconciliation>
  - rules: <https://docs.moderntreasury.com/payments/docs/defining-reconciliation-rules>
- **Blnk** (strategies one_to_one/one_to_many/many_to_one, amount drift, dry run): <https://www.mintlify.com/blnkfinance/blnk/guides/reconciliation>
- **Plaid pending → posted:** <https://plaid.com/docs/transactions/transactions-data/>
- **Bank formats:**
  - SAP on `AcctSvcrRef` uniqueness: <https://userapps.support.sap.com/sap/support/knowledge/en/3745593>
  - Nordea CAMT.053: <https://www.nordea.com/en/doc/camt053-file-structure-changes-following-the-nordic-infrastructure-transition.pdf>
- **Append-only ledgers:**
  - Stripe Ledger: <https://stripe.dev/blog/ledger-stripe-system-for-tracking-and-validating-money-movement>
  - Square Books: <https://developer.squareup.com/blog/books-an-immutable-double-entry-accounting-database-service/>
