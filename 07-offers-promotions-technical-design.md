# 07 — Offers and Promotions Manager: Technical Design (Feature 5)

> Documentation only. SQL and TypeScript are illustrative, not migrations or code to run. Schema in [08 §3.6–§3.10](08-database-schema-design.md), contracts in [09 §12–§19](09-api-and-service-specification.md).
>
> This design assumes **RD21** (restaurants may run offers they pay for) is approved. It reverses, for restaurant-created offers only, decision D1 of `coupons_and_promo_codes_plan.md` ("RedLotus pays for every coupon"). RedLotus-funded coupons keep working exactly as they do today.

## 1. Principle: extend the coupon engine, do not build a second one

The coupon engine (027–029) already does most of what the requirements ask, and it is race-safe and tested (`027_e2e.sql`–`029_e2e.sql`). A restaurant offer therefore **is a coupon**: a `coupons` row of kind `public` with one code, restricted to the owner's restaurant, marked as restaurant-funded, and managed through owner RPCs instead of the Supabase Dashboard.

That gives, with no new logic: percent and flat discounts with caps; minimum order; start, end, weekday and daily-hours windows in IST; per-customer, total and budget limits counted on live orders; case-insensitive codes; the "previewed in the last 24 hours" anti-guessing rule; the coupon-row lock that serialises redemptions; one coupon per order and never together with the festival discount; listing in the checkout sheet, on the Offers page and on menu cards (`list_offers`, `bestOfferFor`); the owner self-use guard (026); release of a use when an order fails.

What is genuinely new:

| New | Why |
|---|---|
| `coupons.funded_by`, `owner_restaurant_id`, `created_by`, `archived_at` | Who pays and who owns the offer |
| `orders.restaurant_funded_discount` + payout change in `order_settlement` | The restaurant's earnings must reflect what it funds |
| `restaurant_offer_settings` | Terms acceptance, kill switch, per-restaurant limits |
| Audience `new_to_restaurant` | "First order" at this restaurant (the existing `new_customers` means new to RedLotus) |
| Owner RPCs (create, update, pause, archive, list, performance) | Owners have no grant on coupon tables, and must not get one (codes are bearer secrets) |
| `coupon_appliers` | "Customers who applied the code"; the existing lookups are pruned after 2 days |
| `restaurant_offer_events` | Audit of owner actions |
| Phase 5b: `discount_type = 'bogo'`, `coupon_menu_items`, `order_items.free_quantity`, item-restricted offers | Product-level promotions do not exist today |

## 2. Requirement coverage

| Requirement | Engine today | Gap closed by |
|---|---|---|
| Create / activate / deactivate / view offers | Dashboard only | Owner RPCs + `/dashboard/offers` |
| Percent with cap, flat ₹ | ✓ (`coupon_amounts`) | — |
| Rounding | ✓ whole rupees, half away from zero | — |
| Discount never above order value, never negative | ✓ CHECKs (`value / cap < min_subtotal`, ≥ 0) | Owner-side limits (§5) |
| Minimum order value | ✓ `min_subtotal`, pre-discount item subtotal | — |
| Start / expiry date and times, states | ✓ `starts_at`, `ends_at`, `active_days`, `daily_*` (IST) | Derived owner-facing states (§3.3) |
| First-order offers | Partly: `new_customers` = no live order anywhere on RedLotus | `new_to_restaurant` (§8) |
| BOGO | ✗ | Phase 5b (§9) |
| Restrict to selected dishes | ✗ (`restaurant_ids` only) | Phase 5b (§9.6) |
| Limits per customer and overall | ✓ `per_customer_limit`, `total_limit`, `budget_rupees` | Budget basis for restaurant offers (§6.3) |
| Code uniqueness, case-insensitive | ✓ `coupon_codes.code UNIQUE`, `normalise_coupon_code()` | Owner code rules (§5.2) |
| Concurrent redemption | ✓ users-row and coupon-row locks in `place_order` | One first-order offer at a time per restaurant (§8.3) |
| No combining offers | ✓ one coupon per order; replaces the festival discount | — |
| Campaign performance | Admin-only `private.coupon_performance` | Owner-scoped RPC + `coupon_appliers` (§11) |
| Restaurant pays | ✗ (RedLotus pays every coupon) | `funded_by`, `restaurant_funded_discount`, view change (§6) |

## 3. The offer model

### 3.1 One offer = one coupon + one code

