# Module: E-Money Recovery (Reversal)   |   Platform: Web (admin panel)
Status: Requirements captured | Tested (30 Dec 2026) — Reversal flow PASS
Source: Mahmuda (QA) — business logic given in chat   |   Last updated: 2026-12-30

## 1. Purpose
Recover e-money from a wrong/erroneous transaction. **Reversal** undoes an approved e-money request — e.g. a user approved another user's money request for the wrong amount. The amount is returned to the **original sender**. (A second submenu, **Pull Back**, also exists under E-money Recovery — not covered here.)

## 2. Roles & Permissions
- Performed from the admin panel by an authorised admin (tested as **Finance Admin**). Requires the acting admin's **4-digit transaction PIN**.

## 3. Flow / Hierarchy / Statuses
1. Go to **E-money Recovery › Reversal**.
2. Enter the **approved e-money request number** → **Search Transaction**.
3. The transaction details load (amount, debit-from, credited-to, fees, remark).
4. Enter a **Reversal Reason** (required) and the **4-digit PIN**, then **Confirm Reversal**.
5. The amount is credited back to the **original sender**; a new reversal transaction is recorded.

## 4. Business Rules
- Only an **approved** e-money request can be reversed; an unknown or already-reversed id returns "No approved e-money request found."
- A transaction can be reversed **once** (no double reversal).
- Confirm is gated until a reason and a full 4-digit PIN are entered; wrong PIN is rejected server-side.
- **Account lockout:** 3 wrong PIN/password attempts block the account — do NOT trigger during QA.

## 5. Key Fields & Constraints
- Search: E-money request number (format `CSEMR…`).
- Authorization: Reversal Reason (textarea, required), 4-box PIN (Show PIN toggle), Confirm Reversal.

## 6. Expected Effects (balances, notifications, side effects)
- Sender balance **+amount**, receiver balance **−amount** (reverses the original transfer).
- A new transaction of type **EMONEY_REVERSAL** (id `CSREV…`) is created with sender/receiver swapped vs the original.
- Statement (ledger) records a credit to the sender and a debit to the receiver with updated current balances.

## 7. Endpoints (observed)
- `POST /api/v1/private/transaction/info` — search/lookup the transaction by id.
- `POST /api/v1/private/transaction/virtual-balance/reversal` — perform the reversal (returns "Balance reversed successfully"; wrong PIN → 400 "Wrong PIN. Please try again.").

## 8. Verified test (30 Dec 2026) — full report in "CardSelling - E-Money Recovery (Reversal) Test Report.xlsx"
Test txn **CSEMR2612300000000231** (EMONEY_TRANSFER, 1,000 IQD): original Finance Admin (ADALAA000668) → Distributor (DSALAA000677). Reversal executed by Finance Admin mim+1060.
- **Reversal PASS:** "Balance reversed successfully" (HTTP 200).
- **Balances (dashboard + Statement agree exactly):** FA 1,501,000 → **1,502,000** (+1,000, returned to sender); Distributor 198,990 → **197,990** (−1,000).
- **Admin Report › Transaction List:** new `CSREV2612300000000080`, type EMONEY_REVERSAL, Distributor → FA, SUCCESS.
- **Statement List:** FA credit 1,000 (bal 1,502,000); Distributor debit 1,000 (bal 197,990) — double-entry consistent.
- **Negatives all handled:** empty search (required); invalid id ("No approved e-money request found."); empty/partial PIN (Confirm disabled); wrong PIN ("Wrong PIN. Please try again.", tested once); double reversal blocked.

### Findings (all Low)
- **ER-01:** already-reversed vs non-existent id show the same "No approved e-money request found." message (can't distinguish).
- **ER-02:** empty-search uses the native browser tooltip, not the app's styled inline error.
- **ER-03:** the original transaction still shows STATUS = SUCCESS in the Transaction List (not flagged "Reversed"); reversal is a separate linked entry.
- **ER-04 (confirm w/ dev):** `/transaction/info` returned 400 once on an incompletely-entered id during rapid submit.

## 9. Dependencies
- E-Money Request / Issuance (the transaction being reversed); transaction PIN (auth); Admin Report (Transaction List, Statement List) for verification.

## 10. Open Questions
- Should the original transaction be flagged "Reversed" in the Transaction List (ER-03)?
- Scope of the **Pull Back** submenu (not yet tested) and how it differs from Reversal.
- Which roles/permissions may perform a reversal (tested as Finance Admin only).
