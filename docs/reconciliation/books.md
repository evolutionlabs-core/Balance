# The books side: what bank lines are compared against

**Input 2 of reconciliation is the book item.** This doc covers:
1. What accounting systems put on the other side of a bank match.
2. How each system stores "cleared" and "reconciled".
3. The hard cases.
4. The canonical book item the engine needs.
5. How Balance's books map onto it today.

Companion to [`bank-transactions.md`](bank-transactions.md) (input 1) and [`research.md`](research.md) (the engine).

---

## 1. Two kinds of target, one question

A bank line asks: **"which thing in the books is this?"** The answer is one of three things.

| Target | What it is | What a match does | Examples |
|---|---|---|---|
| **A. Cash entry already in the books** | Something already recorded as hitting the bank account | **Clears** it. No new accounting. | Payment received with deposit account = Bank; expense paid from Bank; transfer entry; manual journal on Bank |
| **B. Open item** | Something owed, not yet paid | **Applies** cash to it. Creates the payment entry (Dr Bank / Cr Receivable), then clears it. | Unpaid invoice, unpaid bill, credit note to refund |
| **C. Nothing** | No record exists | **Creates** one (rule, or by hand), or excludes the line | Bank fees, fuel, an unknown credit, a personal item |

- Products differ mostly in **which of A and B they let the bank line see**:
  - **Xero and QuickBooks:** both. The bank feed suggests existing payments (A) *and* open invoices and bills (B). Matching an invoice records the payment for you.
  - **ERPNext:** **A only**. Bank transactions match *vouchers that hit the bank account*: Payment Entry, Journal Entry, POS Sales Invoice payments, plus opposite-sign Bank Transactions for transfers. To pay an invoice from the bank screen you create a Payment Entry first (`create_payment_entry_bts`).
  - **Odoo:** **B-shaped for everything**:
    - Every statement line is posted immediately as Dr Bank / Cr **Suspense**.
    - Reconciling replaces the suspense line with the counterpart: the invoice's receivable line, an "Outstanding Receipts" line from a registered payment, or a new expense line.
    - Candidates are **unreconciled, posted move lines on reconcilable accounts** (receivable, payable, outstanding receipts and payments).

---

## 2. Where "cleared" lives

| System | Book record | Cleared / reconciled state | Undo |
|---|---|---|---|
| **GnuCash** | split (one line of a transaction) | `R` flag per split: `n` new → `c` cleared → `y` reconciled. (`f` frozen is not implemented; `v` voided.) `y` is only set from the reconcile window | Edit flag; warning on reconciled splits |
| **QuickBooks Online** | transaction (payment, deposit, expense…) | Blank → **C** (cleared) → **R** (reconciled). Matching a feed line marks it **C**; finishing a statement marks **R** | Undo the match; undo the reconciliation |
| **Xero** | `BankTransaction`, `Payment` | `IsReconciled` boolean. A statement line is "reconciled" once matched | "Unreconcile" a statement line |
| **NetSuite** | transaction line on the bank account | **Cleared** (matched, ready to reconcile) → **Reconciled** (statement finished). Clearing happens on Match Bank Data | Unmatch; undo the statement |
| **ERPNext** | Payment Entry / Journal Entry | `clearance_date` on the voucher (null = uncleared). Bank Transaction: `Pending / Settled / Unreconciled / Reconciled / Cancelled`, with `allocated_amount` / `unallocated_amount` and a child table of linked vouchers | `clear_clearing_date` |
| **Odoo** | `account.move.line` | `reconciled` on the line, via `account.partial.reconcile` rows (debit line ↔ credit line, amount) grouped into `account.full.reconcile`. Statement line: `is_reconciled`, `amount_residual` | `action_undo_reconciliation`: **removes** the partials and rewrites the statement move back to suspense. This is not append-only |

**Takeaways**
- **Two states are universal:**
  - **cleared** (the bank confirmed it): set by daily matching.
  - **reconciled** (a statement close included it): set by month end.
