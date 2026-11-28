# 01 — Codebase Analysis

> Documentation only. Everything below was verified by reading the repository on 2026-11-28 (`main` at `472ae03`). Production can differ from the migrations where something was created by hand in the Supabase Dashboard; where that matters, the text says "verify on production".

## 1. Method

Read in full or in the relevant sections:

- Owner pages: everything under `src/pages/dashboard/` (live board, modals, alert hook, push banner, history, utils, types), `src/pages/dashboard/menu/*`, `src/pages/dashboard/reviews/ReviewsManager.tsx`.
- Routing and auth: `src/App.tsx`, `src/main.tsx`, `src/components/ProtectedRoute.tsx`, `src/context/AuthContext.tsx`, `src/components/Navbar.tsx`, `src/lib/navigation.ts`.
- Shared libraries: `src/lib/errors.ts`, `format.ts`, `orderStatus.ts`, `pricing.ts` (exports), `coupons.ts` (exports), `couponsApi.ts`, `push.ts`, `appResume.ts`, `pagedFetch.ts`, and the `src/components/ui/*` primitives.
- Database: migrations 001–004, 006, 010, 012–014, 018, 022–025, 027, 028, 030–033 (others by grep).
- Edge Functions: `send-push`, `expire-orders`, `notify-pending-orders`, `delete-account`.
- Existing plans: `phase2_owner_dashboard_plan.md`, `owner_menu_management_plan.md`, `coupons_and_promo_codes_plan.md`, `distance_based_delivery_plan.md`, `v2_deferred_issues.md`, `phone_otp_login_plan.md` §2.5.

## 2. Frontend architecture

| Aspect | Finding |
|---|---|
| Stack | React 19, TypeScript (strict, `verbatimModuleSyntax`), Vite 8, `react-router` v8 (`Routes`, `Route`, `Link`, `Navigate`). Plain CSS files next to components. `lucide-react` icons. No chart, table, form or state-management library. `styled-components` is installed but unused. |
| Providers (`main.tsx`) | `BrowserRouter` → `AuthContextProvider` → `DiscountConfigContextProvider` → `DeliveryConfigContextProvider` → `CartContextProvider` → `App`. Nothing owner-specific. |
| Owner routes (`App.tsx:186–209`) | `/dashboard` → `OwnerDashboard`, `/dashboard/menu` → `MenuManager`, `/dashboard/reviews` → `ReviewsManager`. Each is `React.lazy` and wrapped in `<ProtectedRoute role="owner">`. Customers never download them. |
| Shell | Owner pages render **outside** `CustomerShell`. Each page renders the marketing `Navbar` itself. For owners, `Navbar` shows three text links (Dashboard, Menu, Reviews) and collapses to a hamburger below 768 px. There is no owner sub-navigation and no owner layout route. |
| Restaurant resolution | Each owner page fetches `restaurants … .eq("owner_id", user.id).maybeSingle()` on mount (three separate implementations). A `null` result renders `OnboardingIncomplete`. `restaurants.owner_id` is `UNIQUE`, so an owner has at most one restaurant. |
| Styling | Customer screens use the `--rl-*` tokens in `src/styles/tokens.css` and the primitives in `src/components/ui/`. **Owner pages still use hard-coded hex colours** (`#d63031`, `#fdf8f6`, `#e8e2dc` …) in their own CSS; the redesign plan left them out of scope. |
| Dialogs | Owner dialogs (`AcceptOrderModal`, `DeclineModal`, `MenuItemEditor`) are hand-rolled: autofocus, Escape, backdrop click, focus restore. They do **not** use the shared `Dialog` / `Sheet` / `useOverlay`, so they have no focus trap and do not register with `src/lib/backStack.ts`. |
| Toasts | Owner-only `Toast` component: one toast at a time, 3 s, click to dismiss. A second toast replaces the first. |

## 3. Backend architecture

There is no custom API server. The browser and the Android app (Capacitor 8, same bundle) talk to Supabase directly:

