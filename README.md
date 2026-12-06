# Admin payouts screens: record restaurant payouts from the app

> **Status:** Approved by Ankit (2026-12-07: AP1–AP11 and Q1–Q5 **as recommended**). **Not built yet.** Next: implementation on branch `feat/admin-payouts` (§10, §11).
> The SQL, TypeScript and JSON below are the design, not final code.

Related: [restaurant_payouts_plan.md](restaurant_payouts_plan.md) (migration 041: the ledger, the `private` tools, the owner Payouts tab; §6.8 is the SQL runbook this plan replaces for everyday use). CLAUDE.md's rule *"No `/admin` routes. Ankit is sole admin and uses Supabase Dashboard directly. Revisit in v2."* is revisited here (AP1).

---

## 1. Summary

RedLotus pays each restaurant every week by UPI, bank transfer or cash, from outside the app. **That doesn't change.** What changes is how a payment is *recorded*. Today Ankit copies restaurant ids, dates, amounts and UTRs into SQL in the Supabase SQL Editor (041 §6.8). This plan adds a small admin area to the same app, on the website and in the Android app, that only the admin account can open. In it Ankit can:

1. **See who is owed what this week:** the amount per restaurant, who is late, and which restaurants have orders that were never marked delivered.
2. **Pay one restaurant:** check its orders and the exact amount, copy the amount, transfer it from his UPI app, then record the payment (method, UTR, time) in one form. The owner sees it at once and gets the "Payout sent" push, exactly as today.
3. **Look up any payout** across all restaurants (by restaurant or UTR), open it, and void a recording mistake with a reason.

Every action goes through the **same database functions** as the SQL runbook, so the same guards apply: the amount must match the orders, a UTR can be used once, paid weeks never overlap, and the ledger is append-only. The screen can't record anything the SQL Editor couldn't.

| Item | Decision |
|---|---|
| Where | `/admin/payouts` in the existing React app, as a lazy chunk. Customers and owners never download it. |
| Who | Accounts with `users.role = 'admin'`, set by Ankit in the Table Editor. No client can set a role (migration 024). |
| Money movement | **None.** The app records transfers made outside it. Sending money through a payouts API is out of scope (§12). |
| Backend | Migration **042**: seven admin RPCs as thin SECURITY DEFINER wrappers over 041's `private` tools, plus `recorded_by` / `voided_by` on `restaurant_payouts` |
| Security | Every admin RPC checks the admin role on the server, and the whole admin area needs a second factor: an authenticator-app code (AP4). |
| SQL Editor | Keeps working unchanged: the fallback, the opening settlements, bulk fixes |
| Owner side | No change |
| Version | 1.11.0 (OTA; no native change) |

---

## 2. Background

### 2.1 What recording a payout costs today

The runbook (041 §6.8) is five steps per restaurant in the SQL Editor:
1. `payouts_due()`.
2. Copy the `preview_sql` and run it.
3. Read the warnings.
4. Transfer the money.
5. Edit the `record_sql`: replace `<YYYY-MM-DD HH:MI+05:30>` and `<UTR>`, and change the method if it isn't UPI.

The error-prone parts are the pasted UUIDs and dates, the timestamp format, and the adjustments JSON. In practice it needs a computer: the SQL Editor is hard to use on a phone, so a payment made from the phone is recorded later, from memory. Nothing records *who* recorded a payout.

### 2.2 What already exists and is reused

- **The 041 tools**, which hold all validation: `private.payouts_due`, `payout_preview`, `record_payout`, `void_payout`, the `private.unpaid_settlement` view and `private.payout_json`.
- **The owner Payouts code:**
  - `payoutFormat.ts`: dates, windows, method labels, adjustment wording, the voided text;
  - `payoutTypes.ts` and the parsers in `payoutsApi.ts`;
  - the `PayoutDetailsSheet` layout;
  - the `PAYOUT_*` copy in `ownerErrors.ts`.
- **Design-system primitives:** `Sheet`, `Dialog`, `SegmentedControl`, `InlineNotice`, `ListRow`, `Card`, `Badge`, `Chip`, `Skeleton`, `EmptyState`, `Button`, `SearchField`, `SectionHeader`.
- **`ProtectedRoute`** already accepts `role="admin"`, though no route uses it yet.
- **The `restaurant-payouts-push` webhook** (041, created 2026-12-06) fires on every new `restaurant_payouts` row, whichever path inserts it, so the push needs no change.

