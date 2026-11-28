# 08 — Database Schema Design

> **Documentation only. Nothing in this file is a migration.** SQL blocks are illustrative; they show intent, names and constraints for review. When implementation is approved, each phase gets its own migration file plus `supabase/ops/<n>_verify.sql`, `<n>_e2e.sql` and `<n>_rollback.sql`, following migrations 022–033.

## 1. Conventions every change follows

1. **Explicit privileges (023, 024).** Every new table: `ENABLE ROW LEVEL SECURITY`, `REVOKE ALL … FROM PUBLIC, anon, authenticated`, then only the grants listed here, plus `GRANT ALL … TO service_role`. Every new function: `REVOKE ALL ON FUNCTION … FROM PUBLIC, anon` (and `authenticated` unless it is a client RPC), then `GRANT EXECUTE` to the intended role. Preview branches start with restricted privileges, so a missing grant shows up as `42501` there.
2. **Client-written columns need their own column grant.** None of the new columns is client-written; all are written by triggers or SECURITY DEFINER functions.
3. **SECURITY DEFINER functions** pin `SET search_path = ''` and schema-qualify everything (026 hardening).
4. **Never reference a `private` function from an index, CHECK or default on a table clients write** (027 lesson). Triggers may call `private` functions only when the trigger function itself is SECURITY DEFINER (the 028 pattern).
5. **Snapshots are immutable** once written (014 / 030 pattern: silently restored on a later UPDATE).
6. **No guessed backfills** (030 / FS16): historical rows stay NULL where the value was never recorded.
7. **Migration numbers.** `034` is reserved for phone-OTP Phase 5 (CLAUDE.md). These phases are proposed as `035`–`039`; final numbers are assigned in merge order.

## 2. Database impact analysis

| Feature | Existing tables used | New tables | Modified tables / views | Database changes |
|---|---|---|---|---|
| **Order Management** | `orders`, `order_items`, `menu_items`, `restaurants`, `users` | `order_cancellation_reasons`, `order_status_events` | `orders` (+3 columns) | Closing stamps and actor via trigger; audit trigger; `decline_order()` RPC; expiry check on accept; optional admin cancel transition; 2 indexes |
| **Sales Analytics** | `orders`, `order_items`, `menu_items` | none | `order_items` (+`item_name`, optional `item_is_veg`) | Snapshot trigger + backfill; 2 read RPCs; 1 private helper (`resolve_owner_period`; `caller_restaurant_id` arrives in Phase 1); 1 index |
| **Menu UI** | `menu_items`, `menu_item_stats`, `restaurants` | none | none | **None** |
| **Financial Overview** | `orders`, `order_items`, `order_commissions`, `restaurant_commissions` | none | view `order_settlement` (+`has_commission_snapshot`) | 2 read RPCs (SECURITY DEFINER) |
| **Offers & Promotions** | `coupons`, `coupon_codes`, `coupon_lookups`, `orders`, `order_commissions`, `restaurants`, `menu_items` | `restaurant_offer_settings`, `coupon_appliers`, `restaurant_offer_events`; 5b: `coupon_menu_items` | `coupons` (+4 columns, audience value, CHECKs; 5b: +4), `orders` (+`restaurant_funded_discount`), `order_commissions` (+`commission_base`), `order_items` (5b: +`free_quantity`), view `order_settlement` (payout) | Engine changes (`coupon_status`, `coupon_payload`, `preview_coupon`, `place_order` with the same signature); 9 owner RPCs; private reports updated |

## 3. Proposed tables and columns

Each table lists: column, type, nullable, default, foreign key, unique, check, index, RLS.

### 3.1 `orders` — closing metadata (Phase 1)

| Column | Type | Null | Default | FK | Unique | Check | Index | RLS / grants |
|---|---|---|---|---|---|---|---|---|
| `closed_at` | `timestamptz` | yes | — | — | — | `closed_at IS NULL OR status IN ('completed','declined','expired','cancelled')` | — | Existing `orders` SELECT policies and table grant; **no** client write grant (trigger-written) |
| `closed_by` | `text` | yes | — | — | — | `closed_by IN ('restaurant','customer','admin','system')`; NULL unless terminal | — | same |
| `close_reason_code` | `text` | yes | — | → `order_cancellation_reasons(code)` `ON UPDATE RESTRICT ON DELETE RESTRICT` (codes never change; a cascade would fight the immutability trigger) | — | `close_reason_code IS NULL OR status IN ('declined','expired','cancelled')` | — | same |