```
Browser / Android WebView
   │  supabase-js (anon key + user JWT)
   ├── PostgREST  ── tables (RLS + column grants)            e.g. orders, menu_items
   ├── PostgREST  ── RPCs (SECURITY DEFINER, scoped by auth.uid())  place_order, cancel_order, …
   ├── Realtime   ── postgres_changes on public.orders (RLS-filtered per subscriber)
   └── Storage    ── menu-images bucket (owner folders, RLS via owns_menu_image())

pg_cron (every minute) ──► Edge Functions (service_role, X-Cron-Secret)
   expire-orders         pending → expired after expires_at
   notify-pending-orders one SMS per order pending ≥ 1 min (MSG91)
Database Webhook on orders INSERT/UPDATE ──► send-push (FCM HTTP v1)
pg_cron daily/nightly ──► coupon-jobs (win-back, prune lookups), private.refresh_browse_stats()
```

**Service layers in the frontend are thin.** Most owner data access is inline in components (`OwnerDashboard.tsx` builds its own queries). Two exceptions follow a data-layer pattern worth reusing: `src/pages/dashboard/menu/menuApi.ts` (list / create / update / availability / image) and `src/lib/couponsApi.ts` (RPC wrappers plus error-prefix parsing).

## 4. Database: tables and relationships relevant to the dashboard

```
users (1) ──owner_id UNIQUE── (1) restaurants (1) ──< menu_items
  │                                   │                    │
  │ customer_id (RESTRICT)            │ restaurant_id       │ menu_item_id (RESTRICT)
  └────────────────< orders >─────────┘                    │
                        │ (1)                               │
                        ├──< order_items >──────────────────┘
                        ├──(1) order_commissions   (022, no client grant)
                        ├── coupon_id ──> coupons ──< coupon_codes ──< coupon_lookups (027)
                        └── delivery_config_version ──> delivery_config_history (022)
restaurants (1) ──(1) restaurant_commissions (022, no client grant)
restaurants (1) ──(1) restaurant_stats (031/032, public read)
menu_items  (1) ──(1) menu_item_stats  (032, public read)
```

### 4.1 `orders` columns, by migration

| Migration | Columns | Notes |
|---|---|---|
| 001 | `id`, `customer_id`, `restaurant_id`, `status`, `total_amount`, `delivery_address`, `special_instructions`, `decline_reason`, `created_at`, `updated_at`, `expires_at` | CHECK: `declined` requires a non-empty `decline_reason` |
| 004 | `customer_name`, `customer_phone` | Snapshots at placement |
| 006 | `discount_amount`, `delivery_fee` | Snapshot of the resolved rupee discount |
| 010 | `owner_notified_at` | SMS claim marker |
| 014 | `eta_minutes` (10–120), `accepted_at` | Trigger-stamped, immutable |
| 015 | `delivery_lat`, `delivery_lng` | Pin; a pricing input since 022 |
| 022 | `delivery_base_fee`, `delivery_distance_fee`, `delivery_distance_km`, `platform_fee`, `surge_fee`, `surge_label`, `delivery_config_version` | Fee decomposition snapshot |
| 027 | `coupon_id`, `coupon_code_id`, `coupon_code`, `coupon_delivery_waiver`, `auto_discount_forgone` | The coupon's whole value lives in `discount_amount` |
| 030 | `preparing_at`, `out_for_delivery_at`, `completed_at` | Server-stamped, immutable, no backfill |

**Not present:** `payment_method`, `payment_status`, any timestamp for `declined` / `expired` / `cancelled`, any record of *who* closed an order, a structured reason code, any refund or adjustment column.

### 4.2 `order_items`

`id`, `order_id` (CASCADE), `menu_item_id` (RESTRICT), `quantity` (> 0), `unit_price` (> 0, the menu list price at placement since 006). **No name or veg snapshot.** Owners and customers read the dish name through the live `menu_items` join.

### 4.3 Indexes that exist (from migrations)

| Index | Columns |
|---|---|
| `idx_orders_restaurant_status` | `orders (restaurant_id, status)` |
| `idx_orders_customer_created` | `orders (customer_id, created_at DESC)` |
| `idx_orders_pending_expiry` | `orders (status, expires_at) WHERE status = 'pending'` |
| `idx_orders_pending_alert` | `orders (created_at) WHERE status = 'pending' AND owner_notified_at IS NULL` |
| `idx_orders_coupon`, `idx_orders_coupon_code` | partial, on the coupon FKs |
| `idx_orders_customer_phone10` | expression on the last 10 digits of `customer_phone` |
| `idx_order_commissions_restaurant` | `order_commissions (restaurant_id, created_at DESC)` |

