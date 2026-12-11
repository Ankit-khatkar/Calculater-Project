# Admin notifications: send a push from the admin area

> **Status:** Draft for Ankit's review (2026-12-11). Nothing built. Decisions AN1–AN10 in §10 need a yes/no or a change.
> The SQL, TypeScript and JSON below are the design, not final code.

Related: [coupons_and_promo_codes_plan.md](coupons_and_promo_codes_plan.md) §8 (`promo-broadcast`, migration 029), [admin_payouts_plan.md](admin_payouts_plan.md) (the admin area, the code gate, `private.require_admin()`), [native_order_alerts_plan.md](native_order_alerts_plan.md) (`device_tokens.native_alert_version`), `src/lib/appUpdate.ts` (the "Please update" sheet, 1.15.0).

---

## 1. Summary

Today a push to many people is sent by `curl` or a PowerShell script with `CRON_SECRET`: from a computer, by hand, with nothing between a typo and every phone. On 2026-12-11 the owners' "Please update the RedLotus app" push could not be sent from this machine at all, because the secret isn't on it.

This plan adds **Notifications** to the admin area (`/admin/notifications`), on the website and in the Android app:

1. **Write** a title, a message and where a tap opens.
2. **Choose who**: all customers, customers who never ordered, customers who lapsed 30 days, all owners, or owners on an old app build. The live count of people and phones shows beside each choice.
3. **Send it to my phone first**, then **Send to N people**, confirmed by typing N.
4. **See history:** every notification, who sent it, when, to how many people and phones.

| Item | Decision |
|---|---|
| Where | `/admin/notifications` (+ `/new`) in the admin chunk; customers and owners never download it |
| Who | Admin role + the authenticator code (aal2), checked by the database on every call, as for payouts |
| What it sends | A push through the existing `send-push` (FCM, token pruning). No SMS, WhatsApp, email or web push |
| Backend | Migration **045** (columns on `promo_broadcasts`, the audiences, three admin RPCs) + a new Edge Function **`admin-broadcast`** that holds the secret on the server |
| Safety | Count shown before sending, test to my phone, typed count, one send per form (idempotent id), quiet hours, a daily limit for customer-wide sends, a history with names |
| CLI | `promo-broadcast` keeps working unchanged: the fallback |
| Version | 1.16.0 (OTA; no store build) |

**What this is not.** The "Please update" sheet (1.15.0) already reminds every phone on an old build each time the app opens, even with notifications off. A push from this screen is an extra nudge, not the update mechanism. For the next store build: raise `MIN_ANDROID_BUILD` and ship an OTA, as before.

---

## 2. Background

### 2.1 What exists and is reused

- **`send-push`** (Edge Function, `X-Cron-Secret`): the direct payload `{ user_id, title, body, data?, channel? }` sends to every registered device of one user and prunes dead tokens. Channel `"promos"` or the default `"orders"`.
- **`promo-broadcast`** (Edge Function, `X-Cron-Secret`): claims a `campaign_id` in `promo_broadcasts` (primary key, so a repeat is a no-op), reads `public.promo_push_audience(audience)`, calls `send-push` 8 at a time on the `promos` channel and records `recipients` / `sent`.
- **`promo_broadcasts`** (029): `campaign_id`, `title` (≤ 80), `body` (≤ 200), `url` (starts with `/`), `audience` (`all | never_ordered | lapsed_30d`), `recipients`, `sent`, `created_at`. service_role only.
- **`private.require_admin()`** (042): raises `NOT_ADMIN:` or `MFA_REQUIRED:` unless the caller is an admin with an aal2 session.
- **The admin shell** (042): `ProtectedRoute role="admin"`, `MfaGate`, a header with Log out, tabs. `adminErrors.ts` for refusal copy.
- **Android channels** (`ensurePushChannels`, `src/lib/push.ts`): `orders` "Order updates" (importance 5), `promos` "Offers & promotions" (importance 3, users can mute it), `owner_orders` / `new_orders` for owners.
- **Who can be reached:** a signed-in user with at least one row in `device_tokens`, which means the Android app with notifications allowed. Sign-out deletes the token. Website-only users can't be reached by push.

### 2.2 What the CLI path lacks