```sql
-- ILLUSTRATIVE — NOT A MIGRATION
ALTER TABLE public.orders
  ADD COLUMN closed_at         timestamptz,
  ADD COLUMN closed_by         text,
  ADD COLUMN close_reason_code text REFERENCES public.order_cancellation_reasons(code)
                                    ON UPDATE RESTRICT ON DELETE RESTRICT,
  ADD CONSTRAINT orders_closed_at_terminal CHECK (
    closed_at IS NULL OR status IN ('completed','declined','expired','cancelled')),
  ADD CONSTRAINT orders_closed_by_values CHECK (
    closed_by IS NULL OR (closed_by IN ('restaurant','customer','admin','system')
                          AND status IN ('completed','declined','expired','cancelled'))),
  ADD CONSTRAINT orders_close_reason_unfulfilled CHECK (
    close_reason_code IS NULL OR status IN ('declined','expired','cancelled'));
-- No backfill: pre-feature orders keep NULL (reports fall back to the status, 03 §7.3).
```

### 3.2 `order_cancellation_reasons` (Phase 1)

| Column | Type | Null | Default | FK | Unique | Check |
|---|---|---|---|---|---|---|
| `code` | `text` | no | — | — | **PK** | `code ~ '^[a-z_]{3,40}$'` |
| `actor` | `text` | no | — | — | — | `IN ('restaurant','admin','system','customer')` |
| `owner_label` | `text` | no | — | — | — | `length BETWEEN 2 AND 60` |
| `customer_message` | `text` | yes | — | — | — | `length <= 160` |
| `requires_note` | `boolean` | no | `false` | — | — | — |
| `sort_order` | `smallint` | no | `0` | — | — | — |
| `active` | `boolean` | no | `true` | — | — | — |
| `created_at`, `updated_at` | `timestamptz` | no | `now()` | — | — | `set_updated_at` trigger |

- **Index:** the primary key only (a dozen rows).
- **RLS:** enabled; policy `order_cancellation_reasons_read FOR SELECT TO authenticated USING (true)`; `GRANT SELECT TO authenticated`; `GRANT ALL TO service_role`; no `anon` access; writes only from the Dashboard.
- **Seed:** the 12 rows in [03 §7.1](03-order-management-technical-design.md) (RD6). Rows are retired with `active = false`, never deleted (orders reference them).

### 3.3 `order_status_events` (Phase 1)

| Column | Type | Null | Default | FK | Check |
|---|---|---|---|---|---|
| `id` | `bigint` | no | `GENERATED ALWAYS AS IDENTITY` | **PK** | — |
| `order_id` | `uuid` | no | — | → `orders(id) ON DELETE CASCADE` | — |
| `restaurant_id` | `uuid` | no | — | → `restaurants(id)` | — |
| `from_status` | `order_status` | yes | — | — | NULL only for the insert event |
| `to_status` | `order_status` | no | — | — | — |
| `actor_role` | `text` | no | — | — | `IN ('customer','restaurant','admin','system')` |
| `actor_id` | `uuid` | yes | — | none (audit must not depend on user rows) | — |
| `reason_code` | `text` | yes | — | none (audit rows are immutable history) | — |
| `created_at` | `timestamptz` | no | `now()` | — | — |

- **Indexes:** `(order_id, created_at)`, `(restaurant_id, created_at DESC)`.
- **RLS:** enabled, **no policies**, no client grant; `service_role` only. Owners see timelines from the stamps on `orders`.
- **Size:** about 5 rows per order; no retention limit needed at current volume.

### 3.4 `order_items` — dish snapshot (Phase 2, RD16)

| Column | Type | Null | Default | FK | Check | RLS / grants |
|---|---|---|---|---|---|---|
| `item_name` | `text` | **no** (after backfill) | — (trigger-set) | — | `length(item_name) > 0` | Existing `order_items` SELECT policies; no client write (025: no client INSERT; no UPDATE grant) |
| `item_is_veg` (optional) | `boolean` | yes | — (trigger-set) | — | — | same |

