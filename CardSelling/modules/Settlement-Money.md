# Module: Settlement Money (formerly "Reconciliation / Cash Settlement")   |   Platform: Web

Status: Requirements captured; re-test on updated panel in progress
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

## 8. Edge Cases & Known Issues (from prior round; re-verify this round)
- BUG-10 Remarks placeholder said 500 but the counter caps at 200 (200 is the correct limit).
- Reject notification shows raw amount ("250.0000") and a raw ISO timestamp instead of formatted values.
- Reject has no reason field (approver cannot give a reason; requester cannot see one).
- (New observations from this round will be appended after testing.)

## 9. Dependencies
- Shares role hierarchy and the cash receivable/payable balances with the E-Money module; settlement must not touch spendable e-money.

## 10. Open Questions
- None at this time.