- This is deck decision 1 again.
- **Partial allocation is first-class** in Odoo (partials) and ERPNext (allocated/unallocated). One bank line can be spread across many items, and one item across many lines.
- **Undo is destructive in most products.** Odoo deletes partials, QuickBooks un-ticks. Our design (append-only match events) is stricter than the market.

---

## 3. Clearing accounts: the books' own batching

- Businesses often record cash **before** it is banked, or as a batch.
- The books then hold many small items where the bank shows one line. Every mature product has a holding account to bridge that:

| Product | Holding account | Bridge |
|---|---|---|
| QuickBooks | **Undeposited Funds** | Payments sit there. A *Bank Deposit* groups them into one entry to match the single bank line |
| Odoo | **Outstanding Receipts / Outstanding Payments** | Registering a payment hits the outstanding account, not Bank. The bank line reconciles against it |
| Odoo | **Suspense** | Unmatched bank lines live here until reconciled |
| ERPNext | none by default | A Payment Entry goes straight to the bank GL account |

- **The engine needs a *group* concept on the books side too** (a deposit batch: many payments → one bank line). It is the mirror of the bank-side `session_id` family.

---

## 4. Hard cases on the books side

| Case | What the books hold | What the bank shows | How products handle it |
|---|---|---|---|
| **Partial payment** | Invoice 100,000, residual 100,000 | 60,000 | Apply 60,000; residual 40,000 stays open (Xero, QuickBooks, Odoo partials, ERPNext allocation) |
| **Short pay (fee)** | Invoice 100,000 | 98,500 | Apply 100,000 and write off 1,500 to Bank charges. Odoo: `payment_tolerance` on matching rules; Xero: "adjustments" |
| **Overpayment** | Invoice 100,000 | 103,000 | Apply 100,000. 3,000 becomes customer credit or an overpayment record (Xero `RECEIVE-OVERPAYMENT`), refundable later |
| **Prepayment / unapplied cash** | No invoice yet | Money arrives | Record as customer credit (Xero `RECEIVE-PREPAYMENT`), apply when the invoice is raised |
| **One payment, many invoices** | INV 1045 + INV 1046 | One line | Allocate across both (ERPNext child table; Odoo several partials; Xero multi-select) |
| **Many payments, one invoice** | One bill | Several lines | Long-standing Xero request: you split the bill per payment. Odoo and ERPNext allow it |
| **Grouped deposit** | Five payments in a clearing account | One deposit | Group into a deposit, then match (QuickBooks Undeposited Funds) |
| **Duplicate in the books** | Payment typed in by hand | The same money arrives by feed | The classic QuickBooks error: user clicks **Add** instead of **Match**, and income doubles. The engine must prefer existing cash entries (A) before creating (C) |
| **Credit note** | Invoice 100,000 and credit note 20,000 | 80,000 | Net the two open items together |
| **Refund** | Credit note / overpayment | Money out to a customer | Match the outflow to the customer credit, not to a bill |
| **Transfer** | Transfer entry (Bank A → Bank B) | A debit on A, a credit on B | One book entry matches **two** bank lines on two accounts. ERPNext matches opposite-sign Bank Transactions; Xero matches "Transfer" |
| **Voided / reversed** | Entry plus its reversal | Nothing | Pair is netted out and never offered as a candidate |
| **Drafts** | Unposted invoice or bill | Money | Normally excluded. Odoo optionally shows drafts that have a partner |
| **Locked period** | Item in a closed period | Late line | Match allowed, but any correcting entry goes in the open period |
| **Currency** | Invoice in USD | NGN line | Apply at the bank rate; post the difference to FX gain/loss (Odoo `exchange_move_id`) |
| **Non-cash entries** | Depreciation, accruals | — | Never candidates: only lines on bank/cash accounts or receivable/payable are |

---

## 5. The canonical book item the engine needs

The engine should see every candidate, of kind A or B, in **one shape**:

