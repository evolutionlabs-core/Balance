# Bank transactions: what they look like

**Input 1 of reconciliation is the bank line.**
1. What the research says bank transaction records look like.
2. What Beerus (our Nigerian banking sandbox) actually produced when we ran real activity through it.
3. Where the two agree and differ, and what that means for the engine.

Raw feeds from the run are in [`samples/beerus/`](samples/beerus/).

---

## 1. Research: the shapes in the wild

Every source answers the same questions, with different names and different reliability.

| Question | Plaid (aggregator) | Mono (NG aggregator) | UK Open Banking | ISO 20022 CAMT.053 | SWIFT MT940 | BAI2 (US) | OFX |
|---|---|---|---|---|---|---|---|
| Line identity | `transaction_id` | `_id` / `id` | `TransactionId` (optional) | `AcctSvcrRef` (optional, not guaranteed unique) | none (`:61:` ref subfield, bank-specific) | bank ref on `16` record | `FITID` (unique per account) |
| Amount | float, **positive = money out** | integer **kobo** | decimal string + `CreditDebitIndicator` | `Amt` + `CdtDbtInd` | `D`/`C` mark + amount with comma | integer, type code gives sign | `TRNAMT` signed |
| Status | `pending` bool | posted only | `Booked` / `Pending` (v4: `BOOK`/`PDNG`) | `Sts` (`BOOK`, `PDNG`, `INFO`) | booked only (MT942 = intraday) | booked | booked |
| Dates | `date`, `authorized_date` | `date` | `BookingDateTime`, `ValueDateTime` | `BookgDt`, `ValDt` | value date `YYMMDD` + entry date `MMDD` | as-of date per file | `DTPOSTED`, `DTUSER` |
| Description | `name`, `original_description`, `merchant_name` | `narration` | `TransactionInformation` | `AddtlNtryInf`, `RmtInf/Ustrd` | `:86:` free text, up to 6×65 chars | `88` continuation | `NAME`, `MEMO` |
| Counterparty | `counterparties[]`, `payment_meta` | in narration only | `CreditorAccount` / `DebtorAccount` | `RltdPties` (debtor account often withheld) | inside `:86:` | in text | `PAYEE` |
| References | `payment_meta.reference_number` | in narration | `TransactionReference` | `EndToEndId`, `InstrId`, `TxId` | `:61:` `//` bank ref | customer and bank ref | `REFNUM`, `CHECKNUM` |
| Running balance | no | `balance` per line | `Balance` (optional) | statement open/close balances | `:60F:` / `:62F:` open/close | `03` summary | `LEDGERBAL` |
| Pending → posted link | `pending_transaction_id`; pending arrives as **removed**, posted as **added** | — | pending mutable, booked immutable | `PDNG` then `BOOK` entry | MT942 then MT940 | — | — |
| Batching | one line per txn | one per txn | one per txn | **one `Ntry` can hold many `TxDtls`** (batch) | one per line | one per detail | one per txn |

**Patterns across all of them**
- **Two dates:** booking (posting) vs value. Statements and close use booking; matching often prefers value.
- **Sign is not universal:**
  - Plaid uses positive for outflow.
  - Most others use credit/debit flags.
  - Integer minor units are not universal either. Normalise once at ingest.
- **Line identity is weak in files, stronger in APIs.**
  - CAMT, MT940 and BAI2 need a fingerprint fallback.
  - OFX `FITID` and aggregator IDs are usable keys.
- **References live in free text** more often than in structured fields.
  - Czekaj et al.: only ~65% of transfers carry an ID at all, and 4% of those are malformed.
- **Pending lines mutate or vanish.** Only booked lines are statement truth.
- **Fees** are sometimes netted, sometimes their own line, and sometimes batched.

---

## 2. Experiment: Beerus

### Setup

- **Beerus 0.1.0**, built from `evolutionlabs-core/beerus` and running locally on Postgres 16.
- **Banks:**
  - Bank A (NIP 000001)
  - Bank B (digital, 000002)
  - Bank C (000003)
