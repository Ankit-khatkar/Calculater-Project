# 12 — Testing Strategy

> Documentation only. Follows the repository's testing rules (CLAUDE.md "Testing"): Vitest for pure logic and render tests; **no mocked Supabase**; database behaviour proven by `supabase/ops/<n>_e2e.sql` scripts that run in one never-committed transaction on a **preview branch** (never production); verify scripts for privileges and constraints.

## 1. Test layers

| Layer | Tool | Where | Runs |
|---|---|---|---|
| Unit (pure functions) | Vitest | `*.test.ts` beside each lib | `npm test`, CI |
| Component render | Vitest + Testing Library + jsdom | `*.test.tsx` | `npm test`, CI |
| Database behaviour | SQL e2e scripts (`BEGIN … ROLLBACK`) | `supabase/ops/035–039_e2e.sql` | On the PR's preview branch (Supabase MCP `execute_sql` or `db query --db-url`) |
| Privileges and constraints | SQL verify scripts | `supabase/ops/035–039_verify.sql` | Preview branch, then production after `db push` |
| Concurrency | Two database sessions | `supabase/ops/<n>_race.md` (step-by-step, two SQL Editor tabs) or a Node script with two clients against the preview branch | Preview branch |
| Security (roles) | SQL with `set local role` + `request.jwt.claims`, and real sessions with seed accounts (`password123`) | e2e scripts + manual | Preview branch |
| UI and devices | Manual checklist | Android app (OTA to a test device / staging channel), desktop Chrome | Before each merge |
| Advisors | Supabase security and performance advisors | Preview branch | After each migration |

## 2. Unit tests

| Module | Cases |
|---|---|
| `src/lib/shortOrderId.ts` | Format `#` + 8 upper-case; `shortIdToUuidRange` for 4, 7, 8, 32 characters; with `#`, dashes, mixed case; rejects < 4 chars and non-hex; range bounds equal `left(id::text, n)` semantics on a fixture list of UUIDs |
| `src/lib/istRange.ts` | Presets at 00:00:00, 23:59:59 and 05:29 / 05:30 UTC (the IST day boundary); device time zone set to UTC, America/Los_Angeles and Asia/Kolkata gives identical strings; custom ranges inclusive of the end day |
| `historyQuery.ts` | Filters → query parameters; keyset `or=` string with quoted timestamps; search drops the date filter; URL round trip |
| `orderAlertRules.ts` (existing + new) | Repeat setting off → `isRingDue` false after the first ring; first ring per new ID unchanged |
| `ownerErrors.ts` | Every prefix and `ok: false` status maps to the documented copy; unknown → `humaniseSupabaseError` |
| `analyticsFormat.ts` | Delta table of 04 §3.5 (0 / 0, 0 / x, x / 0, x / y, null); percentage points for rates; good-direction arrows; one decimal below 10 %; nice ticks; bucket labels across month and year ends |
| `menu` helpers (05) | `filterMenu`, `sortMenu`, `menuCounts`, URL round trips; existing `validateDraft` / `mapMenuError` unchanged |
| `src/lib/coupons.ts` (5a) | `couponMessage` for `new_to_restaurant_only`; payload parsing with `funded_by` / `offered_by`; old payloads still parse |
| `src/lib/coupons.ts` (5b) | `bogoDiscount`: same-item and mixed pairing, ties, `max_free_units`, rupee cap, no eligible pair → 0; identical results to the SQL function on a shared fixture table (the `couponAmounts` mirror pattern) |
| `offerRules.ts` | Form validation mirrors 07 §5.1; customer-facing text and worked example; editable-field logic after first use |
| `menuValue()` (existing) | Unchanged on an order with `restaurant_funded_discount > 0` |

## 3. Integration tests (database e2e)

### 3.1 Order management (`035_e2e.sql`)