```sql
-- ILLUSTRATIVE — NOT A MIGRATION
ALTER TABLE public.order_items ADD COLUMN item_name text, ADD COLUMN item_is_veg boolean;

UPDATE public.order_items oi                       -- best available: today's names
   SET item_name = mi.name, item_is_veg = mi.is_veg
  FROM public.menu_items mi
 WHERE mi.id = oi.menu_item_id AND oi.item_name IS NULL;

ALTER TABLE public.order_items
  ALTER COLUMN item_name SET NOT NULL,
  ADD CONSTRAINT order_items_item_name_present CHECK (length(item_name) > 0);

-- BEFORE INSERT trigger private.snapshot_order_item() (SECURITY DEFINER) copies
-- menu_items.name / is_veg into the new row; place_order needs no change.
```

### 3.5 View `order_settlement` (Phase 4; Phase 5 redefines one column)

Append-only change through `CREATE OR REPLACE VIEW` (existing columns keep their names, order and types; new columns go at the end):

| Column | Phase | Expression |
|---|---|---|
| `has_commission_snapshot` (new, last) | 4 | `oc.order_id IS NOT NULL` |
| `restaurant_funded_discount` (new, last) | 5a | `o.restaurant_funded_discount` |
| `restaurant_payout` (same name and type, new expression) | 5a | `items.subtotal − coalesce(oc.commission_amount, 0) − o.restaurant_funded_discount` |
| `redlotus_gross` (same, follows automatically) | 5a | `o.total_amount − restaurant_payout` |

Stays `WITH (security_invoker = true)` and revoked from `PUBLIC`, `anon`, `authenticated`.

### 3.6 `coupons` — restaurant-owned offers (Phase 5a)

| Column | Type | Null | Default | FK | Check | Index |
|---|---|---|---|---|---|---|
| `funded_by` | `text` | no | `'redlotus'` | — | `IN ('redlotus','restaurant')` | — |
| `owner_restaurant_id` | `uuid` | yes | — | → `restaurants(id) ON DELETE RESTRICT` | see shape CHECK | partial `(owner_restaurant_id) WHERE owner_restaurant_id IS NOT NULL` |
| `created_by` | `uuid` | yes | — | → `users(id)` | — | — |
| `archived_at` | `timestamptz` | yes | — | — | `archived_at IS NULL OR NOT active` | — |
| `audience` (existing) | `text` | no | `'everyone'` | — | **replaced:** `IN ('everyone','new_customers','returning_customers','new_to_restaurant')` | — |

```sql
-- ILLUSTRATIVE — NOT A MIGRATION
ALTER TABLE public.coupons
  ADD COLUMN funded_by           text NOT NULL DEFAULT 'redlotus',
  ADD COLUMN owner_restaurant_id uuid REFERENCES public.restaurants(id) ON DELETE RESTRICT,
  ADD COLUMN created_by          uuid REFERENCES public.users(id),
  ADD COLUMN archived_at         timestamptz,
  ADD CONSTRAINT coupons_funded_by_values CHECK (funded_by IN ('redlotus','restaurant')),
  ADD CONSTRAINT coupons_restaurant_offer_shape CHECK (
       (funded_by = 'redlotus'   AND owner_restaurant_id IS NULL)
    OR (funded_by = 'restaurant' AND owner_restaurant_id IS NOT NULL
        AND kind = 'public'
        AND restaurant_ids = ARRAY[owner_restaurant_id]
        AND discount_type IN ('percent','flat')          -- 5b adds 'bogo'
        AND ends_at IS NOT NULL)),
  ADD CONSTRAINT coupons_archived_inactive CHECK (archived_at IS NULL OR NOT active);

-- The 027 audience CHECK was declared inline (auto-named): drop it by lookup in
-- pg_constraint (the 022 technique) and re-add it with the new value, plus:
ALTER TABLE public.coupons ADD CONSTRAINT coupons_new_to_restaurant_shape CHECK (
  audience <> 'new_to_restaurant' OR (funded_by = 'restaurant' AND per_customer_limit = 1));

CREATE INDEX idx_coupons_owner_restaurant
  ON public.coupons (owner_restaurant_id) WHERE owner_restaurant_id IS NOT NULL;
```

