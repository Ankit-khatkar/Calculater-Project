# 09 — API and Service Specification

> Documentation only. Request and response bodies are examples for review; nothing here is implemented.

## 1. Conventions

| Topic | Convention (existing unless marked new) |
|---|---|
| Transport | `supabase-js` → PostgREST. Tables: `GET` / `PATCH /rest/v1/<table>`. Functions: `POST /rest/v1/rpc/<name>` (`supabase.rpc(name, args)`). There is no custom API server. |
| Authentication | Supabase session JWT in `Authorization: Bearer …` plus the anon `apikey`. Owners sign in at `/partner/login`. |
| Authorization | Tables: RLS + column grants. RPCs: each checks `auth.uid()` itself; owner RPCs resolve the caller's restaurant with `private.caller_restaurant_id()` and refuse anyone else with `NOT_RESTAURANT_OWNER:`. |
| Money | `numeric(10,2)` on the server; JSON numbers in responses; the client formats with `formatRupees` and never adds money up for a displayed total. |
| Time (new RPCs) | Instants as ISO-8601 strings with the IST offset (`2026-11-28T14:05:12+05:30`); IST calendar dates as `YYYY-MM-DD`. Periods are resolved on the server (04 §4). |
| Errors | Raised errors carry a stable prefix (`ORDER_EXPIRED:`, `INVALID_REASON:` …) that the frontend maps to copy (§20). Lost races are not errors: conditional updates return 0 rows; RPCs return `ok: false` with the current status. |
| Offer RPC refusals (new) | Expected refusals are returned as data — `{"ok": false, "error": "OFFER_INVALID", "field": "min_subtotal", "message": "…"}` — so an attempt can be recorded and the form can mark the field. Only `NOT_RESTAURANT_OWNER:` and unexpected failures are raised. The error names are those in [07 §15](07-offers-promotions-technical-design.md). |
| Function hygiene (new) | `SET search_path = ''`, schema-qualified names, `REVOKE ALL … FROM PUBLIC, anon`, `GRANT EXECUTE … TO authenticated`; read-only RPCs are `STABLE`. |
| Service modules (new) | `src/pages/dashboard/orders/ordersApi.ts`, `sales/analyticsApi.ts`, `earnings/financeApi.ts`, `offers/offersApi.ts`, shared `src/pages/dashboard/ownerErrors.ts`. Components never build queries inline (today `OwnerDashboard.tsx` does). |

## 2. Operation index

| § | Operation | Endpoint | New / existing | Phase |
|---|---|---|---|---|
| 3 | Fetch incoming and active orders, live updates | `GET /rest/v1/orders` + Realtime | Existing (columns added) | 1 |
| 4 | Update order status (accept, progress) | `PATCH /rest/v1/orders` | Existing (+ `ORDER_EXPIRED:`) | 1 |
| 5 | Reject (decline) an order; list reasons | `POST /rpc/decline_order`; `GET /rest/v1/order_cancellation_reasons` | **New** | 1 |
| 6 | Fetch historical orders; order details | `GET /rest/v1/orders` | Existing endpoint, new queries | 1 |
| 7 | Admin cancellation | `private.admin_cancel_order()` (SQL Editor) | **New** (RD7) | 1 |
| 8 | Fetch sales analytics | `POST /rpc/owner_sales_overview` | **New** | 2 |
| 9 | Fetch best-selling items | `POST /rpc/owner_top_items` | **New** | 2 |
| 10 | Fetch financial overview | `POST /rpc/owner_financial_summary` | **New** | 4 |
| 11 | Fetch earnings breakdown | `POST /rpc/owner_earnings_orders` | **New** | 4 |
| 12 | Offer settings, accept terms | `POST /rpc/owner_offer_settings`, `owner_accept_offer_terms` | **New** | 5a |
| 13 | List / get offers | `POST /rpc/owner_list_offers`, `owner_get_offer` | **New** | 5a |
| 14 | Create promotion | `POST /rpc/owner_create_offer` | **New** | 5a |
| 15 | Update promotion | `POST /rpc/owner_update_offer` | **New** | 5a |
| 16 | Activate / deactivate / archive | `POST /rpc/owner_set_offer_active`, `owner_archive_offer` | **New** | 5a |
| 17 | Validate coupon | `POST /rpc/preview_coupon` | Existing (payload extended, side effect added) | 5a |
| 18 | Redeem coupon | `POST /rpc/place_order` | Existing (same signature, internals changed) | 5a / 5b |
| 19 | Fetch campaign performance | `POST /rpc/owner_offer_performance` | **New** | 5a |