- **Our business:** Acme Trading Ltd
  - **current** account at Bank A (`0000000014`)
  - **savings** account at Bank B (`0000000011`)
- **Counterparties:**
  - Ada Obi (Bank B)
  - Tunde Bello (Bank C)
  - Chidi Okafor (Bank A, same bank as Acme)
  - Lagos Fuel Ltd (Bank C)
  - Ngozi Eze (Bank B)
- **Linking:** registered a partner app `recon`, then linked both Acme accounts through the real Connect flow, driven with Playwright:
  - pick bank → bank login → consent → pick accounts → `public_token` → `access_token`
- **Fetching:** `GET /v1/accounts`, `/transactions/sync` (initial, then incremental with the cursor), and `/balance`.

### Activity performed

| # | What | Why it matters for reconciliation |
|---|---|---|
| 1 | Cash deposit ₦200,000 at the branch | No counterparty, no reference |
| 2 | Ada → Acme ₦250,000, narration `INV-1042` (inter-bank NIP) | Clean 1:1 invoice payment |
| 3 | Chidi → Acme ₦75,000, `Payment for INV 1044` (same bank) | Intra-bank: different shape |
| 4 | Tunde → Acme ₦180,000, `INV1045 INV1046` | One payment, two invoices |
| 5 | Ada → Acme ₦50,000, no narration | No reference at all |
| 6 | Acme → Lagos Fuel ₦12,300, `Fuel Dec` | Outflow with fees |
| 7 | Acme → Ngozi ₦400,000, `Office rent Dec` | Large outflow with fees |
| 8 | Acme A → Acme B ₦50,000, `To savings` | Own-account transfer |
| 9 | Cash withdrawal ₦20,000 | |
| 10–11 | Chidi → Acme ₦5,000 `Snacks` **twice** | Legitimate identical lines |
| 12 | Acme → Lagos Fuel ₦2,500.50 | Kobo amount, small transfer |
| 13 | Acme B → Acme A ₦10,000, `From savings` | Transfer in the other direction |
| 14 | Acme → Lagos Fuel ₦7,000 with **timeout, outcome failed** | Debit, then reversal |
| 15 | Acme → Tunde ₦3,000 with **timeout, outcome credited** | Looks pending, really done |
| 16 | Acme → Ngozi ₦1,000 with **timeout, outcome unknown** | Debit, then reversal |
| 17 | Acme → Lagos Fuel ₦4,000 with **Bank C down** | Refused: nothing debited, no line |
| 18–19 | Ada → Acme ₦98,500 `INV 1043`; Tunde → Acme ₦7,000 (after the first sync) | Fee-short payment; incremental sync |

### What came back

- Bank A: **33 lines** (31 in the initial sync, 2 in the incremental one).
- Bank B: **5 lines**.
- Every line had the same shape:

```json
{
  "id": "txn_…",                      // stable, never changes
  "account_id": "acc_…",
  "sequence": 2,                      // order within the account
  "amount_minor": 25000000,           // signed kobo, negative = out
  "currency": "NGN",
  "status": "posted",                 // pending | posted
  "pending_transaction_id": null,
  "booked_at": "2026-12-14T11:48:53+01:00",
  "value_date": "2026-12-14",
  "description_raw": "NIP TRF FRM Ada Obi/Bank B/438563671718/INV-1042",
  "description": "Transfer from Ada Obi",
  "counterparty": {"name": "Ada Obi", "account_number": "0000000028", "bank_code": "000002", "bank_name": "Bank B"},
  "references": {"session_id": "000002261214114853438563671718", "bank_reference": "0010000000004"},
  "channel": "nip",                   // nip | internal | branch | charge | reversal
  "balance_after_minor": 45000000
}
```

The Bank A feed, condensed (₦; full JSON in `samples/beerus/`):