### 2.3 The admin role today

- `user_role` has `admin`.
- Login: `loginDestination` sends an admin to `/`, and `/partner/login` (email + password) serves owners and the admin.
- RLS (002): `*_admin_*` policies let an admin read and write `users`, `restaurants`, `menu_items` and `orders`.
- 035: an admin signed in to the app may cancel any open order.

The payout ledger itself has **no client grant at all**, not even for an admin, so admin access must come through RPCs (§5).

---

## 3. Decisions

| # | Decision | Status |
|---|---|---|
| **AP1** | **`/admin` routes become allowed, for payouts only.** CLAUDE.md's "No `/admin` routes" becomes "Only `/admin/payouts`; everything else stays in the Dashboard." | **Decided**, Ankit 2026-12-07 |
| **AP2** | **Same app, not a separate site.** It shares login, primitives, deploys and the Android app. It is a lazy chunk, and customers and owners never download it (the same invariant as the owner dashboard). | **Decided**, Ankit 2026-12-07 |
| **AP3** | **The server is the only gate.** Every admin RPC starts with `private.require_admin()`; the route guard only decides what to show. | **Decided**, Ankit 2026-12-07 |
| **AP4** | **A second factor for the admin area:** a 6-digit code from an authenticator app (Supabase MFA, TOTP), asked once per session. The RPCs refuse a session that hasn't passed it (`aal2`). This login can change what every owner sees as paid, and it reads every restaurant's commission and phone. | **Decided** (Q2: yes), Ankit 2026-12-07 |
| **AP5** | **The amount is never typed.** It is the server's figure: earnings plus adjustments. If Ankit sends a different amount (rounding, a goodwill credit, a deduction), he adds a credit or deduction line with a reason the restaurant sees. That re-prices the payout before he records it. PD7 stands: nothing is recorded that the orders and adjustments don't explain. | **Decided**, Ankit 2026-12-07 |
| **AP6** | **Voids in the app are for regular payouts only.** An opening settlement is voided only in the SQL Editor. | **Decided**, Ankit 2026-12-07 |
| **AP7** | **Opening settlements stay SQL-only.** They are once per restaurant and done (2026-12-06), and new restaurants don't need one. | **Decided**, Ankit 2026-12-07 |
| **AP8** | **Undelivered orders from ended weeks are shown, not fixed, in the app:** order number, status, placed time, and a Call / WhatsApp button for the restaurant's own number. Resolving them stays with the owner ("Delivered" in their app) or `private.admin_cancel_order` in SQL. | **Decided**, Ankit 2026-12-07; an in-app admin cancel is a later step |
| **AP9** | **`recorded_by` / `voided_by` on `restaurant_payouts`:** the admin's user id from the app, NULL from the SQL Editor. Only the admin sees it ("Recorded in the app by Ankit" / "Recorded in the SQL Editor"). | **Decided**, Ankit 2026-12-07 |
| **AP10** | **Entry point:** a "RedLotus admin" row on Profile for admin accounts, the way owners get "Restaurant dashboard". `loginDestination` stays `/` for admins. | **Decided** (Q4: a Profile row), Ankit 2026-12-07 |
| **AP11** | **No restaurant payment details (UPI ID, bank account) stored in v1.** | **Decided** (Q3: not in v1), Ankit 2026-12-07 |

---

## 4. Screens

Phone first, because Ankit records right after the UPI transfer on the same phone; usable on desktop at up to 720 px wide. Amounts use Indian grouping (`₹1,12,578.81`) like the owner screens. All dates are IST and come from the server.

### 4.1 `AdminShell` (layout route `/admin`)

`ProtectedRoute role="admin"` wraps `AdminShell`, outside `CustomerShell`, like `OwnerShell`:
- A header with "RedLotus admin" and a close button back to `/`.
- Two tabs: **To pay** and **All payouts**. There is room for more tabs later; there is no bottom nav.
- **Code gate (AP4).** Until the session has passed the second factor, the shell shows one screen:
  - **No factor yet:** "Set up your authenticator app", with a QR code and the secret to type, then the first code. Enrolment happens only here.
  - **Factor exists:** "Enter the 6-digit code from your authenticator app."
  - This happens once per session. A wrong code says so; there is no lockout beyond Supabase's own.

