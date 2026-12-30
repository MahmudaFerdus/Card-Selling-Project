# CardSelling — Business Requirements Registry

Persistent requirements store for the **CardSelling** admin panel (web) and app, maintained in this Project so it survives across chats and is available to any future session (and your team). Mirrored to GitHub: **https://github.com/MahmudaFerdus/Card-Selling-Project**

_Last updated: 2026-12-30_

## How this works
- Stored in the **Project** (and mirrored to the GitHub repo above), not personal memory. Any new chat attached to project "CardSelling(Mahmuda)" can read these docs — so you won't have to re-give requirements.
- **One doc per module** under `CardSelling/modules/`. This index is the master registry + status tracker.
- You give me business logic in whatever form is easiest (paste text, upload a doc/sheet, Jira export, screenshots). I normalize each module into the **standard template** below, save it here, and confirm it's stored.

## What I need from you per module
Give whatever you have; I'll mark anything missing as "Not specified" and only chase what blocks testing.
1. **Module name + platform** (Web / App / Both)
2. **Purpose** — what it does
3. **Roles & permissions** — who can do what
4. **Flow / hierarchy** — approval chain and statuses
5. **Business rules** — validations, min/max, uniqueness rules, state transitions
6. **Key fields & constraints**
7. **Expected effects** — balance movements, notifications, side effects
8. **Edge cases / known behaviors**
9. **Dependencies** on other modules

## Security rule (important)
This project may be shared with your team, so I will **never store passwords, PINs, tokens, or API keys** in these docs. Accounts are recorded by **role + account number/email label only**. Give secrets in chat at run time, not in docs.

## Standard module template
```
# Module: <name>   |   Platform: Web / App / Both
Status: Requirements captured | Tested | Verified
Source: <who/where>   |   Last updated: <date>

## 1. Purpose
## 2. Roles & Permissions
## 3. Flow / Hierarchy / Statuses
## 4. Business Rules (validation, limits, uniqueness, state machine)
## 5. Key Fields & Constraints
## 6. Expected Effects (balances, notifications, side effects)
## 7. Endpoints (if known)
## 8. Edge Cases & Known Behaviors
## 9. Dependencies
## 10. Open Questions
```

## Common: Role hierarchy & test accounts (labels only — no secrets)
Hierarchy (low → high):
`Agent → Sales Representative (SR) → Sub Distributor → Distributor → Finance Admin 1 → Finance Admin 2 → Super Admin → System Admin`

| Role | Email | Account No |
|---|---|---|
| System Admin | admin@cardselling.com | SADERBA000001 |
| Super Admin (use this one) | kabbo+1@newroztech.com (apurbo admin) | ADERBA000013 |
| Finance Admin 1 | mim+2011@newroztech.com (Finance Admin Mahmuda) | ADBAGA000576 |
| Distributor | mim+2012@newroztech.com | DSBAGA000577 |
| Sub Distributor | mim+2013@newroztech.com | SDBAGA000578 |
| Sales Representative | mim+2014@newroztech.com | SRBAGA000579 |
| Agent | mim+2015@newroztech.com | AGBAGA000580 (state: Baghdad) |

