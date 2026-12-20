# Module: Reconciliation / Cash Settlement   |   Platform: Web

Status: Requirements captured + Tested
Source: User-authored test cases (CS_V3) + QA verification on staging
Last updated: 2026-12-17

## 1. Purpose
A user settles their outstanding **cash** with their direct superior. On approval the cash position moves (receivable → payable) and the requester's cash payable clears. **No e-money moves** in settlement.

## 2. Roles & Permissions
- Each level settles with the level directly above it, up the hierarchy (SR up to Super Admin).
- The **Approver is auto-set to the requester's direct superior** and is read-only.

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
- Max **200 characters**. (UI bug: placeholder currently says 500 — see Known Issues.)

**Authorization / integrity**
- Approver must be the direct superior — tampering (subordinate/self) → "The approver must be your direct superior."
- A non-designated approver cannot approve → API "No pending request found."
- Requester cannot approve/reject their own settlement, and cannot cancel **another** user's settlement → "No pending request found." (A requester **can** cancel **their own** pending settlement.)
- Acting on an already-processed settlement via API → "No pending request found."

## 5. Key Fields & Constraints
- Amount (read-only = full cash payable), Approver (read-only, auto = direct superior), Remarks (≤200).
- Detail view should show: request number, cash amount, requester details, remarks, and a note that cash is received by the approver and no e-money moves.

## 6. Expected Effects
- **On approval:** approver's cash **receivable decreases** by the amount and cash **payable increases** by it; the **requester's payable clears**. Spendable **e-money unchanged** on both sides. (Verified.)
- **On reject:** no cash moves on either side.
- History shows each settlement with the correct APPROVED/REJECTED status.

## 7. Endpoints (if known)
- `transaction/balance-request` (create, type **SETTLEMENT_REQUEST**)
- `transaction/approve-request` (Idempotency-Key + attributes {requestNo, status, pin}), plus the shared transaction/* list and balance endpoints.

## 8. Edge Cases & Known Issues (observed in testing)
- Remarks placeholder says 500 but the counter caps at 200, which is the correct limit (CARD-2110).
- Reject notification shows raw amount ("250.0000") and a raw ISO timestamp instead of formatted values.
- Reject has no reason field (approver cannot give a reason; requester cannot see one).

## 9. Dependencies
- Shares role hierarchy and the cash receivable/payable balances with the E-Money module; settlement must not touch spendable e-money.

## 10. Open Questions
- None at this time.