| seq | amount | channel | description_raw | session_id (last 12) | bank_ref |
|---|---|---|---|---|---|
| 1 | +200,000 | branch | CASH DEPOSIT | — | …002 |
| 2 | +250,000 | nip | NIP TRF FRM Ada Obi/Bank B/438563671718/INV-1042 | 438563671718 | …004 |
| 3 | +75,000 | internal | TRF FRM Chidi Okafor/0000000021/Payment for INV 1044 | — | …005 |
| 4 | +180,000 | nip | NIP TRF FRM Tunde Bello/Bank C/940264069984/INV1045 INV1046 | 940264069984 | …006 |
| 5 | +50,000 | nip | NIP TRF FRM Ada Obi/Bank B/280239720136 | 280239720136 | …007 |
| 6 | −12,300 | nip | NIP TRF TO Lagos Fuel Ltd/Bank C/974767871444/Fuel Dec | 974767871444 | …008 |
| 7 | −10.00 | charge | NIP CHARGE 974767871444 | 974767871444 | …008 |
| 8 | −0.75 | charge | VAT ON NIP CHARGE 974767871444 | 974767871444 | …008 |
| 9 | −50.00 | charge | STAMP DUTY 974767871444 | 974767871444 | …008 |
| 10–13 | −400,000, −50, −3.75, −50 | nip + charges | Office rent Dec | 364251991267 | …009 |
| 14–17 | −50,000, −10, −0.75, −50 | nip + charges | NIP TRF TO Acme Trading Ltd/Bank B/…/To savings | 823736574618 | …010 |
| 18 | −20,000 | branch | CASH WITHDRAWAL | — | …011 |
| 19 | +5,000 | internal | TRF FRM Chidi Okafor/0000000021/Snacks | — | …012 |
| 20 | +5,000 | internal | TRF FRM Chidi Okafor/0000000021/Snacks | — | …013 |
| 21 | −2,500.50 | nip | NIP TRF TO Lagos Fuel Ltd/Bank C/…/Fuel top-up | 890010706261 | …014 |
| 22 | +10,000 | nip | NIP TRF FRM Acme Trading Ltd/Bank B/…/From savings | 491955337942 | …015 |
| 23–25 | −7,000, −10, −0.75 | nip + charges | …/Fuel failed | 778983990292 | …016 |
| 26 | −3,000 | nip | …/Refund INV-1046 overpay | 675388845760 | …017 |
| 27 | −1,000 | nip | …/Water bill | 426261741645 | …018 |
| 28–30 | +7,000, +10, +0.75 | **reversal** | REV/NIP TRF TO Lagos Fuel Ltd/…/Fuel failed, REV/NIP CHARGE…, REV/VAT… | 778983990292 | …019 |
| 31 | +1,000 | **reversal** | REV/NIP TRF TO Ngozi Eze/…/Water bill | 426261741645 | …020 |
| 32 | +98,500 | nip | NIP TRF FRM Ada Obi/Bank B/690705046113/INV 1043 | 690705046113 | …021 |
| 33 | +7,000 | nip | NIP TRF FRM Tunde Bello/Bank C/190213930353 | 190213930353 | …022 |

On Bank B (savings), the ₦50,000 transfer arrived with the **same `session_id`** as the Bank A debit (`…823736574618`). The ₦10,000 back carried its own fee, VAT and stamp duty lines.

### Findings

**Identity and dedupe**
1. **`id` is the only per-line key.**
   - **`bank_reference` is shared**: one bank ref covers the principal and its fee, VAT and stamp duty lines (4 lines on `…008`), and all lines of one reversal (3 lines on `…019`).
   - The schema says it "may change between syncs" at some banks. Never use it as a key.
2. **Legitimate identical lines exist.**
   - The two `Snacks` lines are the same in amount, date, narration and counterparty. Only `id`, `sequence`, `bank_reference` and `balance_after` differ.
   - A fingerprint without an occurrence index would drop one.
3. **`world_id` marks a feed generation.** It changes after a reset or an unclean shutdown (`cursor_reset` 409). Lines from different worlds must never be mixed.

**Transfer families (the most useful structure)**

