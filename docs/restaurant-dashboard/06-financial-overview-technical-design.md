# 06 — Restaurant Financial Overview: Technical Design (Feature 4)

> Documentation only. SQL is illustrative. Contracts in [09 §10–§11](09-api-and-service-specification.md).

## 1. Summary

| Item | Decision |
|---|---|
| **Total order value** | Σ order value (pre-discount menu value) of all orders **placed** in the period, split into Delivered + In progress + Not fulfilled |
| **Restaurant earnings** | Σ over **delivered** orders of: order value − commission − restaurant-funded discount |
| Source of every figure | The existing `order_settlement` view (022 / 027), the same view Ankit's monthly statement uses, extended with two columns. No second formula is written anywhere. |
| Access | Two SECURITY DEFINER read RPCs scoped to the caller's restaurant (the shape `v2_deferred_issues.md` §7.2 prescribes) |
| Product rule change | Owners see their own commission on a statement-style page (RD17). Live order tickets still show no commission. |
| Data gaps | Subscription fees, payouts, adjustments, taxes, cash-collection status are **not in the database** (§7). The page says so instead of guessing. |

## 2. The existing financial architecture

### 2.1 Money flow (cash on delivery, RedLotus riders)

```
Customer ──pays total_amount in cash──► RedLotus rider ──deposits──► RedLotus
RedLotus ──pays restaurant_payout (monthly statement)──► Restaurant
RedLotus ──invoices monthly subscription (netted on the statement, offline)──► Restaurant
RedLotus ──pays riders (private arrangement, offline)──► Riders
```

### 2.2 What each order stores

| Field | Meaning | Written by |
|---|---|---|
| `order_items.unit_price × quantity` | Menu value per line, list price at placement | `place_order` |
| `orders.discount_amount` | The whole discount: festival discount **or** coupon (item part + delivery waiver) | `place_order` |
| `orders.delivery_fee`, `platform_fee`, `surge_fee` | RedLotus's fees | `place_order` |
| `orders.total_amount` | `items − discount + delivery + platform + surge` | trigger |
| `order_commissions.commission_percent`, `commission_amount` | Rate and rupees, on the **pre-discount** item subtotal, rounded to 2 dp | `place_order` |
| `orders.auto_discount_forgone` | The festival discount a coupon replaced | `place_order` |

### 2.3 Settlement identity (022, 027)

```
restaurant_payout = items_subtotal − commission
redlotus_gross    = total_amount − restaurant_payout
                  = commission + delivery_fee + surge_fee + platform_fee − discount_amount
```

Every discount today is RedLotus-funded, so it falls on RedLotus's side automatically. The monthly statement is `SUM(restaurant_payout)` over `status = 'completed'`, grouped by the month of `created_at`, minus the subscription.

## 3. Total order value

### 3.1 Definition

```
total_order_value(period) = Σ order_value(o)   for every order o of the restaurant with created_at in the period
order_value(o)            = Σ unit_price × quantity   (= items_subtotal in order_settlement)
```

Shown with its breakdown, which adds up exactly:

```
total_order_value = delivered_value + in_progress_value + unfulfilled_value
```

### 3.2 What is in and out

| Consideration | Treatment | Why |
|---|---|---|
| Completed orders | In, as "Delivered" | |
| Pending / accepted / preparing / out for delivery | In, as "In progress" | Orders received but not yet earned |
| Declined / expired / cancelled | In, as "Not fulfilled" | The requirement is orders *received*; the split shows what was lost |
| Festival discount, RedLotus coupons | **Not subtracted** | The restaurant is paid on full menu value |
| Restaurant-funded discounts (Feature 5) | **Not subtracted** here; deducted in earnings | Keeps "value received" and "earned" separate |
| Delivery, platform, surge fees | Excluded | RedLotus's revenue, not the restaurant's |
| Payment status | Not applicable | COD only; a delivered order is assumed paid to the rider (gap G6) |

**Total order value is not earnings.** The card is titled "Orders received (menu value)" and carries the line "This is not what you earn — see Earnings".

Relationship to Feature 2: `delivered_value` for a period equals **Sales** (04 §3.3) for the same period, to the paisa.

## 4. Restaurant earnings

### 4.1 Definition

Per delivered order:

```
earnings(o) = order_value(o) − commission(o) − restaurant_funded_discount(o) − adjustments(o)
```

