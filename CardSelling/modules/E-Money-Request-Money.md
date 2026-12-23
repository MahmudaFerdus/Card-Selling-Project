# Module: E-Money Request Money   |   Platform: Web (panel); Agent→SR via App/API

Status: Requirements captured + Re-tested on updated panel
Source: User-authored test cases (CS_V3) + QA verification on staging
Last updated: 2026-12-23

## 1. Purpose
A user requests an e-money (spendable balance) top-up from their direct superior. On approval, spendable e-money moves from the approver to the requester by the exact amount.

## 2. Roles & Permissions
- Each level requests from the level directly above it, up the hierarchy (Agent → SR → Sub Distributor → Distributor → Finance Admin 1 → Finance Admin 2 → Super Admin → System Admin).
- The **Agent → SR** step runs via the app/API and is out of scope for the admin panel; SR upward is done in the panel.
- The **Approver is auto-set to the requester's direct superior** and is read-only (not chosen by the requester).

## 2a. Updated panel layout (re-touchment, Dec 2026)
- Sidebar menu **E-money Request** has three items:
  - **Request E-money** (`/request-money`) — create + list own requests.
  - **Approve E-money Request** (`/request-money/approve`) — approver's pending queue.
  - **E-money Request History** (`/request-money/history`) — two tabs (see §6a).
- Request list / approve queue columns: **S.No, Request No, Amount, Commission, Status, Remarks, Created At, Actions**. A **Commission** column now exists (shows IQD 0 for a plain e-money request).
- **Amount** is now an HTML number input (type=number): it strips grouping/commas, so it shows `2500` while lists show `IQD 2,500`.
- **Created At** now shows a formatted date **and** time (e.g. `Dec 22, 2026, 03:36 PM`) — the earlier "no time" issue is fixed.
- Approve/Reject flow: a **confirmation dialog** ("Are you sure you want to approve/reject … for IQD X? Where commission is IQD 0") → then a **PIN dialog** ("Enter your PIN", 4 boxes, Show PIN toggle, Security Notice, Submit). Cancel uses a separate confirm ("Yes, Cancel Request") with **no PIN**.

## 3. Flow / Statuses
- Requester creates a request → status **PENDING** → approver approves (→ **APPROVED**) or rejects (→ **REJECTED**); requester may **cancel** their own pending request (→ cancelled).
- Approve and reject require the **approver's** 4-digit transaction **PIN**. The requester **cancelling their own request needs no PIN**.

## 4. Business Rules
**Amount**
- Whole number only; **min 250**, **max 9,999,999,999**.
- Empty → should be "Amount is required". 0 or below 250 → "Amount must be at least 250". Decimal → "Amount must be a whole number". Negative → rejected, no request created. Above max → "Amount cannot exceed 9,999,999,999".
- Known defect: empty and negative amounts both show "Amount must be a whole number" (see §8, BUG-12).

**Remarks**
- Max **200 characters** (placeholder "Optional remarks (max 200 characters)", 0/200 counter); must accept Arabic text and emoji and show them correctly.

**Single pending rule**
- A requester may have only **one pending request at a time**; a second is refused with "You already have a pending e-money request." (Known defect: the form still opens while one is pending — see §8, BUG-13.)

**PIN**
- Required for **approve and reject** (the **approver's** PIN); **not required** for the requester to **cancel** their own request.
- Exactly 4 digits, digits only. Wrong PIN → "Wrong PIN. Please try again." and the request stays pending. Incomplete (3-digit) PIN → submit disabled, "PIN must be exactly 4 digits".

**Funds**
- Approver with insufficient funds → approval refused with "Insufficient funds for this transfer"; no balances change. (Known defect: PIN dialog stays open/empty after the error — see §8, BUG-14.)

**Authorization / integrity**
- Approver must be the requester's direct superior — tampering to a non-superior → "The approver must be your direct superior."
- Unknown/inactive approver → "Approver not found or is inactive."
- Requester cannot approve/reject their own or another user's request, and cannot cancel **another** user's request → API "No pending request found." (A requester **can** cancel **their own** pending request.)
- Invalid status on approve API → "Status must be APPROVED or REJECTED."
- Acting on an already-processed request → "No pending request found."
- No token or a logged-out/old token → **401 Unauthorized**.

## 5. Key Fields & Constraints
- Amount (whole, 250 – 9,999,999,999), Approver (read-only, auto = direct superior), Remarks (≤200), Commission (display, IQD 0 for plain request).
- Detail view should show: request number, amount, commission, requester name/mobile/email, remarks.

## 6. Expected Effects
- **On approval:** approver's spendable e-money decreases by the amount; requester's increases by the same. (Verified — balances move correctly in the ledger.)
- **On reject:** no e-money moves.
- Dashboard: Total Transactions should increase by 1 per approval; Transaction Summary Sent/Received should reflect approved transactions. (Both still broken — see §8.)

## 6a. History (two tabs)
`E-money Request History` has two tabs:
- **Approver History** — requests **I approved** (acting as the approver). Shows a **Requester** column.
- **Requestor History** — **my own requests** that were approved/rejected by my approver/superior. (Known defect: still has **no Approver column** — see §8, BUG-08.)

## 7. Endpoints (if known)
- `transaction/balance-request` (create, type **EMONEY_REQUEST**)
- `transaction/approve-request` (needs Idempotency-Key header + Content-Type: application/json; attributes {requestNo, status, pin})
- `transaction/cancel`, `transaction/pending-requests`, `transaction/requester/view-requests`, `transaction/approver/view-requests`, `transaction/balance`.

## 8. Edge Cases & Known Issues (re-verified 2026-12-23 on updated panel)
Still present (bug IDs per the consolidated bug report):
- BUG-01 Dashboard Total Transactions does not increment after an approval.
- BUG-02 Dashboard Transaction Summary Sent/Received stays 0 IQD after approvals.
- BUG-04 "Device Added" notification shows a raw ISO timestamp.
- BUG-06 Approver field is read-only but styled as a (non-working) dropdown with a chevron.
- BUG-07 Amount field shows no thousands separator while typing (now a number input).
- BUG-08 Requestor History has no Approver column.
- BUG-09 Active Users chart: multi-word axis labels lack spaces and overlap the legend.
- BUG-11 Rejection notification shows amount as "5000.0000" and a raw ISO timestamp.
- BUG-12 Empty and negative amounts both show "Amount must be a whole number".
- BUG-13 Request form opens while a request is already pending; user only learns after Create.
- BUG-14 PIN dialog stays open and empty after an "Insufficient funds" error.
New on the updated panel:
- BUG-25 Realtime toast notifications are shown to the acting user, not the counterparty.
- BUG-26 Approve/Reject confirmation copy is grammatically wrong ("Where commission is IQD 0").
- BUG-27 PIN dialog has no Cancel/Close button (only Submit; Esc to dismiss).
- BUG-28 "Cash on Hand Request" notification shows a raw ISO timestamp + raw account code.
- BUG-29 Row action icons (view/approve/reject/cancel) have no accessible label/tooltip.
Fixed since last round:
- BUG-05 Created At now shows date + time (was "no time").
Security (re-verified, see Index §Security): BUG-17/18/19/20 over-permissioned API (admin API answers "permit for all"; admin can read plaintext OTP), BUG-21 tokens in localStorage, BUG-22 security headers missing, BUG-24 no rate limiting.

## 9. Dependencies
- Shares role hierarchy and balances with Settlement Money and Virtual Money modules.

## 10. Open Questions
- Exact commission calculation (shown in detail view) — not specified.
