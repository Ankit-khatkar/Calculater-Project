# Restaurant Owner Dashboard Enhancements — Technical Documentation

> **Status:** Draft for review (2026-11-28). Documentation only.
> No application code, migration, schema, API, configuration or package was changed to produce it.
> Every SQL, TypeScript and JSON snippet in this folder is **illustrative**. None of it is a migration, and none of it should be run.
> Implementation starts only after Ankit approves these documents and the decisions in [14-open-questions-and-decisions.md](14-open-questions-and-decisions.md).

## 1. What this is

RedLotus already has a working owner dashboard (`/dashboard`, `/dashboard/menu`, `/dashboard/reviews`). This folder plans five enhancements to it:

| # | Feature | What already exists | What is new | Layers touched |
|---|---|---|---|---|
| 1 | **Advanced Order Management** | Live pending / active / today's-history board with Realtime, accept with ETA, decline with a free-text reason, race guards, repeating sound alert, push + SMS backstops | Full order history with search, filters and pagination; order details; structured rejection reasons; who-closed-the-order metadata; an audit trail; alerts that keep working on every owner page; connection status; order ID and payment method on cards | Frontend, backend (one RPC, triggers), database (columns, one reference table, one audit table, indexes) |
| 2 | **Sales and Revenue Analytics** | Nothing for owners (Today's History list only). Admin-only reports in the `private` schema | Sales, orders, AOV, completion and cancellation rates, daily / weekly / monthly revenue, trend charts, best sellers, period comparison | Frontend, backend (two read RPCs), database (indexes, an item-name snapshot) |
| 3 | **Menu Management UI** | Full CRUD for dishes, availability toggle, image upload, Pure Veg guard | Better layout, search, filters, counts, accessible dialogs | **Frontend only.** No backend or schema change |
| 4 | **Financial Overview** | Settlement logic exists for admin only (`order_settlement` view, `order_commissions`), deliberately unreadable by owners | Total order value and restaurant earnings, traceable to each order | Frontend, backend (two read RPCs). No new financial data source; several **data gaps** are listed |
| 5 | **Offers and Promotions Manager** | A complete coupon engine (027–029): percent / flat / free-delivery coupons, windows, limits, budgets, new-customer audience, race-safe redemption. **RedLotus funds every coupon and only Ankit can create them** | Restaurant-created, restaurant-funded offers managed from the dashboard; first-order-at-this-restaurant offers; BOGO and item-restricted offers (later phase); campaign performance | Frontend, backend (RPCs, `place_order` internals), database (coupon columns, settings table, rollup table) |

The single most important finding: **Feature 5 must extend the existing coupon engine, not add a second promotion system.** Most of the requested rules (percent and flat discounts, caps, minimum order, start and end dates, time windows, per-customer and total limits, budgets, case-insensitive codes, concurrency-safe redemption, server-side validation) already exist and are tested. What is missing is who funds the offer, who can create it, and how the restaurant's payout reflects it.

## 2. Reading order

| File | Read it for |
|---|---|
| [01-codebase-analysis.md](01-codebase-analysis.md) | What exists today, verified file by file; reusable pieces; limitations found |
| [02-functional-requirements.md](02-functional-requirements.md) | User stories and acceptance criteria for all five features |
| [03-order-management-technical-design.md](03-order-management-technical-design.md) | Feature 1: lifecycle, Realtime, transitions, cancellation metadata, sound alerts, races |
| [04-sales-analytics-technical-design.md](04-sales-analytics-technical-design.md) | Feature 2: every metric's formula, IST periods, comparisons, queries, performance |
| [05-menu-management-ui-redesign.md](05-menu-management-ui-redesign.md) | Feature 3: current UI, proposed UI, and proof that no backend change is needed |
| [06-financial-overview-technical-design.md](06-financial-overview-technical-design.md) | Feature 4: total order value, restaurant earnings, data mapping, data gaps |
| [07-offers-promotions-technical-design.md](07-offers-promotions-technical-design.md) | Feature 5: offer model, funding, first-order, BOGO, redemption, campaign analytics |
| [08-database-schema-design.md](08-database-schema-design.md) | Every proposed table, column, constraint, index and RLS policy in one place |
| [09-api-and-service-specification.md](09-api-and-service-specification.md) | Every new or changed operation: request, response, validation, errors, transactions |
| [10-security-and-data-integrity.md](10-security-and-data-integrity.md) | Isolation, RLS, financial integrity, coupon abuse, concurrency, audit |
| [11-ui-ux-design-specification.md](11-ui-ux-design-specification.md) | Navigation, page layouts, components, states, responsive behaviour, accessibility |
| [12-testing-strategy.md](12-testing-strategy.md) | Unit, integration, security and UI tests, with edge cases and expected outcomes |
| [13-implementation-roadmap.md](13-implementation-roadmap.md) | Phases, tasks, dependencies, complexity, acceptance and rollout steps |
| [14-open-questions-and-decisions.md](14-open-questions-and-decisions.md) | Decisions RD1–RD30 that need Ankit's approval, and missing information |

## 3. Shared vocabulary

These terms mean the same thing in every document.

| Term | Meaning | Source of truth |
|---|---|---|
| **Order value** (menu value) | The pre-discount menu total of an order: `Σ order_items.unit_price × quantity`. Equal to `total_amount + discount_amount − delivery_fee − platform_fee − surge_fee`. The only money figure owners see today. | `menuValue()` in `src/pages/dashboard/utils.ts`; `orderValueLabel()` in `supabase/functions/send-push/index.ts` |
| **Customer total** | `orders.total_amount`: what the customer pays the rider. Includes RedLotus's delivery, platform and surge fees. **Never shown to owners** (CLAUDE.md). | `recalculate_order_total()` (022) |
| **Completed order** | `status = 'completed'` ("Delivered"). Under cash on delivery, the RedLotus rider has collected the cash. | `order_status` enum |
| **In-progress order** | `pending`, `accepted`, `preparing` or `out_for_delivery` | |
| **Unfulfilled order** | `declined` (restaurant), `expired` (no response in 15 min), `cancelled` (customer) | |
| **Live order** (coupon engine term) | Any status except `declined`, `expired`, `cancelled`. Coupon limits count live orders. | 027 header |
| **Business day** | An IST calendar day, 00:00 to 24:00 `Asia/Kolkata` (proposed, RD12) | |
| **Short order ID** | First 8 hex characters of `orders.id`, upper-case, e.g. `#3F9A1C2B`. Customers already see this on `/orders/:id`. | `src/pages/orders/OrderStatus.tsx:320` |
| **Commission** | `order_commissions.commission_amount`, snapshotted per order at placement | 022 |
| **Restaurant earnings** | Order value − commission − restaurant-funded discount, over completed orders (defined in 06) | `order_settlement.restaurant_payout` (022, 027) |
| **RedLotus-funded discount** | The festival discount (`discount_config`) and every coupon today | 006, 027 |
| **Restaurant-funded discount** | New: the part of an order's discount that the restaurant pays for under Feature 5 | Proposed `orders.restaurant_funded_discount` |
| **RDn** | A decision in [14-open-questions-and-decisions.md](14-open-questions-and-decisions.md) | |

## 4. Conflicts with the current product rules

Several requirements conflict with rules recorded in `CLAUDE.md` or in earlier plans. The documents do not silently resolve them; each is a decision for Ankit.

| Requirement | Existing rule | Where it is decided |
|---|---|---|
| Show "customer information (name only)" on incoming orders | Cards show name, phone, call button, address and a Navigate link | RD1 |
| Show the order's "total amount" | Owners see only "Order value"; the customer total is never shown to owners | RD2 |
| Show "payment method" and filter by payment status | COD only; no `payment_method` or `payment_status` column exists | RD3 |
| "Avoid repeated sounds for the same order" | Since 1.1.2 the alert deliberately repeats every 30 s until the order is handled, because owners were missing orders | RD4 |
| Record cancellations by an administrator | The state machine has no admin path; Ankit works in the Supabase Dashboard, where edits carry no user identity | RD7 |
| Show restaurant earnings | Commission is deliberately unreadable by any client role, and "no owner surface names commission" | RD17 |
| Restaurant-created, restaurant-funded offers | Coupon plan D1: "RedLotus pays for every coupon"; restaurant-funded offers and BOGO are listed v2 items (`v2_deferred_issues.md` §8) | RD21–RD24 |

## 5. Ground rules carried into every design

These come from `CLAUDE.md` and the existing migrations. Every proposal in this folder follows them.

1. **The database is the authority for money.** Prices, discounts, fees, commission, earnings and eligibility are computed or re-checked on the server. The client only displays.
2. **Snapshots, not live lookups.** Historical money comes from columns written at order time (`unit_price`, `discount_amount`, fee columns, `order_commissions`), never from today's menu prices or config.
3. **Owners write only through narrow paths.** Column grants (024, 025) and SECURITY DEFINER RPCs scoped to the caller's restaurant (the `cancel_order` shape).
4. **Every new table, function and client-written column carries its own explicit GRANT / REVOKE** (023, 024). Preview branches start with restricted privileges.
5. **Never put a `private` function in an index, CHECK or default on a table clients write** (027 lesson).
6. **Stable error prefixes** (`PRICING_MISMATCH:`, `COUPON_INVALID:` style) that the frontend maps to copy.
7. **Owner code stays in lazy chunks.** Customers never download owner code.
8. **No new dependencies without a clear reason.** Charts are hand-drawn SVG, like the confetti in `src/lib/confetti.ts`.
9. **Release discipline.** Migrations are rehearsed on the PR's preview branch, `db push` happens before merge, Ankit reviews every PR by hand, and nothing ships during 12–2 PM or 7–9:30 PM IST.

## 6. What happens next

1. Ankit reviews these documents and answers RD1–RD30.
2. The documents are updated with the answers.
3. Implementation follows [13-implementation-roadmap.md](13-implementation-roadmap.md), one phase per pull request (or per pair of pull requests where a migration must land first).