**RLS / grants:** unchanged — RLS on, no policies, no client grant. Owners reach their offers only through the owner RPCs (09).

All existing 027 CHECKs (`coupons_percent_shape`, `coupons_flat_shape`, `coupons_whole_rupees`, `coupons_ceiling`, `coupons_bounded`, `coupons_window`, `coupons_daily_window`) apply to restaurant offers unchanged.

### 3.7 `orders.restaurant_funded_discount` and `order_commissions.commission_base` (Phase 5a)

| Table.column | Type | Null | Default | Check | RLS / grants |
|---|---|---|---|---|---|
| `orders.restaurant_funded_discount` | `numeric(10,2)` | no | `0` | `>= 0`; `<= discount_amount`; `coupon_id IS NOT NULL OR restaurant_funded_discount = 0` | Readable through the existing `orders` grant (owners see their share; a customer seeing who funded their own discount is harmless); written only by `place_order` |
| `order_commissions.commission_base` | `numeric(10,2)` | yes | — | `commission_base IS NULL OR commission_base >= 0` | Unchanged: no client grant. NULL on legacy rows = the item subtotal |

```sql
-- ILLUSTRATIVE — NOT A MIGRATION
ALTER TABLE public.orders
  ADD COLUMN restaurant_funded_discount numeric(10,2) NOT NULL DEFAULT 0,
  ADD CONSTRAINT orders_rf_discount_range CHECK (
    restaurant_funded_discount >= 0 AND restaurant_funded_discount <= discount_amount),
  ADD CONSTRAINT orders_rf_discount_needs_coupon CHECK (
    coupon_id IS NOT NULL OR restaurant_funded_discount = 0);

ALTER TABLE public.order_commissions
  ADD COLUMN commission_base numeric(10,2) CHECK (commission_base IS NULL OR commission_base >= 0);
```

Why this is **not** a "separately-subtracted coupon column" (forbidden by 027): `restaurant_funded_discount` is part of `discount_amount`, appears in no total formula, and only moves money between RedLotus and the restaurant in `order_settlement`. `menuValue()`, `orderValueLabel()` and `recalculate_order_total()` do not change.

### 3.8 `restaurant_offer_settings` (Phase 5a)

| Column | Type | Null | Default | FK | Check |
|---|---|---|---|---|---|
| `restaurant_id` | `uuid` | no | — | **PK**, → `restaurants(id) ON DELETE CASCADE` | — |
| `offers_enabled` | `boolean` | no | `false` | — | — |
| `max_active_offers` | `smallint` | no | `3` | — | `BETWEEN 1 AND 10` |
| `max_discount_per_order` | `numeric(10,2)` | no | `200` | — | `> 0 AND <= 500` |
| `terms_version` | `text` | yes | — | — | — |
| `terms_accepted_at` | `timestamptz` | yes | — | — | `(terms_version IS NULL) = (terms_accepted_at IS NULL)` |
| `terms_accepted_by` | `uuid` | yes | — | → `users(id)` | — |
| `updated_at` | `timestamptz` | no | `now()` | — | `set_updated_at` trigger |

- **RLS:** enabled, no policies, no client grant; `service_role` all. Ankit edits `offers_enabled` and limits in the Table Editor; owners read and accept terms through RPCs.
- A missing row means "offers not enabled".

### 3.9 `coupon_appliers` and `restaurant_offer_events` (Phase 5a)

`coupon_appliers`:

| Column | Type | Null | Default | FK |
|---|---|---|---|---|
| `coupon_id` | `uuid` | no | — | → `coupons(id) ON DELETE CASCADE` |
| `user_id` | `uuid` | no | — | → `users(id)` |
| `first_applied_at` | `timestamptz` | no | `now()` | — |
| `last_applied_at` | `timestamptz` | no | `now()` | — |
| `last_status` | `text` | no | — | — |