4. **`session_id` (the 30-digit NIP session) groups a whole family:** principal + fee + VAT + stamp duty + any reversal lines. It is the natural grouping key for "this bank activity is one business event".
5. **Fees are separate lines, not netted.** Each outgoing NIP transfer produces up to 4 lines. Observed in this run:

   | Amount sent | NIP fee | VAT (7.5%) | Stamp duty |
   |---|---|---|---|
   | ≤ ₦5,000 | 0 | 0 | 0 |
   | ₦5,001–₦50,000 | ₦10 | ₦0.75 | ₦50 if ≥ ₦10,000 |
   | > ₦50,000 | ₦50 | ₦3.75 | ₦50 |

   - Real Nigerian banks charge the **₦50 EMTL on inflows ≥ ₦10,000, to the receiver** (Finance Act 2020).
   - Beerus debits a "STAMP DUTY" from the **sender** instead. Worth confirming with the Beerus authors, since the engine's fee rules will learn from this.
6. **Own-account transfers share one `session_id` across both banks.** This gives an exact transfer-pairing key, with no fuzzy matching needed.
7. **Same-bank (`internal`) transfers have no `session_id`.**
   - `description` is not normalised (it is identical to `description_raw`).
   - The payer's account number sits inside the narration.
   - This is a different parser path from NIP.

**Failures and reversals**

8. **Timeouts don't produce pending lines.**
   - The debit and charges post **immediately**.
   - About 2 minutes later NIBSS re-queries. A failed or unknown outcome appends **`REV/…` reversal lines** (channel `reversal`) with the same `session_id`.
   - **Stamp duty was not charged** on the failed ₦7,000 transfer (below ₦10,000). Its fee and VAT were reversed line by line.
   - A credited outcome stays as a normal debit with no reversal.
   - Engine implication: a debit + reversal pair with the same `session_id` must net to zero and **clear each other**. That is a self-match inside the bank feed, not a match to the books.
9. **A refused transfer (bank down) leaves no line at all.** Nothing to reconcile, but the books may already hold a payment the bank never made.

**Narration and references**

10. **The NIP narration layout is fixed:** `NIP TRF {FRM|TO} {name}/{bank}/{last 12 of session}/{payer narration}`.
    - The payer's text (`INV-1042`, `Payment for INV 1044`, `INV1045 INV1046`, `INV 1043`) is the only place an invoice reference appears.
    - There is no structured reference field. Reference extraction is a parsing job, and must handle `INV-1042` / `INV 1043` / `INV1045` variants.
11. **Counterparty is structured and complete:** name, 10-digit NUBAN, bank code and bank name, on NIP and internal lines alike.
    - Charge, branch and reversal-fee lines have `counterparty: null`.
    - **`(bank_code, account_number)` is a strong payer key.** Once a customer has paid from an account, later payments from it can be recognised exactly, and that key can be learned.
    - The name is the fallback for first-time payers.
12. **No narration means no reference.** Line 5 (₦50,000 from Ada) and line 33 (₦7,000 from Tunde) can only be matched on amount, date and payer name.
13. **The fee-short case:** ₦98,500 for a ₦100,000 invoice (`INV 1043`) is the deck's exact example. The reference is clean, the amount is off by ₦1,500, so it should be suggested and the difference recorded as a fee.

**Status, dates and balances**

14. **Every line came back `posted`.**
    - `pending`, `modified` and `removed` exist in the API but **the banks never emit them**. The bank feed table that held pending rows was dropped (bank ledger migration `00004`).
    - The pending → posted flow (decision 4) **cannot be exercised against Beerus today**.
15. **`value_date` equals the booking date** on every line. There are no back-dated or forward-valued entries yet.
16. **`balance_after_minor` is on every posted line.** That gives a running balance we can check, so continuity (`prev + amount = next`) can detect missing lines.
17. **The end-of-day balance (`/balance?as_of=`)** is only available for **completed business days**, within the history window (90 days, `start_date 2026-09-15`). Statement close can only check balances up to yesterday.
18. **Many lines share one `booked_at` second** (a batch at `11:48:53`). Ordering within a timestamp comes from `sequence`.

---

## 3. Beerus vs the research