**Missing for the new features:** `orders (restaurant_id, created_at)`, `order_items (order_id)`, `order_items (menu_item_id)`. No migration creates them. Postgres does not index foreign keys automatically. Verify on production with `select indexname, indexdef from pg_indexes where tablename in ('orders','order_items');` before adding any, in case one was created by hand.

## 5. Authentication and authorization

| Layer | Finding |
|---|---|
| Login | Partners and admin sign in with email and password at `/partner/login`. Customers use phone OTP (033). |
| Roles | `users.role`: `customer | owner | admin`. `get_user_role()` (SECURITY DEFINER) is used inside RLS policies. Only service_role can change `role` (024 column grants). |
| Route guard | `ProtectedRoute role="owner"` redirects signed-out visitors to `/partner/login?next=…` and other roles to `/`. This is UX only; the database enforces access. |
| Row access | RLS on every table (details in §13). |
| Column access | 024 and 025: owners may UPDATE only `restaurants.is_open`, the `menu_items` business columns, and `orders.status`, `orders.eta_minutes`, `orders.decline_reason`. Nobody but `place_order` may INSERT orders. |
| Privileged paths | SECURITY DEFINER RPCs that check `auth.uid()` themselves: `place_order`, `cancel_order`, `submit_order_review`, `preview_coupon`, `list_offers`, `get_my_referral_code`, `register_device_token`. |
| Private schema | `private.*` holds the coupon engine, admin helpers and reports. API roles have no USAGE on it. |

Note on doc drift: `v2_deferred_issues.md` §1 still describes owners as able to update every column of their restaurant. Migration 024 closed that (owners hold `UPDATE (is_open)` only).

## 6. Owner dashboard structure (`src/pages/dashboard/`)

| File | Responsibility |
|---|---|
| `OwnerDashboard.tsx` (795 lines) | Orchestrator. Resolves the restaurant; holds pending / active / history state; initial fetches; Realtime channel; catch-up on reconnect and app resume; accept, progress and decline handlers with race guards; tickers; toasts. |
| `RestaurantHeader.tsx` | Sticky header: name, cuisine, address, bell (three states), open/closed switch, helper line. |
| `PendingOrdersSection.tsx`, `PendingOrderCard.tsx` | Countdown with urgency classes, "Order value", item lines with prices, handover note, customer name / phone / Call / address / distance / Navigate / notes, Accept and Decline. |
| `ActiveOrdersSection.tsx`, `ActiveOrderCard.tsx` | Status badge, "Promised by" line (late flag), order value, items, customer block, 5-step tracker, one next-step button. |
| `HistorySection.tsx` | Collapsed list of **today's** terminal orders: time, order value, status badge, decline reason. No order ID, items, search, filters or pagination. |
| `AcceptOrderModal.tsx` | ETA chips 20 / 30 / 45 / 60 (30 preselected), confirm autofocused. |
| `DeclineModal.tsx` | Free-text reason, 3–200 characters, shown to the customer. |
| `useNewOrderAlert.ts`, `orderAlertRules.ts` | Sound and title-flash alert driven by the list of waiting orders (details in §11). |
| `OwnerPushBanner.tsx` | Native only: asks for notification permission; warns when notifications or the `owner_orders` channel are blocked. |
| `utils.ts`, `types.ts` | Select strings, status sets, `NEXT_STEP`, tracker helpers, `menuValue()`, `formatPrice()`, `telHref()`, `mapsLink()`, `remaining()`, `urgencyClass()`, `istDayStart()`. |
| `menu/*` | Menu management (§9). |
| `reviews/ReviewsManager.tsx` | Read-only reviews: average, distribution, worst-first dish ratings, recent reviews (up to 200). |

## 7. Order management implementation

