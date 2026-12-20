# Module: POS Purchase (Inventory)   |   Platform: App / POS (API)

Status: Requirements captured + Tested (20 Dec 2026)
Source: Business logic given by Mahmuda + POS collection + QA verification on staging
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
- **Merchant credit is real-time** (confirmed by product owner).
- Idempotency-Key header is required on purchase.
- Amount used for commission matching = the quote's `purchaseAmount` (base). Percentage commission = that % of the base (e.g. 8.5% of 1,500 = 128).

## 5. Key Fields & Constraints
- Pre-purchase: productBundleId, qty, operatorId (per product; Korek = 116), inventoryReqParam (top-ups need `subscriber_no` / MSISDN ≥ 9 chars).
- Purchase: quoteToken, pin (agent PIN 2580), Idempotency-Key header.
- Transaction ID prefix: `CSBP…`.

## 6. Expected Effects
- Agent spendable balance − totalAmount.
- System merchant balance + base (purchaseAmount).
- Commission merchant balance + commissionAmount.
- Voucher issued (serial + PIN) on fulfilment.

## 7. Endpoints (if known) — base `https://staging-apigw-pos.cardselling.cash/`
- `POST public/auth/signin`, `POST public/2fa/auth/signin`, `POST public/2fa/auth/resend`
- `GET private/transaction/balance` → data.content {balance, payable, receivable, totalReceived}
- `GET private/agent/fetch/all/products?categoryType=…`, `GET private/agent/fetch/all/product-bundles?productId=…`, `GET private/agent/fetch/details/product-bundles?bundleId=…`
- `POST private/validation/pre-purchase`, `POST private/purchase` (needs Idempotency-Key), `GET private/verify-purchase-transaction?transactionId=…`
- Merchant balances read on the admin side: `GET .../admin .../get-all-merchants` (by accountNo).

## 8. Edge Cases & Known Behaviors (verified)
- **POS-09/10 (Fail, Functional — CRITICAL):** On a commissioned purchase the **agent is debited the full total** (e.g. 1,628 = base 1,500 + commission 128) and the voucher is delivered, but **neither merchant is credited** — System Merchant (SMERBA000031) stayed 64,667,648 and Commission Merchant (SMALAA000586) stayed 9,937.6 across 4 purchases. Since merchant credit should be real-time, the base + commission are unaccounted (money leaves the agent but never reaches the merchants).
- Product state restriction is **product-level** (`stateIds` on the product), not bundle-level. Bundle 60 "10K" belongs to product **Korek (id 1, operatorId 116, merchantAccountNo SMERBA000031)**; Korek was restricted to state `[1]` (Al Anbar) and had to include the agent's state (Baghdad, stateId 3) to be purchasable. Setting multiple states via `PUT update/product/state/{id}` resulted in "all states" (`stateIds: []`).
- POS access token has a short idle timeout (observed ~minutes) despite a longer JWT exp.

## 9. Dependencies
- **Commission Management** (panel) defines the rules applied here.
- Shares the role hierarchy and balances with the other modules.

## 10. Open Questions
- Root cause of the merchant-credit miss (POS-09/10) — raise with engineering; agent debit and voucher fulfilment work, only merchant crediting is missing.
