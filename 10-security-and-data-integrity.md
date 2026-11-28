# 10 — Security and Data Integrity

> Documentation only. This file collects the security reasoning spread across 03–09 and adds the threat model and the review checklist.

## 1. Layers of protection

| Layer | Enforces | Trust |
|---|---|---|
| `ProtectedRoute role="owner"` | Which screens render | **None** — UX only |
| RLS policies | Which rows a role may read or change | Database |
| Column grants (024, 025) | Which columns a role may write | Database |
| SECURITY DEFINER RPCs | Narrow, validated actions and scoped reads; each checks `auth.uid()` itself | Database |
| Triggers | State machine, server stamps, immutability, derived actor, audit | Database |
| CHECK constraints | Shapes that must never exist (negative money, unbounded coupons, free food) | Database |
| `private` schema | Engine and helpers unreachable from the API | Database |

Rule for every new feature: **the browser is never trusted** for prices, discounts, earnings, eligibility, actor identity or timestamps.

## 2. Restaurant-level data isolation

| Surface | Isolation mechanism |
|---|---|
| Live board, history, order details | RLS `orders_owner_select` / `order_items_owner_select` (row's restaurant owned by `auth.uid()`) |
| Accept / progress | RLS `orders_owner_update` + column grant + conditional update |
| `decline_order` | Inside the function: order's `restaurant_id = private.caller_restaurant_id()` |
| Sales, best sellers, financial summary, earnings list | Inside each function: every query filtered by `private.caller_restaurant_id()`; no parameter can name a restaurant |
| Offer RPCs | `coupons.owner_restaurant_id = private.caller_restaurant_id()` on every read and write |
| Realtime | Supabase evaluates the subscriber's RLS for each `postgres_changes` event |
| Menu (unchanged) | 007 policies + 024 grants + `owns_menu_image()` for Storage |

**Design rule for owner RPCs:** no owner RPC accepts a `restaurant_id` argument. The restaurant is always derived from the session. This removes the whole class of "pass someone else's ID" bugs.

```sql
-- ILLUSTRATIVE skeleton every owner RPC follows
CREATE FUNCTION public.owner_something(p_period text, …)
RETURNS jsonb
LANGUAGE plpgsql STABLE SECURITY DEFINER
SET search_path = ''
AS $$
DECLARE
  v_rid uuid := private.caller_restaurant_id();   -- raises NOT_RESTAURANT_OWNER: for anyone else
BEGIN
  -- every query: WHERE <table>.restaurant_id = v_rid   (or owner_restaurant_id = v_rid)
END;
$$;
REVOKE ALL ON FUNCTION public.owner_something(text, …) FROM PUBLIC, anon;
GRANT EXECUTE ON FUNCTION public.owner_something(text, …) TO authenticated;
```

`private.caller_restaurant_id()` joins `users` and requires `role = 'owner'`, so a customer, an admin, a signed-out caller, or an owner whose restaurant was reassigned all get `NOT_RESTAURANT_OWNER:`.

## 3. RLS and grants

Existing policies stay as they are (01 §13). New objects (08 §6):

- `order_cancellation_reasons`: authenticated SELECT only.
- `order_status_events`, `restaurant_offer_settings`, `coupon_appliers`, `restaurant_offer_events`, `coupon_menu_items`: RLS on, **no policies, no client grants** (the `restaurant_commissions` pattern).
- New `orders` / `order_items` columns: readable through the existing grants, writable by no client.
- New public functions: EXECUTE for `authenticated` only. New `private` functions: no USAGE for API roles.

Every migration's verify script checks these privileges with the single-query pattern of `023_verify.sql`, so a preview branch (restricted defaults) and production (legacy defaults) are both proven.

## 4. Role and permission validation

| Actor | Can | Cannot |
|---|---|---|
| Owner | Read own orders; accept / progress / decline own pending orders; read own analytics and earnings; manage own offers | Read other restaurants; read commission tables directly; write money columns; cancel orders; use any coupon at their own restaurant (026 guard); write `closed_by`, stamps, reason codes directly |
| Customer | Place orders through `place_order`; cancel own pending orders; preview / list coupons | Call any owner RPC (`NOT_RESTAURANT_OWNER:`); read commission; read other customers' orders |
| Admin (app session) | Everything RLS grants admins (Dashboard-level) | Use coupons; call owner RPCs |
| Admin (SQL Editor) | `private.*` helpers, Table Editor | — (full database owner; actions are audited as `admin`) |
| System (service_role) | Expiry, SMS, push, coupon jobs, account deletion | — (audited as `system`) |

## 5. Server-side discount validation

| Guarantee | Mechanism |
|---|---|
| Price comes from the menu | `place_order` sums `menu_items.price × quantity`; `p_items` unit prices are ignored |
| Discount recomputed | Festival, coupon, offer and (5b) BOGO amounts computed on the server; client claims checked within ₹0.01 (`PRICING_MISMATCH:`) |
| Eligibility at placement | `private.coupon_status()` re-runs under the coupon-row lock: window, audience (incl. `new_to_restaurant`), limits, budget, offers switched off, owner conflict guard |
| Code must have been previewed | `coupon_lookups` within 24 h, else `COUPON_INVALID: not_found` |
| Minimum order | Checked against the server subtotal |
| No impossible offer | CHECKs (ceiling, food never free, bounded, cap required) + owner RPC limits |
| Funding split | `restaurant_funded_discount` computed only in `place_order`; no client can write it |
| Expired offers | `now() >= ends_at` → `expired` at placement, regardless of what the client showed |

## 6. Preventing unauthorized financial access

- `restaurant_commissions`, `order_commissions`, `order_settlement` keep **no client grant**. The only path for an owner is `owner_financial_summary` / `owner_earnings_orders`, which return that owner's own figures (RD17).
- Customers cannot learn a restaurant's rate: they cannot call the owner RPCs, and `orders` still has no commission column.
- `orders.restaurant_funded_discount` is visible to the customer on their own order; it reveals who paid for a discount, not a rate.
- Analytics are computed on request and never stored where a client can read them (the FS10 rule for `restaurant_stats` / `menu_item_stats` is untouched).
- Financial responses are kept in memory only, never in `localStorage` (shared kitchen phones).

## 7. Preventing duplicate order processing

| Duplicate | Prevention |
|---|---|
| Two accepts (two devices, double tap) | `WHERE status = 'pending'`; disabled button while saving |
| Accept after the customer cancelled | Same guard; the cancel commits first or the accept does, never both |
| Decline after accept | `decline_order` `WHERE status = 'pending'`, reports the winner |
| Progress twice | `WHERE status = <current>` |
| Card reappearing after action | `handledOrderIdsRef`, `latestStatus` map |
| Notification twice | Alert keyed by order ID; push and SMS are separate channels by design (escalation) |

## 8. Preventing duplicate coupon redemption

| Path | Prevention |
|---|---|
| Same customer, same offer, twice | `per_customer_limit` counted on live orders by account **or** phone, after the users-row lock |
| Two customers take the last use | Coupon-row lock, then counts |
| Budget overshoot | Budget counted (incl. pending orders) after the lock; refused if this order would exceed it |
| Single-use codes | `coupon_codes.max_uses` counted on live orders |
| Two first-order offers in parallel | Only one live `new_to_restaurant` offer per restaurant |
| A failed order | Not live → its use returns automatically (nothing to release, nothing to forget) |

## 9. Concurrency

Lock order is fixed, so no cycle can form:

| Transaction | Locks, in order |
|---|---|
| `place_order` with an offer | `delivery_config` (FOR SHARE) → caller's `users` row (FOR UPDATE) → `coupons` row (FOR UPDATE) |
| `owner_create_offer` | `restaurant_offer_settings` row (FOR UPDATE) |
| `owner_update_offer`, `owner_set_offer_active`, `owner_archive_offer` | `coupons` row (FOR UPDATE) |
| Ankit editing `restaurant_offer_settings` | that row |
| Status changes | the `orders` row (implicit) |

`place_order` reads `restaurant_offer_settings` without a lock; an offer switched off a moment earlier applies to an order already past that read, which is the same "last order before the switch" outcome as today's coupon edits.

## 10. Input validation

| Input | Server rule |
|---|---|
| Order IDs, coupon IDs | `uuid` typed parameters |
| Reason codes | FK + `actor` match + `active` |
| Notes | trimmed, length limits; stored as plain text |
| Periods | Enum + date rules (`INVALID_RANGE:`) |
| Offer JSON | Only known keys are read; types cast explicitly; every field range-checked (07 §5.1); unknown keys ignored |
| Codes | Normalised to `[A-Z0-9]{4,16}`; reserved prefixes refused |
| Text shown to customers (offer title, description, decline note) | Plain text with length limits; React escapes output; no HTML or links rendered |

No dynamic SQL is used in any proposed function (all statements are static with bound parameters), so there is no SQL-injection surface. The client mirrors these rules for fast feedback only.

## 11. Audit logging

| Log | Records | Written by | Read by |
|---|---|---|---|
| `order_status_events` | Every status change: from, to, actor role, actor ID, reason, time | AFTER trigger (SECURITY DEFINER) | Ankit (SQL Editor) |
| `orders.closed_at / closed_by / close_reason_code` | Final outcome of each order | BEFORE trigger | Owner (history), Ankit |
| `restaurant_offer_events` | Terms accepted, offers created / updated / paused / resumed / archived, refused attempts | Owner RPCs | Ankit |
| `coupon_lookups` (existing, 2 days) | Every coupon lookup | `preview_coupon` | Engine rate limit |
| `coupon_appliers` | First and last lookup per customer per coupon | `preview_coupon` | Owner (counts only), Ankit |

The order audit trigger swallows its own errors (with a WARNING) so it can never block an accept or a delivery (the 028 doctrine); `035_verify.sql` reports any order whose latest status has no matching event. Supabase API logs (about 7 days retention) remain the source for request-level forensics.

## 12. Financial integrity

1. **Single formula.** Order value, payout and RedLotus gross come from `order_settlement`; owner earnings read that view; Ankit's statement reads that view.
2. **Snapshots.** `unit_price`, `discount_amount`, fees, `order_commissions` (rate, amount, base), `restaurant_funded_discount` are written once at placement and never by a client.
3. **Exact arithmetic.** `numeric` throughout; commission rounded per order to the paisa; sums of rounded values, so lists reconcile with totals exactly.
4. **Identities checked in tests:** `total = items − discount + fees`; `payout + redlotus_gross = total`; `restaurant_funded_discount ≤ discount_amount`; `delivered_value = Sales`.
5. **History never rewritten.** Renaming dishes (snapshot), changing rates (snapshot), editing offers after use (locked) cannot change past figures.

## 13. Coupon and offer abuse

| Abuse | Mitigation | Residual risk |
|---|---|---|
| Owner orders from own restaurant with an offer | 026 conflict guard (owner account, owner phone, restaurant phone) | Owner using a friend's phone; visible in `private.coupon_uses` |
| Owner farms RedLotus festival funding through an offer | RD22-B: restaurant pays the part above the festival discount | Same as today's festival exposure |
| Offer typo (₹500 instead of ₹50) | Restaurant ceiling ₹200 default, global ₹500, percent ≤ 50, budget or limit required | Within limits, by design |
| Customer multi-accounts for first-order offers | Account or phone match; one number = one account (033) | Second SIM |
| Guessing codes | Preview-before-place, 10 misses / hour, random 8-character secret codes | Negligible |
| Owner probing codes through create | 20 attempts / hour, logged | Negligible |
| Forgotten offer running forever | `ends_at` required, ≤ 90 days | — |
| Restaurant leaves or misbehaves | `offers_enabled = false` stops all its offers at once | — |

## 14. Privacy

- **Customer details for owners** follow RD1: name only on new orders; phone and address only where delivery needs them; never in history, analytics or earnings.
- `coupon_appliers` holds user IDs but only counts leave the database; account deletion removes the user's rows.
- Offer performance shows counts, never which customer applied or ordered.
- Owners share phones with staff: financial pages cache nothing on the device (6); a PIN or hide-amounts option is an open question.

## 15. Threat model

| # | Threat | Actor | Vector | Mitigation |
|---|---|---|---|---|
| T1 | Read another restaurant's orders or sales | Owner | Direct API call | RLS; owner RPCs derive the restaurant from the session |
| T2 | Read commission rates | Customer / owner | Table or view read | No grants; DEFINER RPCs scoped and role-checked |
| T3 | Forge an order's status or money | Owner | `PATCH` other columns | 025 column grant; triggers; immutable stamps |
| T4 | Fake "cancelled by customer" to avoid a reason | Owner | `PATCH status = cancelled` | Transition trigger: only the customer (or admin) can cancel |
| T5 | Accept a long-expired order | Owner | `PATCH` after `expires_at` | `ORDER_EXPIRED:` |
| T6 | Decline another restaurant's order | Owner | `decline_order` with a foreign ID | Ownership check inside the function |
| T7 | Change an offer's terms after customers relied on them | Owner | `owner_update_offer` | Locked fields after first use |
| T8 | Oversell an offer | Customers in parallel | Simultaneous orders | Coupon-row lock + counts after the lock |
| T9 | Use a first-order offer twice | Customer | Second account, same phone | Phone match; lock serialisation |
| T10 | Set the restaurant-funded share low | Owner / client | Request tampering | Computed only in `place_order` |
| T11 | Hide who closed an order | Anyone | Direct writes | `closed_by` derived by trigger, no client grant |
| T12 | Audit failure blocks business | — | Trigger error | Audit trigger swallows its own errors; verify query |
| T13 | XSS via offer text | Owner | Title / description | Plain text, React escaping, length limits |
| T14 | Data leak on a shared phone | Staff | Same login | No local caching of money; open question on PIN |

## 16. Review checklist for every pull request

- [ ] Every new table: RLS enabled, REVOKE first, only intended grants, `service_role` grant.
- [ ] Every new function: `search_path = ''`, schema-qualified, REVOKE / GRANT as specified, `STABLE` when read-only.
- [ ] Every owner RPC derives the restaurant from `private.caller_restaurant_id()` and accepts no restaurant argument.
- [ ] No `private` function in an index, CHECK or default on a client-written table.
- [ ] Trigger functions that touch no-grant tables are SECURITY DEFINER; INVOKER trigger functions call nothing in `private`.
- [ ] No client write grant added for any money, stamp, actor or reason column.
- [ ] `<n>_verify.sql` covers privileges, constraints, trigger order and function security; `<n>_e2e.sql` covers isolation with two owners and a customer.
- [ ] Supabase security and performance advisors run on the preview branch after the migration.
- [ ] Old Android bundles still work (no signature change to existing RPCs; no grant removed that they use).
