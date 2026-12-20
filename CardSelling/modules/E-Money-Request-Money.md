# Module: E-Money Request Money   |   Platform: Web (panel); Agent→SR via App/API

Status: Requirements captured + Tested
Source: User-authored test cases (CS_V3) + QA verification on staging
Last updated: 2026-12-17

## 1. Purpose
A user requests an e-money (spendable balance) top-up from their direct superior. On approval, spendable e-money moves from the approver to the requester by the exact amount.

## 2. Roles & Permissions
- Each level requests from the level directly above it, up the hierarchy (Agent → SR → Sub Distributor → Distributor → Finance Admin 1 → Finance Admin 2 → Super Admin → System Admin).
- The **Agent → SR** step runs via the app/API and is out of scope for the admin panel; SR upward is done in the panel.
- The **Approver is auto-set to the requester's direct superior** and is read-only (not chosen by the requester).

## 3. Flow / Statuses
- Requester creates a request → status **PENDING** → approver approves (→ **APPROVED**) or rejects (→ **REJECTED**); requester may **cancel** their own pending request (→ cancelled).
- Approve and reject require the **approver's** 4-digit transaction **PIN**. The requester **cancelling their own request needs no PIN**.

## 4. Business Rules
**Amount**
- Whole number only; **min 250**, **max 9,999,999,999**.
- Empty → "Amount is required". 0 or below 250 → "Amount must be at least 250". Decimal → "Amount must be a whole number". Negative → rejected, no request created. Above max → "Amount cannot exceed 9,999,999,999".

**Remarks**
- Max **200 characters**; must accept Arabic text and emoji and show them correctly.

**Single pending rule**
- A requester may have only **one pending request at a time**; a second is refused with "You already have a pending e-money request." (So a new request cannot be sent until the current one is approved/rejected/cancelled.)

**PIN**
- Required for **approve and reject** (the **approver's** PIN); **not required** for the requester to **cancel** their own request.
- Exactly 4 digits, digits only. Wrong PIN → "Wrong PIN. Please try again." and the request stays pending. Incomplete (3-digit) PIN → submit disabled, "PIN must be exactly 4 digits".

**Funds**
- Approver with insufficient funds → approval refused with "Insufficient funds for this transfer"; no balances change.

**Authorization / integrity**
- Approver must be the requester's direct superior — tampering to a non-superior → "The approver must be your direct superior."
- Unknown/inactive approver → "Approver not found or is inactive."
- Requester cannot approve/reject their own or another user's request, and cannot cancel **another** user's request → API "No pending request found." (A requester **can** cancel **their own** pending request.)
- Invalid status on approve API → "Status must be APPROVED or REJECTED."
- Acting on an already-processed request → "No pending request found."
- No token or a logged-out/old token → **401 Unauthorized**.

## 5. Key Fields & Constraints
- Amount (whole, 250 – 9,999,999,999), Approver (read-only, auto = direct superior), Remarks (≤200).
- Detail view should show: request number, amount, commission, requester name/mobile/email, remarks.

## 6. Expected Effects
- **On approval:** approver's spendable e-money decreases by the amount; requester's increases by the same. (Verified.)
- **On reject:** no e-money moves.
- History should show each request with the correct APPROVED/REJECTED status **and who approved/rejected it**.
- Dashboard: Total Transactions should increase by 1 per approval; Transaction Summary Sent/Received should reflect approved transactions.

## 7. Endpoints (if known)
- `transaction/balance-request` (create, type **EMONEY_REQUEST**)
- `transaction/approve-request` (needs Idempotency-Key header + Content-Type: application/json; attributes {requestNo, status, pin})
- `transaction/cancel`, `transaction/pending-requests`, `transaction/requester/view-requests`, `transaction/approver/view-requests`, `transaction/balance`.

## 8. Edge Cases & Known Issues (observed in testing)
- Amount field shows no thousands separator while typing.
- Approver field is read-only but styled as a (non-working) dropdown with a chevron.
- Validation wording inconsistent (e.g. negative shows "whole number" instead of min/greater-than-0).
- "Device Added" toast shows a raw ISO timestamp.
- Requestor History has no Approver column.
- Active Users chart: multi-word axis labels lack spaces and overlap the legend.
- Rejection notification shows amount as "250.0000" and a raw ISO timestamp.
- Request form opens while a request is already pending; the user only learns after Create.
- PIN dialog stays open and empty after an "Insufficient funds" error.
- Dashboard: Total Transactions not incrementing; Transaction Summary stuck at 0 IQD; previous user's dashboard data flashes ~2s after switching users.

## 9. Dependencies
- Shares role hierarchy and balances with Settlement and Virtual Money modules.

## 10. Open Questions
- Exact commission calculation (shown in detail view) — not specified.