| # | Scenario | Expected |
|---|---|---|
| O1 | Owner accepts a pending order inside the window | `accepted`, `accepted_at` set, audit row `pending → accepted`, actor `restaurant` |
| O2 | Owner accepts after `expires_at` (cron not run) | `ORDER_EXPIRED:`; order unchanged |
| O3 | `decline_order` with `item_unavailable` + note | `declined`, `decline_reason` = message + note, `close_reason_code`, `closed_by = restaurant`, `closed_at` set, audit row |
| O4 | `decline_order` with `other_restaurant` and no note | `INVALID_REASON: note_required`; nothing written |
| O5 | `decline_order` with an admin reason | `INVALID_REASON: unknown_reason` |
| O6 | `decline_order` on an accepted order | `{"ok": false, "status": "accepted"}` |
| O7 | `decline_order` on another restaurant's order | `NOT_RESTAURANT_OWNER:` |
| O8 | Old-bundle decline (`PATCH status, decline_reason`) | Succeeds; `closed_by = restaurant`, `close_reason_code` NULL, audit row |
| O9 | Expiry by `service_role` | `expired`, `closed_by = system`, `close_reason_code = no_response` |
| O10 | Customer `cancel_order` | `cancelled`, `closed_by = customer`, `close_reason_code = customer_cancelled` |
| O11 | Owner `PATCH status = cancelled` | Raises (only the customer or admin can cancel) |
| O12 | Admin helper cancels a `preparing` order (RD7) | `cancelled`, `closed_by = admin`, reason set, coupon use released |
| O13 | Admin helper on a `completed` order | `ok: false` |
| O14 | Any later UPDATE trying to change `closed_at` / `closed_by` / `close_reason_code` | Values restored |
| O15 | Audit insert forced to fail (e.g. a deliberately failing check inside the test transaction) | Status change still commits; WARNING raised |
| O16 | Apology programme switched on in the test transaction, order declined via RPC | Apology code issued as before (028 unaffected) |
| O17 | Trigger order | `pg_trigger` names sort as 03 §3.1 / 08 §4 |

### 3.2 Sales analytics (`036_e2e.sql`)

| # | Scenario | Expected |
|---|---|---|
| S1 | Fixture of 04 §3.4 | Sales ₹710, orders 6, completed 3, AOV 236.67, completion 50 %, best sellers as listed |
| S2 | Order at 23:59:59.999 IST vs 00:00:00 IST | Different days |
| S3 | `this_week` on a Monday 00:30 IST | Window Monday 00:00 → now; comparison last Monday 00:00 → 00:30 |
| S4 | `this_month` on 31 March | Comparison clamped to all of February |
| S5 | No orders | Zeros, AOV and rates `null`, series all zero buckets |
| S6 | Only declined / expired / cancelled | Sales 0; cancellation 100 % |
| S7 | Dish renamed after an order (with snapshot) | One row, current name, `sold_as` contains the old name |
| S8 | Snapshot trigger | New `order_items` rows get `item_name` from the menu at insert time |
| S9 | `custom` with `from > to`, future `to`, 400 days | `INVALID_RANGE:` |
| S10 | Customer and `anon` call the RPCs | `NOT_RESTAURANT_OWNER:` / no EXECUTE |
| S11 | Two restaurants with orders | Each owner sees only their own totals |

### 3.3 Financial overview (`037_e2e.sql`)

| # | Scenario | Expected |
|---|---|---|
| F1 | Orders P and Q of 06 §4.3 delivered | Earnings 264.00 + 220.00 |
| F2 | Declined / expired / cancelled orders | In total order value (Not fulfilled), never in earnings |
| F3 | Delivered order without `order_commissions` row | Excluded from earnings; counted in `excluded_before_cutover` |
| F4 | Delivered order with a 0 % snapshot | Included, commission 0 |
| F5 | Reconciliation 1–6 of 06 §10 | All hold to the paisa |
| F6 | Earnings list paging with `p_as_of` | No duplicates or gaps; Σ rows = summary |
| F7 | Customer / other owner | Refused / own data only |

### 3.4 Offers (`038_e2e.sql`, `039_e2e.sql`)