- **PK** `(coupon_id, user_id)`; index `(coupon_id, first_applied_at)`.
- **RLS:** enabled, no policies, no client grant. Written by `preview_coupon` (SECURITY DEFINER); read as counts only by owner RPCs.
- **Account deletion:** `delete-account` should delete the user's rows (identity minimisation). That function is not declared in `supabase/config.toml`, so it must be deployed by hand after the change (CLAUDE.md).

`restaurant_offer_events`:

| Column | Type | Null | Default | FK | Check |
|---|---|---|---|---|---|
| `id` | `bigint` | no | identity | **PK** | — |
| `restaurant_id` | `uuid` | no | — | → `restaurants(id)` | — |
| `coupon_id` | `uuid` | yes | — | → `coupons(id)` | — |
| `actor_id` | `uuid` | yes | — | — | — |
| `action` | `text` | no | — | — | `IN ('terms_accepted','created','updated','paused','resumed','archived','duplicated','attempt_refused','disabled_by_admin')` |
| `details` | `jsonb` | no | `'{}'` | — | — |
| `created_at` | `timestamptz` | no | `now()` | — | — |

- Index `(restaurant_id, created_at DESC)`; also used for the 20-attempts-per-hour rate limit.
- **RLS:** enabled, no policies, no client grant.

### 3.10 Phase 5b — BOGO and dish-restricted offers

`coupons` additions:

| Column | Type | Null | Default | Check |
|---|---|---|---|---|
| `discount_type` (existing) | `text` | no | — | **replaced:** `IN ('percent','flat','free_delivery','bogo')` |
| `bogo_same_item_only` | `boolean` | no | `true` | — |
| `max_free_units` | `smallint` | yes | — | `BETWEEN 1 AND 10` |
| `applies_to` | `text` | no | `'order'` | `IN ('order','items')`; `applies_to = 'order' OR funded_by = 'restaurant'` |
| shape | | | | `coupons_bogo_shape`: `discount_type <> 'bogo' OR (discount_value IS NULL AND max_discount IS NOT NULL AND max_free_units IS NOT NULL AND funded_by = 'restaurant')` |

`coupon_menu_items`:

| Column | Type | Null | FK |
|---|---|---|---|
| `coupon_id` | `uuid` | no | → `coupons(id) ON DELETE CASCADE` |
| `menu_item_id` | `uuid` | no | → `menu_items(id) ON DELETE RESTRICT` |

- **PK** `(coupon_id, menu_item_id)`; index `(menu_item_id)`.
- Trigger `private.check_coupon_menu_item_restaurant()` (SECURITY DEFINER): the dish's `restaurant_id` must equal the coupon's `owner_restaurant_id`.
- **RLS:** enabled, no policies, no client grant (eligible dish IDs reach customers through the coupon payload).

`order_items.free_quantity`: `integer NOT NULL DEFAULT 0`, `CHECK (free_quantity >= 0 AND free_quantity <= quantity)`; written only by `place_order`; readable through the existing `order_items` policies.

## 4. Functions and triggers