| Component | Today | Source | Status |
|---|---|---|---|
| Order value (subtotal) | ✓ | `order_settlement.items_subtotal` | Tracked |
| Platform-funded discounts (festival, RedLotus coupons) | not deducted | — | Correctly ignored: RedLotus pays them |
| Restaurant-funded discounts | ₹0 until Feature 5 | `orders.restaurant_funded_discount` (new, 07 §6) | Tracked from Phase 5 |
| Platform commission | ✓ | `order_commissions.commission_amount` (snapshot) | Tracked |
| Refunds | — | — | **Not applicable** (COD, no refunds in v1) |
| Adjustments, penalties, credits | — | — | **Gap G3** |
| Subscription fee | — | — | **Gap G1** (monthly, not per order) |
| Taxes (GST, TCS) | — | — | **Gap G5** (unresolved CA question) |

Period earnings = Σ `earnings(o)` over delivered orders placed in the period. Per-order values are already rounded to the paisa (commission is stored rounded), so the sum of rows equals the total exactly.

### 4.2 Commission with restaurant-funded discounts (RD22, RD23)

Feature 5 introduces a discount the restaurant pays. Two choices change the earnings formula; both are Ankit's (14):

- **RD22 — who funds what when a restaurant offer replaces the festival discount.** (A) The restaurant pays the whole offer. (B, recommended) The restaurant pays only the part above the festival discount the order would otherwise have had (`auto_discount_forgone`); RedLotus keeps paying the festival part.
- **RD23 — commission base.** (A) Commission on the pre-discount subtotal, as today. (B, recommended) Commission on `subtotal − restaurant_funded_discount`: the restaurant is not charged commission on money it gave away itself.

With RD23-B the commission row stores the base it used (`order_commissions.commission_base`, new), so every rupee can be traced.

### 4.3 Worked examples (commission 12 %)

| Order | Items | Discount on the order | Funded by | Commission | Restaurant-funded | **Earnings** |
|---|---|---|---|---|---|---|
| P: no coupon, festival on | ₹300 | ₹33 festival | RedLotus | 12 % × 300 = ₹36.00 | ₹0 | **₹264.00** |
| Q: RedLotus coupon WELCOME50 | ₹250 | ₹50 coupon | RedLotus | 12 % × 250 = ₹30.00 | ₹0 | **₹220.00** |
| R: restaurant's ₹50-off offer, festival off | ₹400 | ₹50 offer | Restaurant | RD23-B: 12 % × 350 = ₹42.00 | ₹50 | **₹308.00** |
| S: restaurant's ₹50-off offer, festival on (would have been ₹44) | ₹400 | ₹50 offer | RD22-B: RedLotus ₹44, restaurant ₹6 | RD23-B: 12 % × 394 = ₹47.28 | ₹6 | **₹346.72** |

Order S under the other options: RD22-A + RD23-A → 400 − 48.00 − 50 = ₹302.00; RD22-A + RD23-B → ₹308.00; RD22-B + RD23-A → 400 − 48.00 − 6 = ₹346.00.

The customer pays the same in every option (₹400 − ₹50 + fees). Only the split between RedLotus and the restaurant changes.

Settlement identity after Feature 5 (still exact):

```
restaurant_payout = items_subtotal − commission − restaurant_funded_discount
redlotus_gross    = total_amount − restaurant_payout
                  = commission + delivery + surge + platform − (discount_amount − restaurant_funded_discount)
```

RedLotus bears only its share of the discount; no other column changes meaning.

## 5. What "earnings" is not

- **Not the bank transfer.** The statement nets the subscription (G1) and may include adjustments (G3); payout timing is not tracked (G2).
- **Not after tax.** GST / TCS treatment is unresolved (`v2_deferred_issues.md` §7.9) (G5).
- The page says: *"Earnings before your monthly subscription and any adjustments. Your monthly statement from RedLotus shows the final payout."*

## 6. Historical data

| Period | What is stored | Treatment |
|---|---|---|
| Before 16 Sep 2026, 22:09 IST (022 cutover) | No `order_commissions` row; the restaurant collected cash itself under the old model | **Excluded from earnings** (RD18). Total order value still includes them. A note: "142 orders before 16 Sep 2026 used the old payment model and are not included in earnings." |
| 16 Sep 22:09 → 17 Sep (before rates were recorded) | `order_commissions` rows with 0 % | Included with ₹0 commission — exactly what the statement used |
| Before May 2026 (006) | `unit_price` held the post-discount price | Values are slightly low; footnote (04 §8) |

To tell "no snapshot" from "0 % snapshot", the view gains `has_commission_snapshot` (§8.2).

## 7. Data gaps

