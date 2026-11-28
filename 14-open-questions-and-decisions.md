# 14 — Open Questions and Decisions

> Documentation only. Each decision lists the options, a recommendation and what it blocks. The other documents assume the **recommended** answer; changing an answer means updating the documents named in "Affects". Please mark each one **Approved**, **Changed: …** or **Deferred**.

## 1. Decisions — Order management (Feature 1)

| ID | Question | Options | Recommendation | Affects | Blocks |
|---|---|---|---|---|---|
| **RD1** | The requirement says incoming orders show "customer information (name only)". Today cards show name, phone, Call, address, distance and Navigate. | (A) Name only everywhere. (B) Name + distance on new orders; phone / address / Navigate on accepted orders only if riders or kitchens use them. (C) Keep today's card. | **B**, after Ankit confirms the rider workflow (M1). History never shows phone or address. Note: this is UI-level; owners can still read those columns through the API (01 §13). | 02, 03 §2.3, 10 §14, 11 §4 | Phase 1 cards |
| **RD2** | The requirement asks for the order's "total amount". Owners see only "Order value"; the customer total is never shown (CLAUDE.md). | (A) Keep "Order value". (B) Show the customer total. | **A.** The customer total carries RedLotus's fees and would not match the item lines or the payout. | 02, 03 §2.4 | Phase 1 |
| **RD3** | Payment method and a payment-status filter. Everything is cash on delivery; no column exists. | (A) Fixed label "Cash on delivery — collected by the RedLotus rider"; no filter; columns added with online payments. (B) Add `payment_method` / `payment_status` now. | **A.** Adding columns with one possible value adds nothing until a second method exists. | 02, 03 §2.4, 06 §3.2 | — |
| **RD4** | "Avoid repeated sounds for the same order" conflicts with the 30-second repeat added in 1.1.2 because owners missed orders. | (A) Keep the repeat, default on, with a setting to turn it off. (B) Ring once per order. | **A.** A missed order costs a sale; the first ring per order is unchanged either way. | 02 FR-1.7, 03 §5.2 | Phase 1 |
| **RD5** | Accepting an order whose 15 minutes are up but the cron has not flipped yet. | (A) Refuse on the server (`ORDER_EXPIRED:`) and disable the button at 00:00. (B) Allow a grace period. (C) Keep today's behaviour. | **A.** The customer is told the window is 15 minutes; the server should agree. | 03 §3.3 | Phase 1 |
| **RD6** | The initial list of rejection reasons, and whether the owner's note is shown to the customer. | List in 03 §7.1; note shown to the customer (as today) or kept internal. | **The 03 §7.1 list; note shown to the customer** (today's DeclineModal already says "they'll see this message"). Ankit can edit labels and messages later in the Dashboard. | 03 §7.1, 08 §3.2 | Phase 1 seed |
| **RD7** | Admin cancellation after acceptance (today no exit exists for an order that cannot be fulfilled after acceptance). | (A) Admin-only transition to `cancelled` from any in-progress status, through a SQL Editor helper, with customer push and copy. (B) Admin can only decline pending orders. | **A.** It closes a real operational gap (orders stuck in Active). Sub-question: should admin cancellations issue an apology code? Recommended: no automatic code; Ankit issues one manually when deserved. | 03 §3.4, 08, 09 §7, `send-push`, `OrderStatus.tsx` | Phase 1 |
| **RD8** | How far back history and search go. | (A) All time. (B) Last 12 months. | **A.** The index keeps any range fast; owners need old order numbers for disputes. | 03 §6 | — |
| **RD9** | Wording: the requirement says "Reject"; the product and customers say "Declined". | (A) Keep "Decline". (B) Switch the UI to "Reject". | **A.** No data change either way; consistency with what customers already see. | 03 §2.1, 11 | — |

## 2. Decisions — Sales analytics (Feature 2)