- No preview of the count before sending, and no test send.
- Only customers: `promo_push_audience` filters `role = 'customer'`. Owners need one `send-push` call each (as on 2026-12-11).
- Always the `promos` channel, which a user may have muted. A service notice ("We're closed for Holi") is muted with the offers.
- No record of who sent it.
- Needs `CRON_SECRET` on the computer, which makes it a desk job.

---

## 3. Audiences

All audiences count **people with at least one registered device**. The screen shows people and devices separately (a person may have two phones).

| Id | Who | Notes |
|---|---|---|
| `all` | Phone-verified customers | as 029 |
| `never_ordered` | … with no order that went through | as 029 |
| `lapsed_30d` | … with a completed order, none in 30 days | as 029 |
| `owners` | Every owner with a restaurant | new |
| `owners_old_build` | Owners with an Android device below `MIN_ANDROID_BUILD` | new, see AN4 |
| `customers_old_build` | Customers with an Android device below it | new, see AN4 |
| `me` | The admin's own devices | the test send, §5.3 |

**Old build (AN4).** Today the only native signal per device is `native_alert_version` (044): NULL means a build before 64. That answers "below 64" and nothing else. To make the old-build audiences work for every future store build, 045 adds **`device_tokens.native_build int`**, reported by `register_device_token` as a fifth argument, `p_native_build` (default NULL, the same no-overload pattern as 044). The app already reads the build for the update sheet (`readAndroidBuild()`), so this is JS-only and rides the 1.16.0 OTA. Until a device re-registers it has `native_build` NULL; the audience treats NULL as old when `native_alert_version` is also NULL (that is a build before 64), else as unknown and leaves it out.

The minimum the screen uses for "old" is passed by the client from `MIN_ANDROID_BUILD`, so the sheet and the audience always agree, and the RPC checks it is between 1 and 100000.

---

## 4. Message kinds and channels (AN5)

| Kind | Android channel | For | Example |
|---|---|---|---|
| **Offer** | `promos` "Offers & promotions" | customers | "₹50 off this weekend" |
| **Notice** | new `notices` "Updates from RedLotus" (importance 4) | anyone | "Please update the RedLotus app", "Closed for Holi on 14 Mar" |

A notice must not ride the `orders` channel: "Order updates" is what people keep loud, and using it for anything else teaches them to mute it. The `notices` channel is created by `ensurePushChannels` (JS, so the 1.16.0 OTA brings it). A phone that hasn't opened 1.16.0 yet has no `notices` channel; Android then shows the push on the app's default channel, which is acceptable for a rare notice.

Owners get only notices. The screen hides Offer when an owner audience is chosen, and the RPC refuses the pair (`BROADCAST_INVALID:`).

---

## 5. Sending

### 5.1 Flow

```
Admin screen ──(user JWT)──▶ admin-broadcast EF
                               1. rpc admin_start_broadcast(...)   ← with the caller's JWT:
                                    require_admin(), checks, claims the row, returns the id
                               2. rpc broadcast_audience_users(id)  ← service role: the user ids
                               3. send-push per user, 8 at a time   ← X-Cron-Secret, server-side
                               4. rpc admin_finish_broadcast(id, recipients, devices)
             ◀── { status, recipients, devices } ──
```

- **The database is the security check**, as for payouts: step 1 runs as the caller, so `require_admin()` sees their role and aal. The Edge Function never decides who is an admin.
- **The secret stays on the server.** The client never sees `CRON_SECRET`; the function reads it from its env and calls `send-push` exactly like `promo-broadcast`.
- `admin-broadcast` is deployed **with** JWT verification (unlike `send-push` and `promo-broadcast`, which are called by cron and webhooks).
- A broadcast to ~1,300 people at 8 at a time takes roughly a minute. The function answers when done; the screen shows "Sending…" and then the result. If the connection drops, the history row shows `sending` and then the final numbers (step 4 runs regardless). A row stuck in `sending` for 10 minutes shows as "Didn't finish" with the numbers recorded so far.

### 5.2 Checks in `admin_start_broadcast` (all server-side)