| # | Missing | Impact on this feature | Options (decision RD19) |
|---|---|---|---|
| G1 | Subscription fee per restaurant and month | Net payout cannot be shown | Keep offline (recommended for now) / add `restaurant_billing` table later |
| G2 | Payout records (date, amount, reference, period) | "Paid / pending" cannot be shown | Later: `restaurant_payouts` table written by Ankit |
| G3 | Adjustments, penalties, credits | Earnings would miss them | Later: `restaurant_adjustments` ledger with reasons |
| G4 | Refunds | — | Not applicable while COD-only |
| G5 | GST / TCS | Earnings shown pre-tax | CA answer first; then decide whether tax lines belong in the statement |
| G6 | Cash actually collected per order | A delivered order is assumed paid | Rider cash-up is a v2 item (`riders`, assignment, `cash_collected_at`) |
| G7 | Commission rate history (effective dates) | None for past orders (snapshotted) | `v2_deferred_issues.md` §7.5 |
| G8 | Restaurant-funded discounts | ₹0 until Feature 5 | Arrives with Phase 5 |

None of these gaps blocks the feature, provided the page labels the figure as "before subscription and adjustments".

## 8. Backend aggregation

### 8.1 Why a SECURITY DEFINER function

`order_commissions` and `order_settlement` are deliberately unreadable by every client role: grants are role-wide and owners share `authenticated` with customers, who must never recover a restaurant's negotiated rate (022 §3). A SECURITY DEFINER function that resolves the caller's own restaurant from `auth.uid()` returns only that restaurant's aggregates and rows, so the rule "no customer can read commission" still holds.

### 8.2 View changes (append-only, `CREATE OR REPLACE VIEW` adds columns at the end)

| Column | Phase | Definition |
|---|---|---|
| `has_commission_snapshot` | 4 | `oc.order_id IS NOT NULL` |
| `restaurant_funded_discount` | 5 | `o.restaurant_funded_discount` |
| `restaurant_payout` (redefined) | 5 | `items.subtotal − coalesce(oc.commission_amount, 0) − o.restaurant_funded_discount` |

Redefining an existing view column's expression is allowed by `CREATE OR REPLACE VIEW` as long as the name and type stay the same. Ankit's statement query keeps working and becomes correct for restaurant-funded offers automatically.

### 8.3 `owner_financial_summary(p_period, p_from, p_to)` — illustrative

```sql
-- illustrative, not a migration
WITH w AS (SELECT * FROM private.resolve_owner_period(p_period, p_from, p_to)),
s AS (
  SELECT s.*
  FROM public.order_settlement s, w
  WHERE s.restaurant_id = private.caller_restaurant_id()     -- the only scope
    AND s.created_at >= w.cur_from AND s.created_at < w.cur_to
)
SELECT jsonb_build_object(
  'total_order_value', coalesce(sum(items_subtotal), 0),
  'delivered_value',   coalesce(sum(items_subtotal) FILTER (WHERE status = 'completed'), 0),
  'in_progress_value', coalesce(sum(items_subtotal) FILTER (WHERE status IN ('pending','accepted','preparing','out_for_delivery')), 0),
  'unfulfilled_value', coalesce(sum(items_subtotal) FILTER (WHERE status IN ('declined','expired','cancelled')), 0),
  'orders', jsonb_build_object(
      'received',    count(*),
      'delivered',   count(*) FILTER (WHERE status = 'completed'),
      'in_progress', count(*) FILTER (WHERE status IN ('pending','accepted','preparing','out_for_delivery')),
      'unfulfilled', count(*) FILTER (WHERE status IN ('declined','expired','cancelled'))),
  'earnings', jsonb_build_object(
      'eligible_orders',            count(*) FILTER (WHERE status = 'completed' AND has_commission_snapshot),
      'order_value',                coalesce(sum(items_subtotal)  FILTER (WHERE status = 'completed' AND has_commission_snapshot), 0),
      'commission',                 coalesce(sum(commission)      FILTER (WHERE status = 'completed' AND has_commission_snapshot), 0),
      'restaurant_funded_discount', coalesce(sum(restaurant_funded_discount) FILTER (WHERE status = 'completed' AND has_commission_snapshot), 0),
      'earnings',                   coalesce(sum(restaurant_payout) FILTER (WHERE status = 'completed' AND has_commission_snapshot), 0)),
  'excluded_before_cutover', jsonb_build_object(
      'orders', count(*) FILTER (WHERE status = 'completed' AND NOT has_commission_snapshot),
      'value',  coalesce(sum(items_subtotal) FILTER (WHERE status = 'completed' AND NOT has_commission_snapshot), 0))
) FROM s;
```

