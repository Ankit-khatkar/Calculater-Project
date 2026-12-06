# Restaurant payouts: what RedLotus holds and what it has paid

> **Status:** Draft for Ankit's review (2026-12-06). Documentation only.
> No application code, migration, policy or Edge Function was changed to produce it.
> Every SQL, TypeScript and JSON snippet here is **illustrative**. None of it is a migration, and none of it should be run.
> Implementation starts only after Ankit approves this document and the open decisions in §15.

Related: [06 Financial overview](restaurant-dashboard-enhancements/06-financial-overview-technical-design.md) (Earnings, migration 037; gap **G2 "payout records"** is what this plan fills), [07 Offers](restaurant-dashboard-enhancements/07-offers-promotions-technical-design.md) (restaurant-funded discounts, 038/039), [distance_based_delivery_plan.md](distance_based_delivery_plan.md) (022: commission, `order_settlement`), [v2_deferred_issues.md](v2_deferred_issues.md) §7.2 ("owner-facing settlement screen").

---

## 1. Summary

Every restaurant partner should be able to answer two questions from the dashboard, the way Zomato and Swiggy partners can:

1. **How much of my money is still with RedLotus?** Earnings from delivered orders that RedLotus has collected in cash but not yet paid out.
2. **How much has RedLotus paid me, when, and for which orders?** Each transfer, the window of orders it covers, the reference number, and the order-by-order breakdown.

RedLotus records each transfer once, from the Supabase SQL Editor, for a restaurant and a **time window** (normally one Monday–Sunday week). Recording it marks every delivered order of that window as paid, so the restaurant's screen moves those earnings from **With RedLotus** to **Paid to you**.

