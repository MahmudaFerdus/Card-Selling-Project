# Module: Generate Virtual Money   |   Platform: Web

> ⚠️ **OUTDATED — business logic changed.** The rules below reflect the version tested on 14 Dec 2026. Mahmuda has updated this module's logic; the new spec is not yet provided. **Do not rely on this doc for current behavior** — replace it when the updated requirements arrive.

Status: Superseded — awaiting updated spec
Source: Business logic given by Mahmuda + verified by QA on staging (old version)
Last updated: 2026-12-17

## 1. Purpose
Lets a privileged admin generate "virtual money" (virtual balance) into their own account. A requestor submits a generate request to an approver; on approval the amount is credited to the requestor's virtual balance.

## 2. Roles & Permissions
- Generate permission is limited to **Finance Admin, Super Admin, System Admin**.
- Distributor and Sub Distributor **cannot** generate virtual money.
- Approver pool: the requestor picks an approver from a global admin list (observed: not restricted to the requestor's direct superior).

## 3. Flow / Statuses
1. Requestor opens Virtual Money > Generate Virtual Money and submits (Amount, Approver, Remarks).
2. Request is created with status **PENDING**.
3. Approver sees it under **Approve Virtual Money Requests** (`/virtual-money/pending`) and approves or rejects.
4. On approval status → **APPROVED**; on rejection → **REJECTED**.
- Routes: `/virtual-money` (requestor list, PENDING only), `/virtual-money/pending` (approver), `/virtual-money/history` (Approver History + Requestor History tabs).

## 4. Business Rules
- A requestor may hold multiple pending requests overall, **but not two pending requests to the same approver** (second one rejected: "A similar pending request already exists"). Rule is per-approver, not per-amount.
- Amount must be a positive number (0 and negatives rejected: "Amount must be a valid positive number").
- Amount and Approver are required.
- Remarks: optional, max 500 chars.

## 5. Key Fields & Constraints
- Amount (number, positive), Approver (searchable dropdown, required), Remarks (≤500).
- Transaction ID prefix: `CSGVM…`.

## 6. Expected Effects
- Per spec: on approval the generated amount should be deposited to the requestor's virtual balance.
- ⚠️ Open: it is not yet confirmed whether that credit should land in the requestor's **Spendable E-money** or a **separate virtual balance** (see Open Questions / Finding VM-11).

## 7. Endpoints (if known)
- `POST virtual-money/generate` (attributes: amount, approverAccountNo, remarks)
- `GET virtual-money/requester/all`, `GET virtual-money/approver-list`
- Approve via panel action on `/virtual-money/pending`.
- `GET transaction/balance` → data.content {balance, payable, receivable, totalReceived} (no virtual-balance field exists).

## 8. Edge Cases & Known Behaviors (verified, old version)
- **VM-11 (Fail, Functional):** after 2 approvals (500 + 5,000), requestor Spendable E-money unchanged (6,588,551); no virtual-balance view anywhere in panel.
- **VM-12 (Fail, Security):** approval needs **no transaction PIN** (only Cancel/Approve), unlike e-money/settlement approvals.
- **VM-13 (Fail, Security):** requestor gets "Unauthorized" on `/virtual-money/history`; approved requests drop off the requestor list (shows PENDING only).
- **VM-14 (Fail, UI/UX):** "A similar pending request already exists" is misleading (fires per-approver even for a different amount).
- **VM-15 (Fail, UI/UX):** generate confirm dialog shows "IQD5000" (no space/separator) and "store into your account" (should be "stored").

## 9. Dependencies
- Shares the role hierarchy and account balances with E-Money and Settlement modules.

## 10. Open Questions
- Should the approved generated amount credit Spendable E-money or a separate virtual balance? (decides whether VM-11 is a true credit bug or a missing requestor-side view).