Plus the `period` block (as in 04) and `current_commission_percent` from `restaurant_commissions` for this restaurant (shown as "Your current rate: 12 %", with "Each order uses the rate on the day it was placed").

### 8.4 `owner_earnings_orders(…)` — the traceable list

Returns delivered orders (or all orders, `p_scope = 'all'`) in the period, newest first, keyset-paginated on `(created_at, id)`, at most 100 per page:

| Field | Source |
|---|---|
| `id`, `short_id`, `created_at`, `status` | `order_settlement` |
| `order_value` | `items_subtotal` |
| `commission_percent`, `commission` | snapshot |
| `restaurant_funded_discount`, `offer_code` (only for the restaurant's own offers) | `orders` |
| `earnings` | `restaurant_payout` for delivered orders with a snapshot, else `null` with a reason (`before_cutover`, `not_delivered`) |

`p_as_of` (returned by the first page) freezes the list to orders placed before that instant so pages never shift.

### 8.5 Indexes

The functions read `order_settlement` filtered by `restaurant_id` and `created_at`, which uses `orders (restaurant_id, created_at DESC, id DESC)` (03 §6.7); the view's per-order item sums use `order_items (order_id)`; `order_commissions` is joined on its primary key.

## 9. Transaction consistency

- Each RPC is one statement, so all totals in one response come from one snapshot.
- The summary and the list are two calls; an order can be delivered between them. Both return `as_of`, and a period that includes "now" is labelled **Live — figures change until the period ends**. For a closed period (yesterday, last month) the figures are stable once its orders have closed.
- Nothing on this page writes anything.

## 10. Reconciliation

Each must hold for every restaurant and period; each is a test in [12](12-testing-strategy.md):

1. `delivered_value + in_progress_value + unfulfilled_value = total_order_value`.
2. Σ of `owner_earnings_orders` rows (all pages) = the summary's `earnings.*` figures.
3. The summary for a month = Ankit's statement query on `order_settlement` (`status = 'completed'`, same restaurant, same IST month).
4. `delivered_value` = Sales from `owner_sales_overview` for the same period (Feature 2).
5. Per order: `restaurant_payout + redlotus_gross = total_amount` (existing identity), and `commission = round(base × percent / 100, 2)`.
6. Per order: `order_value = total_amount + discount_amount − delivery_fee − platform_fee − surge_fee` (the identity `menuValue()` relies on).

## 11. Frontend

### 11.1 Page `/dashboard/earnings` (lazy owner chunk)

```
FinancialOverviewPage
├── PeriodPicker                    shared with Sales (04 §9)
├── LiveBadge                       when the period includes now
├── OrdersReceivedCard              total order value + 3-part breakdown bar + counts
├── EarningsCard                    order value (delivered) − commission − your offers = earnings
│   └── HowCalculated (disclosure)  formula in words, current rate, cutover note
├── NotIncludedNotice               subscription, adjustments, taxes → monthly statement
└── EarningsOrdersTable             per-order rows, keyset "Load more", links to order details
```

- Amounts use `formatRupees`; the deduction lines are visually subordinate and labelled with a minus sign and words ("Commission −₹1,234.56"), never colour alone.
- Empty: "No delivered orders in this period." Error: `InlineNotice` with Try again. Loading: skeleton cards.
- CSV export is **deferred** (it would page through up to a year of orders on a phone); the monthly statement remains the official document.

### 11.2 Privacy on shared phones

Owners often share the login with kitchen staff. Earnings are more sensitive than orders. Without staff accounts (out of scope) the database cannot tell them apart. Recommended: never cache financial responses in `localStorage`; show earnings only on this page (not on the live board). Whether to add a PIN or a "hide amounts" toggle is an open question (14, missing information).

## 12. Security summary

- Owner sees only their restaurant (`private.caller_restaurant_id()`), only through the two functions; no table or view grant changes.
- Customers still cannot read commission: the functions refuse non-owners with `NOT_RESTAURANT_OWNER:`.
- Functions are `STABLE`, `search_path = ''`, `REVOKE … FROM PUBLIC, anon`, `GRANT EXECUTE … TO authenticated`.
- The figures are computed only from stored snapshots, never from live rates or config.

## 13. Testing scenarios (summary)

- The four §4.3 orders as fixtures under each RD22 / RD23 combination.
- An order with no `order_commissions` row is excluded from earnings and counted in the note; a 0 % snapshot is included.
- Declined / expired / cancelled orders appear in total order value, never in earnings.
- Reconciliation checks 1–6 on a seeded preview branch.
- Owner A calling with owner B's session sees only B's numbers; a customer and `anon` are refused.