---

## 3. Fetch incoming and active orders

| | |
|---|---|
| **Method / endpoint** | `GET /rest/v1/orders?select=<PENDING_ORDER_SELECT>&restaurant_id=eq.<rid>&status=eq.pending&order=created_at.asc` (active: `status=in.(accepted,preparing,out_for_delivery)`) |
| **Service** | `ordersApi.fetchPending(rid)`, `fetchActive(rid)` (moved from `OwnerDashboard.tsx`) |
| **Auth / permission** | Owner session; RLS `orders_owner_select`, `order_items_owner_select` |
| **Select additions** | `closed_by`, `close_reason_code` (Phase 1), `restaurant_funded_discount` (5a); `order_items(item_name, free_quantity)` (2 / 5b). The customer block follows RD1. |
| **Response** | Array of orders with nested `order_items`, oldest first |
| **Errors** | Network / RLS errors keep the current list on screen (existing rule) |
| **Transaction** | Read only |

**Live updates.** Channel `owner-<rid>`, `postgres_changes` on `public.orders` for `INSERT` and `UPDATE` with `filter: restaurant_id=eq.<rid>`. Payload: the flat row as the owner may read it. Handling, catch-up and polling: [03 §4](03-order-management-technical-design.md).

## 4. Update order status (accept, progress)

| | |
|---|---|
| **Method / endpoint** | `PATCH /rest/v1/orders?id=eq.<id>&status=eq.<expected>&select=id,status,eta_minutes,accepted_at` with `Prefer: return=representation` |
| **Service** | `ordersApi.acceptOrder(id, etaMinutes)`, `ordersApi.advanceOrder(id, from, to)` |
| **Auth / permission** | Owner of the order's restaurant (RLS `orders_owner_update`); column grant `UPDATE (status, eta_minutes, decline_reason)` |
| **Body** | Accept: `{"status": "accepted", "eta_minutes": 30}` (20 / 30 / 45 / 60 in the UI; 10–120 in the DB). Progress: `{"status": "preparing"}` etc. |
| **Response** | `[{"id": "…", "status": "accepted", "eta_minutes": 30, "accepted_at": "…"}]`, or `[]` when the guard did not match |
| **Validation** | Transition trigger; `stamp_order_accept` (ETA required, **new:** `ORDER_EXPIRED:` after `expires_at`) |
| **Errors** | `[]` → lost race; `ORDER_EXPIRED:`; `ETA_REQUIRED`; `Invalid status transition from … to …`; `42501`; network |
| **DB operations** | One UPDATE; BEFORE triggers (transition, `updated_at`, accept stamp, close stamp, progress stamp); AFTER triggers (audit, coupon programmes); webhook to `send-push` after commit |
| **Transaction** | One statement; the conditional `WHERE status = <expected>` is the concurrency guard |

## 5. Reject (decline) an order

### 5.1 `decline_order`