| Aspect | Research norm | Beerus | Verdict |
|---|---|---|---|
| Line ID | strong in APIs, weak in files | stable `id` | ✅ like Plaid |
| Amount | mixed signs and units | signed kobo integer | ✅ already canonical |
| Status | pending + booked | posted only, in practice | ⚠️ pending path untested |
| Pending link | `pending_transaction_id` | field exists, never set | ⚠️ |
| Two dates | booking + value | `booked_at` + `value_date` (always equal) | ⚠️ no value-date drift |
| Raw + clean text | Plaid keeps both | `description_raw` + `description` | ✅ (internal lines not cleaned) |
| Counterparty | often partial | name + NUBAN + bank code | ✅ richer than most |
| Structured reference | `EndToEndId` in CAMT | none; in narration only | ✅ realistic for NG |
| Scheme reference | — | 30-digit NIP `session_id` | ✅ better than most: groups families and pairs transfers |
| Bank ref uniqueness | not guaranteed (SAP) | shared across a family | ✅ realistic trap |
| Fees | netted or separate | separate lines per fee | ✅ |
| Reversals | separate reversing entry | `REV/` lines, same session | ✅ |
| Batched entries | CAMT `Ntry` with many `TxDtls` | none | ⚠️ no card-settlement batches |
| Running balance | some sources | every posted line | ✅ |
| Statement balances | open/close per file | end of day, past days only | ✅ enough for close |

---

## 4. What this means for the engine

- **Canonical bank line = Beerus's shape, plus three things:**
  - `raw_payload`
  - `source_world`
  - `family_key` (= `session_id`, or `bank_reference` for non-NIP lines)
- **Dedupe on `(source, account, id)`.** For file sources, keep the fingerprint with an occurrence index.
- **Group before matching.** Collapse each `session_id` family into one bank event: principal, fees and taxes, and reversals.
  - Fees and taxes are posted to fee accounts.
  - The principal is matched to the books.
  - A failed transfer plus its reversal nets to zero and clears itself.
- **Exact tier keys we can rely on:**
  - `session_id` for own-account transfers.
  - An invoice number parsed from the narration, with amount.
- **Reference parser:**
  - Tokens like `INV[-\s]?\d+`.
  - The 12-digit session suffix must not be read as a reference.
- **Payer identity = `(bank_code, account_number)`**, learned per customer, with a fuzzy name match as the fallback.
- **Continuity check:** use `balance_after_minor` to detect gaps before trusting a sync.
- **Missing from Beerus**, so test these with synthetic data or ask for Beerus features:
  - pending lines
  - modified and removed lines
  - value-date drift
  - batched settlements (card or POS payouts)
  - multi-currency

## Sources

- **Plaid:**
  - pending and posted: <https://plaid.com/docs/transactions/transactions-data/>
  - Plaid Ruby `Transaction`: <https://www.rubydoc.info/gems/plaid/Plaid/Transaction>
- **Mono:** transactions API, mirrored at <https://apis.io/apis/mono-co/mono-co-transactions-and-statements-api/> (not verified against docs.mono.co)
- **UK Open Banking transactions:** <https://openbankinguk.github.io/test-toc-links/v4.0/resources-and-data-models/aisp/Transactions.html>
- **ISO 20022 CAMT.053:**
  - Nordea MIG: <https://www.nordea.com/en/doc/nordea-mig-camt-053-001-02-bank-to-customer-statement.pdf>
  - Numeral XSD notes: <https://docs.numeral.io/docs/camt053-xsd-business-logic>
  - SAP on `AcctSvcrRef`: <https://userapps.support.sap.com/sap/support/knowledge/en/3745593>
- **MT940:**
  - Westpac: <https://bankrec.westpac.com.au/docs/statements/mt940>
  - ING: <https://assets.ing.com/m/4dac40a51dd3ec00/original/ING-Format-Description-Structured-MT940-MT942-1.pdf>
- **Czekaj et al. 2022** (reference presence in transfers): <https://arxiv.org/abs/2205.10678>
- **Beerus Connect API:** `api/partner/README.md` and `openapi.yaml` in `evolutionlabs-core/beerus`