### 4.2 To pay (`/admin/payouts`)

```
┌ RedLotus admin ─────────────────────── ✕ ┐
│  [ To pay ]   All payouts                │
├──────────────────────────────────────────┤
│  Week of 30 Nov – 6 Dec                  │
│  Pay by Wed 9 Dec                        │
│  ₹4,746.33 to pay · 7 restaurants        │
│  ₹0.00 paid so far · as of 10:32 AM  ⟳   │
├──────────────────────────────────────────┤
│  NEEDS ATTENTION (1)                     │
│  Hotel Aayat                 ₹1,481.13 › │
│  1 order not delivered yet · Late        │
├──────────────────────────────────────────┤
│  TO PAY (6)                              │
│  Hunger Lane                 ₹1,040.00 › │
│  5 orders · 2 – 6 Dec                    │
│  Brew & Bite                   ₹640.80 › │
│  3 orders · 2 – 6 Dec                    │
│  …                                       │
├──────────────────────────────────────────┤
│  PAID THIS WEEK (0)                      │
├──────────────────────────────────────────┤
│  NOTHING DUE (15)                      ▸ │
└──────────────────────────────────────────┘
```
*(Illustrative. The amounts are from 6 Dec; the Late and undelivered marks are made up to show the section.)*

**The four sections:**
- **Needs attention:** restaurants owed money that also have undelivered orders from ended weeks (`stuck_orders > 0`), or that are past Wednesday and unpaid.
- **To pay:** `ready_amount > 0`, largest first.
- **Paid this week:** a regular payout recorded for the window that ends last Sunday, with its amount, method and time.
- **Nothing due:** collapsed. Restaurants with money only from this week show "₹X this week so far, due Wed 16 Dec".

**Chips:** Late, N not delivered, Inactive (Ankit switched the restaurant off), Includes earlier orders.

**Header totals:** to pay, paid this week, and this week so far (not due yet).

Tapping a row opens §4.3. Refresh re-reads everything; the screen also refreshes when the app returns to the foreground (`appResume`).

### 4.3 Pay a restaurant (`/admin/payouts/r/:restaurantId`)

```
┌ ‹  Hunger Lane                 📞  WhatsApp ┐
│  Orders of Wed 2 – Sun 6 Dec 2026        │
│  ⚠ Not one Monday–Sunday week            │
├──────────────────────────────────────────┤
│  Order value                  ₹1,200.00  │
│  Commission                    −₹144.00  │
│  Restaurant's own offers        −₹16.00  │
│  Earnings                     ₹1,040.00  │
│  + Add a credit or deduction             │
│  ──────────────────────────────────────  │
│  To pay                ₹1,040.00  [Copy] │
├──────────────────────────────────────────┤
│  5 orders                              ▾ │
│   #AB12CD34 · Thu 3 Dec, 8:14 PM ₹208.00 │
│   …                                      │
├──────────────────────────────────────────┤
│  [        Record payment        ]        │
├──────────────────────────────────────────┤
│  EARLIER PAYOUTS                         │
│  Opening · 17 Sep – 1 Dec    ₹20,015.50  │
└──────────────────────────────────────────┘
```
*(Illustrative figures.)*

**What it shows:**
- It is the `admin_payout_preview` answer in words. The preview's **warnings** become `InlineNotice`s: not a full week, earlier orders included, orders not delivered yet (with their numbers), earlier orders left for later.
- **Problems** (`can_record = false`) disable Record payment and say why: "Nothing to pay up to 6 Dec", or "Already paid: 30 Nov – 6 Dec (₹…, 9 Dec)" with a link to that payout.
- **Orders:** every order the payout would settle, with number, placed time, amount and a "Carried over" tag.
- **Call / WhatsApp** use the restaurant's own line (`restaurants.phone`, admin only), for the undelivered-orders case.
- **Change the window**, collapsed under the orders: from / to dates and "Include earlier unpaid orders" (on by default). Each change re-previews. This is for a partial week, such as a restaurant leaving or the first week after the opening settlement.
- **Add a credit or deduction (AP5):** kind, amount and reason ("The restaurant sees this"), optionally tied to one of the restaurant's orders. Lines can be removed before recording. Each change re-previews, so To pay is always the server's figure.
- **Copy** puts the exact amount, e.g. `1040.00`, on the clipboard for the UPI app.