**Fetching.** Three initial queries per restaurant: pending (`PENDING_ORDER_SELECT`, oldest first), active (`accepted | preparing | out_for_delivery`), and today's history (`completed | declined | expired | cancelled` with `created_at >= istDayStart()`).

**Realtime.** One channel `owner-${restaurantId}` with two `postgres_changes` listeners filtered by `restaurant_id`:

- `INSERT` → re-fetch the row with joins (the payload is flat) → append to pending if still `pending`. If the fetch fails, re-fetch all pending.
- `UPDATE` → move the order between sections by `payload.new.status`, reading current state through refs. An UPDATE for an order not in local state is ignored ("reconnect refetch will catch it").
- `subscribe` callback → the first `SUBSCRIBED` re-reads pending (closes the gap between the initial fetch and the subscription); every later `SUBSCRIBED` (a reconnect) runs `catchUp()`, which re-fetches all three sections, one run at a time. `CHANNEL_ERROR`, `TIMED_OUT` and `CLOSED` are not handled or shown.
- `onAppResume` (tab visible again or Capacitor `resume`) also runs `catchUp()`.

**Mutations.** All three use the conditional-update race guard:

```ts
supabase.from("orders")
  .update({ status: "accepted", eta_minutes })      // or the next status, or declined + reason
  .eq("id", orderId).eq("status", expectedStatus)
  .select("id, status, …");
// 0 rows = lost race (expired, cancelled, or handled on another device) → toast + refetch
```

Accepted and declined order IDs go into `handledOrderIdsRef` so an in-flight refetch cannot bring them back. The Realtime echo of the owner's own update is a no-op because of existence checks.

**What the owner sees.** Only one money figure: "Order value" (`menuValue()`). The customer's total, fees, discounts, coupon codes and commission are deliberately not shown. Cards show no order ID and no payment method.

## 8. Order lifecycle and status transitions

`order_status` enum: `pending | accepted | preparing | out_for_delivery | completed | declined | expired | cancelled`.

```
pending ──accept (owner, ETA required)──► accepted ──► preparing ──► out_for_delivery ──► completed
   │
   ├──decline (owner, reason required)──► declined
   ├──expire (cron, after expires_at = created_at + 15 min)──► expired
   └──cancel (customer only, via cancel_order RPC)──► cancelled
```

Enforced by `public.enforce_status_transition()` (003, rewritten in 013): any other change raises `Invalid status transition from X to Y`; `pending → cancelled` raises unless `auth.uid() = customer_id`. There is no admin path, and no transition out of `accepted` other than forward. A Dashboard (SQL / Table Editor) edit runs with no JWT, so the trigger cannot tell an admin from a system job.

BEFORE UPDATE triggers on `orders` fire in name order:

1. `check_status_transition` — validates the transition (003/013).
2. `set_orders_updated_at` — `updated_at = now()`.
3. `stamp_order_accept` — requires `eta_minutes` on accept, stamps `accepted_at`, keeps both immutable (014).
4. `stamp_order_progress` — stamps `preparing_at` / `out_for_delivery_at` / `completed_at`, immutable (030).

AFTER triggers: `coupon_programs_on_status` (028, issues apology / milestone / referral codes; swallows its own errors so a coupon bug never blocks a status change). BEFORE INSERT: `check_order_placement` (restaurant open), `orders_require_verified_phone` (033), `stamp_order_progress` (clears stamps). The Database Webhook to `send-push` fires after commit.

**Eligibility gap.** `expires_at` is checked only by the cron. Accepting an order whose 15 minutes are up, but which the cron has not flipped yet (up to about one minute), succeeds. `PendingOrderCard` keeps Accept enabled after the countdown shows 00:00.

## 9. Menu management implementation (`src/pages/dashboard/menu/`)