| Row | Values for a restaurant offer |
|---|---|
| `coupons` | `kind = 'public'`, `funded_by = 'restaurant'`, `owner_restaurant_id = <rid>`, `restaurant_ids = ARRAY[<rid>]`, `created_by = auth.uid()`, `slug` generated (`r_<first 8 of rid>_<6 random>`), `discount_type ∈ {percent, flat}` (5b adds `bogo`), limits and windows from the form, `internal_note` NULL |
| `coupon_codes` | One row: the code (owner-chosen or generated), `issued_reason = 'manual'`, `max_uses` NULL (the coupon's limits decide) |

CHECKs added to `coupons` keep these combinations true for every restaurant offer, whoever writes the row (08 §3.6).

### 3.2 Offer types

| Type | Phase | Customer text example |
|---|---|---|
| Percent off the order, with a cap | 5a | "10% off up to ₹60 on orders above ₹299" |
| Flat ₹ off the order | 5a | "₹50 off on orders above ₹299" |
| Buy one get one free (chosen dishes) | 5b | "Buy 1 get 1 free on pizzas (up to 2 free)" |
| Percent / flat off chosen dishes | 5b | "20% off pizzas up to ₹80 when pizzas total ₹300+" |
| Free delivery | **not for restaurants** | Delivery is RedLotus's service and price; restaurants cannot waive it |

### 3.3 Owner-facing states (derived, never stored)

```
archived_at IS NOT NULL                                → Archived
else ends_at ≤ now                                     → Expired
else NOT restaurant_offer_settings.offers_enabled      → Switched off by RedLotus
else NOT active                                        → Paused
else starts_at > now                                   → Scheduled
else total_limit reached OR budget used (live orders)  → Sold out
else outside active_days / daily hours                 → Active (not right now)
else                                                   → Active
```

```
             create (active=true)                    pause                 resume
 (none) ───────────────────────────► Scheduled/Active ─────► Paused ────────────────► Active
                                         │                     │
                         ends_at passes  │                     │ archive
                                         ▼                     ▼
                                      Expired ──archive──► Archived (terminal, kept for reports)
```

Sold out returns to Active by itself if a live order using the offer fails (its use is released), exactly like today's coupons.

## 4. Discount calculation

### 4.1 Base and order of calculation

1. **Item subtotal** = Σ `menu_items.price × quantity` (list prices, server-side). This is the base for the minimum order and for the discount. Delivery, platform and surge fees are excluded. No taxes are itemised on RedLotus bills, so none are included or excluded.
2. **Minimum order**: `item subtotal ≥ min_subtotal`, else `COUPON_INVALID: min_subtotal`.
3. **Item discount** by type (§4.2). (5b: computed over eligible dishes.)
4. **One or the other**: if the order uses an offer, the festival discount is not applied; the festival amount it would have been is stored as `auto_discount_forgone` (existing).
5. **Delivery fee** priced from the distance and the **pre-discount** subtotal (existing; an offer can never cost the customer free delivery).
6. **Platform and surge fees** added (existing; never discounted).
7. **Total** = subtotal − discount + delivery + platform + surge (existing trigger).
8. **Funding split** (new, §6): `restaurant_funded_discount` and the commission base.

### 4.2 Formulas (unchanged engine, `private.coupon_amounts` ↔ `couponAmounts()`)

| Type | Item discount |
|---|---|
| Percent | `least(round(subtotal × percent / 100), cap)` |
| Flat | `least(value, subtotal)` (and `value < min_subtotal` by CHECK, so it is always the full value) |

Rounding: `round()` on `numeric` is half away from zero; percent discounts are whole rupees; caps and flat values are whole rupees (`coupons_whole_rupees` CHECK).

| Example | Subtotal | Result |
|---|---|---|
| 10 % up to ₹60, min ₹299 | ₹305 | round(30.5) = **₹31** |
| 10 % up to ₹60, min ₹299 | ₹845 | round(84.5) = 85 → capped **₹60** |
| ₹50 off, min ₹299 | ₹299 | **₹50** |
| ₹50 off, min ₹299 | ₹298 | not eligible (`min_subtotal`) |

### 4.3 What can never happen

| Guarantee | Enforced by |
|---|---|
| Negative discount | `discount_amount >= 0` CHECK; formulas are non-negative |
| Discount above the order | `value < min_subtotal` and `cap < min_subtotal` CHECKs (food is never free) |
| More than ₹500 off one order | `coupons_ceiling` CHECK |
| More than the restaurant's ceiling (default ₹200) | Owner RPC validation from `restaurant_offer_settings.max_discount_per_order` |
| Percent without a cap | `coupons_percent_shape` CHECK |
| An unbounded shareable code | `coupons_bounded` CHECK (limit or budget required) |
| Client-chosen discount | `place_order` recomputes and refuses a claim off by more than ₹0.01 |

## 5. Owner-side validation

### 5.1 Fields

| Field | Rule (server-checked; the form mirrors it) | Error code |
|---|---|---|
| `title` | 3–60 characters | `OFFER_INVALID: title` |
| `description` | ≤ 160 characters, optional | `OFFER_INVALID: description` |
| `discount_type` | `percent` or `flat` (5b: `bogo`) | `OFFER_INVALID: discount_type` |
| `percent` | integer 1–50 | `OFFER_INVALID: discount_value` |
| `flat value` | whole rupees, ₹10 to the restaurant ceiling | `OFFER_INVALID: discount_value` |
| `cap` (percent, required) | whole rupees, ₹10 to the ceiling | `OFFER_INVALID: max_discount` |
| `min_subtotal` | ₹50–₹5,000 and greater than the flat value or the cap | `OFFER_INVALID: min_subtotal` |
| `starts_at` | ≥ now − 5 minutes (form default: now) | `OFFER_INVALID: starts_at` |
| `ends_at` | required; > `starts_at`; at most 90 days after `starts_at` (RD27) | `OFFER_INVALID: ends_at` |
| `active_days` | subset of 0–6, or empty for every day | `OFFER_INVALID: active_days` |
| `daily_start` / `daily_end` | both or neither; not equal; may wrap past midnight | `OFFER_INVALID: daily_window` |
| `audience` | `everyone` or `new_to_restaurant` (RD25) | `OFFER_INVALID: audience` |
| `per_customer_limit` | 1–10 (forced to 1 for `new_to_restaurant`) | `OFFER_INVALID: per_customer_limit` |
| `total_limit` / `budget_rupees` | at least one; limit 1–10,000; budget ₹100–₹1,00,000 | `OFFER_INVALID: limits` |
| `code` | §5.2 | `OFFER_INVALID: code`, `OFFER_CODE_TAKEN:` |
| `show_in_offers` | boolean (default true) | — |

### 5.2 Codes (RD26)

- 4–16 characters after normalisation (`private.normalise_coupon_code()`: letters and digits only, upper-case). "pizza-50" is stored as `PIZZA50`; customers may type it in any case, with spaces or dashes.
- Unique across all of RedLotus (`coupon_codes.code UNIQUE`). A taken code returns `OFFER_CODE_TAKEN:` with a suggestion.
- Reserved for RedLotus: codes starting with `RL` or `REDLOTUS` (owners cannot impersonate platform offers).
- "Generate a code" uses `private.new_coupon_code(8)`.
- At most 20 create or code-change attempts per restaurant per hour (`OFFER_RATE_LIMITED:`), recorded in `restaurant_offer_events`. A refusal is returned as a JSON result rather than raised, so the attempt record survives (the same reasoning as `coupon_lookups`). Guessing existing secret codes this way is not practical: batch and personal codes are 8 random characters from a 31-character alphabet (027 §9.3).

### 5.3 Per-restaurant limits (`restaurant_offer_settings`, RD27)

| Setting | Default | Who changes it |
|---|---|---|
| `offers_enabled` | `false` until Ankit switches it on after the terms are accepted | Ankit (Dashboard) |
| `max_active_offers` (Scheduled + Active + Paused + Sold out) | 3 | Ankit |
| `max_discount_per_order` | ₹200 (never above ₹500) | Ankit |
| `terms_version`, `terms_accepted_at`, `terms_accepted_by` | NULL until accepted | Owner (RPC) |

Only one `new_to_restaurant` offer may be live at a time per restaurant (§8.3).

### 5.4 Editing after the first use (FR-5.8)

"First use" = any order, of any status, that carries the coupon. Customers have seen those terms, and reports must describe one set of terms.

| Field | Before first use | After first use |
|---|---|---|
| Title, description, listing | editable | editable |
| Pause / resume | yes | yes |
| `starts_at` | editable (not in the past) | locked |
| `ends_at` | editable | may be extended or brought forward, never before now |
| Weekdays, daily hours | editable | editable (only changes when it can be used) |
| Type, value, cap, minimum, audience, code, dishes (5b) | editable | **locked** — "Duplicate" creates a new offer with the old values prefilled |
| `per_customer_limit` | editable | may only increase |
| `total_limit`, `budget_rupees` | editable | may not go below what live orders already use |

Locked edits return `OFFER_LOCKED: <field>`. Every edit runs under the coupon-row lock, so it serialises with redemptions.

## 6. Funding and settlement

### 6.1 Who pays (RD22)

| Option | Restaurant pays | RedLotus pays | Note |
|---|---|---|---|
| A | the whole offer discount | nothing | When the festival discount is live, RedLotus saves the festival amount at the restaurant's expense |
| **B (recommended)** | `max(0, offer discount − auto_discount_forgone)` | the festival amount the order would have had anyway | Fair in festival periods; identical to A on days without a festival discount |

### 6.2 Commission base (RD23)

| Option | Commission on |
|---|---|
| A | the pre-discount subtotal (today's rule) |
| **B (recommended)** | `subtotal − restaurant_funded_discount` (not charged on what the restaurant gave away) |

Worked examples for all four combinations: [06 §4.3](06-financial-overview-technical-design.md).

### 6.3 Budget basis

For a restaurant offer, `budget_rupees` is the **restaurant's** spending limit, so the engine counts `Σ restaurant_funded_discount` over live orders instead of `Σ discount_amount`. Both places that read the budget (`private.coupon_status` and the overshoot check in `place_order`) branch on `funded_by`. RedLotus-funded coupons are unchanged.

### 6.4 `place_order` v6 (same 13-argument signature)

`CREATE OR REPLACE` with the **same signature** (no DROP, no client change, no stale-bundle issue). Differences from v5, all inside the existing coupon branch:

```sql
-- illustrative fragments
-- (g2) after private.coupon_status(...) = 'ok' and the min_subtotal check:
v_server_discount := CASE
  WHEN v_coupon.discount_type = 'bogo' OR v_coupon.applies_to = 'items'          -- Phase 5b
    THEN (private.coupon_item_discount(v_coupon, p_items)).discount
  ELSE (private.coupon_amounts(v_coupon, v_server_subtotal, 0)).item_discount
END;

-- (i2) budget, on the funded basis:
SELECT coalesce(sum(CASE WHEN v_coupon.funded_by = 'restaurant'
                         THEN o.restaurant_funded_discount ELSE o.discount_amount END), 0)
INTO v_spent FROM public.orders o
WHERE o.coupon_id = v_coupon.id AND o.status NOT IN ('declined', 'expired', 'cancelled');

-- (k) the restaurant's share (RD22-B shown):
v_restaurant_share := CASE WHEN v_uses_coupon AND v_coupon.funded_by = 'restaurant'
                           THEN greatest(0, v_server_discount - v_auto_forgone) ELSE 0 END;
-- inserted as orders.restaurant_funded_discount

-- (l) commission (RD23-B shown):
v_commission_base := v_server_subtotal - v_restaurant_share;
v_commission      := round(v_commission_base * v_commission_pct / 100.0, 2);
-- inserted with order_commissions.commission_base = v_commission_base
```

`v_server_discount` here is the item discount only (restaurant offers never waive delivery, so the waiver is always 0 for them).

### 6.5 Effects elsewhere

| Surface | Change |
|---|---|
| `order_settlement` | `restaurant_payout = items_subtotal − commission − restaurant_funded_discount` (06 §8.2); identity stays exact |
| `private.coupon_performance` | Adds restaurant share and RedLotus share columns |
| Owner live ticket | "Your offer −₹X" line under Order value (RD29) |
| Owner new-order push | Unchanged (order value) |
| Customer receipt | Unchanged discount line; optional "Offer from <restaurant>" |
| `menuValue()`, `orderValueLabel()`, `recalculate_order_total()` | Unchanged — the discount still lives in `discount_amount` |

## 7. Time windows and states

- Owners enter IST dates and times; the RPC converts with `AT TIME ZONE 'Asia/Kolkata'` and stores `timestamptz` (existing columns).
- The window is half-open: usable from `starts_at` inclusive to `ends_at` exclusive. An order placed at 23:59:59 on the last day is in; at 00:00:00 the next day it is `expired`.
- Weekdays and daily hours are evaluated in IST by the existing engine; a window past midnight (22:00 → 02:00) belongs to the weekday on which the order is placed (existing rule: a Friday-night window needs both Friday and Saturday).
- **Expired offers never apply to new orders**: `place_order` re-runs `private.coupon_status()` under the coupon-row lock at placement time. An order placed before expiry keeps its discount even if accepted after expiry (snapshot).
- A customer who previewed an offer before it expired and taps Place order after gets `COUPON_INVALID: expired`; checkout drops the coupon, re-prices and asks again (existing flow).

## 8. First-order offers

### 8.1 Definition (RD25)

`audience = 'new_to_restaurant'`: the customer has **no live order at this restaurant** — no order in `pending`, `accepted`, `preparing`, `out_for_delivery` or `completed` — matched by account **or** by the last 10 digits of the phone.

| Situation | Eligible? |
|---|---|
| Never ordered here | Yes |
| Only declined / expired / cancelled orders here | Yes (failed orders don't count, the existing "live order" rule) |
| An order here is pending right now | No (it would become a second "first" order) |
| A delivered order here | No |
| Orders only at other restaurants | Yes |
| A second account on the same phone with an order here | No (phone match) |
| A different phone and account (a second SIM) | Yes — undetectable; bounded by budgets and limits (`coupons_and_promo_codes_plan.md` §9.4) |

The existing `new_customers` audience (new to RedLotus) stays available for RedLotus coupons; restaurants are offered "Everyone" and "New to my restaurant".

### 8.2 Server-side check

```sql
-- illustrative addition to private.coupon_status(), after the existing audience checks
IF p_user IS NOT NULL AND c.audience = 'new_to_restaurant' AND EXISTS (
     SELECT 1 FROM public.orders o
     WHERE o.restaurant_id = c.owner_restaurant_id
       AND o.status NOT IN ('declined', 'expired', 'cancelled')
       AND (o.customer_id = p_user
            OR (length(v_phone10) = 10
                AND right(regexp_replace(o.customer_phone, '\D', '', 'g'), 10) = v_phone10))) THEN
  RETURN 'new_to_restaurant_only';
END IF;
```

The phone expression matches `idx_orders_customer_phone10` (built-in functions only, per the 027 rule). The new status `new_to_restaurant_only` is added to the client's `CouponServerStatus` union and `couponMessage()` ("This offer is for your first order at <restaurant>"). Bundles without the update show their generic coupon message.

### 8.3 Concurrency

- Two orders by the **same account**: `place_order` locks the caller's `users` row when a coupon is used, so they run one after the other; the second sees the first.
- Two accounts on the **same phone**, same offer: both lock the same `coupons` row; the second waits, then sees the first order (committed) and gets `new_to_restaurant_only`.
- Two different first-order offers at one restaurant would take different coupon locks, so **only one `new_to_restaurant` offer may be live per restaurant** (owner RPC rule).
- Repeat use: `per_customer_limit = 1` (forced), counted on live orders by account or phone.

## 9. Buy One Get One (Phase 5b)

### 9.1 Why it needs real engine changes

Today a coupon only takes rupees off the whole order (`coupon_amounts` sees the subtotal, not the cart), `preview_coupon` does not receive the cart, and `order_items.unit_price` has `CHECK (> 0)`, so a ₹0 "free" line is impossible. BOGO needs dish eligibility, a cart-aware calculation on both client and server, and a way to show which units were free.

### 9.2 Data model

| Object | Purpose |
|---|---|
| `coupons.discount_type` adds `'bogo'` | The type |
| `coupons.bogo_same_item_only boolean` | Pair only identical dishes (default) or any eligible dishes |
| `coupons.max_free_units smallint` (1–10) | Most free units per order |
| `coupons.max_discount` (required for BOGO) | Rupee cap; inherits the ₹500 ceiling and the restaurant ceiling |
| `coupon_menu_items (coupon_id, menu_item_id)` | Eligible dishes; a trigger checks each dish belongs to the coupon's restaurant |
| `order_items.free_quantity` (0 ≤ x ≤ quantity) | How many units of the line were free; written only by `place_order` |

### 9.3 Calculation (server `private.coupon_item_discount()`, client mirror `bogoDiscount()`)

Prices come from `menu_items.price` on the server (never from the client).

**Same dish only (default):**

```
for each eligible line: free = floor(quantity / 2)
take free units from the most expensive lines first, up to max_free_units
discount = least(Σ price of free units, max_discount)
```

**Any eligible dishes ("of equal or lesser value"):**

```
list every eligible unit, sort by price descending (ties by menu_item_id)
the 2nd, 4th, 6th … units are free (the cheaper unit of each pair)
keep the first max_free_units of them
discount = least(Σ their prices, max_discount)
```

| Example (eligible: Margherita ₹199, Farmhouse ₹299; max 2 free; cap ₹400) | Same dish only | Any eligible |
|---|---|---|
| 3 × Margherita, 1 × Farmhouse | 1 free Margherita → **₹199** | units 299, 199, 199, 199 → free 199 + 199 → **₹398** |
| 1 × Margherita, 1 × Farmhouse | nothing free → `COUPON_INVALID: no_saving` | free 199 → **₹199** |
| 4 × Farmhouse | 2 free → ₹598 → capped **₹400** | same → **₹400** |

When the rupee cap binds, `free_quantity` still records the units chosen as free and the receipt says "Buy 1 get 1 (up to ₹400 off)".

### 9.4 Rules

| Question | Rule |
|---|---|
| Eligible products | Dishes listed in `coupon_menu_items`, all from the offer's restaurant, available at order time |
| Eligible quantities | Pairs of eligible units |
| Same vs different dish | `bogo_same_item_only` |
| Maximum free | `max_free_units` and `max_discount` |
| Several pairs | Yes, up to the maximum |
| With other discounts | Never: one offer per order, never with the festival discount (the customer keeps whichever saves more) |
| Minimum order | `min_subtotal` on the full item subtotal; at least one free unit, else `no_saving` |
| Cart validation | `place_order` recomputes from `p_items` and refuses a client claim off by more than ₹0.01 (`PRICING_MISMATCH:`) |
| Cancellation | A failed order releases the use; nothing to refund (COD) |
| Refunds | Not applicable in v1; a future partial refund would have to reverse `free_quantity` units first |
| Analytics | Free units count in quantity sold; item sales stay at list price (gross); the free value is reported separately |
| Old app versions | `parseCouponOffer()` rejects an unknown discount type, so bundles without BOGO support simply do not show BOGO offers |

### 9.5 Client changes for BOGO

`preview_coupon` / `list_offers` payloads gain `eligible_menu_item_ids`, `bogo_same_item_only`, `max_free_units`; `src/lib/coupons.ts` gains `bogoDiscount(lines, rules)` mirrored with the SQL (same tests on both sides, like `couponAmounts`); `computeCartPricing` passes cart lines when the coupon is BOGO; the receipt and `billLines.ts` show "Buy 1 get 1 −₹X"; the owner ticket shows "2 × Margherita (1 free)".

### 9.6 Dish-restricted percent and flat offers (Phase 5b)

`coupons.applies_to` (`order` default, or `items`) with `coupon_menu_items`: the discount is computed on the eligible dishes' subtotal, and `min_subtotal` applies to that eligible subtotal ("20 % off pizzas up to ₹80 when pizzas total ₹300+"). It uses the same cart-aware machinery as BOGO, which is why both are 5b.

## 10. Coupon lifecycle and redemption flow

```
Owner                 Owner RPCs                    Customer app                 Database
  │ create offer ───► owner_create_offer() ──insert coupons + coupon_codes + event──► coupons
  │                                                     │
  │                   list_offers(restaurant) ◄──────── checkout sheet / Offers page / menu card
  │                                                     │ tap offer
  │                   preview_coupon(code, restaurant) ◄┤ ── records coupon_lookups + coupon_appliers
  │                                                     │ checkout prices it (couponAmounts / bogoDiscount)
  │                                                     │ Place order
  │                   place_order(…, p_coupon_code) ◄───┘
  │                     lock users row → lock coupons row → coupon_status (incl. new_to_restaurant,
  │                     offers_enabled, budget basis) → min_subtotal → discount → claims ±₹0.01
  │                     → insert order (discount_amount, coupon_*, restaurant_funded_discount)
  │                     → order_commissions (commission_base)
  │ ◄── order rings (Realtime) with "Your offer −₹X"
  │ accept / prepare / deliver ──► status = completed   ══► successful redemption
  │ or decline / expiry / customer cancel                ══► failed: use released automatically
```

## 11. Campaign performance

### 11.1 Metrics

| Metric | Definition | Source |
|---|---|---|
| Offers created | Restaurant's coupons (archived included) | `coupons.owner_restaurant_id` |
| Active offers | State Active now (§3.3) | derived |
| **Customers who applied** | Distinct customers who looked up the code and found it (any eligibility result) | `coupon_appliers` (new) |
| Eligible appliers | Of those, the ones whose latest lookup was `ok` | `coupon_appliers.last_status` |
| **Orders placed with the offer** (redemptions) | Orders with `coupon_id` = the offer, any status | `orders` |
| **Successful redemptions** | … with `status = 'completed'` | `orders` |
| Failed | … `declined`, `expired`, `cancelled` (use released) | `orders` |
| In progress | the rest | `orders` |
| Offer sales | Σ order value of successful redemptions | `orders` |
| Discount given | Σ `discount_amount` of successful redemptions | `orders` |
| Your share / RedLotus share | Σ `restaurant_funded_discount` / the rest | `orders` |
| AOV with the offer | Offer sales ÷ successful redemptions | |
| **Redemption rate** | Successful redemptions ÷ customers who applied × 100 (`NULL` when 0) | |
| New customers won | Successful redemptions that were the customer's first completed order at this restaurant (account or phone) | `orders` |
| Budget used / left, uses / limit | Live orders, on the restaurant-share basis | `orders`, `coupons` |

**Attribution.** An order belongs to an offer only if it carries that offer's `coupon_id` (the customer applied the code). There is no view-through or influence attribution, and an order can belong to at most one offer. A cancelled, declined or expired order is never counted as a successful redemption; it appears only under Failed.

### 11.2 Why `coupon_appliers`

`coupon_lookups` is pruned after two days (by `preview_coupon` per caller, and daily by `coupon-jobs`), so it cannot answer "how many customers applied this code during the campaign". `preview_coupon` gains one statement:

```sql
-- illustrative, inside preview_coupon after a found code
INSERT INTO public.coupon_appliers AS a (coupon_id, user_id, first_applied_at, last_applied_at, last_status)
VALUES (v_c.id, v_uid, now(), now(), v_status)
ON CONFLICT (coupon_id, user_id)
DO UPDATE SET last_applied_at = excluded.last_applied_at, last_status = excluded.last_status;
```

One row per customer per coupon, no client grant, read only through the owner performance RPC (counts only, never identities).

### 11.3 Performance query (illustrative)

```sql
WITH c AS (
  SELECT * FROM public.coupons
  WHERE owner_restaurant_id = v_rid AND (p_coupon_id IS NULL OR id = p_coupon_id)
), o AS (
  SELECT o.*, o.total_amount + o.discount_amount - o.delivery_fee
               - o.platform_fee - o.surge_fee AS order_value
  FROM public.orders o JOIN c ON c.id = o.coupon_id
  WHERE o.restaurant_id = v_rid
    AND o.created_at >= v_from AND o.created_at < v_to
)
SELECT c.id,
  (SELECT count(*) FROM public.coupon_appliers a WHERE a.coupon_id = c.id
     AND a.first_applied_at >= v_from AND a.first_applied_at < v_to)            AS applied,
  count(o.id)                                                                    AS placed,
  count(o.id) FILTER (WHERE o.status = 'completed')                              AS successful,
  count(o.id) FILTER (WHERE o.status IN ('declined','expired','cancelled'))      AS failed,
  coalesce(sum(o.order_value) FILTER (WHERE o.status = 'completed'), 0)          AS offer_sales,
  coalesce(sum(o.discount_amount) FILTER (WHERE o.status = 'completed'), 0)      AS discount_given,
  coalesce(sum(o.restaurant_funded_discount) FILTER (WHERE o.status = 'completed'), 0) AS your_share
FROM c LEFT JOIN o ON o.coupon_id = c.id
GROUP BY c.id;
-- plus new customers won (first completed order at this restaurant per customer/phone)
-- and budget / uses on live orders (all time, not period-limited)
```

Uses the existing partial index `idx_orders_coupon` and `orders (restaurant_id, created_at)`. Offers per restaurant are few, so this is cheap.

## 12. Business rules

| Rule | Decision |
|---|---|
| Combine several offers | No. One offer (coupon) per order |
| Combine with the festival discount | No. The customer keeps the bigger saving (existing checkout logic) |
| Combine with a RedLotus coupon | No (one coupon per order) |
| Restrict to dishes | Phase 5b (`applies_to = 'items'`, BOGO) |
| Limit by customer | `per_customer_limit` (account or phone); audience |
| Overall limits | `total_limit` and/or `budget_rupees` (one required) |
| Code uniqueness | Global, normalised, case-insensitive; RedLotus prefixes reserved |
| Eligibility order | Existing order (`not_found → not_eligible → verify_phone → … → wrong_restaurant → audience → used → sold_out → ok`) with `new_to_restaurant_only` beside the other audience checks and "switched off by RedLotus" reported as `unavailable` |
| Concurrent redemption | Coupon-row lock + counts after the lock (existing) |
| Calculation order | §4.1 |
| Refunds | None (COD); a failed order releases the use |
| Editing | §5.4 |
| Who can create | Owners of a restaurant with `offers_enabled` and current terms accepted |
| Moderation | Live immediately within the limits; Ankit can pause any offer or switch a restaurant off (RD28) |

### 12.1 Abuse protection

| Abuse | Protection |
|---|---|
| Owner uses their own offer | 026 guard reused: owners, admins, and anyone on the restaurant's or owner's phone are `not_eligible` |
| Owner creates a giant discount by mistake | Restaurant ceiling, ₹500 ceiling, percent ≤ 50, budget or limit required, 90-day maximum |
| Owner exploits RedLotus's festival funding with a friend's orders | RD22-B makes the restaurant pay only above the festival amount — a fake order still costs the friend the food and the restaurant its share |
| Customer shares a first-order offer across accounts | Phone match; one number = one account since phone-OTP login |
| Code guessing | Preview-before-place rule; 10 misses / hour; owner code-attempt rate limit |
| Owner probes others' codes via create | 20 attempts / hour; random secret codes are 8 of 31 characters |
| Too many offers | `max_active_offers` |
| Overspend | Budget checked under lock, including pending orders |

### 12.2 Essential now vs deferred

| Phase 5a (first release) | Phase 5b | Later |
|---|---|---|
| Restaurant-funded percent and flat order offers; minimum order; dates, weekdays, hours; Everyone / New to my restaurant; per-customer, total and budget limits; owner-chosen or generated codes; listing; pause, resume, archive, duplicate; terms and kill switch; settlement and earnings deduction; ticket line; campaign performance; `coupon_appliers`; audit | BOGO; dish-restricted percent / flat; `free_quantity` on tickets and receipts | Co-funded offers with custom splits; automatic code-less offers; auto-apply the best offer; "returning to my restaurant" audience; budget alerts; owner push campaigns; approval workflow; offer A/B tests |

## 13. Database and API summary

| Object | Change | Phase |
|---|---|---|
| `coupons` | + `funded_by`, `owner_restaurant_id`, `created_by`, `archived_at`; audience + `new_to_restaurant`; CHECKs | 5a |
| `coupons` | + `bogo` type, `bogo_same_item_only`, `max_free_units`, `applies_to` | 5b |
| `orders` | + `restaurant_funded_discount` | 5a |
| `order_commissions` | + `commission_base` | 5a |
| `order_items` | + `free_quantity` | 5b |
| `restaurant_offer_settings`, `coupon_appliers`, `restaurant_offer_events` | new | 5a |
| `coupon_menu_items` | new | 5b |
| `private.coupon_status`, `private.coupon_payload`, `preview_coupon`, `place_order` (same signature), `order_settlement`, `private.coupon_performance` | changed | 5a (5b for BOGO parts) |
| `owner_offer_settings`, `owner_accept_offer_terms`, `owner_list_offers`, `owner_get_offer`, `owner_create_offer`, `owner_update_offer`, `owner_set_offer_active`, `owner_archive_offer`, `owner_offer_performance` | new RPCs | 5a |

Details: [08](08-database-schema-design.md), [09](09-api-and-service-specification.md).

## 14. Frontend

Owner pages (`/dashboard/offers`, `/dashboard/offers/new`, `/dashboard/offers/:id`): terms screen, offers list by state, editor with live customer preview and a worked example, offer details with performance. Layouts in [11 §7](11-ui-ux-design-specification.md).

Customer side (5a): no required change. Restaurant offers already flow through `list_offers` and `preview_coupon` into the checkout sheet, the Offers page and the menu chips. Optional: "Offer from <restaurant>" copy, and the `new_to_restaurant_only` message. 5b adds the BOGO pricing mirror and receipt lines.

## 15. Error handling

| Code | Meaning | Owner copy |
|---|---|---|
| `NOT_RESTAURANT_OWNER:` | Caller has no restaurant | `OnboardingIncomplete` |
| `OFFERS_DISABLED:` | `offers_enabled = false` | "Offers are switched off for your restaurant. Contact RedLotus." |
| `TERMS_REQUIRED:` | Terms not accepted or outdated | Terms screen |
| `OFFER_INVALID: <field>` | Validation | Message on the field |
| `OFFER_LOCKED: <field>` | Edit after first use | "This can't change after customers have used the offer. Duplicate it instead." |
| `OFFER_LIMIT_REACHED:` | `max_active_offers` reached or a second first-order offer | "You can run up to 3 offers at a time." |
| `OFFER_CODE_TAKEN:` | Code exists | "That code is taken. Try PIZZA50B." |
| `OFFER_RATE_LIMITED:` | Too many attempts | "Too many tries. Try again in an hour." |
| `OFFER_NOT_FOUND:` | Not this restaurant's offer | "Offer not found." |

Customer side keeps `COUPON_INVALID: <status>`, with the new status `new_to_restaurant_only`.

## 16. Key tests

Full list in [12](12-testing-strategy.md): the four funding examples; `new_to_restaurant` with failed orders, a pending order, a same-phone second account, and two simultaneous first orders; expiry at the exact boundary; budget on the restaurant-share basis with a pending order; editing locks; owner self-use refused; offers switched off mid-checkout; BOGO pairing, caps and `no_saving`; reconciliation of offer orders through `order_settlement`.