| Object | Kind | Security | Phase | Purpose |
|---|---|---|---|---|
| `private.order_actor(order_status, uuid)` | function | DEFINER | 1 | Actor rules (03 §7.3) |
| `private.stamp_order_close()` + trigger `stamp_order_close` | BEFORE UPDATE on `orders` | DEFINER | 1 | `closed_at`, `closed_by`, reason consistency, immutability |
| `private.log_order_status_event()` + trigger `log_order_status_event` | AFTER INSERT OR UPDATE OF status on `orders` | DEFINER, swallows errors | 1 | Audit row |
| `public.enforce_status_transition()` | existing trigger function | INVOKER | 1 (if RD7) | Admin-only cancel branch; must not call `private` |
| `public.stamp_order_accept()` | existing trigger function | INVOKER | 1 (RD5) | `ORDER_EXPIRED:` |
| `private.caller_restaurant_id()` | function | DEFINER | 1 | Caller's restaurant or `NOT_RESTAURANT_OWNER:` |
| `public.decline_order(uuid, text, text)` | RPC | DEFINER | 1 | Structured decline |
| `private.admin_cancel_order(uuid, text, text)` | SQL Editor helper | owner | 1 (if RD7) | Admin cancel |
| `private.snapshot_order_item()` + trigger | BEFORE INSERT on `order_items` | DEFINER | 2 | Dish name snapshot |
| `private.resolve_owner_period(text, date, date)` | function | INVOKER (pure) | 2 | IST windows (04 §4.2) |
| `public.owner_sales_overview(text, date, date)` | RPC | DEFINER, STABLE | 2 | Sales metrics |
| `public.owner_top_items(text, date, date, text, int)` | RPC | DEFINER, STABLE | 2 | Best sellers |
| `public.owner_financial_summary(text, date, date)` | RPC | DEFINER, STABLE | 4 | Order value and earnings |
| `public.owner_earnings_orders(…)` | RPC | DEFINER, STABLE | 4 | Traceable per-order list |
| `private.coupon_status(…)` | existing | — | 5a | `new_to_restaurant`, offers switched off, budget basis |
| `private.coupon_payload(…)` | existing | — | 5a | + `funded_by`, `offered_by` (5b: BOGO fields) |
| `public.preview_coupon(text, uuid)` | existing RPC | DEFINER | 5a | + `coupon_appliers` upsert (signature unchanged) |
| `public.place_order(…13 args)` | existing RPC | DEFINER | 5a / 5b | Funded share, commission base, budget basis; 5b BOGO and `free_quantity` (signature unchanged) |
| `private.coupon_performance` | existing view | invoker | 5a | + shares |
| `private.offer_state(public.coupons)` | function | DEFINER | 5a | Derived owner-facing state |
| `public.owner_offer_settings()`, `owner_accept_offer_terms(text)`, `owner_list_offers(boolean)`, `owner_get_offer(uuid)`, `owner_create_offer(jsonb)`, `owner_update_offer(uuid, jsonb)`, `owner_set_offer_active(uuid, boolean)`, `owner_archive_offer(uuid)`, `owner_offer_performance(uuid, text, date, date)` | RPCs | DEFINER | 5a | Offer management |
| `private.coupon_item_discount(public.coupons, jsonb)` | function | DEFINER | 5b | BOGO and dish-restricted amounts |
| `private.check_coupon_menu_item_restaurant()` + trigger | BEFORE INSERT/UPDATE on `coupon_menu_items` | DEFINER | 5b | Same-restaurant rule |

BEFORE UPDATE triggers on `orders` will fire in name order: `check_status_transition` → `set_orders_updated_at` → `stamp_order_accept` → `stamp_order_close` → `stamp_order_progress`.

## 5. Indexes

| Index | Table | Columns | Phase | Reason |
|---|---|---|---|---|
| `idx_orders_restaurant_created` | `orders` | `(restaurant_id, created_at DESC, id DESC)` | 1 | History keyset pages, date filters, every analytics and finance query |
| `idx_order_items_order` | `order_items` | `(order_id)` | 1 | Embedded items, the `order_items` RLS policy, settlement view item sums |
| `idx_order_items_menu_item` | `order_items` | `(menu_item_id)` | 2 | Best sellers; FK checks on `menu_items` |
| `idx_order_status_events_order` | `order_status_events` | `(order_id, created_at)` | 1 | Audit by order |
| `idx_order_status_events_restaurant` | `order_status_events` | `(restaurant_id, created_at DESC)` | 1 | Audit by restaurant |
| `idx_coupons_owner_restaurant` | `coupons` | `(owner_restaurant_id)` partial | 5a | Owner's offers |
| `idx_coupon_appliers_first` | `coupon_appliers` | `(coupon_id, first_applied_at)` | 5a | Applications per period |
| `idx_restaurant_offer_events_restaurant` | `restaurant_offer_events` | `(restaurant_id, created_at DESC)` | 5a | Rate limit, audit |
| `idx_coupon_menu_items_menu_item` | `coupon_menu_items` | `(menu_item_id)` | 5b | FK checks, "offers on this dish" |

Before creating the `orders` / `order_items` indexes, check production (`select indexname, indexdef from pg_indexes where tablename in ('orders','order_items')`) in case an equivalent was created by hand. At current table sizes a plain `CREATE INDEX` holds its lock for well under a second; run it outside 12–2 PM and 7–9:30 PM IST. (`CREATE INDEX CONCURRENTLY` cannot run inside the transaction a migration file runs in.)

