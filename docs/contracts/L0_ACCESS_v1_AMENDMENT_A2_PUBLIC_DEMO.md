# access/v1 amendment A2: the public demo account (4 Dec 2026)

**Basis:** CHAT-53 (public use through a demo FPO with fictional data), CHAT-59 A4 (its login shown on the sign-in page, nothing a visitor does persists), CHAT-60 (how: a read-only viewer instead of a nightly reset), L0_ACCESS_CONTRACT_v1 §2–§5. Everything access/v1 fixes stays unless this amendment says otherwise.

## A2.1 Why read-only, not a nightly reset
- The stock ledger, plans, decisions, contacts, consents, delivery records, handovers, sales and the audit log are **append-only** (database triggers refuse UPDATE and DELETE). That is an invariant of the architecture (auditability, exact inventory) and is not weakened for a demo.
- So a nightly reset could not remove what a visitor typed. A name or phone number a stranger enters would stay in the database for good, and there is no erasure path yet (messaging/v1 lists erasure as not built).
- A read-only account meets the goal of CHAT-59 A4 ("nothing a visitor does persists") more strictly: a visitor can write nothing, so there is nothing to reset.

## A2.2 The demo account
- One user of role `VIEWER` (capability `data.read` only, §2) in **one fictional FPO** (`origin = SYNTHETIC`) made for the demo.
- Every change a visitor tries is refused by the existing rules: 403 `FORBIDDEN` with issue `CAPABILITY_MISSING`. No new write path exists for this account.
- The demo FPO holds fictional members, lots and plans only. It has **no phone contacts and no consents**, so no number is ever shown and nothing can be sent. (A `VIEWER` would see numbers masked anyway.)
- After seeding, nobody keeps the demo FPO admin's password. The seeding script sets a random one and does not print or store it, so the demo FPO stays as seeded. The operator can still use `reset-password` if it ever has to change.

## A2.3 Server setting and the one new refusal
- Backend setting `KN_DEMO_USERNAME` (environment only; unset means no demo account).
- `POST /auth/change-password` for that user, once their first forced change is done (`must_change_password = false`): **403 `FORBIDDEN`, issue `DEMO_ACCOUNT`**. Nothing is changed and no session is revoked. Without this rule a visitor could change the shared password, sign everyone else out and lock the demo.
- The first forced change, which the seeding script makes to set the public password, is allowed as usual.
- `PUT /auth/language` stays allowed. It changes only the account's interface language, which each visitor can switch back.

## A2.4 Sign-in page
- Website settings `KN_DEMO_USERNAME` and `KN_DEMO_PASSWORD` (environment). When both are set, the sign-in page shows a box "Try the public demo" with the username, the password, and the words **read-only, fictional data**.
- The password is public by design: the account can only read one fictional FPO.
- When either setting is missing, the box is not shown.

## A2.5 Known limits (DEMO)
- Sign-in throttling is per username (§7). Anyone who types the demo password wrong 5 times in 15 minutes blocks the demo sign-in for 15 minutes for everyone. Accepted for a college demo; it is not changed, because changing throttling would weaken §7 for every account.
- Many visitors share one account at the same time; sessions are independent (§6).

## A2.6 Tests
- **AD-T01:** the demo user's change of password after the first is refused with 403 `DEMO_ACCOUNT`. The password hash is unchanged and no session is revoked.
- **AD-T02:** the demo user's first forced change works.
- **AD-T03:** another user's change of password is not affected by the setting.
- **AD-T04:** the demo user's writes (for example `POST /members`) are refused with `CAPABILITY_MISSING`.
- **AD-T05:** the sign-in page shows the box only when both website settings are set (browser test).