- Merchants: **System Merchant** SMERBA000031 (kabbo+56@newroztech.com) · **Commission Merchant** SMALAA000586 (Mim, mim+4045@newroztech.com).
- **Do NOT use `mim+2017@newroztech.com` (ADBAGA000582, Super Admin)** — out of hierarchy, per your instruction.
- **E-Money Issuance test accounts (27 Dec, reliable):** Super Admin **mim+1010@newroztech.com** (ADALAA000655, "Admin User Mahmuda") · Finance Admin **mim+1020@newroztech.com** (ADALAA000656, "Finance Admin User Mahmuda"). System/fixed cash account **SADERBA000001** (normal debit, cash asset). Note: mim+2011 / mim@ balances were manually edited in DB and are unreliable.
- **User Management test accounts (30 Dec, reliable):** Onboarding Admin **mim+1050@newroztech.com** (ADALAA000667) · Finance Admin **mim+1060@newroztech.com** (ADALAA000668, "Ferdus Finance Admin") · Distributor **mim+1070@newroztech.com** (DSALAA000677, "Ferdus Distributor") · Sub Distributor **mim+1025@newroztech.com** (SDALAA000681) · Sub Distributor **mim+1026@newroztech.com** (SDALAA000682) · Sales Representative **mim+1027@newroztech.com** (SRALAA000683, App only). New QA users use email format `mim+<random>@newroztech.com`.
- **Account lockout:** 3 wrong PIN/password attempts block the account — do NOT trigger during QA.
- Passwords/PINs are intentionally not stored here. (Agent PIN handled in chat.)
- Environments: staging panel `https://staging-panel.cardselling.cash` · admin API `https://staging-apigw-admin.cardselling.cash/api/v1/private/` · POS API `https://staging-apigw-pos.cardselling.cash/`.
- **QA balance-verification note:** for POS purchase/commission checks, trust the DB `balance` ledger (`balance_before`/`balance_after` per transaction). The admin `get-all-merchants` `balance` field is non-authoritative (observed out of sync with the ledger).

## Shared transaction rules (apply across request/settlement modules)
- Approver is **auto-set to the requester's direct superior** (read-only).
- **One pending request per requester per type** (e-money / settlement).
- Approve and reject require the **approver's 4-digit PIN**; the requester **cancelling their own request needs no PIN**.
- Requester **cannot approve/reject** their own or others' requests, and **cannot cancel another user's** request → "No pending request found." / 401. A requester **can cancel their own** pending request.

## Registry
| # | Module | Platform | Requirements | Tested | Doc |
|---|---|---|---|---|---|
| 1 | E-Money Request Money | Web | ✅ Captured | ✅ Re-tested on updated panel (22 Dec) | `modules/E-Money-Request-Money.md` |
| 2 | Settlement Money (was "Reconciliation") | Web | ✅ Captured | ✅ Re-tested 23 Dec (core flow PASS; UI rename not applied; reject/no-cash not re-verified) | `modules/Settlement-Money.md` |
| 3 | Generate Virtual Money | Web | ⛔ Superseded by #6 E-Money Issuance | Yes (old) | `modules/Generate-Virtual-Money.md` |
| 4 | Commission Management | Web | ✅ Captured | ✅ Yes (all pass) | `modules/Commission-Management.md` |
| 5 | POS Purchase (Inventory) | App/POS | ✅ Captured | ✅ Yes (verified) | `modules/POS-Purchase.md` |
| 6 | E-Money Issuance (was "Virtual Money") | Web | ✅ Captured | ✅ Tested 27 Dec (money flow PASS; 9 UI/UX+functional bugs) | `modules/E-Money-Issuance.md` |
| 7 | User Management (Roles, Admins, Distributor/Sub-Dist/SR, User Verification, Merchant) | Web (SR/Agent: App) | ✅ Captured | ✅ Tested 30 Dec (verifier logic + Merchant + **approval flow PASS**; 8 issues, 0 blockers; UM-01 = 500 only when a non-assigned admin approves) | `modules/User-Management.md` |
| 8 | E-Money Recovery (Reversal) | Web | ✅ Captured | ✅ Tested 30 Dec (**Reversal PASS** — money + Transaction List + Statement verified; 4 Low obs; Pull Back not yet tested) | `modules/E-Money-Recovery.md` |
| — | Finance / Chart of Accounts | Web | — audit | ℹ️ Ledger out of balance by 6,496,000 IQD — root cause = manual DB wallet edits (test-data artifact, NOT a product bug); see E-Money-Issuance.md §9 | (audit only) |

_Add a row here as each new module is stored._

> **Rename note (23 Dec 2026):** Module 2 "Reconciliation / Cash Settlement" is renamed to **Settlement Money**. The old "Reconciliation" name is retired in docs; the UI (menu + submenu) should use "Settlement Money" too (verify during this round). Doc file moved to `modules/Settlement-Money.md`.