| Item | Decision |
|---|---|
| What a restaurant is owed per order | `order_settlement.restaurant_payout` (order value − commission − the restaurant's own offer share). Already computed and already shown on Earnings. **No new money formula.** |
| When an order becomes payable | When it is **delivered** (`status = 'completed'`) and has a commission snapshot (placed after the 16 Sep 2026 cutover) |
| Payout cycle | **Weekly, Monday–Sunday IST**, by the day the order was **placed**; paid by the following **Wednesday** (PD1, Ankit 2026-12-06) |
| Subscription fee | **Collected separately**, never deducted from a payout (PD2, Ankit 2026-12-06) |
| Payments made before this feature | **One opening entry per restaurant**: "Settled before payout tracking", up to a date Ankit gives (PD3, Ankit 2026-12-06) |
| Who records payouts, and where | **Ankit, in the SQL Editor**, through `private.*` functions (PD4, Ankit 2026-12-06). No admin screen in v1. |
| What the owner sees | A new **Payouts** tab: With RedLotus (ready for payout + this week so far), Paid to you, the payout history and each payout's orders. The Earnings page shows which orders are paid. |
| New data | Three ledger tables: `restaurant_payouts`, `restaurant_payout_orders`, `restaurant_payout_adjustments` (migration **041**) |
| Access | Owners read only through SECURITY DEFINER RPCs scoped to their own restaurant. No client role can read or write the tables. |

---

## 2. Background

### 2.1 How the money moves today (COD, RedLotus riders)

```
Customer ──pays total_amount in cash──► RedLotus rider ──deposits──► RedLotus
RedLotus ──pays the restaurant its earnings (offline, no record in the app)──► Restaurant
Restaurant ──pays its monthly subscription separately (UPI / cash)──► RedLotus
```

The second arrow is the gap. Since the 16 Sep 2026 cutover RedLotus collects the cash for every order and pays restaurants by hand. The app knows what each restaurant has **earned** (Earnings, 037), but not what has been **paid**. So it can't tell an owner what RedLotus still holds.

> **Correction to 06 §2.1.** 06 said the subscription is "netted on the statement, offline". Ankit confirmed on 2026-12-06 that it is **collected separately**. Payouts therefore never carry a subscription line, and the Earnings copy that points to "your monthly statement" changes (§9.6).

### 2.2 What already exists and is reused

| Piece | Where | Used for |
|---|---|---|
| `order_settlement` view (038's version) | 022 → 027 → 037 → 038 | The per-order amount: `restaurant_payout = items_subtotal − commission − restaurant_funded_discount`, plus `has_commission_snapshot` |
| `order_commissions` snapshot | 022, 038 (`commission_base`) | Commission is fixed at placement, so a renegotiation never changes what an old order pays |
| `private.caller_restaurant_id()` | 035 | Owner scoping (`NOT_RESTAURANT_OWNER:` for anyone else) |
| `private.ist_iso()` | 036 | IST timestamps in RPC answers |
| `owner_financial_summary`, `owner_earnings_orders` | 037, replaced in 038 | Gain payout fields (§8.5) |
| `idx_orders_restaurant_created`, `idx_orders_restaurant_status` | 035, 003 | The unpaid-orders reads |
| `send-push` + Database Webhook pattern | 020 | The "payout sent" push (Phase D) |
| The SQL Editor helper pattern (`private.admin_cancel_order`) | 035 | How Ankit records payouts |

### 2.3 What partners expect (the Zomato / Swiggy pattern)

The pattern restaurant partners already know from the large platforms is a **weekly payout cycle** with:
- an **upcoming payout** figure for the week that has ended, with an expected date;
- a running figure for the **current week**;
- a list of **past payouts**, each with its date, amount, bank reference (UTR) and the cycle it covers;
- each payout's **breakdown** (order value, commission, discounts the restaurant funded, adjustments, net amount) and its **orders**.

This plan provides all of these. It leaves out the platforms' tax lines (TDS / TCS) until RedLotus's CA answers RD20 (§14), and leaves out automatic bank transfers (§14).

---

## 3. Decisions

Decided by Ankit on 2026-12-06: PD1–PD4. Recommended and waiting for approval: PD5–PD16 (§15 lists them as questions).

| # | Decision | Status |
|---|---|---|
| **PD1** | Weekly cycle, Monday 00:00 – Sunday 23:59 IST. Paid by the following Wednesday. | **Decided** |
| **PD2** | The subscription is collected separately and never appears in a payout. | **Decided** |
| **PD3** | Orders paid before this feature are settled with one **opening settlement** per restaurant, up to a date Ankit gives. There is no detail per transfer. | **Decided** (the dates are still needed, §15 Q1) |
| **PD4** | Payouts are recorded in the SQL Editor through `private` functions. No admin screen, no `/admin` route. | **Decided** |
| **PD5** | An order belongs to the week it was **placed** (`created_at`, IST), the same rule as Sales, Earnings and the old statement. It becomes payable only once delivered. | Recommended |
| **PD6** | An order delivered after its week was paid (for example, stuck in "Out for delivery") is **carried over** into the next payout automatically, labelled "from an earlier week". Nothing is ever stranded. | Recommended |
| **PD7** | The recorded amount must equal the computed amount **to the paisa**. Any difference must be a named adjustment line. Otherwise the record is refused. | Recommended |
| **PD8** | Adjustments exist in v1 as optional credit / deduction lines, each with a reason the restaurant can read. Usually there are none. | Recommended |
| **PD9** | Orders RedLotus cancels **after the kitchen accepted** are not payable automatically. Compensation, if any, is a credit adjustment. | Recommended; the policy itself is §15 Q2 |
| **PD10** | A payout is never edited or deleted. A mistake is **voided** (its orders become unpaid again) and recorded again. The owner sees a voided entry as "Cancelled entry" with the reason. | Recommended |
| **PD11** | A new **Payouts** tab next to Earnings. RD17 ("only Earnings shows commission") is extended to Payouts, also statement-style. The live board still never shows money owed. | Recommended |
| **PD12** | A push to the owner when a payout is recorded ("Payout sent: ₹4,620.00"). | Recommended (Phase D) |
| **PD13** | A payout window must have ended (last day ≤ yesterday, IST). Paid windows of one restaurant never overlap (an exclusion constraint). | Recommended |
| **PD14** | UPI and bank transfers need a reference (UTR). A reference can't be used by two live payouts. | Recommended |
| **PD15** | The opening settlement shows its period, order count and computed amount, labelled "Settled before payout tracking". | Recommended |
| **PD16** | The owner sees "Expected by Wed 9 Dec". After that date, "Taking longer than usual", with the partner WhatsApp. | Recommended |

---

## 4. Concepts and definitions

### 4.1 Per order

```
payable(o)       = o.status = 'completed' AND o.has_commission_snapshot
amount(o)        = order_settlement.restaurant_payout
                 = items_subtotal − commission − restaurant_funded_discount
paid(o)          = o has a link row in a non-voided payout
with_redlotus(o) = payable(o) AND NOT paid(o)
```

An order's life with respect to payouts:

```
placed ─► in progress ─► delivered ──────────► paid (in payout P)
  │            │          "With RedLotus"         │
  │            └► declined / expired / cancelled  └─ P voided ─► back to "With RedLotus"
  │               (never payable)
  └─ placed before 16 Sep 2026 22:09 IST (no commission snapshot): never payable;
     the restaurant collected that cash itself (RD18)
```

`amount(o)` cannot change once the order is delivered. Items, commission and the offer share are snapshots, and no status leaves `completed`. So a payout's order amounts stay true for ever.

Worked examples (12 % commission, the 06 §4.3 orders):

| Order | Order value | Discount, funded by | Commission | Your offer share | **Amount** |
|---|---|---|---|---|---|
| A1: no coupon | ₹300.00 | none | 12 % × 300 = ₹36.00 | ₹0 | **₹264.00** |
| A2: RedLotus coupon WELCOME50 | ₹250.00 | ₹50, RedLotus | 12 % × 250 = ₹30.00 | ₹0 | **₹220.00** |
| A3: the restaurant's ₹50-off offer | ₹400.00 | ₹50, restaurant | 12 % × 350 = ₹42.00 | ₹50.00 | **₹308.00** |

A payout covering only these three orders pays **₹792.00**.

### 4.2 Per restaurant (what the owner sees)

| Term on screen | Definition |
|---|---|
| **With RedLotus** | Σ `amount(o)` over `with_redlotus(o)`: everything delivered and not yet paid |
| **Ready for payout** | The part of With RedLotus placed **before this week's Monday** (weeks that have ended). Expected by the Wednesday after the latest such week. |
| **This week so far** | The part of With RedLotus placed **this week** (Monday to now). Paid after the week ends. |
| **In progress** | Orders not delivered yet. Not counted anywhere until delivered; shown as a small note. |
| **Paid to you** | Σ `amount_paid` of the restaurant's non-voided payouts, the opening settlement included |
| **Payout** | One transfer: a window, the orders it settled, optional adjustments, the amount paid, the date, the method and the reference |
| **Carried over** | An order in a payout that was placed before the payout's window (delivered late, or in a gap between windows) |

### 4.3 Identities (each one is a test, §12)

```
payout.amount_paid  = payout.earnings + payout.adjustments_total
payout.earnings     = Σ link.amount              (its orders)
link.amount         = order_settlement.restaurant_payout   (snapshot = live)

Σ amount(o) over all payable orders of a restaurant
                    = Σ link.amount over its non-voided payouts + With RedLotus
```

For any Earnings period, `earnings = paid + with_redlotus` over the delivered orders placed in that period.

### 4.4 The weekly cycle

```
cycle(d) = [Monday of d's ISO week, Sunday of that week]     (IST dates)
pay_by   = that Sunday + 3 days                              (Wednesday)
```

Example: an order placed Thu 3 Dec 2026 → cycle 30 Nov – 6 Dec → paid by Wed 9 Dec.

The cycle is computed in one place, `private.payout_cycle(date)` (§6.1). Changing the cadence is a migration, never a client constant. The client never works out a cycle; the server returns every date (the same rule as Sales periods, 036).

---

## 5. Data model (migration 041)

### 5.1 `public.restaurant_payouts`, one row per transfer

| Column | Type | Rule |
|---|---|---|
| `id` | `uuid` PK | `gen_random_uuid()` |
| `restaurant_id` | `uuid` NOT NULL | FK `restaurants(id)` **ON DELETE RESTRICT** |
| `kind` | `text` NOT NULL | `'regular'` or `'opening'` |
| `period_from`, `period_to` | `date` NOT NULL | IST dates, inclusive; CHECK `period_from <= period_to` |
| `order_count` | `integer` NOT NULL | ≥ 1 |
| `carried_over_count` | `integer` NOT NULL | ≥ 0, ≤ `order_count` |
| `order_value` | `numeric(10,2)` NOT NULL | Σ `items_subtotal` of its orders |
| `commission` | `numeric(10,2)` NOT NULL | Σ commission |
| `restaurant_funded_discount` | `numeric(10,2)` NOT NULL | Σ the restaurant's offer share |
| `earnings` | `numeric(10,2)` NOT NULL | Σ `amount(o)` = `order_value − commission − restaurant_funded_discount` (CHECK) |
| `adjustments_total` | `numeric(10,2)` NOT NULL DEFAULT 0 | Σ credits − Σ deductions |
| `amount_paid` | `numeric(10,2)` NOT NULL | CHECK `= earnings + adjustments_total` and `>= 0` |
| `paid_at` | `timestamptz` | When the money moved. NOT NULL for `regular`, NULL for `opening` |
| `method` | `text` | `upi`, `bank_transfer`, `cash`, `other`. NOT NULL for `regular` |
| `reference` | `text` | The UTR / transaction id, 6–40 characters. Required for `upi` and `bank_transfer` |
| `note` | `text` | ≤ 200 characters. **Shown to the restaurant.** |
| `internal_note` | `text` | ≤ 500 characters. **Never returned by an owner RPC.** |
| `status` | `text` NOT NULL DEFAULT `'paid'` | `paid` or `voided` |
| `voided_at`, `void_reason` | `timestamptz`, `text` | Both set if and only if `status = 'voided'`; reason 3–200 characters |
| `recorded_at` | `timestamptz` NOT NULL DEFAULT `now()` | |

Constraints and indexes:
- **No overlapping paid windows per restaurant (PD13):**
  `EXCLUDE USING gist (restaurant_id WITH =, daterange(period_from, period_to, '[]') WITH &&) WHERE (status = 'paid')`.
  This needs `btree_gist` (`CREATE EXTENSION IF NOT EXISTS btree_gist WITH SCHEMA extensions`). Assumption A1 (§13): confirm it installs on a preview branch. If it doesn't, the same rule moves into `record_payout` under its advisory lock, and `041_verify.sql` checks it.
- One live opening settlement per restaurant: unique `(restaurant_id) WHERE kind = 'opening' AND status = 'paid'`.
- One reference, one live payout (PD14): unique `(method, upper(reference)) WHERE status = 'paid' AND reference IS NOT NULL`. This catches the same UTR pasted for two restaurants.
- `(restaurant_id, period_to DESC, id DESC)` for the owner's history (keyset).

### 5.2 `public.restaurant_payout_orders`, which orders a payout settled

| Column | Type | Rule |
|---|---|---|
| `payout_id` | `uuid` NOT NULL | FK `restaurant_payouts(id)` ON DELETE RESTRICT |
| `order_id` | `uuid` NOT NULL | FK `orders(id)` ON DELETE RESTRICT |
| `restaurant_id` | `uuid` NOT NULL | Copied; must equal the payout's and the order's |
| `order_created_at` | `timestamptz` NOT NULL | For ordering and the "from an earlier week" label |
| `order_value`, `commission_percent`, `commission`, `restaurant_funded_discount`, `amount` | `numeric` | Snapshot of `order_settlement` at recording (it can't change, §4.1; `041_verify` proves it) |
| `carried_over` | `boolean` NOT NULL | `order_created_at` < start of the payout's window |
| `voided` | `boolean` NOT NULL DEFAULT false | Set with the parent's void |

PK `(payout_id, order_id)`. **The core guard is a unique index `(order_id) WHERE NOT voided`: an order can be in at most one live payout.** Index `(payout_id, order_created_at DESC, order_id DESC)` for the details list.

### 5.3 `public.restaurant_payout_adjustments`

| Column | Type | Rule |
|---|---|---|
| `id` | `uuid` PK | |
| `payout_id` | `uuid` NOT NULL | FK, ON DELETE RESTRICT |
| `kind` | `text` NOT NULL | `credit` (RedLotus pays more) or `deduction` (RedLotus pays less) |
| `amount` | `numeric(10,2)` NOT NULL | CHECK `> 0` and `<= 100000` |
| `reason` | `text` NOT NULL | 3–200 characters. **Shown to the restaurant.** |
| `order_id` | `uuid` NULL | Optional FK to the order it concerns (for example, a compensated cancellation) |
| `created_at` | `timestamptz` NOT NULL DEFAULT `now()` | |

There is no subscription kind (PD2). Typical lines: "Order #AB12CD34 cancelled by RedLotus after cooking" (credit), "Rounding" (either way), "Correction for the 23–29 Nov payout" (either way).

### 5.4 Integrity triggers (an append-only ledger)

- `private.guard_payout_update` (BEFORE UPDATE on `restaurant_payouts`): the only allowed change is `status 'paid' → 'voided'` together with `voided_at` / `void_reason`. Any other change raises `PAYOUT_LOCKED:`. A voided row never changes again.
- `private.guard_payout_link_update` (BEFORE UPDATE on `restaurant_payout_orders`): only `voided false → true`, and only when the parent is voided.
- BEFORE DELETE on all three tables raises `PAYOUT_LOCKED: payouts are never deleted; void instead`.
- `private.check_payout_link` (BEFORE INSERT on `restaurant_payout_orders`): the order is the payout's restaurant's, `completed`, and has a commission snapshot. This is defence in depth for a hand-made Table Editor insert. The functions already ensure it.
- Adjustments: no UPDATE and no DELETE. They are inserted only in the same call that creates the payout.

### 5.5 Grants and RLS (the 022 / 027 / 038 doctrine)

- RLS **on** for all three tables, **no policies**.
- `REVOKE ALL … FROM PUBLIC, anon, authenticated`; `GRANT ALL … TO service_role` (023: preview branches have restricted defaults, so the grant must be explicit).
- No column grant to any client role: owners read through the RPCs in §8 and customers never see anything.
- Every `private` function: `REVOKE ALL ON ALL FUNCTIONS IN SCHEMA private FROM PUBLIC, anon, authenticated` (as 037 does).
- Owner RPCs: `REVOKE … FROM PUBLIC, anon`; `GRANT EXECUTE … TO authenticated, service_role`.

---

## 6. RedLotus operations (SQL Editor)

All in schema `private`: no client can call them and they run as the SQL Editor's role (like `private.admin_cancel_order`). Each one validates its input and answers in words. Expected problems raise a stable prefix so a mistake can't pass silently.

### 6.1 Helpers

```sql
-- illustrative
-- The cycle containing an IST date: Monday, Sunday, the Wednesday after.
CREATE FUNCTION private.payout_cycle(p_day date,
  OUT cycle_from date, OUT cycle_to date, OUT pay_by date)
LANGUAGE sql IMMUTABLE SET search_path = '' AS $$
  SELECT d, d + 6, d + 9
  FROM (SELECT p_day - (extract(isodow FROM p_day)::int - 1) AS d) x;
$$;

-- Payable orders not in a live payout: the single definition of "With RedLotus".
CREATE VIEW private.unpaid_settlement WITH (security_invoker = true) AS
SELECT s.*
  FROM public.order_settlement s
 WHERE s.status = 'completed'
   AND s.has_commission_snapshot
   AND NOT EXISTS (SELECT 1 FROM public.restaurant_payout_orders l
                    WHERE l.order_id = s.id AND NOT l.voided);
```

An IST date `d` starts at `d::timestamp AT TIME ZONE 'Asia/Kolkata'`. A window `[from, to]` is `[start(from), start(to + 1))`.

### 6.2 `private.payouts_due(p_today date DEFAULT IST today)`: the weekly to-do list

One row per active restaurant with anything to pay or anything stuck:

| Column | Meaning |
|---|---|
| `restaurant`, `restaurant_id` | |
| `ready_amount`, `ready_orders` | Unpaid and delivered, placed before this week's Monday |
| `window_from`, `window_to` | The suggested window: the day after the last paid window (or the first unpaid order's day) → last Sunday |
| `earlier_orders` | How many of the ready orders are from before `window_from` (carried over) |
| `this_week_amount`, `this_week_orders` | Not due yet |
| `stuck_orders` | Orders of ended weeks still `accepted / preparing / out_for_delivery`. Resolve these before paying (ask the owner to mark them delivered, or `admin_cancel_order`). |
| `last_payout` | The last paid window, amount and date |
| `preview_sql` | A ready `select private.payout_preview(…)` line to copy |

### 6.3 `private.payout_preview(p_restaurant_id, p_from DEFAULT last Monday, p_to DEFAULT last Sunday, p_include_earlier DEFAULT true, p_adjustments DEFAULT '[]')`

Read only. Answers exactly what `record_payout` would settle:

```json
{
  "restaurant": "Sharma Bhojnalaya",
  "window": { "from": "2026-11-30", "to": "2026-12-06", "is_full_week": true },
  "orders": 26, "carried_over": 1,
  "order_value": 5300.00, "commission": 630.00, "restaurant_funded_discount": 50.00,
  "earnings": 4620.00, "adjustments_total": 0.00,
  "amount_to_pay": 4620.00,
  "warnings": [
    "1 order from 28 Nov was delivered late and is included (carried over).",
    "1 order of this window is still Out for delivery and will NOT be paid now: #C41D08E7."
  ],
  "record_sql": "select private.record_payout('…', '2026-11-30', '2026-12-06', 4620.00, '<paid at>', 'upi', '<UTR>');"
}
```

Warnings include: the window isn't one Monday–Sunday week; it overlaps a paid window (it would be refused); there are unpaid orders before the window (with `p_include_earlier => false` they are left for later); orders of the window are not delivered yet; nothing to pay.

### 6.4 `private.record_payout(…)`: record a transfer

```sql
-- illustrative
CREATE OR REPLACE FUNCTION private.record_payout(
  p_restaurant_id   uuid,
  p_from            date,
  p_to              date,
  p_amount          numeric,
  p_paid_at         timestamptz,
  p_method          text,
  p_reference       text,
  p_note            text    DEFAULT NULL,   -- shown to the restaurant
  p_adjustments     jsonb   DEFAULT '[]',   -- [{"kind":"credit","amount":120,"reason":"…","order_id":"…"}]
  p_include_earlier boolean DEFAULT true,
  p_internal_note   text    DEFAULT NULL    -- RedLotus only
)
RETURNS jsonb
LANGUAGE plpgsql
SET search_path = ''
AS $$
DECLARE
  v_today date        := (now() AT TIME ZONE 'Asia/Kolkata')::date;
  v_lo    timestamptz := p_from::timestamp       AT TIME ZONE 'Asia/Kolkata';
  v_hi    timestamptz := (p_to + 1)::timestamp   AT TIME ZONE 'Asia/Kolkata';
  v_ids uuid[]; v_n int; v_carried int;
  v_value numeric; v_comm numeric; v_offer numeric; v_earn numeric; v_adj numeric;
  v_id uuid;
BEGIN
  -- One payout at a time per restaurant (a double Run in the SQL Editor).
  PERFORM pg_advisory_xact_lock(hashtextextended('payout:' || p_restaurant_id::text, 0));

  IF p_from IS NULL OR p_to IS NULL OR p_from > p_to OR p_to >= v_today
     OR p_to - p_from > 91 THEN
    RAISE EXCEPTION 'PAYOUT_WINDOW_INVALID: the window must have ended (last day before today, IST) and be at most 92 days';
  END IF;
  -- method / reference / paid_at checks (§6.7), then the adjustment lines:
  v_adj := private.payout_adjustments_total(p_adjustments);   -- raises PAYOUT_INVALID: on a bad line
  -- a friendlier message than the exclusion constraint's:
  PERFORM private.assert_no_overlap(p_restaurant_id, p_from, p_to);   -- PAYOUT_OVERLAP: <window> (<id>)

  -- ONE statement fixes the set, so the header and the links describe the same orders.
  SELECT array_agg(u.id), count(*), count(*) FILTER (WHERE u.created_at < v_lo),
         coalesce(sum(u.items_subtotal), 0), coalesce(sum(u.commission), 0),
         coalesce(sum(u.restaurant_funded_discount), 0), coalesce(sum(u.restaurant_payout), 0)
    INTO v_ids, v_n, v_carried, v_value, v_comm, v_offer, v_earn
    FROM private.unpaid_settlement u
   WHERE u.restaurant_id = p_restaurant_id
     AND u.created_at < v_hi
     AND (p_include_earlier OR u.created_at >= v_lo);

  IF v_n = 0 THEN
    RAISE EXCEPTION 'PAYOUT_NOTHING_TO_PAY: no delivered, unpaid orders up to %', p_to;
  END IF;
  IF round(v_earn + v_adj, 2) <> round(p_amount, 2) THEN
    RAISE EXCEPTION 'PAYOUT_AMOUNT_MISMATCH: expected % for % orders (earnings %, adjustments %)',
      round(v_earn + v_adj, 2), v_n, round(v_earn, 2), v_adj;
  END IF;

  INSERT INTO public.restaurant_payouts (restaurant_id, kind, period_from, period_to,
         order_count, carried_over_count, order_value, commission, restaurant_funded_discount,
         earnings, adjustments_total, amount_paid, paid_at, method, reference, note, internal_note)
  VALUES (p_restaurant_id, 'regular', p_from, p_to, v_n, v_carried, v_value, v_comm, v_offer,
          v_earn, v_adj, round(p_amount, 2), p_paid_at, p_method,
          nullif(btrim(p_reference), ''), nullif(btrim(p_note), ''), nullif(btrim(p_internal_note), ''))
  RETURNING id INTO v_id;

  INSERT INTO public.restaurant_payout_orders (payout_id, order_id, restaurant_id, order_created_at,
         order_value, commission_percent, commission, restaurant_funded_discount, amount, carried_over)
  SELECT v_id, s.id, s.restaurant_id, s.created_at, s.items_subtotal, s.commission_percent,
         s.commission, s.restaurant_funded_discount, s.restaurant_payout, s.created_at < v_lo
    FROM public.order_settlement s
   WHERE s.id = ANY (v_ids);      -- the unique (order_id) WHERE NOT voided index is the last guard

  INSERT INTO public.restaurant_payout_adjustments (payout_id, kind, amount, reason, order_id)
  SELECT v_id, a ->> 'kind', (a ->> 'amount')::numeric, btrim(a ->> 'reason'), (a ->> 'order_id')::uuid
    FROM jsonb_array_elements(p_adjustments) a;

  RETURN jsonb_build_object('ok', true, 'payout_id', v_id, 'orders', v_n,
                            'carried_over', v_carried, 'amount_paid', round(p_amount, 2));
END;
$$;
```

Why the amount must match (PD7): between the preview and the record, a late order can be delivered, and the set of orders grows. The mismatch error says so with the new figure. Ankit then either transfers the difference and records the new amount, or passes `p_include_earlier => false` to leave earlier orders for next week. Nothing is recorded that the money didn't cover.

### 6.5 `private.record_opening_settlement(p_restaurant_id, p_up_to date, p_note DEFAULT 'Paid outside the app')`

PD3's one-time entry. It settles every payable, unpaid order placed up to the end of `p_up_to`, as a `kind = 'opening'` payout. The window runs from the first such order's IST day to `p_up_to`. The amount is the computed earnings; there is no method, reference or `paid_at`. Refused if the restaurant already has a live opening settlement (`PAYOUT_OPENING_EXISTS:`) or if the window would overlap a paid one. It returns the order count and amount, so Ankit can check them against his books before going live. It can be run for all restaurants in one statement:

```sql
-- illustrative: the same date for everyone (§15 Q1)
select r.name, private.record_opening_settlement(r.id, '2026-11-29')
  from public.restaurants r
 where exists (select 1 from private.unpaid_settlement u
                where u.restaurant_id = r.id
                  and u.created_at < '2026-11-30'::timestamp at time zone 'Asia/Kolkata');
```

### 6.6 `private.void_payout(p_payout_id, p_reason)`

Sets `status = 'voided'`, `voided_at = now()` and the reason, and sets `voided = true` on its link rows, in one transaction. Its orders are immediately "With RedLotus" again. Refused for an already voided payout (`PAYOUT_ALREADY_VOIDED:`). Use it only for a recording mistake: wrong restaurant, wrong window, or a typo that passed the checks. **A real transfer that was wrong is fixed with an adjustment on the next payout, not a void**, because the money did move.

### 6.7 Validation and error prefixes

| Prefix | When |
|---|---|
| `PAYOUT_WINDOW_INVALID:` | `from > to`, the window hasn't ended (`to ≥ today` IST), or it's longer than 92 days |
| `PAYOUT_OVERLAP:` | Overlaps a paid window of the same restaurant (names it) |
| `PAYOUT_NOTHING_TO_PAY:` | No delivered, unpaid orders in scope |
| `PAYOUT_AMOUNT_MISMATCH:` | `p_amount ≠ earnings + adjustments` (gives the expected figure) |
| `PAYOUT_INVALID:` | Unknown restaurant; method not one of the four; reference missing for UPI / bank, outside 6–40 characters or not `[A-Za-z0-9 /-]`; `paid_at` NULL, in the future (> now + 5 min) or before the window starts; an adjustment with a bad kind, amount or reason, or whose `order_id` isn't this restaurant's; `amount_paid < 0` |
| `PAYOUT_REFERENCE_USED:` | The reference is on another live payout |
| `PAYOUT_OPENING_EXISTS:` | A second opening settlement |
| `PAYOUT_ALREADY_VOIDED:` | Voiding twice |
| `PAYOUT_LOCKED:` | Any UPDATE / DELETE the triggers refuse |

### 6.8 The weekly runbook (Ankit)

Monday or Tuesday, outside 12–2 PM and 7–9:30 PM:

1. `select * from private.payouts_due();` lists who is owed what for last week.
2. Clear `stuck_orders`: ask the owner to mark them delivered, or cancel with `private.admin_cancel_order(…)`.
3. For each restaurant: run its `preview_sql`, read the warnings, and note `amount_to_pay`.
4. Transfer exactly that amount by UPI / bank and copy the UTR.
5. Run the `record_sql` with the real `paid_at` and UTR. The owner sees it at once (and gets a push from Phase D).
6. Everything should be recorded by **Wednesday** (PD1). Owners see "Taking longer than usual" after that (PD16).

Fixes:
- Paid a little more or less than computed (rounding, a goodwill credit): record with `p_adjustments`, e.g. `'[{"kind":"credit","amount":120,"reason":"Order #AB12CD34 cancelled by RedLotus after cooking"}]'`.
- Recorded for the wrong restaurant or window: `select private.void_payout('<id>', 'Recorded for the wrong restaurant');` then record again.
- Restaurant leaving: one last payout with a partial window (allowed; the preview warns it isn't a full week).

**Never edit these tables in the Table Editor.** The triggers refuse it, and the functions are the only supported path (same rule as `place_order` for orders).

---

## 7. Launch: the opening balance (PD3)

Without it, every order delivered since 16 Sep 2026 would show as "With RedLotus", which would be wrong and alarming. Sequence:

1. Ankit gives the **last day each restaurant has been paid in full** (one date for all, or per restaurant: §15 Q1). The natural choice is a Sunday, e.g. **Sun 29 Nov 2026**, so the first regular payout is the week **30 Nov – 6 Dec, by Wed 9 Dec**.
2. After `db push` of 041 and **before** the frontend merge: run `record_opening_settlement` per restaurant (§6.5).
3. Check `payouts_due()` against Ankit's books: each restaurant's ready amount should be exactly what he still owes.
4. Only then merge the frontend, so no owner ever sees a wrong balance.

A restaurant onboarded later needs no opening settlement; its first payout starts at its first order.

---

## 8. Owner API (SECURITY DEFINER RPCs)

All `STABLE`, `SECURITY DEFINER`, `SET search_path = ''`, scoped by `private.caller_restaurant_id()` (no restaurant argument; anyone else gets `NOT_RESTAURANT_OWNER:`), `EXECUTE` for `authenticated` and `service_role` only. Timestamps go through `private.ist_iso`, and dates are `YYYY-MM-DD` (IST). **`internal_note` is never returned.** Nothing writes.

### 8.1 `owner_payout_summary()`

```json
{
  "as_of": "2026-12-15T10:15:00+05:30",
  "with_redlotus": { "amount": 5700.10, "orders": 33, "oldest_order_at": "2026-12-05T20:41:00+05:30" },
  "ready_for_payout": {
    "amount": 3980.00, "orders": 22, "earlier_orders": 1,
    "cycle_from": "2026-12-07", "cycle_to": "2026-12-13",
    "pay_by": "2026-12-16", "late": false
  },
  "current_cycle": {
    "amount": 1720.10, "orders": 11,
    "cycle_from": "2026-12-14", "cycle_to": "2026-12-20", "pay_by": "2026-12-23"
  },
  "in_progress": { "orders": 2, "amount": 560.00 },
  "paid": { "amount": 52326.75, "payouts": 2, "opening_amount": 47706.75 },
  "last_payout": {
    "id": "…", "kind": "regular", "amount_paid": 4620.00, "paid_at": "2026-12-09T11:30:00+05:30",
    "period_from": "2026-11-30", "period_to": "2026-12-06", "method": "upi", "reference": "433812345678"
  }
}
```

- `ready_for_payout` covers ended weeks. Its `cycle_*` is **last** week, and `earlier_orders` counts ready orders from before it (carried over, or an overdue earlier week). `late` = today (IST) > `pay_by` and `amount > 0`. It is `null` when nothing is ready.
- `in_progress.amount` is what those orders will add once delivered (their `restaurant_payout`; commission is snapshotted at placement).
- `paid` excludes voided payouts. `last_payout` is the latest **regular** payout, else the opening settlement, else `null`.

### 8.2 `owner_list_payouts(p_cursor jsonb DEFAULT NULL, p_limit int DEFAULT 20)`

Newest first, keyset on `(period_to, id)`, at most 50 a page, voided entries included (PD10). Each row:

```json
{ "id": "…", "kind": "regular", "status": "paid",
  "period_from": "2026-11-30", "period_to": "2026-12-06",
  "orders": 26, "carried_over_orders": 1,
  "earnings": 4620.00, "adjustments_total": 0.00, "amount_paid": 4620.00,
  "paid_at": "2026-12-09T11:30:00+05:30", "method": "upi", "reference": "433812345678",
  "void_reason": null }
```

Errors: `INVALID_CURSOR:`.

### 8.3 `owner_get_payout(p_payout_id uuid)`

The row above plus `order_value`, `commission`, `restaurant_funded_discount`, `note`, `voided_at` and `adjustments: [{ kind, amount, reason, order_short_id }]`. Another restaurant's id, or an unknown one, gets `PAYOUT_NOT_FOUND:`. It never says whether the id exists elsewhere.

### 8.4 `owner_payout_orders(p_payout_id uuid, p_cursor jsonb DEFAULT NULL, p_limit int DEFAULT 50)`

The payout's orders, newest first, keyset on `(order_created_at, order_id)`, at most 100 a page, from the link snapshots:

```json
{ "id": "…", "short_id": "#9F3A21C0", "created_at": "2026-12-03T19:12:00+05:30",
  "order_value": 400.00, "commission_percent": 12, "commission": 42.00,
  "restaurant_funded_discount": 50.00, "amount": 308.00, "carried_over": false }
```

Errors: `PAYOUT_NOT_FOUND:`, `INVALID_CURSOR:`.

### 8.5 Changes to the Earnings RPCs (038's bodies, same signatures)

`CREATE OR REPLACE` with 038's bodies verbatim plus keys at the end. Old app bundles ignore unknown keys, so nothing breaks before the OTA.
- `owner_financial_summary`: `earnings.paid` and `earnings.with_redlotus` for the period's delivered orders (§4.3: they add up to `earnings.earnings`).
- `owner_earnings_orders`: each row gains `payout: { "status": "paid" | "with_redlotus", "payout_id", "paid_at" }`, or `null` for orders that aren't payable (not delivered, or before the cutover).

---

## 9. Owner UI

### 9.1 Route and navigation

- `/dashboard/payouts/:id?`: **one** route, like `/dashboard/orders/:id?`, so opening a payout's details doesn't remount the list. Lazy owner chunk inside `OwnerShell` (customers never download it). `:id` opens `PayoutDetailsSheet`.
- `OwnerTabs`: Orders · History · Menu · Sales · Earnings · **Payouts** · Offers · Reviews.
- No figure on the live board or the Today strip (06 §11.2: kitchen staff share the phone). Nothing is cached on the device. Refresh on the Refresh button, Try again and an app resume (`onAppResume`).

### 9.2 Page layout (phone first, Tue 15 Dec, a week after the first regular payout)

```
Payouts                                                [↻ Refresh]

┌ With RedLotus ────────────────────────────────────────────────┐
│ ₹5,700.10                                                     │
│ 33 delivered orders not paid yet                              │
│ ───────────────────────────────────────────────────────────── │
│ Ready for payout · 7 – 13 Dec                  ₹3,980.00      │
│   Expected by Wed 16 Dec                                      │
│   Includes 1 order delivered after its week                   │
│ This week so far · 14 – 20 Dec                 ₹1,720.10      │
│   Paid after the week ends, by Wed 23 Dec                     │
│ ⓘ 2 orders in progress (₹560.00) are added once delivered     │
└───────────────────────────────────────────────────────────────┘

┌ Paid to you ──────────────────────────────────────────────────┐
│ ₹52,326.75 since 16 Sep 2026                                  │
│ Last payout ₹4,620.00 · Wed 9 Dec · UPI · Ref 433812345678 ⧉  │
└───────────────────────────────────────────────────────────────┘

▸ How payouts work

Payout history
  30 Nov – 6 Dec 2026     ₹4,620.00   [Paid] 9 Dec          ›
  16 Sep – 29 Nov 2026    ₹47,706.75  Settled before payout tracking ›
  [Load more]
```

From 1024 px: the two cards side by side, the history below as a table (Window · Orders · Amount · Paid on · Reference).

**How payouts work** (disclosure):
> RedLotus collects the cash for your delivered orders. Each week's orders (Monday to Sunday) are paid to you by the following Wednesday. Each order pays its order value minus RedLotus's commission and your own offers, the same as on Earnings. Orders count once they're delivered. Your monthly subscription is billed separately and is never taken from a payout.

### 9.3 Payout details (`PayoutDetailsSheet` on the shared `Sheet`)

```
Payout · 30 Nov – 6 Dec 2026                        [Paid]
Paid on Wed 9 Dec 2026, 11:30 AM · UPI
Reference 433812345678                                 [Copy]

Order value (26 delivered orders)                 ₹5,300.00
Commission                                        −₹630.00
Your offers                                        −₹50.00
Earnings                                          ₹4,620.00
Adjustments                                          ₹0.00
Amount paid                                       ₹4,620.00

Orders
  #9F3A21C0 · Thu 3 Dec, 7:12 PM   ₹400 − ₹42 − ₹50 =  ₹308.00 ›
  #1B77E0A2 · Sat 28 Nov · from an earlier week        ₹264.00 ›
  [Load more]
```

- Each order row links to `/dashboard/orders/:id`.
- Adjustments are one line each, with sign, amount and reason ("Credit +₹120.00: Order #AB12CD34 cancelled by RedLotus after cooking").
- The `note` shows under the header when present.
- A voided payout shows the badge **Cancelled entry**, the reason, and "These orders are back in With RedLotus". Its amount isn't counted in Paid to you.
- The opening settlement shows "Settled before payout tracking · Paid outside the app", with no reference and no date, and its order list.

### 9.4 States and copy

| State | What shows |
|---|---|
| Loading | Skeleton cards (as Earnings) |
| Error | `EmptyState` "Couldn't load your payouts" + Try again; `NOT_RESTAURANT_OWNER:` → `OnboardingIncomplete` |
| Failed refresh | Figures stay, with `InlineNotice` "Couldn't refresh. These figures may be out of date." |
| No delivered orders ever | `EmptyState` "No payouts yet": "When your orders are delivered, your earnings collect here and RedLotus pays them every week." |
| With RedLotus = 0 | "Nothing with RedLotus right now. You're paid up to Sun 6 Dec." |
| `ready_for_payout.late` | `InlineNotice` (warning): "Your payout for 7 – 13 Dec is taking longer than usual. Questions? WhatsApp RedLotus" (`WHATSAPP_PARTNER_HELP`, `src/lib/contact.ts`) |
| `earlier_orders > 0` | "Includes N order(s) delivered after their week" |

Words, never colour alone: **Paid** (success badge), **Cancelled entry** (neutral badge), **With RedLotus** (neutral). Deductions carry a minus sign and a label. The amounts use `formatRupees`. The reference's Copy button has `aria-label="Copy reference number"` and announces "Copied" in the shell's polite live region.

### 9.5 Files

```
src/pages/dashboard/payouts/
  PayoutsPage.tsx            route component: summary + history, Refresh, resume
  WithRedLotusCard.tsx       balance, ready / this week, in-progress note, late notice
  PaidToYouCard.tsx          total paid, last payout with Copy
  PayoutHistoryList.tsx      keyset "Load more" (rows → ?id)
  PayoutDetailsSheet.tsx     breakdown, adjustments, orders (keyset)
  payoutsApi.ts              every payout RPC call (components never build queries)
  payoutTypes.ts             response types
  payoutFormat.ts            window labels ("30 Nov – 6 Dec", across months / years),
                             "Expected by Wed 9 Dec", status words, method names
  payoutFormat.test.ts, payoutsPage.test.tsx
  Payouts.css
```

Reuse: `Card`, `Badge`, `Button`, `ListRow`, `Sheet`, `EmptyState`, `InlineNotice`, `Skeleton`, `formatRupees`, `ownerError()` (add `PAYOUT_NOT_FOUND:` copy), `shortOrderId`.

### 9.6 Earnings page changes

- `NOT_INCLUDED_TEXT` (`earningsFormat.ts`) becomes: "Earnings before taxes. Your subscription is billed separately. RedLotus pays your earnings every week; see Payouts."
- `EarningsCard`: under Your earnings, "Paid ₹X · With RedLotus ₹Y" (from §8.5) with a link to Payouts.
- `EarningsOrdersTable`: delivered rows get **Paid · 9 Dec** or **With RedLotus**. "Paid" links to that payout.

### 9.7 Push on a recorded payout (Phase D)

- A Database Webhook on `public.restaurant_payouts` INSERT → `send-push` (the same `X-Cron-Secret` header as the orders webhook). This is set up by hand per environment, like the existing one.
- `send-push` gets a third payload branch, `table: "restaurant_payouts"`. It skips `kind = 'opening'`, looks up the owner (`restaurants.owner_id`) and pushes on the normal `orders` channel (not the loud `owner_orders`):
  **"Payout sent: ₹4,620.00"**, "For orders of 30 Nov – 6 Dec. UPI ref 433812345678." `data.url = /dashboard/payouts/<id>`. Coerce numerics (they can arrive as strings, as the orders branch already does).
- A void sends nothing: the entry changes on the screen with its reason.
- After the merge, check that `send-push` actually deployed (`npx supabase functions list`; the PR #68 merge deployed nothing).

---

## 10. Security and integrity

- **Isolation:** owners see only their restaurant (`private.caller_restaurant_id()`), only through the §8 RPCs. A payout id from another restaurant answers `PAYOUT_NOT_FOUND:`, the same as a missing one.
- **Customers can't read anything:** no grant on the tables. Every owner RPC refuses a non-owner. Commission stays unreadable by customers (022).
- **Nobody can write from a client:** the write functions live in `private` (no USAGE for API roles). The tables carry no client grant.
- **Double payment is unrepresentable:** an order can sit in at most one live payout (partial unique index); paid windows can't overlap (exclusion constraint); a UTR can't be reused (unique index); a concurrent second `record_payout` for the same restaurant waits on the advisory lock, then finds nothing to pay.
- **Money can't drift:** the header CHECKs tie `amount_paid` to earnings + adjustments. Per-order amounts are snapshots of immutable figures. The recorded amount must match to the paisa (PD7).
- **Append-only:** no UPDATE except the void, no DELETE (triggers). A void keeps the row and its links, so the history of what was recorded stays intact.
- **Privacy on shared phones:** the same posture as Earnings (06 §11.2). Payouts appear only on their page, nothing is cached on the device, and the push names an amount (owners asked to see payouts; §15 Q5 asks whether the push should hide it).
- **Old app versions:** unaffected (new keys only; new RPCs are called only by the new bundle).

---

## 11. Edge cases

| # | Case | Behaviour |
|---|---|---|
| E1 | Placed Sun 23:58, delivered Mon 00:20 | Belongs to the week it was **placed** (PD5) |
| E2 | Still "Out for delivery" when the week is paid | Not paid. The preview warns. Paid in a later payout once delivered, as "from an earlier week" (PD6) |
| E3 | Declined / expired / cancelled by the customer | Never payable |
| E4 | Cancelled by RedLotus after the kitchen accepted | Not payable. Compensation, if any, is a credit adjustment (PD9, §15 Q2) |
| E5 | Placed before the 16 Sep 2026 cutover | Never payable (the restaurant collected that cash, RD18) |
| E6 | 0 % commission snapshot (16–17 Sep) | Payable, at the full order value |
| E7 | Restaurant-funded offer / BOGO (038, 039) | Already net in `restaurant_payout` |
| E8 | RedLotus coupon or festival discount | RedLotus pays it; the restaurant's amount is unchanged |
| E9 | Commission renegotiated | Past orders keep their snapshot; payouts unchanged |
| E10 | A week with no delivered orders | No payout; nothing ready |
| E11 | Late order delivered between preview and record | `PAYOUT_AMOUNT_MISMATCH:` with the new figure (§6.4) |
| E12 | The same payout recorded twice | The second call waits on the lock, then fails `PAYOUT_OVERLAP:` (or `PAYOUT_NOTHING_TO_PAY:`, or `PAYOUT_REFERENCE_USED:`) |
| E13 | Wrong restaurant / window recorded | `void_payout`, then record again |
| E14 | The real transfer was wrong | Adjustment on the next payout (the money did move) |
| E15 | Restaurant deactivated or leaving | Still paid; a partial last window is allowed |
| E16 | Restaurant changes owner account | Payouts belong to the restaurant; the new owner sees the history |
| E17 | Gap between windows | Gap orders are included in the next payout as carried over (with `p_include_earlier`, the default) |
| E18 | Recording on Sunday for the week ending today | Refused: the window hasn't ended (PD13) |
| E19 | One transfer split into two UTRs | One payout; the reference field holds both ("UTR1 / UTR2", ≤ 40 characters) |
| E20 | Amount with paise | Supported to the paisa (UPI and bank transfers carry paise) |

---

## 12. Reconciliation and testing

### 12.1 Invariants (`041_verify.sql`, read only, any environment)

1. Per payout: `amount_paid = earnings + adjustments_total`; `earnings = order_value − commission − restaurant_funded_discount`; `order_count` = its link rows; `earnings` = Σ link `amount`; `adjustments_total` = Σ signed adjustments.
2. Per link: `amount` = the order's current `order_settlement.restaurant_payout`; the order is `completed`, has a snapshot and is the payout's restaurant's.
3. No order in two live payouts; no two overlapping paid windows; no reused reference.
4. Per restaurant: Σ payable `amount` = Σ live link `amount` + With RedLotus (the owner summary's figure).
5. `payouts_due().ready_amount` = `owner_payout_summary().ready_for_payout.amount` for each restaurant.
6. For any Earnings period: `earnings.paid + earnings.with_redlotus = earnings.earnings`.
7. Grants: no `anon` / `authenticated` privilege on the three tables, the view or any `private` function; EXECUTE on the four owner RPCs for `authenticated` only (plus `service_role`). RLS on, zero policies.

### 12.2 End to end (`041_e2e.sql`, one never-committed transaction, preview branch or PGlite harness, never production)

| # | Scenario | Expected |
|---|---|---|
| P1 | The three §4.1 orders delivered in one week, recorded at ₹792.00 | One payout, 3 links, the amounts as in the table |
| P2 | Same, recorded at ₹790.00 | `PAYOUT_AMOUNT_MISMATCH: expected 792.00` |
| P3 | ₹790.00 with a ₹2.00 deduction "Rounding" | Accepted; `adjustments_total = −2.00` |
| P4 | An order still `out_for_delivery` at record time, delivered later | Not in P1's payout; in the next one with `carried_over = true` |
| P5 | Second record for the same window | `PAYOUT_OVERLAP:` |
| P6 | Same UTR for another restaurant | `PAYOUT_REFERENCE_USED:` |
| P7 | Window ending today / `from > to` / 100 days | `PAYOUT_WINDOW_INVALID:` |
| P8 | Void P1 | Its orders are With RedLotus again; re-record succeeds; the voided row is unchanged |
| P9 | UPDATE an amount / DELETE a payout | `PAYOUT_LOCKED:` |
| P10 | Opening settlement up to a Sunday, then a second one | First OK (window = first order's day → that Sunday); second `PAYOUT_OPENING_EXISTS:` |
| P11 | Pre-cutover order (no snapshot) / 0 % snapshot | Never included / included at full value |
| P12 | Declined, expired, customer-cancelled, admin-cancelled orders | Never included |
| P13 | Order placed 23:59:59 IST Sunday vs 00:00:00 IST Monday | Different weeks |
| P14 | Owner A asks for owner B's payout | `PAYOUT_NOT_FOUND:` |
| P15 | Customer / `anon` call the owner RPCs | `NOT_RESTAURANT_OWNER:` / permission denied |
| P16 | `internal_note` set | Absent from every owner RPC answer |
| P17 | Summary on Tue / Thu of a week with last week unpaid | `late = false` / `true` |
| P18 | Invariants 1–6 after P1–P17 | All hold |

### 12.3 Races (`041_race.md`, two SQL sessions)

- Two `record_payout` calls for the same restaurant: the second waits on the advisory lock, then refuses.
- `record_payout` while an owner marks an order delivered: the order is either in the payout or left for the next one, never half-recorded (the set is fixed in one statement; §6.4).
- `void_payout` while `record_payout` runs for the same restaurant: serialised by the lock (void takes it too).

### 12.4 Frontend tests

- `payoutFormat.test.ts`: window labels (same month, across months, across years), the Wednesday copy, late copy, method names, status words.
- `payoutsPage.test.tsx`: loading, error, empty, paid-up, late, carried-over note, voided entry, opening settlement, Load more, details sheet, Copy announcement.
- `earnings.test.ts` / `earningsPage.test.tsx`: the new copy, the Paid / With RedLotus split and row chips.

---

## 13. Assumptions to check during implementation

| # | Assumption | How to check |
|---|---|---|
| A1 | `btree_gist` installs in `extensions` and the exclusion constraint works on `uuid` + `daterange` | Preview branch / PGlite. Otherwise move the rule into the function under the lock (§5.1) |
| A2 | No `completed` order can change its settlement figures | Already true by snapshot rules (022, 036, 038); `041_verify` §12.1-2 proves it on live data |
| A3 | The owner devices have the `orders` notification channel | Check `NativeBridge` / push channel setup before Phase D |
| A4 | 038's Earnings bodies are the current ones (039 didn't replace them) | `grep` showed 039 doesn't touch them; recheck at implementation |

---

## 14. Out of scope (v1)

- **Automatic bank payouts** (for example RazorpayX / Cashfree Payouts). The natural next step: `record_payout` would then be called by the payout webhook instead of by hand.
- **Taxes:** TDS / TCS / GST lines wait for the CA's answer (RD20, `v2_deferred_issues.md` §7.9). Adjustment lines can carry them later if needed.
- **Downloadable statements / invoices (PDF).** The details sheet is the statement for now.
- **Rider cash reconciliation** (G6): "With RedLotus" assumes the rider deposited the cash; that risk is RedLotus's, not the restaurant's.
- **Bank / UPI details storage** for restaurants. Ankit keeps them; the payout stores only the reference.
- **In-app payout disputes.** WhatsApp for now (partner number).
- **An admin screen** (PD4) and a per-restaurant cadence.

---

## 15. Questions for Ankit

| # | Question | Needed by | Recommendation |
|---|---|---|---|
| **Q1** | Up to which date has each restaurant been paid in full? One date for everyone, or a list? | Launch (§7), not building | One Sunday for all, e.g. **Sun 29 Nov 2026**, if true for every partner |
| **Q2** | When RedLotus cancels an order **after** the kitchen accepted (rider problem, customer unreachable), does the restaurant get paid for it? | PD9 | Pay the order's normal amount (value − commission) as a credit adjustment when it was already **Preparing** or **Out for delivery**. Nothing when it was only Accepted. This is the Zomato-style fairness rule. |
| **Q3** | Is **Wednesday** the right "pay by" day? | PD1 | Yes: Monday for the report, Tuesday for transfers, Wednesday as slack |
| **Q4** | Show the transfer reference (UTR) to owners? | §9.2 | Yes: owners match it against their bank statement |
| **Q5** | May the "Payout sent" push show the amount on a shared phone's lock screen? | §9.7 | Yes (it's the owner's own money and they asked to track it); otherwise "A payout was sent. Tap to see it." |
| **Q6** | Extend RD17 so Payouts also shows commission? | PD11 | Yes: statement-style, same as Earnings |
| **Q7** | Approve PD5–PD16 as recommended? | Implementation | Yes |

---

## 16. Rollout

Each step waits for Ankit's manual review (never `db push`, merge, deploy or OTA a feature branch without it). No step runs during 12–2 PM or 7–9:30 PM IST.

| Phase | What | Notes |
|---|---|---|
| **A: Backend (041)** | Tables, triggers, grants, `private` functions, owner RPCs, the two Earnings RPC updates. `supabase/ops/041_verify.sql`, `041_e2e.sql`, `041_race.md`, `041_rollback.sql` | Rehearse on the PR's preview branch or the PGlite harness; a `BEGIN … ROLLBACK` dry run on production only if Ankit asks |
| **B: Opening balance** | After `db push`: `record_opening_settlement` per restaurant (Q1 dates), check `payouts_due()` against Ankit's books | **Before** the frontend merge (§7) |
| **C: Frontend** | Payouts tab, details sheet, Earnings changes; version bump to the next minor (1.10.0) | Merge → Vercel production + Capgo OTA. db push must come first (the new screen calls the new RPCs). |
| **D: Push** | `send-push` branch + the Database Webhook on `restaurant_payouts` (by hand) | Can ship with C or after |
| **First payout** | Week 30 Nov – 6 Dec (if Q1 = 29 Nov), recorded by Wed 9 Dec with the runbook (§6.8) | Watch `041_verify` afterwards |

**Rollback:** `041_rollback.sql` drops the owner RPCs and `private` functions and restores 038's Earnings bodies verbatim. It **keeps the three tables and their rows** (the ledger is a record of real transfers). The frontend hides the tab by reverting the route and tab entry.

### 16.1 Docs and rules to update with the implementation

- `CLAUDE.md`: the Routes table (`/dashboard/payouts`), the Database table list (three tables), migrations "001–041".
- `.claude/rules/owner-dashboard.md`: route row, a **Payouts (041)** bullet (RPCs, error prefixes, verify / e2e / rollback); RD17 extended to Payouts.
- `.claude/rules/database.md`: RLS summary lines for the three tables.
- `restaurant-dashboard-enhancements/06`: G2 resolved; the §2.1 subscription correction.
- `v2_deferred_issues.md` §7.2: done.