| # | Scenario | Expected |
|---|---|---|
| P1 | Create a valid flat offer | Coupon + code + event; state Active; listed by `list_offers(rid)` |
| P2 | Each invalid field (07 §5.1) | `ok: false`, matching `field`; nothing created; `attempt_refused` event |
| P3 | Code `pizza-50` when `PIZZA50` exists | `OFFER_CODE_TAKEN` with a suggestion |
| P4 | Fourth offer with `max_active_offers = 3` | `OFFER_LIMIT_REACHED` |
| P5 | Second `new_to_restaurant` offer | `OFFER_LIMIT_REACHED` |
| P6 | `offers_enabled = false` | Create refused; existing offer previews `unavailable`; `place_order` refuses `COUPON_INVALID: unavailable` |
| P7 | Customer orders with the offer, festival off | `restaurant_funded_discount = discount`; commission per RD23; payout identity holds |
| P8 | Same with festival on (order S) | Share 6.00, commission 47.28, earnings 346.72 (RD22-B / RD23-B) |
| P9 | Budget on restaurant-share basis with a pending order | Pending order counts; an order that would exceed the budget → `sold_out` |
| P10 | `new_to_restaurant`: prior declined order only | Eligible |
| P11 | `new_to_restaurant`: pending order here | `new_to_restaurant_only` |
| P12 | `new_to_restaurant`: second account, same phone, delivered order here | `new_to_restaurant_only` |
| P13 | Order placed at `ends_at` exactly | `COUPON_INVALID: expired` |
| P14 | Update locked field after first use | `OFFER_LOCKED`; lowering `total_limit` below live uses refused |
| P15 | Pause, then place | `COUPON_INVALID: unavailable`; an already pending offer order keeps its discount |
| P16 | Owner previews own code / owner's phone account orders | `not_eligible` (026 guard) |
| P17 | Performance: placed / successful / failed / appliers / new customers | Match fixture counts; cancelled order counted only under Failed |
| P18 | `coupon_appliers` upsert | One row per customer per coupon; `last_status` updates |
| P19 (5b) | BOGO cases of 07 §9.3 | 199 / 398 / 400 and `no_saving`; `free_quantity` on lines; client claim off by 1 paisa → `PRICING_MISMATCH:` |
| P20 | RedLotus coupons unchanged | Re-run the relevant 027 e2e cases; same results |

## 4. Security tests

| # | Actor | Attempt | Expected |
|---|---|---|---|
| X1 | Owner A | `GET /orders?restaurant_id=eq.<B>` | Empty (RLS) |
| X2 | Owner A | Any owner RPC | Only A's data; no argument can select B |
| X3 | Owner A | `decline_order(<B's order>)` | `NOT_RESTAURANT_OWNER:` |
| X4 | Owner A | `owner_update_offer(<B's offer>)` | `OFFER_NOT_FOUND` |
| X5 | Owner | `PATCH orders` setting `closed_by`, `close_reason_code`, `restaurant_funded_discount`, `total_amount` | `42501` |
| X6 | Owner | `SELECT` from `order_commissions`, `order_settlement`, `coupons`, `coupon_appliers`, `order_status_events`, `restaurant_offer_settings` | `42501` / empty |
| X7 | Customer | Owner RPCs | `NOT_RESTAURANT_OWNER:` |
| X8 | `anon` | Owner RPCs, `decline_order` | No EXECUTE |
| X9 | Customer | `place_order` with a tampered `p_discount` | `PRICING_MISMATCH:` |
| X10 | Customer | `place_order` with a code never previewed | `COUPON_INVALID: not_found` |
| X11 | Customer | 11 wrong codes in an hour | `too_many_attempts` |
| X12 | Owner | 21 create attempts in an hour | `OFFER_RATE_LIMITED` |
| X13 | Owner | Offer title `<img src=x onerror=…>` | Saved as text, rendered as text |
| X14 | Verify scripts | Privileges, `prosecdef`, `search_path`, no `private` in indexes / CHECKs / defaults of client tables | All pass on preview and production |

## 5. Concurrency tests (two sessions)

| # | Session 1 | Session 2 | Expected |
|---|---|---|---|
| C1 | Owner accepts | Owner on another device accepts | One `accepted`; the other 0 rows |
| C2 | Owner accepts | Customer cancels | Exactly one wins; the loser gets 0 rows / `false` |
| C3 | `decline_order` | Accept | One wins; `decline_order` reports the winner |
| C4 | Customer X takes the last use | Customer Y takes the last use | One order; the other `sold_out` (coupon-row lock) |
| C5 | Two first orders, same account | | Second waits on the users row, then `new_to_restaurant_only` |
| C6 | Two first orders, two accounts, same phone | | Second waits on the coupon row, then refused |
| C7 | Owner edits the offer | Customer places with it | Serialised on the coupon row; the order uses either the old or the new terms consistently; a locked change is refused |
| C8 | Owner creates two offers at once at the limit | | One succeeds, one `OFFER_LIMIT_REACHED` (settings row lock) |
| C9 | Expiry cron | Owner accepts at the boundary | Either expired or accepted, never both; `ORDER_EXPIRED:` if the window passed |

## 6. UI tests

### 6.1 Render tests (Vitest + Testing Library)