| Field | Meaning | Why the engine needs it |
|---|---|---|
| `id`, `kind` | Stable ID; `cash_entry` / `open_invoice` / `open_bill` / `credit` / `transfer` / `deposit_group` | Recording, explanation |
| `workspace`, `bank_account` | Owning books; GL bank account (for cash entries) | Hard scope filter |
| `direction` | `in` / `out` | Sign veto |
| `amount_open_minor`, `currency` | **Residual**, not the total | Partial payments; re-matching after a partial |
| `amount_total_minor` | Original amount | Explaining short or over pays |
| `document_date`, `due_date`, `cash_date` | Issue, due, and when the cash was recorded | Date window and gap features |
| `party` | Customer or vendor ID + name | Name feature; group-by-party for combinations |
| `party_bank_accounts` | Known `(bank_code, account_number)` pairs for this party, **learned** from past matches | Strongest payer key from Beerus (see `bank-transactions.md` §2 finding 11) |
| `references` | Invoice / bill number, payment reference, memo tokens | Exact tier |
| `group_id` | Deposit batch or transfer pair | n:1 / 1:n without subset search |
| `status` | Open, partially paid, paid, void | Eligibility |
| `cleared_state` | `uncleared` / `cleared` / `reconciled` (+ match IDs) | Eligibility; statement close |
| `posted`, `period_locked` | Posting state; inside a closed period? | Eligibility; correction rules |

**Eligibility filter**
- posted (not draft)
- not void and not reversed
- `amount_open > 0`
- uncleared
- same workspace, currency and bank account (for kind A)

**Lifecycle on the books side**

```
invoice/bill:  draft ─► open ─► partially paid ─► paid      (void, credited)
cash entry:    recorded (uncleared) ─► cleared ─► reconciled 🔒
match:         applied ─► voided (append) ─► applied again
```

---

## 6. Balance today, against that shape

Read-only look at the current schema. No changes proposed here.

| Canonical need | Balance today | Gap |
|---|---|---|
| Open invoices | `invoices`: `invoice_number`, `reference`, `customer_id`, `issue_date`, `due_date`, `total_minor`, `currency_code`, status `draft/sent/paid/voided`; `balance_due_kobo` derived from payments | No `partially_paid` status (derived only). Residual is computed, not stored |
| Open bills | `bills`: `bill_number`, `vendor_id`, `bill_date`, `due_date`, `total_kobo`, status `draft/open/paid/voided`; `balance_due_kobo` | Same as invoices |
| Payments (cash entries) | `invoice_payments` / `bill_payments`: `amount_kobo`, `journal_entry_id`, `reverses_*_id`. The JE carries `effective_date`; the deposit account is a JE line (`InvoicePayment` builder: Dr payment account / Cr AR) | No payment reference, method or payer bank details on the payment |
| Expenses | `expenses`: `payment_account_id`, `payment_date`, `memo`, `total_kobo`, status `draft/posted/voided` | Fine as kind A |
| Manual journals | `journal_entries`: `reference`, `description`, `effective_date`, `source`, `reverses_entry_id`, `tags`; lines with `account_id`, `debit`, `credit`, `customer_id`, `vendor_id` | Fine as kind A when a line hits a cash account |
| Bank accounts | Accounts of subtype `cash` (catalog keys `cash`, `bank`, `savings`) | No link from a GL account to a Beerus account (`acc_…`), and no notion of "this GL account has a feed" |
| Cleared / reconciled | — | **Missing.** No per-line or per-entry cleared state, and no statement or period-reconciliation record |
| Party bank details | `customers` / `vendors`: name, email, phone, address | **No bank account fields.** Nowhere to learn `(bank_code, NUBAN)` |
| Clearing account | — | No undeposited-funds equivalent. Payments post straight to the chosen cash account |
| Credits / overpayments | — | No customer-credit or overpayment record |
| Transfers | Manual JE between two cash accounts | No transfer object to pair with two bank lines |
| Period lock | `ledgers.closed_through`, enforced by `PeriodState::PeriodStatus` | Good: a reconciled period can reuse it, or sit alongside it |
| Append-only corrections | `reverses_entry_id`, `reverses_invoice_payment_id`, `reverses_bill_payment_id` | Good: matches deck decision 11 |

