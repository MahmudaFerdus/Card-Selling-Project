# Module: E-Money Issuance (rebranded "Virtual Money" / "Generate Virtual Money")   |   Platform: Web

Status: Requirements captured + Tested (27 Dec 2026)
Source: User-authored business rules + QA verification on staging
Last updated: 2026-12-27

> Naming: this module is **E-money Issuance** but the UI still carries the old "Virtual Money" name in breadcrumbs, page titles context and URLs (`/virtual-money/*`). Treat "Generate Virtual Money" (registry #3, outdated) as superseded by this module.

## 1. Purpose
An **admin or finance admin** requests new e-money to be issued (generated) into their own account. On approval the e-money is created and credited to the requester; the cash backing is recorded against the fixed system account. This is how e-money enters the system before being distributed downstream.

## 2. Roles & Permissions
- **Only Admin and Finance Admin** can request an e-money issuance. Lower roles (Distributor, Sub-Distributor, SR, Agent) do **not** have the E-money Issuance menu. (Verified: lower roles lack the menu.)
- A **Finance Admin requests issuance to any Finance Admin or Admin** (the approver is **selected** from a dropdown of admins/finance admins — not auto-set).

## 3. Flow / Statuses
- Requester creates an issuance request → **PENDING** → approver approves (→ **APPROVED**) or rejects/denies (→ **REJECTED**).
- Approve and reject require the **approver's** 4-digit PIN.
- Menu: **Request E-money Issuance** (`/virtual-money`), **Approve E-money Issuance** (`/virtual-money/pending`), **E-money Issuance History** (`/virtual-money/history`).

## 4. Business Rules
- **Single pending:** after sending one request, a second is refused ("A similar pending request already exists").
- **Approver's spendable balance is irrelevant** — no money is deducted from the approver. The money is linked to the fixed **system account SADERBA000001** (System Admin "John Doe"), a **normal debit account / cash asset**.
- Amount: entered by the requester; approver is required. (Defect: the form currently accepts decimals — see Known Issues.)
- Remarks: optional, max 500 characters.

## 5. Key Fields & Constraints
- Amount (IQD), Approver (selectable admin/finance admin), Remarks (≤500).
- System/fixed account: **SADERBA000001** (GL head 1100 Cash assets, normal Debit).

## 6. Expected Effects (VERIFIED correct, 27 Dec 2026)
On approval of an issuance of amount X (FA mim+1020 → SA mim+1010, X = 1,000):
- **System account SADERBA000001 (Cash assets, debit) increases by X** (5,000,009,550 → 5,000,010,550). The approver "gets the same amount" into the system cash account.
- **Requester is credited**: spendable e-money **+X** (7,000 → 8,000) and **Total Received +X** (7,000 → 8,000). The requester holds the e-money but owes it (liability) — settled later.
- **Approver is NOT deducted** (SA mim+1010 spendable unchanged at 4,500, even though 4,500 < typical issuance — the approver can have 0 and it still works).
- GL posting is balanced: **Dr Cash assets / Cr Issuance float** (Issuance float 2160 +X). 
- **On reject:** no money moves (system account, approver and requester all unchanged).

## 7. History (two tabs)
- **Approver History** — requests the approver has acted on (as the approver). Shows the Initiator.
- **Requestor History** — the requester's own requests, approved/rejected by their approver. (Defect: no Approver column in the table; approver is shown in the per-row detail view.)
- **View (eye)** opens an "E-money Issuance Details" modal: status, transaction id, amount, created/updated, full **Approver Details** (name, mobile, email, account no), remarks. (Works well.)

## 8. Known Issues (27 Dec 2026 — see "CardSelling - E-Money Issuance & Chart of Accounts Bug Report.xlsx")
- ISS-01 Amount field accepts decimals (e.g. 100.50) — fractional e-money can be issued.
- ISS-02 Request confirmation copy: "IQD100.50" (no space) and "will be generated and store" (should be "stored").
- ISS-03 Single-pending message generic ("A similar pending request already exists") and shown only after confirming.
- ISS-04 Requestor History table has no Approver column (approver only visible via the detail view).
- ISS-05 Approver History lists still-PENDING requests with Approve/Reject actions (duplicates the Approve queue).
- ISS-06 Reject wording inconsistent: dialog says "Deny" / "Deny E-money Issuance" while toast/status say "Rejected"/"REJECTED".
- ISS-07 Approve confirmation mislabels the requester (", Admin" after a Finance Admin) and reads "this account (…)".
- ISS-08 Naming inconsistent: breadcrumbs/URLs "Virtual Money", approve title plural "Approve E-money Issuances".
- ISS-09 Dashboard "Total Transactions" does not count an approved issuance (known dashboard-counter defect).

## 9. Related finding — Finance / Chart of Accounts (ROOT CAUSE: manual DB edits — NOT a product bug)
The general ledger (Finance > Chart of Accounts) is **out of balance by 6,496,000 IQD** (total credits 5,006,505,550 vs total debits 5,000,009,550) — e-money liabilities exceed the cash backing in SADERBA000001.
**Root cause (confirmed by the tester):** wallet balances were edited **directly in the database** for testing (e.g. an SR bumped 3,500 → 3,500,000 = +3,496,500, plus two agent accounts), which raises the liability/credit side **without** the matching cash/debit entry, so the two totals drift apart. The application's own transactions (e.g. E-money Issuance) post **both** sides and keep the ledger balanced — verified in §6. **Therefore this is a test-data artifact, not an application defect.** To re-balance, add funds through the app (issuance debits cash, credits the wallet) or post a matching balancing entry per manual edit. Keep this in mind: the Chart of Accounts will not balance while test wallets are hand-edited.

## 10. Dependencies
- Feeds the Issuance float (2160) that is then distributed via the wallet modules; shares the system account with all cash-backed e-money.
- Test accounts (this round): FA **mim+1020** (ADALAA000656, "Finance Admin User Mahmuda"), SA **mim+1010** (ADALAA000655, "Admin User Mahmuda"). (Note: mim+2011 / mim@ balances were manually edited in DB and are unreliable.)
