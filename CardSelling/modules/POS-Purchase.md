# Module: POS Purchase (Inventory)   |   Platform: App / POS (API)

Status: Requirements captured + Tested + Verified (20 Dec 2026)
Source: Business logic given by Mahmuda + POS collection + QA verification on staging (DB ledger confirmed)
Last updated: 2026-12-20

## 1. Purpose
An agent buys a product bundle (e.g. a mobile top-up / voucher) through the POS app. The product's base value is debited from the agent and credited to the product's **system merchant**. If an active commission rule matches, the commission is added on top: the agent pays base + commission, the system merchant still gets only the base, and the **commission (profit) merchant** gets the commission.

## 2. Roles & Permissions
- Purchases are made by an **Agent** (POS app).
- A product is only purchasable if the agent's **registered state** is in the product's `stateIds` (empty `stateIds` = all states). Otherwise → "This product is not available in your state."

## 3. Flow / Statuses
1. **Sign in** — `POST public/auth/signin` (email+password) → returns a 2FA token and sends an OTP to the agent's email → `POST public/2fa/auth/signin` (token+otp) → `access_token`. (2FA may be off for some accounts, returning the token directly.)
2. **Pre-purchase (quote)** — `POST private/validation/pre-purchase` {productBundleId, qty, operatorId, inventoryReqParam:[{key:"subscriber_no", value}]} → returns `quoteToken` + `purchaseAmount` (base), `commissionAmount`, `totalAmount`.
3. **Purchase** — `POST private/purchase` {quoteToken, pin} with an **`Idempotency-Key` header** → `SUCCESS`, issues a voucher (deliverableType "voucher"); transactionType `INVENTORY_PURCHASE`.

## 4. Business Rules — money flow
- **Without commission:** agent is debited the **base value**; the **system merchant** (the product's `merchantAccountNo`) is credited the base value.
- **With commission** (active rule matches the amount, range inclusive of endpoints): agent is debited **base + commission**; system merchant is credited **only the base**; **commission merchant** is credited **only the commission**.
- Commission is always **positive** (no negative commission).
- **Merchant credit is real-time**, posted in the same transaction as balanced double-entry (verified — see §8).
- Idempotency-Key header is required on purchase.
- Amount used for commission matching = the quote's `purchaseAmount` (base). Percentage commission = that % of the base (e.g. 8.5% of 1,500 = 128).

## 5. Key Fields & Constraints
- Pre-purchase: productBundleId, qty, operatorId (per product; Korek = 116), inventoryReqParam (top-ups need `subscriber_no` / MSISDN ≥ 9 chars).
- Purchase: quoteToken, pin (agent PIN 2580), Idempotency-Key header.
- Transaction ID prefix: `CSBP…`.

## 6. Expected Effects — VERIFIED (double-entry ledger)
For a commissioned purchase of bundle 60 "10K" (base 1,500, commission 128 @ 8.5%), txn `CSBP2612200000046101` posted four balanced ledger rows:
| # | Account | Type | Purpose | Amount | Before → After |
|---|---|---|---|---|---|
| 1 | Agent AGBAGA000580 | DEBIT | PRINCIPAL | 1,500 | 966,190 → 964,690 |
| 2 | System Merchant SMERBA000031 | CREDIT | PRINCIPAL | 1,500 | 68,467,195.8 → 68,468,695.8 |
| 3 | Agent AGBAGA000580 | DEBIT | COMMISSION | 128 | 964,690 → 964,562 |
| 4 | Commission Merchant SMALAA000586 | CREDIT | COMMISSION | 128 | 15,778.6 → 15,906.6 |
So agent −1,628 total; system merchant +1,500 (base); commission merchant +128 (commission). All correct and real-time. A voucher (serial + PIN) is issued on fulfilment.

## 7. Endpoints (if known) — base `https://staging-apigw-pos.cardselling.cash/`
- `POST public/auth/signin`, `POST public/2fa/auth/signin`, `POST public/2fa/auth/resend`
- `GET private/transaction/balance` → data.content {balance, payable, receivable, totalReceived}  (reliable for the AGENT's own balance)
- `GET private/agent/fetch/all/products?categoryType=…`, `GET private/agent/fetch/all/product-bundles?productId=…`, `GET private/agent/fetch/details/product-bundles?bundleId=…`
- `POST private/validation/pre-purchase`, `POST private/purchase` (needs Idempotency-Key), `GET private/verify-purchase-transaction?transactionId=…`

## 8. Edge Cases & Known Behaviors (verified)
- **Merchant crediting works correctly** (base → system merchant, commission → commission merchant), posted real-time as balanced double-entry in the `balance` ledger. Confirmed against the DB for txn CSBP2612200000046101.
- **Balance-source caveat (for QA):** the admin `get-all-merchants` endpoint's `balance` field does **not** match the live ledger (it read 64,667,648 for SMERBA000031 vs the ledger's ~68.4M, and 9,937.6 for SMALAA000586 vs 15,778.6). For purchase/commission verification, trust the **DB `balance` ledger** (or `balance_before`/`balance_after` per transaction), not `get-all-merchants`.
- Product state restriction is **product-level** (`stateIds` on the product), not bundle-level. Bundle 60 "10K" belongs to product **Korek (id 1, operatorId 116, merchantAccountNo SMERBA000031)**; Korek was restricted to state `[1]` (Al Anbar) and had to include the agent's state (Baghdad, stateId 3) to be purchasable. Setting multiple states via `PUT update/product/state/{id}` resulted in "all states" (`stateIds: []`).
- POS access token has a short idle timeout (observed ~minutes) despite a longer JWT exp.

## 9. Dependencies
- **Commission Management** (panel) defines the rules applied here.
- Shares the role hierarchy and balances with the other modules.

## 10. Open Questions
- None at this time. (Earlier "merchant not credited" concern was a QA measurement error — reading `get-all-merchants` instead of the ledger — now resolved.)