## 6. RLS and grants for new objects

| Object | anon | authenticated | service_role | Notes |
|---|---|---|---|---|
| `order_cancellation_reasons` | — | SELECT (policy `USING (true)`) | ALL | Reference data |
| `order_status_events` | — | — | ALL | Audit, no policies |
| `orders` new columns | — | SELECT via existing grant + policies | ALL | No client write |
| `order_items` new columns | — | SELECT via existing grant + policies | ALL | No client write |
| `restaurant_offer_settings` | — | — | ALL | RPC access only |
| `coupon_appliers` | — | — | ALL | RPC access only |
| `restaurant_offer_events` | — | — | ALL | RPC access only |
| `coupon_menu_items` | — | — | ALL | RPC access only |
| `coupons` new columns | — | — | ALL | Unchanged doctrine |
| New public RPCs | no EXECUTE | EXECUTE | EXECUTE | Each checks the caller itself |
| New `private` functions | no USAGE | no USAGE | — | Called by DEFINER functions and triggers |

## 7. Relationships of the new objects

```
order_cancellation_reasons (code) ◄── orders.close_reason_code
orders (id) ──< order_status_events (order_id)          restaurants (id) ──< order_status_events
order_items.item_name / item_is_veg / free_quantity     (snapshots on existing rows)

restaurants (id) ──(1) restaurant_offer_settings
restaurants (id) ──< coupons.owner_restaurant_id         (funded_by = 'restaurant')
coupons (id) ──< coupon_appliers >── users (id)
coupons (id) ──< coupon_menu_items >── menu_items (id)   (5b)
restaurants (id) ──< restaurant_offer_events >── coupons (id)
orders.restaurant_funded_discount, order_commissions.commission_base  (per-order snapshots)
```

## 8. Migration plan

| File (proposed) | Phase | Contents | Data work | Ops scripts |
|---|---|---|---|---|
| `035_order_management.sql` | 1 | Reasons table + seed; `orders` columns; audit table; `order_actor`, `stamp_order_close`, `log_order_status_event`, `caller_restaurant_id`; `decline_order`; accept expiry; admin cancel (if RD7); 2 indexes; grants | none | verify (grants, CHECKs, trigger order, `prosecdef`, `search_path`), e2e (every actor path, races, audit failure does not block), rollback |
| `036_owner_sales_analytics.sql` | 2 | `order_items.item_name` (+`item_is_veg`), snapshot trigger, backfill, NOT NULL; `resolve_owner_period`; 2 RPCs; index | backfill UPDATE over `order_items` | verify, e2e (fixtures in 04 §3.4, boundaries), rollback (drop RPCs; keep the column, it holds history) |
| — | 3 | Menu UI | — | — |
| `037_owner_financials.sql` | 4 | View column; 2 RPCs | none | verify, e2e (reconciliation 06 §10), rollback |
| `038_restaurant_offers.sql` | 5a | `coupons` columns and CHECKs; audience; `orders` / `order_commissions` columns; 3 tables; engine changes; `place_order` (same signature); view payout; reports; 9 RPCs | none | verify (also re-run 027 checks: no `private` in indexes / CHECKs), e2e (funding examples, first-order races, budget basis, locks), rollback (restores v5 bodies) |
| `039_restaurant_offers_bogo.sql` | 5b | BOGO columns, `coupon_menu_items`, `free_quantity`, `coupon_item_discount`, `place_order` branch | none | verify, e2e, rollback |

Every migration is rehearsed on the PR's preview branch (or the PGlite harness), `db push` to production happens **before** the merge, and Ankit reviews each PR by hand (feedback rule). `ALTER TABLE … ADD COLUMN` with a constant default is a metadata-only change in Postgres 11+; the only full-table rewrite is the `order_items` backfill, which touches a few thousand rows.

## 9. Not changed

`order_status` enum values; `place_order`'s signature; `cancel_order`; `orders_owner_update` and the 025 column grant (kept for old bundles); `menu_items` schema and grants; Storage buckets and policies; `discount_config`; `delivery_config`; `restaurant_commissions`; `coupon_codes`; `coupon_lookups`; `coupon_programs`; `users`.