| Piece | Behaviour |
|---|---|
| `MenuManager.tsx` | Resolves restaurant (with `is_pure_veg`), lists dishes sorted by name, optimistic availability toggle with rollback, add / edit dialog, toast. No search, filter, counts or grouping. |
| `MenuItemRow.tsx` | Thumbnail, veg mark, name, "Out of stock" chip, description, price, availability switch, Edit. |
| `MenuItemEditor.tsx` | Name (≤ 80), description (≤ 300), price (> 0, ≤ 2 decimals), veg / non-veg (forced choice; non-veg disabled for Pure Veg), image. Inserts or updates the row first, then uploads the image, so an image failure never loses the dish. |
| `ImageUploader.tsx`, `imageCompression.ts` | JPEG / PNG / WebP; EXIF-aware canvas compression to < 115 KB (bucket cap 120 KiB). |
| `menuApi.ts` | The only data layer: `listMenuItems`, `createMenuItem`, `updateMenuItem`, `setAvailability`, `uploadMenuImage` (`menu-images/{restaurant_id}/{item_id}.{ext}`, `?v=` cache-buster, best-effort delete of the old key), `removeMenuImage`. |
| `types.ts` | `validateDraft()` (unit-tested), `mapMenuError()` (maps `PURE_VEG_RESTAURANT:`), `sharedKeyFromUrl()`. |

Database rules the UI must respect: owners may INSERT and UPDATE only `name`, `description`, `price`, `is_veg`, `is_available`, `image_url` (+ `restaurant_id` on insert) (024); there is **no DELETE** (no policy, and `order_items.menu_item_id` is `ON DELETE RESTRICT`), so the availability switch is the "remove from menu" action; Pure Veg restaurants cannot have an available non-veg dish (031 triggers); menu categories do not exist (v2).

## 10. Payments and transactions

- **Cash on delivery only.** No payment gateway, no payment tables, no refunds. "Cash on delivery" is hard-coded copy in `Checkout.tsx:902` and `ConfirmOrderModal.tsx:126`.
- **Who pays whom.** The RedLotus rider collects `total_amount` from the customer. RedLotus pays the restaurant `items_subtotal − commission` and keeps `commission + delivery + surge + platform − discount` (`distance_based_delivery_plan.md` §7). Subscription (₹1,500–2,000 per month) is netted offline.
- **Pricing authority.** `place_order` v5 (027, 13 arguments) recomputes the subtotal from `menu_items.price`, the festival discount, the distance-based delivery fee, platform and surge fees, applies at most one coupon (instead of the festival discount), checks the client's claims (±₹0.01, delivery ±₹1), writes the order, the items and the `order_commissions` row in one transaction.
- **Commission.** `order_commissions.commission_amount = ROUND(items_subtotal × commission_percent / 100, 2)`, on the pre-discount subtotal, snapshotted per order. `restaurant_commissions` and `order_commissions` have no grant to `anon` or `authenticated`.
- **Settlement view.** `public.order_settlement` (022, updated 027), `security_invoker`, no client grant:
  - `restaurant_payout = items_subtotal − commission`
  - `redlotus_gross = total_amount − restaurant_payout`
  - It covers every order of every status; the monthly statement filters `status = 'completed'` and groups by `created_at` month.
- **Historical caveats.** Orders before migration 006 (May 2026) stored the post-discount price in `unit_price`; orders before the 022 cutover (16 Sep 2026, 22:09 IST) have no `order_commissions` row; orders before 030 (2 Nov 2026) have no progress stamps.

## 11. Notifications

