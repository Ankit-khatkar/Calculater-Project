# 13 — Implementation Roadmap

> Documentation only. No dates are given, because development capacity is not known. Complexity uses a relative scale:
> **S** a day or two of focused work · **M** about a week · **L** one to two weeks · **XL** more than two weeks. Each includes tests and review.

## 1. Phases and dependencies

```
Phase 0  Decisions + checks ──┬──► Phase 1  Order management (035 + owner shell) ──┬──► Phase 2  Sales analytics (036)
                              │                                                    │        │
                              │                                                    │        ▼
                              │                                                    │   Phase 4  Financial overview (037)
                              │                                                    │        │
                              │                                                    │        ▼
                              │                                                    │   Phase 5a Offers (038) ──► Phase 5b BOGO (039)
                              │                                                    │
                              └──► Phase 3  Menu UI (frontend only) ◄── can start any time; easier after the shell
Phase 6  Integration, security review, final validation — after each of 1, 4 and 5a, and once at the end
```

| Phase | Depends on | Can run in parallel with |
|---|---|---|
| 0 | — | — |
| 1 | 0 (RD1–RD7, RD30) | 3 |
| 2 | 1 (shell, `caller_restaurant_id`, history index); RD10–RD16 | 3 |
| 3 | nothing hard (easier after 1's shell and tokens work) | 1, 2, 4 |
| 4 | 2 (`resolve_owner_period`, `PeriodPicker`, `KpiTile`); RD17–RD20 | 3 |
| 5a | 4 (earnings must show the deduction); RD21–RD29; partner terms text | 3 |
| 5b | 5a | — |
| 6 | each phase | — |

## 2. Phase 0 — Decisions and checks (S)

| Task | Owner |
|---|---|
| Answer RD1–RD30 in [14](14-open-questions-and-decisions.md) and update these documents | Ankit |
| Confirm the rider workflow (do riders or kitchens use the customer phone / address on the owner screen?) — drives RD1 | Ankit |
| Check production indexes on `orders` / `order_items` (`pg_indexes`) | Dev (read-only query, with Ankit's go-ahead) |
| Confirm migration numbers after phone-OTP Phase 5 (`034`) | Dev |
| Start the CA question on GST / TCS for restaurant-funded offers and commission display (not blocking Phases 1–4) | Ankit |
| Draft the restaurant offer terms in plain language (needed before 5a) | Ankit |

**Acceptance:** every decision has an answer or an explicit "deferred"; the documents reflect them.

## 3. Phase 1 — Order management (L)

### Tasks

| # | Task | Layer |
|---|---|---|
| 1.1 | Migration `035`: reasons table + seed; `orders.closed_at`, `closed_by`, `close_reason_code`; `order_status_events`; `private.order_actor`, `stamp_order_close`, `log_order_status_event`, `caller_restaurant_id`; `decline_order`; `ORDER_EXPIRED:` in `stamp_order_accept`; admin cancel transition + helper (RD7); indexes `orders (restaurant_id, created_at DESC, id DESC)`, `order_items (order_id)`; grants | DB / backend |
| 1.2 | `035_verify.sql`, `035_e2e.sql`, `035_rollback.sql`, race steps | DB |
| 1.3 | `send-push`: push on admin cancellation (if RD7) | Backend (Edge Function, declared in `config.toml`) |
| 1.4 | `OwnerShell` layout route, `OwnerTabs`, `OwnerRestaurantProvider` | Frontend |
| 1.5 | `OwnerOrdersProvider` + `useOrdersChannel`: move state, effects and handlers out of `OwnerDashboard`; connection pill; polling fallback; safety re-read; `latestStatus` race fix | Frontend |
| 1.6 | Alerts on every owner page: `NewOrderBanner`, playback-blocked notice, live-region announcement, repeat setting (RD4), Alert settings sheet | Frontend |
| 1.7 | Cards: short ID, payment label (RD3), customer block (RD1), status icons, Accept disabled at 00:00, "Your offer" slot (empty until 5a) | Frontend |
| 1.8 | Dialogs on shared `Dialog` / `Sheet`: Accept, Decline with reasons (`decline_order`) | Frontend |
| 1.9 | Today's History on IST; `/dashboard/orders` history page, filters, search, keyset paging, details sheet | Frontend |
| 1.10 | Customer `OrderStatus` copy for admin cancellations (if RD7) | Frontend (customer) |
| 1.11 | `navigation.ts`: owner tab roots for Android back | Frontend |
| 1.12 | Pure libs + tests: `shortOrderId`, `istRange`, `historyQuery`, `ownerErrors`; render tests | Frontend |

**Acceptance:** FR-1.1–FR-1.7 (02); exit tests of 12 §10.

**Release notes:** keep the owner `PATCH` decline path working (old bundles); bump `package.json` version for the OTA; the history page works without the new columns' values on old orders.

## 4. Phase 2 — Sales analytics (M)

| # | Task | Layer |
|---|---|---|
| 2.1 | Migration `036`: `order_items.item_name` (+`item_is_veg`), snapshot trigger, backfill, NOT NULL; `private.resolve_owner_period`; `owner_sales_overview`; `owner_top_items`; index `order_items (menu_item_id)`; grants | DB / backend |
| 2.2 | Ops scripts (`036_*`) with the 04 §3.4 fixture and boundary cases | DB |
| 2.3 | `/dashboard/sales`: `PeriodPicker`, `KpiTile`, `ComparisonDelta`, `RevenueChart` (SVG) + table, `OutcomeBreakdown`, `TopItemsTable` | Frontend |
| 2.4 | Today strip on `/dashboard` | Frontend |
| 2.5 | Chart token in `tokens.css` | Frontend |
| 2.6 | Optional: customer order pages use `item_name` instead of the "Item" fallback | Frontend (customer) |

**Acceptance:** FR-2.1–FR-2.7; figures equal the fixture; RPC p95 < 300 ms on a 10,000-order fixture.

## 5. Phase 3 — Menu UI redesign (M, frontend only)

| # | Task |
|---|---|
| 3.1 | Summary bar, search, filter chips, sort, URL state (pure helpers + tests) |
| 3.2 | Row redesign: visible availability label, per-row busy and inline error, rating and Popular badge |
| 3.3 | Editor on shared `Sheet` / side panel with preview and discard guard |
| 3.4 | Token-based CSS for the menu pages |

**Acceptance:** FR-3.1–FR-3.2; **the diff contains no file under `supabase/`**; existing menu tests pass.

## 6. Phase 4 — Financial overview (M)

| # | Task | Layer |
|---|---|---|
| 4.1 | Migration `037`: `order_settlement` + `has_commission_snapshot`; `owner_financial_summary`; `owner_earnings_orders`; grants | DB / backend |
| 4.2 | Ops scripts with reconciliation checks 06 §10 | DB |
| 4.3 | `/dashboard/earnings`: cards, "How calculated", not-included notice, per-order list | Frontend |
| 4.4 | Copy review with Ankit (commission wording, statement note) | Product |

**Acceptance:** FR-4.1–FR-4.5; reconciliation 1–6 pass on the preview branch; Ankit compares one real month against his statement after `db push`.

## 7. Phase 5a — Offers and promotions (XL)

| # | Task | Layer |
|---|---|---|
| 5.1 | Migration `038`: `coupons` columns / CHECKs / audience; `orders.restaurant_funded_discount`; `order_commissions.commission_base`; `restaurant_offer_settings`, `coupon_appliers`, `restaurant_offer_events`; engine changes (`coupon_status`, `coupon_payload`, `preview_coupon`, `place_order` same signature); `order_settlement` payout; `private.coupon_performance`; 9 owner RPCs; grants | DB / backend |
| 5.2 | Ops scripts: P1–P18, P20 and races C4–C8; re-run 027 e2e | DB |
| 5.3 | `delete-account`: remove the user's `coupon_appliers` rows (deploy by hand — not in `config.toml`) | Backend |
| 5.4 | Owner pages: terms, list, editor with preview, details and performance, duplicate | Frontend |
| 5.5 | "Your offer −₹X" on live cards, history and details; earnings deduction line | Frontend |
| 5.6 | Customer: `new_to_restaurant_only` message; optional "Offer from <restaurant>" | Frontend (customer) |
| 5.7 | `src/lib/coupons.ts` updates + tests | Frontend |
| 5.8 | Partner onboarding: terms acceptance, Ankit switches `offers_enabled` per restaurant | Operations |

**Acceptance:** FR-5.1–FR-5.5, FR-5.7, FR-5.8; RedLotus coupons behave exactly as before (027 e2e); settlement identity holds for restaurant offers.

## 8. Phase 5b — BOGO and dish-restricted offers (L)

| # | Task | Layer |
|---|---|---|
| 5b.1 | Migration `039`: BOGO columns, `coupon_menu_items`, `order_items.free_quantity`, `private.coupon_item_discount`, `place_order` branch, payload fields | DB / backend |
| 5b.2 | `bogoDiscount()` mirror + shared fixture parity tests; `computeCartPricing` cart lines | Frontend |
| 5b.3 | Checkout sheet, receipts, `billLines`, owner tickets ("1 free") | Frontend |
| 5b.4 | Offer editor: dish picker, BOGO options | Frontend |

**Acceptance:** FR-5.6; P19; old bundles hide BOGO offers instead of mispricing them.

## 9. Phase 6 — Integration testing, security review, final validation (M)

- Full regression (12 §8) and every e2e / verify script on a fresh preview branch.
- Security review against the checklist in 10 §16; Supabase advisors clean.
- Manual device checklist (12 §6.2) on a real owner phone.
- Load check: a seeded restaurant with 10,000 orders; analytics and history timings recorded.
- Documentation updates: CLAUDE.md (routes, new tables, rules), `GEMINI.md` mirror, `v2_deferred_issues.md` (§1 is stale; coupon items moved out of v2), the coupons plan (D1 now has an exception).

## 10. Release mechanics (every phase)

1. Work on a feature branch; Ankit reviews every PR by hand before anything reaches production (no `db push`, merge, deploy or OTA without his explicit approval).
2. The PR touches `supabase/` from its first commit so the preview branch is created (or create it with the CLI).
3. Rehearse the migration and run `<n>_verify.sql` / `<n>_e2e.sql` on the preview branch.
4. `db push` to production **before** the merge (the order used since 022), outside 12–2 PM and 7–9:30 PM IST; run `<n>_verify.sql` on production.
5. Merge; check Vercel production and, after merges that touch functions, `npx supabase functions list` (a merge does not always deploy functions); deploy undeclared functions by hand.
6. Bump `package.json` so the Capgo OTA ships to the Android app; confirm owners receive it (`device_tokens.app_version`).
7. Watch the first evening's orders for alerts, declines and push.

## 11. Technical risks

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R1 | Moving the alert hook breaks ringing (the most sensitive owner feature) | Medium | High | Keep the hook unchanged, move only its mount point; existing hook tests; device test before merge; ship Phase 1 alone |
| R2 | A `place_order` change breaks ordering | Low | Very high | Same signature; changes confined to the coupon branch; full 027 e2e re-run; rollback restores v5 |
| R3 | Redefining `order_settlement.restaurant_payout` changes Ankit's statement | Low | High | Identical results when `restaurant_funded_discount = 0` (test); reconcile one month before and after |
| R4 | Triggers on `orders` slow down or block status changes | Low | High | Small trigger bodies; audit swallows errors; trigger order verified |
| R5 | Old Android bundles call removed paths | Medium | Medium | No grant removed, no signature changed; old decline path kept |
| R6 | Owners confuse order value, sales and earnings | Medium | Medium | Fixed labels, "This is not what you earn", how-calculated panel, Ankit's copy review |
| R7 | Earnings differ from the statement in a partner's eyes | Medium | High | Same view for both; per-order traceability; launch with a reconciled month |
| R8 | GST / TCS treatment of restaurant-funded discounts | Unknown | High | CA question in Phase 0; earnings labelled pre-tax |
| R9 | Realtime polling and safety re-reads add load | Low | Low | One indexed query per 2 min per open dashboard; only while visible |
| R10 | Analytics slow at scale | Low (today) | Medium | Indexes now; rollups designed (04 §7.3) for later |
| R11 | Scope creep into v2 items (riders, payouts, categories) | Medium | Medium | Out-of-scope list (02); decisions logged |
