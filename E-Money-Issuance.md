# Module: E-Money Issuance (rebranded "Virtual Money" / "Generate Virtual Money")   |   Platform: Web

Status: Requirements updated (permission-based) + Re-tested (29 Dec 2026)
Source: User-authored business rules + QA verification on staging
Last updated: 2026-12-29

> Naming: the UI now uses **E-money Issuance** in the menu, breadcrumbs, titles and URLs (`/e-money-issuance/*`). The old "Virtual Money" name is retired.

## 1. Purpose
An **admin user (Admin / Finance Admin)** with the **"Can request e-money issuance"** permission requests new e-money to be issued (generated) into their own account. On approval the e-money is created and credited to the requester; the cash backing is recorded against the fixed system account. This is how e-money enters the system before being distributed downstream.

## 2. Roles & Permissions (changed 29 Dec 2026)
Access needs **both**: the user is an **admin user (Admin / Finance Admin)** **and** has the matching permission. Being an admin alone is not enough. (Corrected by the module owner on 29 Dec 2026.)
- **Request:** an admin user with **"Can request e-money issuance"** (`CAN_REQUEST_EMONEY_ISSUANCE`).
- **Approve / reject:** the admin user selected in the **Approver** field, if they have **"Can approve e-money issuance"** (`CAN_APPROVE_EMONEY_ISSUANCE`).
- **Admin users without the permission** must not get access to that function.
- **Distributor, Sub-Distributor, SR and Agent** cannot be given either permission and can neither request nor approve. Their permissions are **read-only in this panel**; they are managed in a separate role and permission management application.
- The approver is **selected by the requester** (not auto-set). A requester cannot select themselves.

## 3. Flow / Statuses
- Requester creates an issuance request → **PENDING** → approver approves (→ **APPROVED**) or rejects/denies (→ **REJECTED**).
- Approve and reject require the **approver's** 4-digit PIN.
- Menu: **Request E-money Issuance** (`/e-money-issuance`), **Approve E-money Issuance** (`/e-money-issuance/pending`), **E-money Issuance History** (`/e-money-issuance/history`).

## 4. Business Rules
- **One pending request per approver** (confirmed 29 Dec 2026): a second request to the **same** approver is refused while the first is pending ("A similar pending request already exists"). A request to a **different** approver is allowed.
- **No cancel:** the requester cannot cancel a pending request (by design, confirmed 29 Dec 2026).
- **No new-request notification:** the approver is not notified of a new request (by design, confirmed 29 Dec 2026).
- **Approver's spendable balance is irrelevant** — no money is deducted from the approver. The money is linked to the fixed **system account SADERBA000001** (System Admin "John Doe"), a **normal debit account / cash asset**.
- Amount: required, whole number, minimum 1. The API allows at most 11 digits. (Defects: see Known Issues.)
- Remarks: optional, max 500 characters.

## 5. Key Fields & Constraints
- Amount (IQD), Approver (selectable, eligible approvers only), Remarks (≤500).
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

## 8. Known Issues (re-tested 29 Dec 2026; see "CardSelling - E-Money Issuance Bug Report (29 Dec 2026).xlsx")
High
- EMI-01 Requests with remarks longer than 120 characters cannot be approved ("This transfer could not be completed"), although the form allows 500.
- EMI-02 API accepts an approver who is not in the eligible approver list (e.g. an Agent).
- EMI-04 Simultaneous submissions to the same approver create duplicate pending requests.
- EMI-05 Approver sees a rounded amount (100.5 shown as IQD 101).

Medium
- EMI-06 API accepts decimal amounts (the form now blocks them; ISS-01 partly fixed).
- EMI-09 Dashboard Total Transactions / Received Amounts ignore approved issuances (ISS-09).
- EMI-10 Approve and Reject buttons are cut off at 1366 x 768.
- EMI-11 Approvers with the same name cannot be told apart.
- EMI-12 Initiator Details shows the approver's account number.
- EMI-13 Login tokens are stored in localStorage (BUG-21).
- EMI-14 Security headers are missing on the panel (BUG-22).

Low
- EMI-15 Notifications say "Balance Request" and show a raw timestamp.
- EMI-16 Form does not enforce the 11-digit limit.
- EMI-17 Request confirmation: unformatted amount, unclear text (ISS-02 partly fixed).
- EMI-18 Approve confirmation text is unclear (ISS-07).
- EMI-19 Misleading message for negative or non-numeric amounts.
- EMI-20 Requestor History has no Approver column (ISS-04).
- EMI-21 Pending requests appear in Approver History (ISS-05; its Approve/Reject actions are gone).
- EMI-22 Row action icons have no label or tooltip.

EMI-03, EMI-07 and EMI-08 were withdrawn on 29 Dec 2026: confirmed as expected behaviour (see §4).

Fixed since 27 Dec: ISS-06 (reject wording is consistent), ISS-08 (naming).

## 9. Related finding — Finance / Chart of Accounts (ROOT CAUSE: manual DB edits — NOT a product bug)
The general ledger (Finance > Chart of Accounts) is **out of balance by 6,496,000 IQD** (total credits 5,006,505,550 vs total debits 5,000,009,550) — e-money liabilities exceed the cash backing in SADERBA000001.
**Root cause (confirmed by the tester):** wallet balances were edited **directly in the database** for testing (e.g. an SR bumped 3,500 → 3,500,000 = +3,496,500, plus two agent accounts), which raises the liability/credit side **without** the matching cash/debit entry, so the two totals drift apart. The application's own transactions (e.g. E-money Issuance) post **both** sides and keep the ledger balanced — verified in §6. **Therefore this is a test-data artifact, not an application defect.** To re-balance, add funds through the app (issuance debits cash, credits the wallet) or post a matching balancing entry per manual edit. Keep this in mind: the Chart of Accounts will not balance while test wallets are hand-edited.

## 10. Dependencies
- Feeds the Issuance float (2160) that is then distributed via the wallet modules; shares the system account with all cash-backed e-money.
- Test accounts (this round): FA **mim+1020** (ADALAA000656, "Finance Admin User Mahmuda"), SA **mim+1010** (ADALAA000655, "Admin User Mahmuda"). (Note: mim+2011 / mim@ balances were manually edited in DB and are unreliable.)

## 11. Open Questions
- Access control verified 29 Dec 2026 for an **OnBoardingAdmin without both permissions** and a **Distributor**: menu hidden, direct links open "Unauthorized Access", and the API returns 403 for list, create, approve and reject.
- Not tested separately: Sub-Distributor, SR and Agent.
- Not tested yet: an admin user with only one of the two permissions.
