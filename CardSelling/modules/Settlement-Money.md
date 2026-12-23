# Module: Settlement Money (formerly "Reconciliation / Cash Settlement")   |   Platform: Web

Status: Requirements captured; re-tested on updated panel (23 Dec 2026) — core flow PASS, rename not applied
Source: User-authored test cases (CS_V3) + QA verification on staging
Last updated: 2026-12-23

> Naming: this module is now called **Settlement Money**. The old name "Reconciliation" / "Reconciliation Money" is retired and should not appear in the UI (menu + submenu) or docs. During e-money re-testing the sidebar still showed "Reconciliation Money" — confirm the rename is applied everywhere as part of this round.

## 1. Purpose
A user settles their outstanding **cash** with their direct superior — i.e. the superior **collects cash from the users underneath/downstream of them**. On approval the cash position moves (receivable → payable) and the requester's cash payable clears. **No e-money (spendable balance) moves in settlement.**

## 2. Roles & Permissions
- Each level settles with the level directly above it, up the hierarchy (Agent/SR up to Super Admin).
- The **Approver is auto-set to the requester's direct superior** and is read-only.
- Example test setup (this round): an **SR raises a Settlement request to its Sub-Distributor**; the Sub-Distributor approves and collects the cash.

## 3. Flow / Statuses
- Requester creates a settlement → **PENDING** → approver approves (→ **APPROVED**) or rejects (→ **REJECTED**); the requester may **cancel** their own pending settlement (→ cancelled).
- Approve **and** reject require the **approver's** PIN. The requester **cancelling their own settlement needs no PIN**.

## 4. Business Rules
**Amount**
- The settlement amount equals the requester's **full cash payable** and is **read-only** (not editable). An injected/overridden amount on create must be rejected ("the amount must not be sent").
- Cannot create a settlement when cash payable is 0 → "You have no cash to settle."

**Single pending rule**
- Only one pending settlement per requester; a second is refused with "You already have a pending settlement request."

**Remarks**
- Max **200 characters**. (Prior UI bug: placeholder said 500 while the counter caps at 200 — re-verify this round, BUG-10.)

**Authorization / integrity**
- Approver must be the direct superior — tampering (subordinate/self) → "The approver must be your direct superior."
- A non-designated approver cannot approve → API "No pending request found."
- Requester cannot approve/reject their own settlement, and cannot cancel **another** user's settlement → "No pending request found." (A requester **can** cancel **their own** pending settlement.)
- Acting on an already-processed settlement via API → "No pending request found."

## 5. Key Fields & Constraints
- Amount (read-only = full cash payable), Approver (read-only, auto = direct superior), Remarks (≤200).
- Detail view should show: request number, cash amount, requester details, remarks, and a note that cash is received by the approver and no e-money moves.

## 6. Expected Effects
- **On approval:** approver's cash **receivable decreases** by the amount and cash **payable increases** by it; the **requester's payable clears**. Spendable **e-money unchanged** on both sides.
- **On reject:** no cash moves on either side.

## 6a. History (two tabs) — to verify this round
Settlement Money history should have two tabs, matching the e-money pattern:
- **Approver History** — settlements **I approved** (acting as the approver).
- **Requestor History** — **my own** settlements that were approved/rejected by my approver/superior.

## 7. Endpoints (if known)
- `transaction/balance-request` (create, type **SETTLEMENT_REQUEST**)
- `transaction/approve-request` (Idempotency-Key + attributes {requestNo, status, pin}), plus the shared transaction/* list and balance endpoints.

## 8. Edge Cases & Known Issues (re-tested 23 Dec 2026)
Verified PASS (not bugs): core approval works; on approval the approver's cash receivable decreases and payable increases by the amount (4,300→3,800 receivable, 0→500 payable) with spendable e-money unchanged (10,000); amount field is read-only = full cash payable; confirmation copy is correct ("…records cash received from the requester. No e-money moves."); approver PIN required to approve **and reject**; **reject moves no cash** (payable/receivable/e-money all unchanged) with a clean "Request rejected" toast; **single-pending enforced** ("You already have a pending settlement request."); **requester cancel needs no PIN** ("…cancelled successfully"); history has two tabs; timestamps include the time.

Confirmed issues this round (see consolidated bug report, "Settlement Money" tab):
- STL-01 Module NOT renamed to "Settlement Money" in the UI — menu "Reconciliation Money", submenus "Approve Reconciliation Money" / "Reconciliation Transaction History", breadcrumbs, dashboard "Reconciliation" card and /reconciliation-money URLs all still say "Reconciliation". Only the success toast says "Settlement request approved" (inconsistent).
- STL-02 (BUG-10) Remarks placeholder says "max 500 characters" but the counter caps at 200.
- STL-03 Requestor History has no Approver column (can't see who approved/rejected your settlement); Approver History does show a Requester column.
- STL-04 Approver field read-only but styled as a non-working dropdown (chevron) — same pattern as e-money BUG-06.
- STL-05 When the settlement amount exceeds the approver's cash receivable, the error shows a raw amount ("Amount is more than the cash still receivable (4300.0000).") and the PIN dialog stays open with empty boxes (mirrors BUG-11 raw format + BUG-14 PIN behaviour).
- STL-06 PIN dialog has no Cancel/Close button (only Submit) — same as e-money BUG-27.
- STL-07 Settlement create notification shows a raw ISO timestamp + raw account code ("Cash on hand request of 500 created at 2026-12-23T11:11:10.976018311 is requested by SDBAGA000578."), shown on the requester's own screen (BUG-25/BUG-28 pattern).
- STL-08 Create form opens while a settlement is already pending; user only learns after Create (BUG-13 pattern). The single-pending rule itself is correctly enforced.
- STL-09 Reject has no reason field (approver cannot give a reason; requester cannot see one).

Business-rule note: a settlement can only be approved up to the approver's cash receivable from that requester; an amount above it is refused ("Amount is more than the cash still receivable"). The settlement amount is DB/payable-driven, so a mismatch between the requester's payable and the approver's receivable (e.g. 250,000 vs 4,300) blocks approval — keep the two ledgers in sync.

NOT verified this round (SR account login returned "Login Failed" — likely a different password): the **SR-side reject notification** format (the approver's reject toast is a clean "Request rejected", so the requester-facing rejection message couldn't be captured from the approver side); and the **no-cash case** ("You have no cash to settle"). Re-test once SR credentials are available, or an account with 0 cash payable.

## 9. Dependencies
- Shares role hierarchy and the cash receivable/payable balances with the E-Money module; settlement must not touch spendable e-money.

## 10. Open Questions
- None at this time.
