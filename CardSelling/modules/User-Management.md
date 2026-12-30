# Module: User Management (Roles, Admins, Distributor/Sub-Distributor/SR, User Verification, Merchant)   |   Platform: Web (admin panel); SR/Agent use the App
Status: Requirements captured | Tested (30 Dec 2026)
Source: Mahmuda (QA) — requirements given in chat + Postman collections (POS / SR / ADMIN)   |   Last updated: 2026-12-30

## 1. Purpose
Create and manage system users and their hierarchy: Roles & permissions, Admin users, Distributors, Sub-Distributors, Sales Representatives (SR), the User Verification (approval) queue, and Merchants. New non-admin users are onboarded via a verification step that, on approval, emails a reset-password link; after setting a password the user can log in. **SR and Agent use the mobile App, not the web panel.**

## 2. Roles & Permissions
- Hierarchy (low → high): `Agent → SR → Sub Distributor → Distributor → Finance Admin → Super Admin → System Admin`.
- **Roles module:** create a role with **Role Name (mandatory)** + Description + selected module permissions. Form has a permission **search** field; role list has a **Filter Roles** option. (For QA: keep ≤ 5 test roles.)
- A **verifier** must be an **Admin / Finance Admin** who holds the permissions **'Can approve fund actions'** AND **'Can Verify user'**; otherwise that admin/finance-admin cannot approve the created user.

## 3. Flow / Hierarchy / Statuses
**Distributor creation (by Finance Admin / Admin):**
- Verifier field is **optional**. If **no verifier** selected → new distributor is created **under the creator's own hierarchy** (then appears in the User Verification queue for approval).
- If a **different verifier** is selected → that verifier must be an admin/finance-admin with the two permissions above, or they won't be able to approve.

**Sub-Distributor creation:**
- By an **Admin / Finance Admin / Onboarding Admin** → **must select a verifier** (verifier/superior sits in that sub-distributor's hierarchy). Verifier field is **required**.
- By a **Distributor** (logged in) → **no verifier field**; sub-distributor is **auto-created under that distributor's** hierarchy.

**Sales Representative (SR) creation — same logic:**
- By a **Sub-Distributor** → **no verifier field**; SR **auto-created under that sub-distributor's** hierarchy.
- By another admin user → **must select a verifier**.
- (A Distributor has no "Add SR" option.)

**User Verification → login:**
- The creation request lands in **User Management › User Verification** (status PENDING).
- On **approval** (approver enters a remark) → a **reset-password email** is sent to the user's registered email.
- After the user sets a new password → they can log in. **SR/Agent log in via the App only.**

**Row actions (user lists):**
- **Update Hierarchy** — move a user under a new superior (required 'Select New Superior').
- **Resend Temporary Password** — re-send the temp-password email to the user (`POST /temp-password/resend`).

## 4. Business Rules (validation, limits, uniqueness, state machine)
- Role Name mandatory; at least one permission required.
- New-user email format for QA: **`mim+<random>@newroztech.com`**.
- Create forms (Distributor/Admin/Merchant): First/Last Name, Email, Mobile (10 digits), Country/State/City, Address, Role all validated.
- **Account lockout:** 3 wrong PIN/password attempts **block the account** (do NOT trigger during QA).
- OTP (where required): obtain from the **OTP Activity** feature or ask the requester.

## 5. Key Fields & Constraints
- **Add Admin User:** First Name, Last Name, Email, Mobile Number, Country (defaults Iraq), State, City, Address, Role.
- **Create Distributor/Sub-Distributor:** above + **Verifier** (conditional per §3).
- **Add SR:** full KYC — First/Last Name, DOB, Gender, User Image, Email, Phone, Country/State/City, Address, Level, Document Type/Document, Issue/Expiry Date, Remarks. No verifier when created by a sub-distributor.
- **Create Merchant:** First/Last Name, Email, Mobile, State, City, Address, **User Type**, **Subtype**, Display Name, Country, Icon.

## 6. Expected Effects (balances, notifications, side effects)
- Approval → reset-password email to user. Resend Temporary Password → temp-password email (returns 200).
- New distributor without verifier → created under creator hierarchy, pending verification.

## 7. Endpoints (observed)
- `POST /api/v1/private/users/verify` — approve / reject a user verification. Works for the assigned verifier; returns HTTP 500 for a non-assigned admin — see §8 / UM-01.
- `POST /api/v1/private/temp-password/resend` — resend temporary password (returns 200).

## 8. Edge Cases & Known Behaviors (QA findings — 30 Dec 2026)
Full bug report: **"CardSelling - User Management & Merchant Bug Report.xlsx"**. Summary:
- **UM-01 (Medium — re-tested & downgraded from Blocker):** The approval flow **WORKS** — a freshly created request approved by its **assigned verifier** succeeds end-to-end (verified 30 Dec: sub-dist created by Onboarding Admin mim+1050 with verifier Ferdus Distributor mim+1070, approved by that distributor → "User verification approved successfully", user left the queue). The 500 on `/users/verify` only occurs when an admin who is **not** the record's assigned verifier approves/rejects (seen with FA mim+1060 on orphaned records mim+1080/1090) — it should return a clean "not authorised" message instead of a server error.
- **UM-02 (Medium):** Verifier & Update-Hierarchy "superior" dropdowns list OnBoarding Admins and are not visibly filtered by the required 'Can approve fund actions' / 'Can Verify user' permissions (needs dev/back-end confirmation).
- **UM-03 (Medium):** Empty First/Last Name show "must be at least 2 characters" instead of "is required" (Distributor/Admin/Role forms).
- **UM-04 (Medium):** Approve/Reject required "Remark" blocks submit **silently** (no validation message).
- **UM-05 (Low):** Role name force **title-cased** ("QA Test Role Alpha" → "Qa Test Role Alpha"); mangles acronyms.
- **UM-06 (Low):** Resend Temp Password confirm dialog uses premature past tense + wrong pronoun ("…has been sent to your registered email").
- **UM-07 (Low):** Resend success toast grammar: "Send temporary password successfully" → "Sent…".
- **UM-08 (Low):** Mobile validation grammar: "Phone number must be in 10 digits".
- **Cross-module (known):** "Device Added" notification shows a raw ISO timestamp (also seen in E-Money Issuance).

**Verifier logic — all PASS:** distributor (verifier optional, auto-under-hierarchy when none) · sub-dist by FA/Onboarding Admin (verifier required; verifier list = **distributors**) · sub-dist by distributor (no verifier) · SR by sub-dist (no verifier). **Approval happy-path PASS** (see UM-01). Note: when a FA creates a distributor with **no verifier**, the record routes to its hierarchy's designated approver's queue (not the creator's own) — confirm exact routing with dev.

**Merchant — PASS:** two User Types **System Merchant** / **General Merchant**. Subtype depends on type — System: Add Money / Fee / Cash Back / Reward / Top Up Partner; General: Cash Collection / Product. **System merchants are not eligible to log in; only General merchants can** — web evidence consistent (System merchants get auto `@cardselling.cash` emails with no inbox; General merchants get real emails). Actual login eligibility must be verified on the **merchant App** (out of web-panel scope).

## 9. Dependencies
- Keycloak auth (JWT); email service (reset-password + temp-password); Roles/permissions feed the verifier eligibility rule.

## 10. Open Questions
- Confirm back-end permission filtering for verifier/superior lists (UM-02).
- Why `/users/verify` returns 500 (not a clean 403) when a non-assigned admin approves (UM-01); and whether records mim+1080/1090 are orphaned test data.
- Exact routing of a no-verifier distributor created by a Finance Admin (whose queue it lands in).
