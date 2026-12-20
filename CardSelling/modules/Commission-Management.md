# Module: Commission Management   |   Platform: Web (panel)

Status: Requirements captured + Tested (17 Dec 2026)
Source: Business logic given by Mahmuda + QA verification on staging
Last updated: 2026-12-20

## 1. Purpose
Admins configure commission rules that apply to transactions (e.g. POS inventory purchases). A rule maps a sender → receiver + transaction type + currency to an amount range and a commission (percentage or fixed) paid to a commission merchant.

## 2. Roles & Permissions
- Configured in the panel under **Commissions > Commission Management** (Finance Admin and above).
- For an inventory purchase rule: **Sender = Agent, Receiver = System Merchant, Transaction Type = Inventory Purchase**.

## 3. Flow / Actions
- Add Commission (form), Edit (pencil), View (eye), Delete (trash), and Filter (sender/receiver/status/transaction type).

## 4. Business Rules
- **No overlap:** active rules for the same sender, receiver, currency and transaction type must not overlap. Overlap → "Commission config range overlaps with an existing configuration." (Only **active** rules are checked — an active rule may overlap an inactive one.)
- Amount ranges are **inclusive** of both endpoints (From and To).
- **From < To** required → "To amount must be greater than From amount."
- **Commission amount** must be zero or positive (no negative). Percentage charge type must be **0–100** → "A percentage commission must be between 0 and 100."
- Charge type: **Percentage** or **Fixed**.
- Status: **Active** or **Inactive** (only active rules apply and are overlap-checked).
- Commission account must be a real **commission merchant** → else "Provided merchant account number is not a commission merchant."
- **Edit:** From/To/Amount/Charge Type are **locked (read-only) by design**; only Sender, Receiver, Transaction Type, Commission merchant, Currency and Status are editable.

## 5. Key Fields & Constraints
- Sender, Receiver, Transaction Type, Currency (IQD), From Amount, To Amount, Commission merchant, Commission Charge Type, Amount, Status.
- The list's ACCOUNT NO column shows the **commission merchant** account.

## 6. Expected Effects
- A matching active rule adds its commission to a purchase (see POS-Purchase module): commission merchant is credited the commission; system merchant still gets only the base.

## 7. Endpoints (if known) — admin gateway
- `GET fetch/commission/configs?page&size` (list), `POST save/commission/configs` (create; attributes {sender, receiver, currency, fromAmount, toAmount, transactionTypeId, state, commissionChargeType, amount, commissionAccountNo}).

## 8. Edge Cases & Known Behaviors (verified)
- Server-side validation mirrors the UI: negative amount, percentage>100, From>To, and overlap are all rejected with 400 at the API (not UI-only); unauthenticated → 401; non-commission-merchant account → 400. (All Pass — good defense in depth.)
- Minor: the negative-amount message says "zero or positive," so a **0** commission is technically allowed by the field.

## 9. Dependencies
- Rules here are consumed by **POS Purchase** (Inventory) to compute commission.

## 10. Open Questions
- None at this time.