**What Balance already gets right for reconciliation**
- Integer minor units.
- Reversal-based corrections.
- Ledger close date.
- A single posting path (`AccountingEngine`) that a "create from bank line" or "apply to invoice" outcome can go through.

**The biggest gaps**
1. A cleared/reconciled state on book items.
2. Payer bank details on customers and vendors.
3. A link between GL bank accounts and feed accounts.
4. Credits, overpayments and transfers as first-class things.

---

## 7. Implications for the engine

- **Candidates come from two pools:**
  - **A:** uncleared cash-account lines (payments, expenses, journals, transfers).
  - **B:** open receivable/payable items (invoices, bills, credits).
  - Run A before B. Matching an existing payment is safer than creating a second one, which avoids the QuickBooks double-count.
- **Always compare against the residual (`amount_open`)**, never the total.
- **Allocation, not just links:** a match is `(bank lines ↔ book items, amount per pair)`. That covers partials, many invoices, and fees written off.
- **Groups on both sides:** bank `session_id` families on one side, book deposit and transfer groups on the other. Grouping first turns many 1:n cases into 1:1.
- **Learning target:** each confirmed match teaches `party ↔ (bank_code, account_number)`. That is the cheapest big accuracy win given Beerus's counterparty data.
- **Undo:** stay append-only, even though most products delete on undo.

## Sources

- **ERPNext** source, read directly:
  - Bank Reconciliation Tool, `get_pe_matching_query`, `get_je_matching_query`, `get_bt_matching_query`: <https://github.com/frappe/erpnext/blob/develop/erpnext/accounts/doctype/bank_reconciliation_tool/bank_reconciliation_tool.py>
  - Bank Transaction fields: <https://github.com/frappe/erpnext/blob/develop/erpnext/accounts/doctype/bank_transaction/bank_transaction.json>
- **Odoo** source, read directly:
  - statement line (suspense, `is_reconciled`, matching domain, undo): <https://github.com/odoo/odoo/blob/master/addons/account/models/account_bank_statement_line.py>
  - reconcile models (`match_amount`, `match_label`, `payment_tolerance`): <https://github.com/odoo/odoo/blob/master/addons/account/models/account_reconcile_model.py>
  - partial reconcile: <https://github.com/odoo/odoo/blob/master/addons/account/models/account_partial_reconcile.py>
- **GnuCash** reconcile status: <https://code.gnucash.org/docs/C/gnucash-manual/trans-stts.html>
- **QuickBooks:**
  - bank deposits and Undeposited Funds: <https://quickbooks.intuit.com/learn-support/en-us/help-article/bank-deposits/record-make-bank-deposits-quickbooks-online/L2BBZOPdr_US_en_US>
  - matching: <https://quickbooks.intuit.com/learn-support/en-us/help-article/bank-feeds/match-online-bank-transactions-quickbooks-online/L6qyw0PvP_US_en_US>
- **Xero:**
  - BankTransactions `IsReconciled`, prepayment and overpayment types: <https://cdn.cdata.com/help/DXH/cis/pg_accountingtable-banktransactions.htm>
  - Payments `IsReconciled`: <https://xero.uservoice.com/forums/5528-accounting-api/suggestions/5587280-include-the-isreconciled-field-when-returning-mult>
  - many payments to one invoice request: <https://productideas.xero.com/forums/939198-for-small-businesses/suggestions/44960404-reconciliation-match-multiple-payments-to-one-in>
- **NetSuite:**
  - Match Bank Data: <https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_4843222719.html>
  - transaction types in rules: <https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_1506624083.html>