### 4.4 Record payment (a `Sheet`)

| Field | Rule |
|---|---|
| Amount | Read only: the current To pay. Under it: "Sent a different amount? Close this and add a credit or deduction first." |
| Method | `SegmentedControl`: UPI · Bank transfer · Cash · Other. Default UPI. |
| UTR / reference | Required for UPI and bank transfer, optional for Other, hidden for Cash. 6–40 letters, digits, spaces, `/` or `-` (the DB CHECK). A Paste button. |
| Paid at | Date and time, default now (IST). Not in the future, not before the window starts. Sent with an explicit `+05:30`, whatever the phone's time zone. |
| Note for the restaurant | Optional, up to 200 characters. "The restaurant sees this." |
| Internal note | Optional, up to 500 characters. "Only RedLotus sees this." |

The foot reads **"Record ₹1,040.00 by UPI to Hunger Lane for 2 – 6 Dec"**, and the button is busy while saving. On success the sheet closes, a notice says "Recorded. Hunger Lane can see it now.", and the To pay screen shows the row under Paid this week.

### 4.5 All payouts (`/admin/payouts/all/:payoutId?`)

**The list:** every payout of every restaurant, newest recorded first, with Load more (keyset).
- **Filters:** restaurant, status (all / paid / voided), kind (all / regular / opening).
- **UTR search:** case-insensitive, exact or prefix. This answers "which payout was this UTR?".
- **Each row:** restaurant, window, amount, method and reference, paid date, and a Voided badge.