| ID | Question | Options | Recommendation | Affects |
|---|---|---|---|---|
| **RD10** | What counts as "sales". | (A) Order value of completed orders. (B) Customer totals. (C) Order value net of RedLotus discounts. | **A.** It is what the restaurant is paid on and matches the statement. | 04 §3 |
| **RD11** | Which date an order belongs to. | (A) Placed (`created_at`). (B) Delivered (`completed_at`). | **A.** Available for every order (completion stamps only since 2 Nov 2026) and matches the statement query. | 04 §4.1 |
| **RD12** | Business day. | (A) IST midnight to midnight. (B) A cut-off such as 04:00. | **A**, unless a partner trades past midnight (M8). | 04 §4.1 |
| **RD13** | Week start. | Monday (ISO) / Sunday | **Monday.** | 04 §4.2 |
| **RD14** | Comparison for periods still running. | (A) Same elapsed time ("today until 2:05 PM vs yesterday until 2:05 PM"). (B) Against the full previous period. | **A.** B makes every morning look like a collapse. | 04 §3.5, §4.2 |
| **RD15** | Denominator for completion and cancellation rates. | (A) Closed orders (rates add up to 100 %). (B) All orders received. | **A.** In-progress orders are not failures. | 04 §3.3 |
| **RD16** | Snapshot dish names on `order_items` (and optionally `is_veg`). | (A) Add `item_name` (+ `item_is_veg`) via trigger, backfill current names. (B) Live names only. | **A, with `item_is_veg`.** Renamed dishes otherwise rewrite history; also fixes the customer "Item" fallback. | 04 §5, 08 §3.4 |

## 3. Decisions — Financial overview (Feature 4)

| ID | Question | Options | Recommendation | Affects |
|---|---|---|---|---|
| **RD17** | Show owners their commission and earnings. Today commission is deliberately unreadable and "no owner surface names commission". | (A) Yes, on the Earnings page only (statement style), never on live tickets. (B) Earnings total only, no commission line. (C) No. | **A.** The partner's own contract terms; per-order traceability needs the line. `v2_deferred_issues.md` §7.2 already anticipates this screen. | 06, 10 §6 |
| **RD18** | Orders before the commission cutover (16 Sep 2026, 22:09 IST). | (A) Exclude from earnings with a note. (B) Show with ₹0 commission. | **A.** They were settled under the old model; showing them as "earned" would be wrong. | 06 §6 |
| **RD19** | Subscription fees and adjustments. | (A) Stay off-app; the page says the statement has the final payout. (B) Add billing and adjustment tables now. | **A** for this release; B when payouts are recorded in the database. | 06 §7 |
| **RD20** | Tax treatment (GST / TCS) of commission and restaurant-funded discounts. | — | A question for a CA (`v2_deferred_issues.md` §7.9). Until answered, label earnings "before tax" and keep tax lines off the page. Not blocking Phases 1–4. | 06 §5 |

## 4. Decisions — Offers and promotions (Feature 5)

| ID | Question | Options | Recommendation | Affects |
|---|---|---|---|---|
| **RD21** | Allow restaurant-created, restaurant-funded offers (an exception to coupon plan D1 "RedLotus pays for every coupon"). Needs the partner's written consent. | Yes / No | **Yes**, with in-app terms acceptance and Ankit's per-restaurant switch. | 07 (all), 06 |
| **RD22** | Who pays when a restaurant offer replaces the festival discount. | (A) Restaurant pays the whole offer. (B) Restaurant pays only the part above the festival discount the order would have had. | **B.** Fair during festivals; same as A on other days. | 06 §4, 07 §6.1 |
| **RD23** | Commission base on orders with a restaurant-funded discount. | (A) Pre-discount subtotal (today). (B) Subtotal minus the restaurant-funded discount. | **B.** Restaurants are not charged commission on money they gave away. Costs RedLotus a few rupees per offer order. | 06 §4, 07 §6.2 |
| **RD24** | Offer types in the first release. | (A) Percent and flat order offers now; BOGO and dish-restricted in 5b. (B) Everything at once. | **A.** BOGO needs cart-aware pricing on both sides and touches checkout. | 07 §3.2, §12.2 |
| **RD25** | "First order" and the audiences owners can choose. | (A) Everyone, New to my restaurant. (B) Also "New to RedLotus" (the existing `new_customers`). (C) Also "Returning to my restaurant". | **A.** "New to RedLotus" stays a RedLotus acquisition tool; "returning" can come later. | 07 §8 |
| **RD26** | Offer codes. | Owner-chosen (4–16 letters / digits), with "Generate"; reserved prefixes `RL`, `REDLOTUS`. | **As stated.** | 07 §5.2 |
| **RD27** | Limits. | Max 3 live offers per restaurant; per-order ceiling ₹200 (≤ ₹500); percent ≤ 50; end date required, ≤ 90 days; budget or use limit required; one first-order offer at a time. | **As stated**; Ankit can raise the per-restaurant values in the Dashboard. | 02, 07 §5 |
| **RD28** | Moderation. | (A) Live immediately within the limits; Ankit can pause an offer or switch a restaurant off. (B) Every offer waits for approval. | **A.** B makes a solo founder a bottleneck; the limits bound the risk. | 07 §12 |
| **RD29** | Show the restaurant-funded discount to owners on live tickets, history and earnings. | Yes / No | **Yes** ("Your offer −₹X"). This extends the "one money figure" rule with one clearly labelled line. | 07 §6.5, 11 |