| Channel | Implementation | Limits |
|---|---|---|
| In-app sound | `useNewOrderAlert(waitingOrders)`: an `HTMLAudioElement` singleton (`/alert_buzz_strong.mp3`). Rings when a new order ID joins the waiting list, then every 30 s (`ALERT_REPEAT_MS`, checked every 5 s) while any waiting order is inside its 15-minute window, until muted. An order with its Accept or Decline dialog open is left out. 1 s debounce. Web: unlocks on the first pointerdown / keydown anywhere. Native: primes on mount (the WebView allows playback without a gesture). Mute is persisted in `localStorage["redlotus_owner_sound_muted"]` with a one-time repair. | **Runs only while `OwnerDashboard` is mounted**, i.e. only on `/dashboard`. |
| Visual | Title flash `(n) New Order(s) — RedLotus` while the tab is hidden; bell needs-unlock state with a pulsing dot and hint text. | No in-page banner or vibration when playback fails while the page is visible. |
| Owner push | `send-push` (Database Webhook on INSERT) sends the owner a push on the loud `owner_orders` channel (importance 5, `order_alert.mp3`) with the order value. `OwnerPushBanner` checks permission and the channel. | No `pushNotificationReceived` handler exists in `src/`; `capacitor.config.ts` says the foreground presentation options are iOS-only. Whether a push is audible while the app is open on another owner page needs checking on a device. |
| SMS backstop | `notify-pending-orders`: one MSG91 SMS to `restaurants.phone` for an order pending ≥ 1 min; claim-then-send on `owner_notified_at`. | One SMS per order, no retry. |
| Customer push | `send-push` on status UPDATE: accepted, preparing, out for delivery, delivered, declined, expired. Skips `cancelled` (the customer's own action). | Would need new copy if admins could cancel (RD7). |

## 12. Database functions, triggers and Edge Functions used by the dashboard

| Object | Kind | Role in the dashboard |
|---|---|---|
| `enforce_status_transition()` | BEFORE UPDATE trigger | State machine |
| `stamp_order_accept()` | BEFORE UPDATE trigger | ETA required, `accepted_at` stamp |
| `stamp_order_progress()` | BEFORE INSERT/UPDATE trigger | Progress stamps |
| `recalculate_order_total()` | AFTER INSERT on `order_items` | `total_amount` identity |
| `private.on_order_status_coupons()` | AFTER UPDATE OF status | Automatic coupons (all programmes seeded off) |
| `place_order(…13 args)` | RPC, SECURITY DEFINER | The only way to create an order |
| `cancel_order(uuid)` | RPC, SECURITY DEFINER | Customer cancellation (pending only), returns false on a lost race |
| `private.refresh_browse_stats()` | nightly pg_cron | Observed prep time, popularity percentiles |
| `private.coupon_performance`, `coupon_uses`, `coupon_daily_spend` | views (admin) | Coupon reports, SQL Editor only |
| `order_settlement`, `order_delivery_margin` | views (admin) | Settlement, margin |
| `expire-orders`, `notify-pending-orders`, `send-push`, `coupon-jobs`, `delete-account` | Edge Functions | Expiry, SMS, push, coupon jobs, anonymisation (scrubs order addresses, keeps `customer_name`) |

## 13. Row Level Security relevant to owners

| Table | Owner can | Mechanism |
|---|---|---|
| `restaurants` | SELECT own; UPDATE `is_open` only | `restaurants_owner_select/update` (scoped `TO authenticated` by 018) + 024 column grant |
| `menu_items` | SELECT own (all, including unavailable); INSERT / UPDATE business columns; no DELETE | 007 policies + 024 column grants |
| `orders` | SELECT every column of own restaurant's orders; UPDATE `status`, `eta_minutes`, `decline_reason` | `orders_owner_select`, `orders_owner_update` (USING only) + 025 column grant + triggers |
| `order_items` | SELECT own restaurant's | `order_items_owner_select` (EXISTS join per row) |
| `order_commissions`, `restaurant_commissions`, `order_settlement` | nothing | no grant at all |
| `coupons`, `coupon_codes`, `coupon_lookups`, `coupon_programs` | nothing | no grant at all |
| `restaurant_stats`, `menu_item_stats`, `restaurant_reviews`, `dish_reviews` | SELECT (public read) | public policies; reviews withhold `customer_id` |

Two consequences for the new features:

1. **The owner can already read their whole order history through the API**, including `customer_phone`, address, pin and `coupon_code`. "Name only" (RD1) can be honoured in the UI, but not enforced in the database without breaking customers: column privileges belong to the `authenticated` role, which owners and customers share.
2. **Financial and coupon data need SECURITY DEFINER read functions** scoped to the caller's restaurant, the shape `v2_deferred_issues.md` §7 already prescribes for an owner settlement screen.

The RLS policies call `auth.uid()` and `get_user_role()` per row (not wrapped in `(select …)`), and the `order_items` owner policy runs an `EXISTS` join per row. That is fine for pages of 25 rows. For aggregates over thousands of orders it is a reason to aggregate inside a scoped function instead of through RLS (see 04 §6).

## 14. Reusable UI components (`src/components/ui/`)

| Component | Use in the new owner pages |
|---|---|
| `Button` / `ButtonLink` (`primary | secondary | tertiary | danger | neutral`, `loading`) | All actions |
| `IconButton` | Header actions, row menus |
| `Chip` (`tone="success"` for applied filters — Ankit's rule) | Status and period filters |
| `Badge` (`brand | success | warning | danger | neutral`) | Status badges, offer states |
| `Card`, `SectionHeader`, `ListRow` | KPI tiles, sections, history rows |
| `Dialog`, `Sheet`, `useOverlay` | Focus trap, Escape, backdrop, scroll lock, Android back. Replace the hand-rolled owner modals. |
| `SegmentedControl` | Period picker, chart granularity |
| `SearchField` | Order ID search, menu search |
| `Skeleton`, `EmptyState`, `InlineNotice` | Loading, empty and error states |
| `VegMark`, `RatingPill` | Dish rows |

Also reusable: `formatRupees`, `formatDateTimeIST`, `formatClockIST` (`src/lib/format.ts`), `humaniseSupabaseError` (`errors.ts`), `onAppResume` (`appResume.ts`), `useMediaQuery` / `DESKTOP_QUERY`, `useNow`, `fetchAllPages` (`pagedFetch.ts`, 1,000-row pages), `ORDER_STATUS` labels and tones (`orderStatus.ts`), `couponAmounts` / `describeDiscount` / `couponMessage` (`coupons.ts`).

## 15. Realtime subscriptions in the app

| Channel | Table / event | Consumer |
|---|---|---|
| `owner-${restaurantId}` | `orders` INSERT + UPDATE, `restaurant_id=eq.X` | `OwnerDashboard` |
| per-order channel | `orders` UPDATE | customer `OrderStatus` |
| config channels | `discount_config`, `delivery_config` UPDATE | the two config contexts |

`orders` is in the `supabase_realtime` publication (006 made it explicit). Realtime does not replay missed events, which is why the dashboard re-fetches on every reconnect.

## 16. Error handling and validation patterns

- **Async errors** go through `humaniseSupabaseError()`: logs the raw error with `[supabase-error]`, maps network errors, `PGRST116`, `42501`, `23505`, `23503`, `23514`, and passes short RPC messages through.
- **Stable prefixes** for domain errors: `PRICING_MISMATCH:`, `COUPON_INVALID: <status>`, `DELIVERY_TOO_FAR:`, `PHONE_NOT_VERIFIED:`, `PURE_VEG_RESTAURANT:`, `REVIEW_NOT_ELIGIBLE:`, `ETA_REQUIRED`. The frontend pattern-matches them (`couponErrorStatus()`, `mapMenuError()`).
- **Lost races are not errors.** Conditional updates that touch 0 rows, and RPCs that return `false` (`cancel_order`), become a warning toast plus a refetch.
- **Validation mirrors the database.** `validateDraft()` mirrors the `menu_items` CHECKs; the coupon TypeScript mirrors (`couponAmounts`) mirror `private.coupon_amounts`. The database is always the final check.
- **Page states** follow a `loading | error | data` triplet with a retry.

## 17. Feature inventory: requirement against the code

| Requirement | Status | Where | Gap |
|---|---|---|---|
| New orders appear without refresh | **Exists** | Realtime INSERT + catch-up | Only on `/dashboard` |
| Order ID on cards | Missing | — | Customers see `#XXXXXXXX`; owners see nothing |
| Customer name | Exists | cards | Phone, address, Navigate also shown (RD1) |
| Items and quantities | Exists | cards | Live dish names (no snapshot) |
| Total amount | Partial | "Order value" | Deliberately not the customer total (RD2) |
| Payment method | Missing | — | COD only; no column (RD3) |
| Distinguish new / accepted / ongoing | Partial | sections + badges | Accepted and Preparing share one colour |
| Subscription failure handling | Partial | catch-up on reconnect / resume | No visible state, no polling fallback |
| No duplicate notifications / processing | Exists | alerted-ID set, list dedupe, race guards, `handledOrderIdsRef` | One INSERT/UPDATE ordering race (03 §4.4) |
| Accept | Exists | AcceptOrderModal + guard | Accept allowed after `expires_at` until the cron runs |
| Reject with reason | Partial | DeclineModal | Free text only, not structured |
| Concurrency safety | Exists | conditional updates + trigger | — |
| Status lifecycle | Exists | trigger | No admin path |
| Order history | Partial | Today's History | Today only, no search, filters, pagination or details |
| Payment status filter | Not applicable | — | No payment status exists |
| Cancellation metadata (who, when, why) | Missing | — | Status implies the actor; no timestamp, code or admin attribution |
| Sound alerts | Exists | `useNewOrderAlert` | Repeats by design (RD4); not on other owner pages |
| Visible fallback when sound fails | Partial | title flash, bell hint | Nothing in-page while visible |
| Sales, AOV, trends, best sellers, comparisons | Missing | — | Admin has `coupon_daily_spend` only |
| Menu UI | Exists | `menu/*` | UI improvements only |
| Total order value, earnings | Missing (owner) | `order_settlement` (admin) | Needs a scoped read RPC; several data gaps |
| Offers manager | Missing (owner) | coupon engine (admin) | Restaurant funding, owner management, BOGO, item rules |
| Campaign performance | Missing (owner) | `private.coupon_performance` (admin) | Owner-scoped version; "applications" history pruned after 2 days |

## 18. Limitations and risks found

| # | Limitation | Evidence | Addressed in |
|---|---|---|---|
| L1 | New-order sound, title flash and Realtime run only on `/dashboard`. With more owner pages, an owner reading analytics or editing the menu hears nothing from the app. | `useNewOrderAlert` and the channel live inside `OwnerDashboard.tsx` | 03 §5 |
| L2 | History covers today only and uses the **device's** midnight, not IST. | `istDayStart()` in `utils.ts` | 03 §6 |
| L3 | Decline reasons are free text; nothing structured for analytics. | `DeclineModal.tsx` | 03 §7 |
| L4 | No record of who closed an order or when (for declined, expired, cancelled). `updated_at` also moves for other reasons (account deletion scrubs addresses). | 001, 030 header | 03 §7 |
| L5 | No audit trail of status changes. The 2026-09-25 audit found an order whose `customer_id` had been changed, actor unknown, because nothing records who wrote what. | `phone_otp_login_plan.md` §2.5 | 03 §8 |
| L6 | Accept succeeds after `expires_at` until the cron runs; the card's Accept stays enabled at 00:00. | `PendingOrderCard.tsx:148`, 014 | 03 §3.3 |
| L7 | Realtime errors are not surfaced; no polling fallback; an UPDATE for an unknown order is ignored; an INSERT re-fetch can race a later UPDATE. | `OwnerDashboard.tsx:263–452` | 03 §4 |
| L8 | Owner dialogs lack a focus trap and Android back handling. | no `useOverlay` / `backStack` in `src/pages/dashboard` | 05, 11 |
| L9 | `order_items` has no dish-name snapshot; a renamed dish rewrites history. | 001, 004 | 04 §5 |
| L10 | Missing indexes for history and analytics. | §4.3 | 08 |
| L11 | Three owner pages each resolve the restaurant separately. | `OwnerDashboard`, `MenuManager`, `ReviewsManager` | 11 §3 |
| L12 | Owner CSS uses hex colours, not tokens. | `*.css` under `dashboard/` | 05, 11 |
| L13 | Historical caveats: pre-006 prices, pre-022 commission, pre-030 stamps. | §10 | 04 §9, 06 §6 |
| L14 | Coupon lookups are pruned after 2 days, so coupon "applications" cannot be reported over time. | `preview_coupon`, `coupon-jobs` | 07 §9 |
| L15 | No payment method, payment status, payout status, subscription billing, adjustments or refunds in the database. | §4.1, §10 | 06 §7 |
| L16 | Owners can read every column of their orders through the API; "name only" cannot be enforced by RLS alone. | §13 | 03 §2, RD1 |
| L17 | A newer toast replaces the previous one immediately. | `Toast.tsx` | 11 §8 |
| L18 | `v2_deferred_issues.md` §1 is out of date (024 fixed it). | 024 | Doc update after approval |