| | |
|---|---|
| **Method / endpoint** | `POST /rest/v1/rpc/decline_order` |
| **Service** | `ordersApi.declineOrder(id, reasonCode, note)` |
| **Auth** | Authenticated |
| **Permission** | The order's restaurant must belong to `auth.uid()` (checked inside; SECURITY DEFINER bypasses RLS) |
| **Request** | `{"p_order_id": "3f9a1c2b-…", "p_reason_code": "item_unavailable", "p_note": "Paneer finished"}` |
| **Response** | `{"ok": true, "status": "declined"}` or `{"ok": false, "status": "cancelled"}` (the status that won the race) |
| **Validation** | Reason exists, `actor = 'restaurant'`, `active`; note trimmed, ≤ 200 characters; required (≥ 3 characters) when `requires_note`; order exists in the caller's restaurant |
| **Errors** | `NOT_RESTAURANT_OWNER:` (no restaurant, or the order is another restaurant's); `INVALID_REASON: unknown_reason | note_required | note_too_long` |
| **DB operations** | `UPDATE orders SET status = 'declined', decline_reason = <composed message>, close_reason_code = <code> WHERE id = $1 AND restaurant_id = <rid> AND status = 'pending'`; if 0 rows, `SELECT status` to report the winner |
| **Transaction** | One function call = one transaction; triggers (close stamp, audit, apology programme) run inside it; the customer push follows after commit |

Customer message composition: `customer_message` of the reason, then a space and the note when a note exists; for `requires_note` reasons, the note alone. Stored in `orders.decline_reason` (shown to the customer as today).

### 5.2 List reasons

`GET /rest/v1/order_cancellation_reasons?select=code,owner_label,requires_note&actor=eq.restaurant&active=eq.true&order=sort_order` — authenticated read (policy `USING (true)`); cached for the session; an empty or failed fetch shows "Other" only, so declining is never blocked.

## 6. Fetch historical orders and order details

### 6.1 List

| | |
|---|---|
| **Method / endpoint** | `GET /rest/v1/orders?select=<HISTORY_LIST_SELECT>&restaurant_id=eq.<rid>&created_at=gte.<from>&created_at=lt.<to>&status=in.(…)&order=created_at.desc,id.desc&limit=25` |
| **Keyset (next page)** | `&or=(created_at.lt."<c>",and(created_at.eq."<c>",id.lt.<i>))` from the last row |
| **Search** | `&id=gte.<lo>&id=lte.<hi>` from `shortIdToUuidRange()`; the date filter is dropped while searching |
| **Count** | Same filters with `Prefer: count=exact` and `HEAD`, once per filter change |
| **Service** | `ordersApi.fetchHistoryPage(filters, cursor)`, `ordersApi.countHistory(filters)` |
| **Auth / permission** | Owner session; RLS limits rows to the owner's restaurant |
| **Response** | Array of rows (03 §6.5) |
| **Validation (client)** | Range ≤ 366 days; search: 4–32 hex characters (optional `#`, dashes ignored) |
| **Errors** | Network / RLS → error state with retry |
| **Transaction** | Read only |

### 6.2 Details

`GET /rest/v1/orders?select=<ORDER_DETAIL_SELECT>&id=eq.<id>&restaurant_id=eq.<rid>` with `.single()`. `PGRST116` (no row — another restaurant's order, or a bad ID) → "Order not found". Customer phone, address and pin are not selected.

## 7. Admin cancellation (SQL Editor helper, RD7)

| | |
|---|---|
| **Call** | `select private.admin_cancel_order('<order_id>', 'admin_delivery_problem', 'Rider had an accident');` in the Supabase SQL Editor |
| **Auth / permission** | Only roles with USAGE on `private` (the Dashboard). Not callable through the API. |
| **Validation** | Reason with `actor = 'admin'`, active; note rules as §5.1; order in `pending`, `accepted`, `preparing` or `out_for_delivery` |
| **Response** | `{"ok": true, "status": "cancelled"}` or `{"ok": false, "status": "<current>"}` |
| **DB operations** | `UPDATE orders SET status = 'cancelled', close_reason_code = $2, decline_reason = <message> WHERE id = $1 AND status IN (…)`; triggers derive `closed_by = 'admin'`, write the audit row, release any coupon use; the webhook pushes the customer (new copy) |
| **Transaction** | One statement |

## 8. Fetch sales analytics — `owner_sales_overview`

| | |
|---|---|
| **Method / endpoint** | `POST /rest/v1/rpc/owner_sales_overview` |
| **Service** | `analyticsApi.fetchSalesOverview(period)` |
| **Auth / permission** | Authenticated owner with a restaurant |
| **Request** | `{"p_period": "this_week"}` or `{"p_period": "custom", "p_from": "2026-11-01", "p_to": "2026-11-15"}` |
| **Response** | See [04 §6.2](04-sales-analytics-technical-design.md): `period`, `compare`, `current`, `previous`, `series`, `as_of` |
| **Validation** | `p_period ∈ {today, yesterday, this_week, last_week, this_month, last_month, last_7_days, last_30_days, custom}`; custom: both dates, `from ≤ to ≤ today (IST)`, ≤ 366 days |
| **Errors** | `NOT_RESTAURANT_OWNER:`; `INVALID_RANGE: <reason>` |
| **DB operations** | One read over `orders` (index `orders (restaurant_id, created_at …)`) for both windows; `generate_series` buckets |
| **Transaction** | `STABLE`, read only, one statement snapshot |

## 9. Fetch best-selling items — `owner_top_items`

| | |
|---|---|
| **Method / endpoint** | `POST /rest/v1/rpc/owner_top_items` |
| **Service** | `analyticsApi.fetchTopItems(period, sort, limit)` |
| **Request** | `{"p_period": "this_month", "p_sort": "quantity", "p_limit": 10}` |
| **Response** | `{"period": {…}, "total_sales": 52340.00, "items": [{"rank": 1, "menu_item_id": "…", "name": "Aloo Tikki Burger", "sold_as": ["Veg Burger"], "is_veg": true, "quantity": 212, "sales": 16960.00, "orders": 180, "share_of_sales": 32.4}]}` |
| **Validation** | Period as §8; `p_sort ∈ {quantity, sales}`; `p_limit` 1–100 (default 10) |
| **Errors** | `NOT_RESTAURANT_OWNER:`, `INVALID_RANGE:` |
| **DB operations** | `orders ⋈ order_items ⋈ menu_items`, completed orders only, grouped by `menu_item_id` |
| **Transaction** | `STABLE`, read only |

## 10. Fetch financial overview — `owner_financial_summary`

| | |
|---|---|
| **Method / endpoint** | `POST /rest/v1/rpc/owner_financial_summary` |
| **Service** | `financeApi.fetchFinancialSummary(period)` |
| **Auth / permission** | Authenticated owner; SECURITY DEFINER because it reads `order_settlement` / `order_commissions` (no client grant) |
| **Request** | `{"p_period": "last_month"}` |
| **Response** | `{"period": {…}, "total_order_value": 61250.00, "delivered_value": 54100.00, "in_progress_value": 0, "unfulfilled_value": 7150.00, "orders": {"received": 214, "delivered": 189, "in_progress": 0, "unfulfilled": 25}, "earnings": {"eligible_orders": 189, "order_value": 54100.00, "commission": 6492.00, "restaurant_funded_discount": 0, "earnings": 47608.00}, "excluded_before_cutover": {"orders": 0, "value": 0}, "current_commission_percent": 12.00, "as_of": "…"}` |
| **Validation** | Period as §8 |
| **Errors** | `NOT_RESTAURANT_OWNER:`, `INVALID_RANGE:` |
| **DB operations** | One read over `order_settlement` filtered by the caller's restaurant and the window |
| **Transaction** | `STABLE`, read only |

## 11. Fetch earnings breakdown — `owner_earnings_orders`

| | |
|---|---|
| **Method / endpoint** | `POST /rest/v1/rpc/owner_earnings_orders` |
| **Service** | `financeApi.fetchEarningsOrders(period, scope, cursor)` |
| **Request** | `{"p_period": "last_month", "p_scope": "delivered", "p_as_of": null, "p_cursor": null, "p_limit": 50}`; later pages pass `p_as_of` and `p_cursor: {"created_at": "…", "id": "…"}` from the previous response |
| **Response** | `{"as_of": "…", "rows": [{"id": "…", "short_id": "#3F9A1C2B", "created_at": "…", "status": "completed", "order_value": 400.00, "commission_percent": 12.00, "commission_base": 394.00, "commission": 47.28, "restaurant_funded_discount": 6.00, "offer_code": "PIZZA50", "earnings": 346.72, "excluded_reason": null}], "next_cursor": {…} }` |
| **Validation** | Period as §8; `p_scope ∈ {delivered, all}`; `p_limit` 1–100 |
| **Errors** | `NOT_RESTAURANT_OWNER:`, `INVALID_RANGE:` |
| **DB operations** | Keyset read over `order_settlement` (+ `orders` for the offer code), `created_at < p_as_of` |
| **Transaction** | `STABLE`, read only |

## 12. Offer settings and terms

### 12.1 `owner_offer_settings()`

Request `{}`. Response:

```json
{ "offers_enabled": true,
  "terms": { "current_version": "2026-12-v1", "accepted_version": "2026-12-v1", "accepted_at": "…" },
  "limits": { "max_active_offers": 3, "max_discount_per_order": 200.00 },
  "live_offer_count": 1 }
```

Errors: `NOT_RESTAURANT_OWNER:`. Read only (a missing settings row reads as disabled).

### 12.2 `owner_accept_offer_terms(p_terms_version text)`

| | |
|---|---|
| **Request** | `{"p_terms_version": "2026-12-v1"}` (the version the screen showed) |
| **Response** | The settings object (§12.1), or `{"ok": false, "error": "TERMS_VERSION_MISMATCH"}` if the shown version is not current |
| **DB operations** | Upsert `restaurant_offer_settings` (version, time, user; `offers_enabled` untouched — Ankit enables); insert `restaurant_offer_events('terms_accepted')` |
| **Transaction** | One function call |

## 13. List and get offers

### 13.1 `owner_list_offers(p_include_archived boolean DEFAULT false)`

Response: `{"offers": [ <offer> … ]}` ordered Active, Scheduled, Paused, Sold out, Expired, Archived, then newest first. `<offer>`:

```json
{ "id": "…", "title": "Weekend pizza deal", "description": "…", "code": "PIZZA50",
  "discount_type": "flat", "discount_value": 50, "max_discount": null, "min_subtotal": 299,
  "starts_at": "2026-12-05T00:00:00+05:30", "ends_at": "2027-01-01T00:00:00+05:30",
  "active_days": [5, 6, 0], "daily_start": "18:00", "daily_end": "23:00",
  "audience": "everyone", "per_customer_limit": 1, "total_limit": 200, "budget_rupees": 5000,
  "show_in_offers": true, "state": "active", "first_used": true,
  "usage": { "uses_live": 37, "budget_used_live": 1850.00 },
  "quick_metrics": { "successful": 33, "offer_sales": 12480.00 } }
```

### 13.2 `owner_get_offer(p_coupon_id uuid)`

Returns one `<offer>` plus `"editable_fields": ["title", "description", "show_in_offers", "ends_at", "active_days", "daily_window", "per_customer_limit", "total_limit", "budget_rupees"]` reflecting 07 §5.4. Unknown or another restaurant's offer → `{"ok": false, "error": "OFFER_NOT_FOUND"}`.

Both: authenticated owner; read only; codes are returned only for the caller's own offers.

## 14. Create promotion — `owner_create_offer(p_offer jsonb)`

| | |
|---|---|
| **Request** | `{"p_offer": {"title": "Weekend pizza deal", "description": "₹50 off on ₹299+", "discount_type": "flat", "discount_value": 50, "min_subtotal": 299, "starts_at": "2026-12-05T00:00:00+05:30", "ends_at": "2027-01-01T00:00:00+05:30", "active_days": [5, 6, 0], "daily_start": "18:00", "daily_end": "23:00", "audience": "everyone", "per_customer_limit": 1, "total_limit": 200, "budget_rupees": 5000, "code": "pizza-50", "show_in_offers": true}}` (`"code": null` generates one) |
| **Response** | `{"ok": true, "offer": <offer>}` or `{"ok": false, "error": "OFFER_CODE_TAKEN", "field": "code", "message": "…", "suggestion": "PIZZA50B"}` |
| **Validation** | Every rule in 07 §5.1–§5.3; terms current; `offers_enabled`; `max_active_offers`; one live `new_to_restaurant` offer; rate limit 20 attempts / hour |
| **Errors (data)** | `OFFERS_DISABLED`, `TERMS_REQUIRED`, `OFFER_INVALID` (+ `field`), `OFFER_LIMIT_REACHED`, `OFFER_CODE_TAKEN`, `OFFER_RATE_LIMITED` |
| **Errors (raised)** | `NOT_RESTAURANT_OWNER:` |
| **DB operations** | `SELECT … FROM restaurant_offer_settings WHERE restaurant_id = <rid> FOR UPDATE` (serialises creates for the count limit); insert `coupons` (`kind 'public'`, `funded_by 'restaurant'`, owner, `restaurant_ids = {rid}`, generated slug, IST times converted); insert `coupon_codes` with `ON CONFLICT (code) DO NOTHING` (0 rows → code taken); insert `restaurant_offer_events` (`created` or `attempt_refused`) |
| **Transaction** | One function call; a refusal returns data (the attempt row commits); CHECK violations abort everything |

## 15. Update promotion — `owner_update_offer(p_coupon_id uuid, p_patch jsonb)`

| | |
|---|---|
| **Request** | `{"p_coupon_id": "…", "p_patch": {"ends_at": "2027-01-15T00:00:00+05:30", "total_limit": 300}}` (only fields being changed) |
| **Response** | `{"ok": true, "offer": <offer>}` or `{"ok": false, "error": "OFFER_LOCKED", "field": "discount_value", "message": "…"}` |
| **Validation** | Ownership; not archived; 07 §5.1 rules for each changed field; 07 §5.4 locks after the first use; limits not below live usage; `ends_at` not before now |
| **DB operations** | `SELECT … FROM coupons WHERE id = $1 AND owner_restaurant_id = <rid> FOR UPDATE` (serialises with `place_order`'s lock on the same row); `EXISTS (orders WHERE coupon_id = $1)` for first use; UPDATE; event `updated` with the changed fields |
| **Transaction** | One function call |

## 16. Activate, deactivate, archive

### 16.1 `owner_set_offer_active(p_coupon_id uuid, p_active boolean)`

| | |
|---|---|
| **Response** | `{"ok": true, "offer": <offer>}` or refusal (`OFFER_NOT_FOUND`, `OFFERS_DISABLED`, `TERMS_REQUIRED`, `OFFER_INVALID` with `field: "ends_at"` when resuming an expired offer) |
| **Effect** | Pause: new orders get `COUPON_INVALID: unavailable`; orders already placed keep their discount. Resume: usable again inside its window. |
| **DB operations** | Lock the coupon row; UPDATE `active`; event `paused` / `resumed` |

### 16.2 `owner_archive_offer(p_coupon_id uuid)`

Allowed for Paused, Expired or Sold out offers. Sets `active = false`, `archived_at = now()`; event `archived`. Archived offers stay in reports. "Duplicate" is a client action: `owner_get_offer` → prefilled create form with a new code.

## 17. Validate coupon — `preview_coupon` (existing)

| | |
|---|---|
| **Method / endpoint** | `POST /rest/v1/rpc/preview_coupon` (unchanged signature `(p_code text, p_restaurant_id uuid)`) |
| **Service** | `src/lib/couponsApi.ts → previewCoupon()` (unchanged call) |
| **Auth / permission** | Authenticated customer (owners and admins get `not_eligible`) |
| **Response additions** | `funded_by`, `offered_by` (restaurant name), `audience`; 5b: `applies_to`, `eligible_menu_item_ids`, `bogo_same_item_only`, `max_free_units`. New status value `new_to_restaurant_only`; a switched-off restaurant offer reads `unavailable`. |
| **Side effect added** | Upsert `coupon_appliers (coupon_id, user_id)` for found codes |
| **Unchanged** | 10 misses / hour limit, `coupon_lookups`, `reserved_by_pending_order`, the eligibility order |
| **Transaction** | One function call |

## 18. Redeem coupon — `place_order` (existing)

| | |
|---|---|
| **Method / endpoint** | `POST /rest/v1/rpc/place_order` — the same 13 arguments (`p_restaurant_id`, `p_delivery_address`, `p_special_instructions`, `p_items`, `p_subtotal`, `p_discount`, `p_delivery_fee`, `p_delivery_lat`, `p_delivery_lng`, `p_platform_fee`, `p_surge_fee`, `p_coupon_code`, `p_delivery_waiver`) |
| **Service** | `Checkout.tsx` (unchanged call shape) |
| **New behaviour** | `new_to_restaurant` audience; switched-off restaurant offers refused; budget on the restaurant-share basis; `orders.restaurant_funded_discount`; `order_commissions.commission_base` and commission per RD23; 5b: BOGO / dish-restricted discount from `p_items` and `order_items.free_quantity` |
| **Errors** | Existing: `COUPON_INVALID: <status>` (now also `new_to_restaurant_only`), `PRICING_MISMATCH: …`, `DELIVERY_TOO_FAR:`, `DELIVERY_PIN_REQUIRED:`, `PHONE_NOT_VERIFIED:` |
| **Transaction** | One function call. Locks in the existing order: `delivery_config` FOR SHARE → caller's `users` row FOR UPDATE → `coupons` row FOR UPDATE; eligibility, limits and budget are counted after the locks |

Because the signature does not change, Android bundles that have not received the OTA keep working; they simply do not show the new copy.

## 19. Fetch campaign performance — `owner_offer_performance`

| | |
|---|---|
| **Method / endpoint** | `POST /rest/v1/rpc/owner_offer_performance` |
| **Service** | `offersApi.fetchOfferPerformance(couponId?, period)` |
| **Request** | `{"p_coupon_id": null, "p_period": "all"}` or `{"p_coupon_id": "…", "p_period": "this_month"}` (`all` = since each offer's creation; other periods as §8) |
| **Response** | `{"period": {…}, "totals": {"offers_created": 4, "active_offers": 1, "applied": 120, "placed": 61, "successful": 52, "failed": 6, "in_progress": 3, "offer_sales": 19870.00, "discount_given": 2600.00, "your_share": 1980.00, "redlotus_share": 620.00, "aov": 382.12, "redemption_rate": 43.3, "new_customers": 21}, "offers": [{"id": "…", "title": "…", "code": "PIZZA50", "state": "active", "…same metrics…": 0, "budget": {"limit": 5000, "used_live": 1850, "left": 3150}, "uses": {"limit": 200, "used_live": 37}}]}` |
| **Validation** | `p_coupon_id` must be the caller's offer (else `OFFER_NOT_FOUND` as data); period as §8 or `all` |
| **Errors** | `NOT_RESTAURANT_OWNER:`, `INVALID_RANGE:` |
| **DB operations** | Read `coupons` (owner's), `orders` by `coupon_id` (partial index), `coupon_appliers` counts |
| **Transaction** | `STABLE`, read only |

Metric definitions: [07 §11](07-offers-promotions-technical-design.md).

## 20. Frontend error mapping (`src/pages/dashboard/ownerErrors.ts`)

| Code / condition | Owner copy |
|---|---|
| Conditional update returned 0 rows | "This order was already handled or cancelled. Refreshing…" |
| `ORDER_EXPIRED:` | "This order's 15 minutes ran out." |
| `ok: false` from `decline_order` | By status: cancelled → "The customer cancelled this order."; accepted / preparing … → "This order was already accepted on another device."; expired → "This order's 15 minutes ran out."; declined → "This order was already declined." |
| `INVALID_REASON:` | Field message in the decline dialog |
| `NOT_RESTAURANT_OWNER:` | `OnboardingIncomplete`, or "You can't change this order." |
| `INVALID_RANGE:` | "Choose a period of up to one year, ending today or earlier." |
| `OFFERS_DISABLED` | "Offers are switched off for your restaurant. Contact RedLotus." |
| `TERMS_REQUIRED` / `TERMS_VERSION_MISMATCH` | Show the current terms |
| `OFFER_INVALID` + `field` | The field's validation message |
| `OFFER_LOCKED` + `field` | "This can't change after customers have used the offer. Duplicate it instead." |
| `OFFER_LIMIT_REACHED` | "You can run up to {n} offers at a time." / "Only one first-order offer can run at a time." |
| `OFFER_CODE_TAKEN` | "That code is taken. Try {suggestion}." |
| `OFFER_RATE_LIMITED` | "Too many tries. Please try again in an hour." |
| `OFFER_NOT_FOUND` | "Offer not found." |
| Network (`humaniseSupabaseError`) | "Couldn't reach RedLotus. Check your connection and try again." |
| Anything else | `humaniseSupabaseError()` (logs `[supabase-error]`) |