## 5. Decision — Navigation (all features)

| ID | Question | Options | Recommendation | Affects |
|---|---|---|---|---|
| **RD30** | Owner navigation. | (A) One owner layout route with a tab row (Orders, History, Menu, Sales, Earnings, Offers, Reviews) under a compact restaurant header; the live board stays at `/dashboard`; Navbar links move into the tabs. (B) Keep adding links to the marketing Navbar. (C) A separate overview page. | **A.** Seven sections are too many for the Navbar; the live board must stay at `/dashboard` (push deep links, Android back minimises there). | 11 §2, 13 |

## 6. Missing information

| # | Needed | Why | Needed by |
|---|---|---|---|
| M1 | How riders get the customer's address and phone today (from the owner's screen, from Ankit, other?) | RD1 | Phase 1 |
| M2 | Who uses the owner login: the owner only, or kitchen staff too? Is a PIN or "hide amounts" wanted for Earnings? | Privacy of financial data (06 §11.2) | Phase 4 |
| M3 | Order volumes: the busiest restaurant's orders per day and in total | Confirms performance assumptions (04 §7) | Phase 2 |
| M4 | Statement cadence and format today; subscription amounts per partner | Labels on the Earnings page; RD19 | Phase 4 |
| M5 | Which partners want to run offers; the wording of the partner agreement amendment | RD21; terms text | Phase 5a |
| M6 | The CA's answer on GST / TCS | RD20 | Before showing any tax figure |
| M7 | Does Ankit need to cancel from a phone (an in-app admin action) or is the SQL Editor helper enough? | RD7 | Phase 1 |
| M8 | Does any partner take orders after midnight? | RD12 | Phase 2 |
| M9 | Should owners see that RedLotus-funded coupons brought them orders ("WELCOME50: 12 orders")? | Possible addition to Sales | Phase 2 or later |
| M10 | Is a CSV export of earnings needed, or is the monthly statement enough? | Deferred in 06 §11.1 | Phase 4 |
| M11 | When are online payments expected? | RD3 | — |

## 7. Architectural uncertainties to verify during implementation

| # | Uncertainty | How to verify |
|---|---|---|
| A1 | Whether an owner push is audible while the Android app is open on another page (no `pushNotificationReceived` handler; presentation options described as iOS-only) | Device test; either way the in-app ring moves to every owner page |
| A2 | Whether production already has hand-made indexes on `orders` / `order_items` | `pg_indexes` query (with Ankit's go-ahead) |
| A3 | `auth.jwt() ->> 'role'` is NULL in SQL Editor / Table Editor sessions and `service_role` in Edge Functions, as the actor rules assume | E2E on the preview branch with each path |
| A4 | `CREATE OR REPLACE VIEW` accepts the new `restaurant_payout` expression (same name and type) | Rehearsal on the preview branch |
| A5 | Old Android bundles keep declining through the direct `PATCH` without errors after 035 | Test with a build from before the OTA |
| A6 | Vibration inside the Android app needs the `VIBRATE` permission (a store build) | Deferred to the native alarm work; web vibration only |
| A7 | Supabase Realtime connection limits at the current plan with one extra owner-wide subscription | One channel per owner device, unchanged count; confirm in the dashboard metrics |

## 8. Already decided elsewhere (not reopened)

- No new order statuses; the transition rules for owners and customers stay as they are.
- `place_order`'s signature does not change.
- The coupon's whole value stays in `orders.discount_amount`; no separately-subtracted coupon column.
- Commission stays in no-grant tables; owners reach it only through scoped functions.
- Menu categories, dish deletion, rider tracking, payouts and online payments stay out of scope.