| Check | Refusal |
|---|---|
| Admin + aal2 | `NOT_ADMIN:` / `MFA_REQUIRED:` |
| Title 1–80, message 1–200, trimmed; url an in-app path (`^/[^/\\]`, no `//`) or none | `BROADCAST_INVALID:` |
| Kind × audience allowed (§4) | `BROADCAST_INVALID:` |
| `expected_people` = the audience's count now (the typed number) | `BROADCAST_COUNT_CHANGED: now N` |
| Quiet hours (AN6): no sends 21:30–09:00 IST, except `me` | `BROADCAST_QUIET_HOURS:` |
| Daily limit (AN7): one send to a customer-wide audience (`all`, `never_ordered`, `lapsed_30d`, `customers_old_build`) per rolling 24 h | `BROADCAST_TOO_SOON: next after <time>` |
| `campaign_id` already used | returns `already_sent` (idempotent, as 029) |

`campaign_id` is generated by the screen once per form (`adm-20261211-k3f9q2`), so a double tap or a retry after a dropped connection never sends twice.

### 5.3 Test send

**Send to my phone** sends the same title, message, kind and link to audience `me` (the admin's own devices) with `test = true`. It skips the daily limit and quiet hours, isn't counted, and is listed in history as "Test". It refuses `BROADCAST_NO_DEVICE:` when the admin has no device registered ("Open the RedLotus app on your phone and allow notifications first").

The real **Send** button is enabled only after a test send of the same text in this form (AN8). Changing the text after the test asks for a new test.

---

## 6. Screens

The admin header gets two top-level tabs, **Payouts** and **Notifications**; the payouts sub-tabs (To pay, All payouts) move under Payouts.

### 6.1 `/admin/notifications`: history

- **New notification** button.
- The list, newest first, keyset "Load more": title, kind badge (Offer / Notice / Test), audience in words, "1,214 people · 1,290 phones", sent by, when (IST). A row that didn't finish shows "Didn't finish" in warning tone.
- Tap a row: a `Sheet` with the full message, the link, the numbers and **Send again…** (opens the form pre-filled with a fresh id).

### 6.2 `/admin/notifications/new`: the form

1. **Kind:** `SegmentedControl` Offer · Notice.
2. **Who:** a `ListRow` list of the audiences allowed for the kind, each with its live count ("312 people · 330 phones"), from `admin_broadcast_counts()`.
3. **Title** (80) and **Message** (200) with counters. App wording ("app", "update") is fine (app-first, 2026-12-05); no PWA "install" wording.
4. **When tapped, open:** Home `/` · Offers `/coupons` · a coupon (`/coupons?apply=CODE`, code typed) · Orders `/orders` · Owner dashboard `/dashboard` (owner audiences only) · Nothing.
5. **Preview:** a card drawn like an Android notification (RedLotus icon, title, message, two lines).
6. **Send to my phone** (secondary), then **Send to 1,214 people** (primary). The second opens a `Dialog`: "Send to 1,214 people now? This can't be undone." with a field "Type 1214 to confirm" (the button stays disabled until it matches) and focus on Cancel.
7. While sending: the form locks, "Sending to 1,214 people…". Then an `InlineNotice`: "Sent to 1,214 people (1,290 phones)" and back to history.

Refusals use `adminErrors.ts` wording, e.g. `BROADCAST_QUIET_HOURS:` → "Notifications can't go out between 9:30 PM and 9 AM. Try again after 9 AM."

---

## 7. Database: migration 045

```sql
-- 1. promo_broadcasts grows; existing rows stay valid.
ALTER TABLE public.promo_broadcasts
  ADD COLUMN kind        text NOT NULL DEFAULT 'offer' CHECK (kind IN ('offer', 'notice')),
  ADD COLUMN test        boolean NOT NULL DEFAULT false,
  ADD COLUMN min_build   int CHECK (min_build BETWEEN 1 AND 100000),
  ADD COLUMN created_by  uuid REFERENCES public.users (id),   -- NULL = the CLI
  ADD COLUMN status      text NOT NULL DEFAULT 'sent' CHECK (status IN ('sending', 'sent')),
  ADD COLUMN finished_at timestamptz;
-- audience CHECK widened to the seven ids in §3.

-- 2. The native build per device (AN4).
ALTER TABLE public.device_tokens ADD COLUMN native_build int CHECK (native_build > 0);
-- register_device_token: DROP the 4-argument function, CREATE with
-- p_native_build int DEFAULT NULL (044's no-overload pattern).

-- 3. Audiences: private.broadcast_audience(audience, min_build, caller)
--    → user ids. promo_push_audience stays as it is (the CLI path).

-- 4. Admin RPCs, SECURITY DEFINER, search_path = '', each PERFORM private.require_admin():
--    admin_broadcast_counts(min_build)            → per audience: people, devices
--    admin_start_broadcast(campaign_id, kind, audience, title, body, url,
--                          min_build, expected_people, test) → id or already_sent
--    admin_list_broadcasts(cursor, limit)          → history, keyset (created_at, campaign_id)
-- 5. service_role only: broadcast_audience_users(campaign_id),
--    admin_finish_broadcast(campaign_id, recipients, devices).
-- Grants: EXECUTE on the admin_* RPCs to authenticated + service_role, never
-- anon; promo_broadcasts keeps no client grant; private.* revoked from clients.
```

`supabase/ops/045_verify.sql`, `045_e2e.sql` (PGlite or a preview branch, never production) and `045_rollback.sql` (drops the RPCs, restores 044's `register_device_token`, drops the new columns; rows kept). Regenerate `database.ts`.

---

## 8. Code

- `supabase/functions/admin-broadcast/index.ts` (new, verify JWT on). Shares the fan-out loop with `promo-broadcast` through a small `_shared/broadcast.ts`.
- `src/lib/push.ts`: create the `notices` channel; send `p_native_build` on registration.
- `src/pages/admin/notifications/`: `NotificationsPage.tsx`, `NewNotificationPage.tsx`, `BroadcastDetailsSheet.tsx`, `ConfirmSendDialog.tsx`, `notificationsApi.ts`, and pure logic in `notificationForm.ts` (validation = the SQL CHECKs, the link builder, the id generator, words for audiences and refusals) with `notificationForm.test.ts`.
- `AdminShell`: the two top-level tabs; routes in `App.tsx` as lazy admin chunks.
- Docs: `.claude/rules/admin.md` (routes, rules, 045), CLAUDE.md routes table line, `native-android.md` (`notices` channel, `native_build`).

---

## 9. Testing and release

1. Pure tests (`notificationForm.test.ts`), screen tests with mocked RPCs, the 045 e2e (audiences, every refusal, idempotency, the daily limit, quiet hours with a fixed clock, `me`), 042/044 e2e again (044's `register_device_token` is replaced).
2. Preview branch: 045 verify + e2e. The Edge Function there can't reach FCM unless the branch has the service-account secret; test the refusals and the `sending → sent` bookkeeping with a stubbed `send-push` URL.
3. Production, after Ankit's review: `db push` 045 → deploy `admin-broadcast` → merge (Vercel + OTA 1.16.0) → a **test send** to Ankit's phone → one real Notice to `owners`.

Rollback: hide the tab (OTA), `045_rollback.sql`, delete the function. The CLI path works throughout.

---

## 10. Decisions for Ankit

| # | Question | Recommendation |
|---|---|---|
| AN1 | Build Notifications in the admin area at all | **Yes**, as above |
| AN2 | Reuse `promo_broadcasts` (add columns) rather than a new table | **Reuse**: one history for CLI and app sends |
| AN3 | The seven audiences in §3 | **Yes**; no single-customer sends in v1 (support uses WhatsApp) |
| AN4 | Add `device_tokens.native_build` so "old build" works for future store builds | **Yes** (JS-only, OTA) |
| AN5 | Two kinds: Offer on `promos`, Notice on a new `notices` channel; owners get Notices only | **Yes** |
| AN6 | Quiet hours 21:30–09:00 IST for every real send | **Yes** (test sends exempt) |
| AN7 | At most one customer-wide send per rolling 24 h | **Yes**; owner audiences unlimited |
| AN8 | Real Send only after a test send of the same text | **Yes** |
| AN9 | Typed-count confirmation for every real send | **Yes**, even for small owner sends: it's cheap |
| AN10 | Out of scope for v1: an in-app inbox, scheduling, images, single users, SMS / WhatsApp, web push | **Yes**: revisit after a month of use |

---

## 11. Out of scope (v1)

- **An in-app inbox** (a bell with saved messages): a new table, screens and read state. The push already lands in Android's notification shade.
- **Scheduling** ("send at 6 PM Friday"): needs a queue or a cron; send it at 6 PM instead.
- **Images and action buttons** in the notification.
- **Sending to one named user** from the screen.
- **Website users:** no web push. They see offers on the Offers tab.
- **SMS / WhatsApp broadcasts:** cost and consent rules; MSG91 stays for OTP and owner escalation only.