- Live board: new order joins → ring requested once; banner on another route; connection pill states; Accept disabled at 00:00; decline dialog requires a reason and a note for Other; lost-race messages.
- History: filters as green chips; search validation; keyset Load more appends without duplicates; details sheet traps focus and closes on Escape / Android back.
- Sales: tiles, deltas, `null` cases, chart table toggle, empty and error states.
- Earnings: deduction lines, "not included" notice, before-cutover note.
- Offers: terms gate; form validation per field; server `field` errors shown on the field; locked fields after first use; preview text and example.
- Menu (05 §10).

### 6.2 Manual device checklist

| Check | Android app (360 px, low-end) | Desktop Chrome |
|---|---|---|
| New order rings on every owner page; banner links to live board | ✓ | ✓ (after first click) |
| Sound blocked → visible banner; bell unlock | — (native primes) | ✓ |
| Airplane mode 60 s → Reconnecting → recovers, rings once | ✓ | ✓ (DevTools offline) |
| App backgrounded 5 min → resume → catch-up | ✓ | tab hidden |
| Android back: sheet closes first; tab roots → `/dashboard`; `/dashboard` minimises | ✓ | — |
| Keyboard over sheets (decline note, offer form) | ✓ | — |
| No horizontal scroll at 360 px on every page | ✓ | narrow window |
| Charts readable; table toggle | ✓ | ✓ |
| Screen reader (TalkBack) reads cards, badges, deltas | ✓ | (NVDA optional) |
| Reduced motion | ✓ | ✓ |

## 7. Edge cases by feature

| Feature | Edge case | Expected outcome |
|---|---|---|
| Orders | Customer cancels while the Accept dialog is open | Dialog closes on the Realtime update or the accept returns 0 rows; toast names the customer |
| Orders | INSERT event arrives after the order was already accepted elsewhere | No stale card, no ring (`latestStatus`) |
| Orders | Device clock 10 min fast | Countdown wrong locally, but the server decides expiry (`ORDER_EXPIRED:`) |
| Orders | Old bundle on one device, new bundle on another | Both work; reason code missing only for old-bundle declines |
| History | Search `#3f9a` on a restaurant with no match | "No order starts with 3F9A" |
| History | 10,000 orders, last page | Keyset query stays fast (index) |
| Analytics | Order placed 23:50, delivered 00:20 | Counts on the day placed; yesterday marked Live until it closes |
| Analytics | Restaurant created this week | Previous period zero → "New" |
| Analytics | Leap day, 29 Feb | Month comparison clamps correctly |
| Finance | Rate renegotiated mid-month | Each order keeps its own snapshot rate; "current rate" note |
| Finance | Pre-006 orders in range | Footnote; values not adjusted |
| Offers | Offer paused after a customer previewed it | `COUPON_INVALID: unavailable` at placement; checkout re-prices |
| Offers | Order with the offer declined | Use and budget released; counted as Failed |
| Offers | Restaurant switched off mid-campaign | All its offers stop at once; owner sees the banner |
| Offers | BOGO with one eligible unit | `no_saving`; festival discount kept if live |
| Menu | 150 dishes, filters + search | Instant filtering; counts correct |

## 8. Regression suite

Must keep passing unchanged: `useNewOrderAlert.test.ts`, `orderAlertRules.test.ts`, `OwnerPushBanner.test.tsx`, dashboard `utils.test.ts` (incl. `menuValue` on coupon orders), `menu.test.ts`, `MenuItemEditor.test.tsx`, `pricing.test.ts`, `coupons.test.ts`, `couponStorage.test.ts`, `CouponSheet.test.tsx`, `checkoutGate.test.ts`, `billLines.test.ts`, `orderStatus.test.ts`, `navigation.test.ts`, and the 022–033 verify / e2e scripts on the preview branch.

## 9. Test data

A preview-branch seed extension (in the e2e scripts, never in `seed.sql` for production): two restaurants with owners, commission rows (12 % and 10 %), customers (one pair sharing a phone), orders in every status spread across IST day, week and month boundaries, a renamed dish, a pre-cutover order without a commission row, and restaurant offers in every state.

## 10. Exit criteria per phase

| Phase | Must pass before merge |
|---|---|
| 1 | O1–O17, X1–X8, C1–C3, C9, render tests, manual device checklist rows 1–5 |
| 2 | S1–S11, analytics unit tests, Sales render tests |
| 3 | Menu unit and render tests, manual menu checks; no migration in the diff |
| 4 | F1–F7, reconciliation against `order_settlement` on the preview branch |
| 5a | P1–P18, P20, X9–X13, C4–C8 |
| 5b | P19, BOGO mirror parity tests |
| 6 | Full regression, advisors clean, verify scripts on production after `db push` |