**Details** (a `Sheet` over the list, from the same route like the owner's `payouts/:id?`):
- everything the owner sees;
- the internal note;
- "Recorded in the app by Ankit · 9 Dec, 11:32 AM" or "Recorded in the SQL Editor";
- for a voided payout: voided by, when and why;
- the adjustments, and the orders with Load more;
- Copy UTR;
- **Void payout**, for regular, paid entries only (AP6).

### 4.6 Void payout (a `Dialog`)

> **Void this payout?**
> Its 5 orders go back to *With RedLotus*. Hunger Lane will see this entry as cancelled, with your reason.
> Use this only for a recording mistake (wrong restaurant, wrong week, a typo in the UTR). If the money really went, keep this entry and fix it with a credit or deduction on the next payout.
>
> Reason (the restaurant sees it): [ … ] (3–200 characters)
>
> [ Keep it ] (default focus) · [ Void payout ] (danger)

### 4.7 States and copy

Loading shows skeletons. Errors show a banner with Try again, using `humaniseSupabaseError` for transport errors, never a raw message. Each server refusal has its own copy (`adminErrors.ts`):

| Server says | The screen says |
|---|---|
| `PAYOUT_AMOUNT_MISMATCH:` | "An order was delivered since this screen loaded. The amount is now ₹X. Check it before you record." The screen re-previews; nothing is recorded. |
| `PAYOUT_OVERLAP:` | "This week is already recorded for Hunger Lane (2 – 6 Dec, ₹1,040.00)." Links to it. |
| `PAYOUT_REFERENCE_USED:` | "This UTR is already on another payout." Links to it through the UTR search. |
| `PAYOUT_WINDOW_INVALID:` / `PAYOUT_NOTHING_TO_PAY:` / `PAYOUT_INVALID:` / `PAYOUT_ALREADY_VOIDED:` | The text after the prefix, which 041 already writes as a sentence |
| `NOT_ADMIN:` | "This account isn't a RedLotus admin." |
| `MFA_REQUIRED:` | Opens the code gate (§4.1) |

---

## 5. Backend: migration `042_admin_payouts.sql`

### 5.1 Who recorded it (AP9)

```sql
-- illustrative
ALTER TABLE public.restaurant_payouts
  ADD COLUMN IF NOT EXISTS recorded_by uuid REFERENCES public.users (id),
  ADD COLUMN IF NOT EXISTS voided_by   uuid REFERENCES public.users (id);
```

- **`record_payout`** is re-created with the same signature and the same body verbatim, plus `recorded_by = auth.uid()`. In the SQL Editor `auth.uid()` is NULL. Inside a SECURITY DEFINER wrapper it still returns the caller, because it reads the request's JWT claims, not the role.
- **`void_payout`** sets `voided_by = auth.uid()` the same way.
- **`private.guard_payout_change`** must allow `voided_by` to change *only* on the paid → voided update. Its allow-list today is `status`, `voided_at` and `void_reason`. Without this change every void would fail with `PAYOUT_LOCKED:`.
- **No `ON DELETE` action:** the guard forbids updates, so `SET NULL` could never run, and an admin's `users` row is never deleted.
- `private.payout_json` (the owner shape) does **not** gain the new columns. Owners never see who recorded a payout.

### 5.2 The admin check

```sql
-- illustrative
CREATE OR REPLACE FUNCTION private.require_admin()
RETURNS void LANGUAGE plpgsql STABLE SECURITY DEFINER SET search_path = '' AS $$
BEGIN
  IF auth.uid() IS NULL
     OR NOT EXISTS (SELECT 1 FROM public.users u
                     WHERE u.id = auth.uid() AND u.role = 'admin') THEN
    RAISE EXCEPTION 'NOT_ADMIN: this account is not a RedLotus admin';
  END IF;
  IF coalesce(auth.jwt() ->> 'aal', 'aal1') <> 'aal2' THEN       -- AP4
    RAISE EXCEPTION 'MFA_REQUIRED: enter the code from your authenticator app';
  END IF;
END;
$$;
```

The role is read from `users` on every call, so removing someone's admin role takes effect immediately. It isn't cached in the JWT.

### 5.3 The admin RPCs

All seven are in `public` because the client must reach them:
- `SECURITY DEFINER` with `SET search_path = ''`;
- `PERFORM private.require_admin()` as the first statement;
- `REVOKE ALL … FROM PUBLIC, anon`, then `GRANT EXECUTE … TO authenticated, service_role` (the 023 doctrine).

They call the 041 functions and never repeat their rules.

| RPC | Wraps | Returns |
|---|---|---|
| `admin_payouts_overview()` | `payouts_due(today)` LEFT JOINed onto **all** restaurants, plus this cycle's regular payouts | `{ as_of, cycle: {from, to, pay_by, past_pay_by}, totals: {to_pay, to_pay_restaurants, paid_this_cycle, this_week_so_far}, rows: [...] }`. Each row: `restaurant_id, name, is_active, phone, ready_amount, ready_orders, earlier_orders, window_from, window_to, stuck_orders, this_week_amount, this_week_orders, last_payout, paid_this_cycle, section` (`attention / to_pay / paid / nothing_due`, decided on the server so the app and SQL agree) |
| `admin_payout_preview(p_restaurant_id, p_from, p_to, p_include_earlier, p_adjustments)` | `payout_preview` | The preview without `record_sql`, plus `restaurant: {name, phone, is_active}`, `orders: [...]` (the unpaid orders in scope: id, placed at, order value, commission %, commission, own-offer share, amount, carried over), `not_delivered: [...]` (the window's open orders: id, status, placed at) and `recent_payouts` (the last 5) |
| `admin_record_payout(…11 arguments of record_payout…)` | `record_payout` | `{ ok, payout_id, orders, carried_over, amount_paid }` |
| `admin_void_payout(p_payout_id, p_reason)` | `void_payout`; refuses `kind = 'opening'` (`PAYOUT_INVALID: void an opening settlement in the SQL Editor`, AP6) | `{ ok, payout_id, orders_back_with_redlotus }` |
| `admin_list_payouts(p_filters jsonb, p_cursor jsonb, p_limit int)` | the table | `{ rows, next_cursor }`, keyset on `(recorded_at DESC, id DESC)`. Filters: `restaurant_id`, `status`, `kind`, `reference` (exact or prefix on `upper(reference)`). Rows: the owner shape plus `restaurant_name`, `internal_note`, `recorded_by_name`, `recorded_at` |
| `admin_get_payout(p_payout_id)` | the table | One payout in full: the owner shape plus the internal note, recorded / voided by and at, and the adjustments with their order numbers |
| `admin_payout_orders(p_payout_id, p_cursor, p_limit)` | the link rows | The owner `owner_payout_orders` shape, for any restaurant |

- **Reference search:** `restaurant_payouts_reference_once` already indexes `upper(reference)` for live payouts. Voided ones are scanned, which is fine at this size.
- **Size:** the whole ledger is a few rows per restaurant per week (about 1,000 a year at today's 22 restaurants), so nothing here needs more indexes.

### 5.4 What doesn't change

- The ledger tables keep **no client grant**; the admin reads them only through these RPCs.
- RLS stays on with zero policies.
- Owner RPCs, the Earnings RPCs, the push webhook and the SQL tools stay as they are, apart from the `recorded_by` / `voided_by` stamps.
- No `private` function becomes client-callable: the wrappers are new functions, and `private` keeps no USAGE for clients.

---

## 6. Frontend

### 6.1 Routes (`App.tsx`)

```
/admin                              → <Navigate to="/admin/payouts" replace>
/admin/payouts                      → AdminPayoutsPage (To pay)
/admin/payouts/r/:restaurantId      → RestaurantPayoutPage
/admin/payouts/all/:payoutId?       → AllPayoutsPage (+ details sheet; one route so the list doesn't remount)
```

- All of them sit under one layout route: `<ProtectedRoute role="admin"><AdminShell /></ProtectedRoute>`.
- **`ProtectedRoute` change:** today only `role="owner"` sends a signed-out visitor to `/partner/login`. `role="admin"` must do the same; the admin has no phone login.
- **Profile change:** a "RedLotus admin" row for `profile.role === "admin"` (AP10).

### 6.2 Files

| File | What |
|---|---|
| `src/pages/admin/shell/AdminShell.tsx` (+ `.css`) | Header, tabs, the code gate |
| `src/pages/admin/shell/MfaGate.tsx` | Enrol (QR + secret) and challenge, using `supabase.auth.mfa.*` |
| `src/pages/admin/payouts/AdminPayoutsPage.tsx` | To pay (§4.2) |
| `src/pages/admin/payouts/RestaurantPayoutPage.tsx` | Pay a restaurant (§4.3) |
| `src/pages/admin/payouts/AdjustmentsEditor.tsx` | Credit / deduction lines |
| `src/pages/admin/payouts/RecordPaymentSheet.tsx` | §4.4 |
| `src/pages/admin/payouts/AllPayoutsPage.tsx`, `AdminPayoutDetailsSheet.tsx` | §4.5 |
| `src/pages/admin/payouts/VoidPayoutDialog.tsx` | §4.6 |
| `src/pages/admin/payouts/adminPayoutsApi.ts`, `adminPayoutTypes.ts` | Fetchers and strict parsers, like `payoutsApi.ts` |
| `src/pages/admin/payouts/adminPayoutForm.ts` | Pure: the UTR rule (the DB CHECK's regex, one copy each side, tested against the same cases), IST `paid_at` building, the future / before-window checks, adjustment lines, can-submit |
| `src/pages/admin/payouts/adminPayoutsView.ts` | Pure: section grouping, sorting, chips, totals wording |
| `src/pages/admin/adminErrors.ts` | Prefix → copy (§4.7) |
| `src/lib/payouts/payoutFormat.ts`, `payoutTypes.ts` | **Moved** from `src/pages/dashboard/payouts/` with no behaviour change, so the owner and admin chunks share pure code without one area importing the other |

### 6.3 Bundle invariant

The admin pages are one lazy chunk group. `index` and the owner chunks must not import it. Check it after the build, the same way as for the owner dashboard. Add to CLAUDE.md: **customers and owners never download the admin chunk.**

---

## 7. Security

- **The server decides.** `require_admin()` runs first in every admin RPC; a customer or owner calling one gets `NOT_ADMIN:`, and anon has no EXECUTE.
- **The admin role can't be self-assigned.** `users.role` is excluded from client write grants (024), so an admin is made only in the Table Editor.
- **The second factor (AP4).** TOTP through Supabase Auth: enrolment happens on first entry, and the session must be `aal2` for every admin RPC.
  - **Lost phone:** remove the factor in Dashboard → Authentication → Users, then enrol again. The SQL Editor runbook always works meanwhile.
  - **Before release:** check in the Dashboard that TOTP is enabled for the project.
- **Data only the admin sees:** every restaurant's commission, its own phone line, and the internal notes. These come only from admin RPCs; owner RPCs are unchanged, so an owner still can't see another restaurant's figures or any internal note.
- **Audit:** `recorded_by` / `voided_by` with `recorded_at` / `voided_at`. The SQL Editor path leaves the user columns NULL, which reads "Recorded in the SQL Editor".
- **No new client table or column grants.** The ledger stays unreadable by construction (the 022 / 027 / 041 doctrine).
- **Double submits** are harmless. 041's advisory lock serialises payouts per restaurant, and the second of two identical submits hits `PAYOUT_OVERLAP:` (same week) or `PAYOUT_REFERENCE_USED:` (same UTR).

---

## 8. Edge cases

| Case | What happens |
|---|---|
| An order is delivered between the preview and Record | `PAYOUT_AMOUNT_MISMATCH:`. The screen re-previews and shows the new amount. Ankit transfers the difference, or adds a deduction if he means to pay it next week, then records. |
| Double tap, or the same payment recorded on two devices | The first wins. The second gets `PAYOUT_OVERLAP:`, and the screen shows "Already recorded" with a link. |
| The network drops after Record is tapped | The outcome is unknown. The sheet stays open with "Couldn't confirm. Checking…" and re-reads the preview. If the window is now paid, it shows Recorded; otherwise Record is enabled again. A repeat can't create a second payout (row above). |
| A typo in the UTR, found later | Void it ("Wrong UTR") and record it again for the same week. The owner sees the cancelled entry and the new one. |
| Money sent to the wrong restaurant | Void the record on the restaurant that didn't get the money; its orders go back to With RedLotus and are paid again properly. Recover the money from the restaurant that got it, outside the app or as a deduction on its next payout. |
| Orders from an ended week not delivered yet | Shown on the pay screen with their numbers. Recording is still allowed (they aren't paid now), and they go into a later payout once delivered. |
| Past Wednesday, unpaid | A "Late" chip and the Needs attention section. Owners already see "Taking longer than usual" (041 PD16). |
| Inactive restaurant with money due | Listed with an "Inactive" chip and paid the same way (e.g. Bistro Nawalgarh after its last orders). |
| Partial week (first week after the opening settlement, a restaurant leaving) | Allowed. The preview's "not one Monday–Sunday week" warning is shown. |
| The phone is not on IST | Every date comes from the server, and `paid_at` is sent with `+05:30`. |
| Recording the next day | Ankit changes Paid at (default now). Before the window start and future times are refused. |
| Trying to void an opening settlement in the app | No Void button. The RPC refuses as well (AP6). |
| The SQL Editor and the app used at once | The same functions and the same locks. Whatever is recorded first wins. |

---

## 9. Testing

**Database:**
- **`supabase/ops/042_verify.sql`** (read only):
  - grants: anon can't execute, authenticated can;
  - `require_admin()` exists;
  - `recorded_by` / `voided_by` exist and are not in the owner JSON;
  - the guard lets `voided_by` change only on void;
  - the ledger still has no client grant.
- **`supabase/ops/042_e2e.sql`** (one never-committed transaction, on a preview branch or PGlite):
  - an admin with `aal2` runs overview, preview, record, list, get, orders and void;
  - `recorded_by` / `voided_by` are the admin from the wrappers and NULL from the SQL tools;
  - a customer and an owner get `NOT_ADMIN:`, and an admin at `aal1` gets `MFA_REQUIRED:`;
  - anon is refused;
  - an opening void is refused through the app path;
  - mismatch, overlap and UTR refusals pass through unchanged;
  - owner RPC answers carry no new fields;
  - the overview's sections agree with `payouts_due()`.
- **Regression:** `041_e2e.sql` must still pass 99 of 99, because 042 re-creates `record_payout` and `void_payout`.

**Frontend:**
- **Unit tests:** `adminPayoutForm` (UTR cases mirrored from the DB, `paid_at` from a non-IST phone, the boundaries), `adminPayoutsView` (sections, sorting, totals, late), the parsers, `adminErrors`.
- **Render tests:** each page's states; the pay screen (warnings, problems disable Record, orders, re-preview on a new adjustment); `RecordPaymentSheet` (UTR required for UPI and bank, hidden for cash, busy, mismatch → re-preview, unknown outcome → re-check); `VoidPayoutDialog` (reason required, focus on Keep it); `MfaGate`; `ProtectedRoute` sending a signed-out visitor of `/admin` to `/partner/login`.
- **Build:** the admin chunk is separate from `index` and from the owner chunks.

**Manual:** on the preview deployment, with an admin test account enrolled in TOTP, record, look up and void one payout end to end, on a phone.

---

## 10. Rollout

1. ~~Ankit answers §13 and approves AP1–AP11.~~ Done 2026-12-07: all as recommended.
2. Branch `feat/admin-payouts`: migration 042, the screens, version **1.11.0**.
3. On the PR's preview branch: `042_verify`, `042_e2e` and `041_e2e`.
4. Ankit reviews the PR.
5. **`db push` 042 first.** The new screens call the new RPCs; the app owners have today is unaffected. Then run `042_verify` on production.
6. Merge: Vercel and OTA 1.11.0. Check with `npx supabase functions list` that no function needed redeploying (none changes here).
7. Make sure Ankit's admin account has `role = 'admin'` (Table Editor), open `/admin` and enrol the authenticator app.
8. The SQL runbook stays as the fallback. 041 §6.8 is updated to say "the app first".

The **2–6 Dec payouts (due Wed 9 Dec)** go through the SQL runbook: this won't be built and reviewed by then.

### 10.1 Docs to update with the implementation

- **CLAUDE.md:**
  - the routes table gets `/admin/payouts`;
  - the "No `/admin` routes" rule is narrowed (AP1);
  - the chunk invariant (§6.3);
  - migrations 001–042;
  - `ProtectedRoute`'s admin redirect.
- **A new `.claude/rules/admin.md`** for `src/pages/admin/**`, with the rules of §5 and §7.
- **`restaurant_payouts_plan.md`:** §6.8 says "the app first".
- `.claude/rules/database.md`: the RLS / grants line for the admin RPCs.

---

## 11. Phases

| Phase | Scope |
|---|---|
| **A: Backend (042)** | Columns, guard, the stamps, `require_admin`, the seven RPCs, verify / e2e |
| **B: To pay + Pay a restaurant + Record** | §4.1–4.4, the code gate (AP4). This is the part that replaces the runbook. |
| **C: All payouts + Void** | §4.5–4.6 |

A, B and C ship together as 1.11.0 unless Ankit wants B first, in which case C is a later minor.

---

## 12. Out of scope

- **Sending money from the app** through a payouts API (RazorpayX, Cashfree Payouts). That needs a business payouts account with KYC, stored bank details for every restaurant, a fee per transfer and handling for failed or reversed transfers. It also breaks the v1 "no payment gateway" rule. Revisit when the number of restaurants makes manual transfers slow.
- **Storing restaurants' UPI IDs or bank details** and "Pay with UPI app" links (§13 Q3).
- Opening settlements in the app (AP7); voiding them in the app (AP6).
- Cancelling undelivered orders from the app (AP8).
- Other admin tools (restaurants, menus, coupons, commissions, offers): still the Dashboard.
- A CSV export of payouts for the accounts (§13 Q5).
- Several admins with different permissions.

---

## 13. Questions for Ankit (answered)

Answered by Ankit on 2026-12-07: Q1–Q5 **as recommended**.

| # | Question | Answer |
|---|---|---|
| **Q1** | Which account is the admin? Does it already have `role = 'admin'`? | **Ankit's partner-login (email + password) account**, with `role = 'admin'` set in the Table Editor (check it before release, §10 step 7). One admin. |
| **Q2** | Require an authenticator-app code for the admin area (AP4)? It adds one setup step and a code once per session. | **Yes.** This login can change what every restaurant sees as paid and reads everyone's commission. |
| **Q3** | Store each restaurant's UPI ID (admin only) so the pay screen shows it with a Copy button? | **Not in v1.** Add it after a few weeks of using the screen, if finding UPI IDs turns out to be the slow part. Bank account details stay out of the app. |
| **Q4** | How do you get to the admin area: a Profile row, or land on `/admin/payouts` after login? | **A Profile row.** Login keeps taking you to Home, so you still see the app as customers do. |
| **Q5** | A monthly CSV export of payouts (restaurant, window, amount, method, UTR, date) for your accounts? | **Later.** The All payouts list and the SQL Editor cover it for now. |
