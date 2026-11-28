# 04 — Sales and Revenue Analytics: Technical Design (Feature 2)

> Documentation only. SQL is illustrative, not a migration. Function contracts are in [09 §8–§9](09-api-and-service-specification.md); schema in [08](08-database-schema-design.md).

## 1. Summary

| Piece | Decision |
|---|---|
| Where the numbers are computed | In Postgres, by two read-only RPCs scoped to the caller's restaurant: `owner_sales_overview()` and `owner_top_items()` |
| What "sales" means | Order value (pre-discount menu value) of **completed** orders (RD10) |
| Which date an order belongs to | The IST day it was **placed** (`created_at`) (RD11, RD12) |
| Periods | Resolved on the server from `now()` in `Asia/Kolkata`; weeks run Monday–Sunday (RD13) |
| Comparisons | Like-for-like elapsed time for periods still running (RD14) |
| Renamed dishes | `order_items.item_name` snapshot (RD16) |
| New infrastructure | None. No analytics store, no materialized views, no cache server. Indexes only: `order_items (menu_item_id)` in this phase, plus the two Phase 1 indexes it shares (§7.1). |
| Charts | Hand-drawn SVG with a data-table alternative. No chart library. |

## 2. What the data supports today

| Need | Column(s) | Available since | Caveat |
|---|---|---|---|
| When an order was placed | `orders.created_at` | always | — |
| Outcome | `orders.status` | always | — |
| Order value | `total_amount + discount_amount − delivery_fee − platform_fee − surge_fee` (= Σ `unit_price × quantity`) | always | Before migration 006 (May 2026) `unit_price` held the post-discount price, so old orders show a slightly lower value (the discount was then the restaurant's) |
| Items, quantities, prices | `order_items.menu_item_id`, `quantity`, `unit_price` | always | No name snapshot (§5) |
| Step times | `accepted_at` (014), `preparing_at`, `out_for_delivery_at`, `completed_at` (030) | 2 Nov 2026 for progress stamps | Not used for attribution (old orders lack them) |
| Who / why closed | `closed_by`, `close_reason_code` | Feature 1 release | Older orders fall back to the status (03 §7.3) |

Everything needed is already in tables the owner may read. The only reason to add server functions is to aggregate efficiently and consistently (§6.1).

## 3. Metric definitions

All money is in rupees, computed in `numeric` on the server, rounded to 2 decimals only at the end.

### 3.1 Order value of one order

```
order_value(o) = o.total_amount + o.discount_amount − o.delivery_fee − o.platform_fee − o.surge_fee
               = Σ over its items (unit_price × quantity)              -- identity kept by place_order and 027
```

The same formula as `menuValue()` (dashboard) and `orderValueLabel()` (push), so every owner surface shows the same number. It is **not** reduced by the festival discount or by RedLotus-funded coupons, because the restaurant is paid on full menu value. Restaurant-funded discounts (Feature 5) are a deduction from earnings (06), not from sales.

### 3.2 Status groups

| Group | Statuses |
|---|---|
| Completed | `completed` |
| In progress | `pending`, `accepted`, `preparing`, `out_for_delivery` |
| Unfulfilled | `declined`, `expired`, `cancelled` |
| Closed | Completed + Unfulfilled |

### 3.3 The metrics

| Metric | Formula | Included | Excluded |
|---|---|---|---|
| **Sales** | Σ `order_value` over Completed orders placed in the period | Completed only | Everything else; delivery / platform / surge fees; RedLotus discounts are not subtracted |
| **Orders received** | count of orders placed in the period | every status | — |
| **Completed orders** | count of Completed | | |
| **In progress** | count of In progress | | |
| **Unfulfilled** | count of Unfulfilled, split: declined (restaurant), declined (admin), no response, cancelled by customer, cancelled by RedLotus | | |
| **AOV** | Sales ÷ Completed orders, rounded to 2 dp; `NULL` when Completed = 0 | Completed only | Unfulfilled and in-progress orders (they would drag the average with money never earned) |
| **Completion rate** | Completed ÷ Closed × 100; `NULL` when Closed = 0 | Closed orders | In-progress orders (RD15: otherwise every busy evening would look like failure) |
| **Cancellation rate** | Unfulfilled ÷ Closed × 100; `NULL` when Closed = 0 | | Completion + cancellation = 100 % |
| **Sales per bucket** | Sales restricted to orders placed in the bucket | | |
| **Item quantity** | Σ `quantity` of the dish over Completed orders | Free BOGO units are counted (Phase 5b) | Unfulfilled orders |
| **Item sales** | Σ `unit_price × quantity` over Completed orders | | Order-level discounts (not allocated to dishes) |
| **Item share** | Item sales ÷ Sales × 100 | | |

### 3.4 Worked example

One restaurant, Friday 27 Nov 2026 (IST):

| Order | Placed | Status | Items (list price) | Order value | Customer total |
|---|---|---|---|---|---|
| A | 12:10 | completed | 2 × Paneer Tikka ₹150 | ₹300 | ₹302 (₹33 festival discount, ₹30 delivery, ₹5 platform) |
| B | 13:05 | completed | 1 × Thali ₹180, 2 × Lassi ₹40 | ₹260 | ₹290 |
| C | 19:40 | declined (item_unavailable) | 1 × Biryani ₹220 | ₹220 | — |
| D | 20:15 | expired | 1 × Thali ₹180 | ₹180 | — |
| E | 21:30 | cancelled by customer | 2 × Lassi ₹40 | ₹80 | — |
| F | 23:50 | completed at 00:25 Saturday | 1 × Paneer Tikka ₹150 | ₹150 | ₹185 |

Friday's figures: Sales = 300 + 260 + 150 = **₹710** (F counts for Friday, the day it was placed). Orders received = **6**. Completed = 3, Unfulfilled = 3 (1 declined, 1 no response, 1 cancelled). AOV = 710 ÷ 3 = **₹236.67** (shown ₹237). Completion = 3 ÷ 6 = **50 %**, cancellation = **50 %**. Best sellers by quantity: Paneer Tikka 3 (₹450), Lassi 2 (₹80, E excluded), Thali 1 (₹180).

Not used anywhere in sales: the customer totals (₹302, ₹290, ₹185), the festival discount, the fees.

### 3.5 Comparison

```
abs_change = current − previous
pct_change = (current − previous) ÷ previous × 100     -- only when previous ≠ 0
```

| previous | current | Shown |
|---|---|---|
| 0 | 0 | "No change" (or "—") |
| 0 | > 0 | "+₹710 · New" (no percentage) |
| > 0 | 0 | "−₹500 · −100 %" |
| > 0 | > 0 | "+₹210 · +42 %" (one decimal below 10 %) |
| AOV or a rate `NULL` on either side | | "—" for the change |

Rates (completion, cancellation) compare in **percentage points** ("+5 pts"), not percent of percent. Each metric declares its good direction (`up` for sales, AOV, completion; `down` for cancellation) so arrows and colours are right; the arrow and the sign are always shown in text too.

## 4. Business timezone and date boundaries

### 4.1 Rules

- Business time zone: `Asia/Kolkata` (UTC+05:30, no daylight saving, so conversions are exact).
- Business day: 00:00 to 24:00 IST (RD12). A configurable cut-off (for example 04:00 for late kitchens) is not needed for village restaurants that close by 23:00 and is not proposed.
- Attribution: by `created_at` (RD11). Reasons: every order has it (completion stamps exist only since 2 Nov 2026); it matches the monthly statement query in `distance_based_delivery_plan.md` §7; an order cannot move between days after it is placed.
- Consequence: a period's sales can still rise after the period ends (order F above is completed after midnight). Periods that include the current moment are labelled **Live**; a closed period is final once its last order closes (usually within about 2 hours; an order left in progress keeps it open, which is one more reason for the admin cancellation path in 03 §3.4).
- Periods are resolved **on the server** from `now()`, never from the device clock. Owner phones with a wrong clock or time zone get correct figures.

### 4.2 Period presets

| `p_period` | Current window `[from, to)` | Comparison window |
|---|---|---|
| `today` | today 00:00 → now | yesterday 00:00 → yesterday at the same clock time |
| `yesterday` | yesterday 00:00 → today 00:00 | the day before, full |
| `this_week` | this Monday 00:00 → now | last Monday 00:00 → last week at the same elapsed time |
| `last_week` | last Monday → this Monday | the week before, full |
| `this_month` | 1st of this month 00:00 → now | 1st of last month 00:00 → same elapsed time, clamped to the end of last month |
| `last_month` | 1st of last month → 1st of this month | the month before, full |
| `last_7_days` | 6 days ago 00:00 → now | the 7 days before, same elapsed time |
| `last_30_days` | 29 days ago 00:00 → now | the 30 days before, same elapsed time |
| `custom` (`p_from`, `p_to` dates, inclusive) | `p_from` 00:00 → min(`p_to` + 1 day 00:00, now) | the same number of days immediately before, same elapsed time |

Validation: `custom` needs both dates, `p_from ≤ p_to`, `p_to ≤ today`, at most 366 days; anything else raises `INVALID_RANGE:`.

Month clamp example: on 31 March at 10:00, "this month" is 1–31 March 10:00; "same elapsed time" from 1 February would run into March, so the comparison is clamped to all of February. On 28 November 14:05 the comparison is 1 October 00:00 → 28 October 14:05.

### 4.3 Buckets for the trend chart

| Range length | Bucket | Labels |
|---|---|---|
| ≤ 31 days | day | "Mon 23" |
| 32–182 days | ISO week (Monday start) | "23–29 Nov" |
| > 182 days | calendar month | "Nov 2026" |

Buckets are computed on IST local time (`date_trunc(bucket, created_at AT TIME ZONE 'Asia/Kolkata')`) and zero-filled with `generate_series`, so a day with no sales is a 0 bar, not a gap. A partial first or last bucket is labelled with its real dates ("from Wed 25").

## 5. Best sellers and renamed dishes (RD16)

**Problem.** `order_items` stores `menu_item_id` but no name. If an owner renames "Veg Burger" to "Aloo Tikki Burger", every past sale shows the new name; if they reuse a dish row for a different dish, history merges two dishes. Deleting is impossible (`ON DELETE RESTRICT`), so dishes never disappear.

**Proposed.** `order_items.item_name text`, set by a BEFORE INSERT trigger from `menu_items.name` at the moment the order is placed. Only `place_order` inserts `order_items` (025), so no client can set or change it, and `place_order` itself needs no change. Existing rows are backfilled from current names (the best available; renames that happened before the snapshot existed cannot be recovered), then the column becomes `NOT NULL`. Optional in the same change: `item_is_veg boolean`, for the same reason. Side benefit: customer order pages can show the real dish name even when RLS hides a closed restaurant's menu (today they fall back to "Item").

**Grouping rule.** Group by `menu_item_id` (stable identity), label with the most recent snapshot name, and list other names the dish was sold under: "Aloo Tikki Burger (sold earlier as Veg Burger)". Sorting is by the chosen measure, then sales, then name, so ties are deterministic.

## 6. Query strategy

### 6.1 Why aggregate in a scoped SECURITY DEFINER function

| Option | Problem |
|---|---|
| Fetch orders and sum in the browser | Downloads every order in the range; money added up in floating point on the client; a different answer on every device; violates NFR-7 |
| SECURITY INVOKER function relying on RLS | The `orders` policies call `get_user_role()` per row and `order_items` runs an `EXISTS` join per row (01 §13). Fine for 25 rows, wasteful for 10,000 |
| **SECURITY DEFINER function with explicit scoping** (chosen) | One round trip, exact `numeric` sums, uses the indexes directly. Isolation is enforced by resolving the restaurant from `auth.uid()` once and filtering every query on it. This is the shape `v2_deferred_issues.md` §7 prescribes for owner money screens. |

Shared private helpers (callable by the DEFINER functions, not by clients):

```sql
-- illustrative
CREATE FUNCTION private.caller_restaurant_id()
RETURNS uuid
LANGUAGE plpgsql STABLE SECURITY DEFINER SET search_path = ''
AS $$
DECLARE v_rid uuid;
BEGIN
  SELECT r.id INTO v_rid
  FROM public.restaurants r
  JOIN public.users u ON u.id = r.owner_id AND u.role = 'owner'
  WHERE r.owner_id = auth.uid();
  IF v_rid IS NULL THEN
    RAISE EXCEPTION 'NOT_RESTAURANT_OWNER: no restaurant for this account';
  END IF;
  RETURN v_rid;
END;
$$;

-- private.resolve_owner_period(p_period, p_from, p_to)
--   OUT cur_from, cur_to, cmp_from, cmp_to timestamptz, OUT days int, OUT is_live boolean
--   implements the table in §4.2; raises INVALID_RANGE: on bad input
```

### 6.2 `owner_sales_overview(p_period, p_from, p_to)` — illustrative body

```sql
-- illustrative, not a migration
WITH w AS (SELECT * FROM private.resolve_owner_period(p_period, p_from, p_to)),
o AS (
  SELECT o.status, o.created_at, o.closed_by,
         o.total_amount + o.discount_amount - o.delivery_fee
           - o.platform_fee - o.surge_fee                              AS order_value,
         (o.created_at >= w.cur_from AND o.created_at < w.cur_to)      AS in_cur
  FROM public.orders o, w
  WHERE o.restaurant_id = v_rid                                         -- the only scope
    AND (   (o.created_at >= w.cur_from AND o.created_at < w.cur_to)
         OR (o.created_at >= w.cmp_from AND o.created_at < w.cmp_to))
),
totals AS (
  SELECT in_cur,
    count(*)                                                            AS orders_received,
    count(*) FILTER (WHERE status = 'completed')                        AS completed,
    count(*) FILTER (WHERE status IN ('pending','accepted','preparing','out_for_delivery')) AS in_progress,
    count(*) FILTER (WHERE status = 'declined')                         AS declined,
    count(*) FILTER (WHERE status = 'expired')                          AS no_response,
    count(*) FILTER (WHERE status = 'cancelled' AND coalesce(closed_by, 'customer') = 'customer') AS cancelled_customer,
    count(*) FILTER (WHERE status = 'cancelled' AND closed_by = 'admin') AS cancelled_admin,
    coalesce(sum(order_value) FILTER (WHERE status = 'completed'), 0)   AS sales
  FROM o GROUP BY in_cur
)
SELECT … -- per window: the counts, sales, round(sales / nullif(completed, 0), 2) AS aov,
         -- rates over closed = completed + declined + no_response + cancelled_*
```

Series (current window only):

```sql
SELECT b.bucket_start,
       coalesce(sum(o.order_value) FILTER (WHERE o.status = 'completed'), 0) AS sales,
       count(o.status)             FILTER (WHERE o.status = 'completed')     AS completed
FROM generate_series(
       date_trunc(v_bucket, w.cur_from AT TIME ZONE 'Asia/Kolkata'),
       (w.cur_to AT TIME ZONE 'Asia/Kolkata') - interval '1 microsecond',
       ('1 ' || v_bucket)::interval) AS b(bucket_start)
LEFT JOIN o ON o.in_cur
           AND date_trunc(v_bucket, o.created_at AT TIME ZONE 'Asia/Kolkata') = b.bucket_start
GROUP BY b.bucket_start
ORDER BY b.bucket_start;
```

Response shape (full contract in 09 §8):

```json
{
  "period":  { "key": "this_week", "from": "2026-11-23T00:00:00+05:30", "to": "2026-11-28T14:05:12+05:30", "is_live": true, "bucket": "day" },
  "compare": { "from": "2026-11-16T00:00:00+05:30", "to": "2026-11-21T14:05:12+05:30" },
  "current":  { "sales": 18240.00, "orders_received": 71, "completed": 64, "in_progress": 2,
                "unfulfilled": { "declined": 3, "no_response": 1, "cancelled_customer": 1, "cancelled_admin": 0 },
                "aov": 285.00, "completion_rate": 92.75, "cancellation_rate": 7.25 },
  "previous": { "sales": 15110.00, "orders_received": 60, "completed": 55, "in_progress": 0,
                "unfulfilled": { "declined": 4, "no_response": 1, "cancelled_customer": 0, "cancelled_admin": 0 },
                "aov": 274.73, "completion_rate": 91.67, "cancellation_rate": 8.33 },
  "series": [ { "start": "2026-11-23", "sales": 2650.00, "completed": 9 }, "…" ],
  "as_of": "2026-11-28T14:05:12+05:30"
}
```

The client formats; it computes only the display deltas (§3.5) from `current` and `previous`.

### 6.3 `owner_top_items(p_period, p_from, p_to, p_sort, p_limit)` — illustrative body

```sql
SELECT oi.menu_item_id,
       (array_agg(coalesce(oi.item_name, mi.name) ORDER BY o.created_at DESC))[1] AS name,
       array_agg(DISTINCT coalesce(oi.item_name, mi.name))                       AS sold_as,
       bool_or(mi.is_veg)                                                         AS is_veg,
       sum(oi.quantity)                                                           AS quantity,
       sum(oi.unit_price * oi.quantity)                                           AS sales,
       count(DISTINCT o.id)                                                       AS orders
FROM public.orders o
JOIN public.order_items oi ON oi.order_id = o.id
JOIN public.menu_items  mi ON mi.id = oi.menu_item_id
WHERE o.restaurant_id = v_rid
  AND o.status = 'completed'
  AND o.created_at >= w.cur_from AND o.created_at < w.cur_to
GROUP BY oi.menu_item_id
ORDER BY CASE WHEN p_sort = 'sales' THEN sum(oi.unit_price * oi.quantity)
              ELSE sum(oi.quantity) END DESC,
         sales DESC, name
LIMIT least(coalesce(p_limit, 10), 100);
```

The response adds `rank`, `share_of_sales` (against the period's total sales) and the period block.

## 7. Aggregation strategy and performance

### 7.1 Indexes

| Index | Why |
|---|---|
| `orders (restaurant_id, created_at DESC, id DESC)` | Every query is "this restaurant, this time range" (shared with history, 03 §6.7) |
| `order_items (order_id)` | Join orders → items |
| `order_items (menu_item_id)` | Best sellers grouping; also speeds the FK check when a dish row is touched |

### 7.2 Expected cost

| Orders per restaurant (all time) | One month | One year |
|---|---|---|
| 10,000 | ~1,000 rows from the index; a few ms | ~10,000 rows + ~25,000 items; ~20–50 ms |
| 100,000 | ~5 ms | ~200–400 ms |

Today the largest restaurants have hundreds to low thousands of orders, so the functions answer in single-digit milliseconds.

### 7.3 When to add rollups (not now)

Add a `restaurant_daily_sales (restaurant_id, ist_day, sales, completed, declined, …)` table, refreshed nightly by the existing pg_cron pattern (like `private.refresh_browse_stats()`), with "today" computed live, **only if** p95 of either RPC exceeds 300 ms or a restaurant passes 100,000 orders. The RPC contracts stay the same, so the frontend would not change.

### 7.4 Caching

- No server cache. Each call is a fresh, consistent read.
- Client: results kept in memory per `(period, from, to)` for 60 s; re-fetched on app resume; the Today strip on `/dashboard` re-fetches 3 s after an order is marked Delivered (debounced, so a burst causes one call).
- Never cached in `localStorage` (financial data on a shared kitchen phone).

### 7.5 Avoiding N+1 and re-renders

- One call returns summary, comparison and series; best sellers is a second call made in parallel. No per-day or per-dish requests.
- Chart and table are pure renderers of the response; KPI tiles memoise on the response object; period changes cancel stale requests (ignore responses whose request key no longer matches).

## 8. Data consistency and financial accuracy

- One SQL statement per RPC reads one snapshot (READ COMMITTED gives statement-level consistency), so totals, breakdowns and series always agree with each other.
- Sums use `numeric`; `AOV` and rates are rounded once, at the end. The client never adds money for display.
- Sales for a period equals the "Delivered" part of Total order value in the Financial overview (06) for the same period, to the paisa. A test asserts it (12).
- Owners see only their own restaurant; no figure about another restaurant is computed (the FS10 rule about public raw counts is not affected: nothing is written anywhere).
- Historical caveat shown in the UI footnote when the range starts before 19 May 2026: "Orders before May 2026 were recorded after discount."

## 9. Frontend

### 9.1 Components (`src/pages/dashboard/sales/`)

| Component | Responsibility |
|---|---|
| `SalesAnalyticsPage` | Route `/dashboard/sales`; reads `?period=&from=&to=`; loads both RPCs in parallel |
| `PeriodPicker` | `SegmentedControl` (Today, This week, This month) + a "More" sheet (Yesterday, Last week, Last month, Last 7 / 30 days, Custom with two date inputs) |
| `KpiTile` | Label, value, comparison delta (arrow + sign + text), optional sparkline; `Card` + `Skeleton` |
| `ComparisonDelta` | Pure formatting from §3.5; `goodDirection` prop |
| `RevenueChart` | SVG bars, gridlines, thinned labels, tap/focus to read a bar; "View as table" toggle |
| `RevenueTable` | Accessible table of the same series |
| `OutcomeBreakdown` | Completed / in progress / unfulfilled with the reasons split; links to filtered history (`/dashboard/orders?status=declined&from=…`) |
| `TopItemsTable` | Rank, dish (with "sold earlier as"), quantity, sales, share; sort toggle (Quantity / Sales); "Show all" |
| `analyticsApi.ts` | `fetchSalesOverview()`, `fetchTopItems()`, error mapping |
| `analyticsFormat.ts` | Pure, tested: delta text, percentage formatting, bucket labels, nice axis ticks |

### 9.2 Chart and filter requirements

- **Forms.** Sales per bucket: vertical bars. KPI sparklines: a 7- or 30-point line, decorative (`aria-hidden`), the KPI text carries the meaning.
- **Axes.** Y axis in rupees with 3–5 "nice" ticks (₹0, ₹2k, ₹4k); X labels thinned to fit (at most 7 on a 360 px screen).
- **Colour.** Bars use a chart token added to `tokens.css` (proposed `--rl-color-chart-primary`, AA contrast against `--rl-color-bg-surface`), not brand red (red reads as "bad" on money). Deltas use the status tokens **and** an arrow and sign. Applied filters use green chips (`Chip tone="success"`, Ankit's rule).
- **Interaction.** Tap or focus a bar to show "Mon 23 Nov · ₹2,650 · 9 orders". Keyboard users get the same data in the table.
- **Accessibility.** The chart SVG has `role="img"` and an `aria-label` summary ("Sales by day, 23–28 Nov; highest Friday ₹4,320"); reduced motion turns off bar growth animation.
- **Responsive.** Tiles: 2 columns below 768 px, 4 columns from 1024 px; chart full width; best-seller table becomes a list below 480 px.
- **States.** Loading: tile and chart skeletons. Empty (no orders): `EmptyState` "No orders in this period" with "Try last 30 days". Error: `InlineNotice tone="danger"` with Try again; `NOT_RESTAURANT_OWNER:` shows `OnboardingIncomplete`.

### 9.3 Today strip on `/dashboard` (Dashboard Overview)

Four compact tiles above the live sections: Sales today, Orders today, AOV today, Completion today, each with "vs yesterday (same time)". Tapping opens `/dashboard/sales?period=today`. Uses `owner_sales_overview('today')`; refreshed on mount, on resume and after a delivery (debounced).

## 10. Testing scenarios (summary)

Full list in [12](12-testing-strategy.md).

- The §3.4 worked example as a fixture: every figure matches.
- Midnight: an order at 23:59:59 IST counts for that day; at 00:00:00 for the next; the device set to UTC changes nothing.
- Week starts Monday; month clamp on 29–31 of a month; a leap-year February.
- Zero cases: no orders; previous zero; no completed orders (AOV "—"); no closed orders (rates "—").
- Only completed orders in sales; declined / expired / cancelled never added.
- Renamed dish keeps its sales under one row with "sold earlier as".
- Another owner calling the RPC gets only their own numbers; a customer gets `NOT_RESTAURANT_OWNER:`.
- Sales for a period equals Financial overview's Delivered value for the same period.
