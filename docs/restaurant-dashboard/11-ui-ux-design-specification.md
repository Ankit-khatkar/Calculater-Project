# 11 — UI / UX Design Specification

> Documentation only. Wireframes are ASCII sketches for structure, not visual designs. Visual style follows the existing RedLotus system: `--rl-*` tokens (`src/styles/tokens.css`), Plus Jakarta Sans, the primitives in `src/components/ui/`, brand red for actions, **green for applied filters** (Ankit's rule, 2026-11-02).

## 1. Principles

1. **Phone first.** Most owners run the dashboard in the Android app on one kitchen phone. Every page works at 360 px with one hand; desktop gets more columns, not different features.
2. **Orders come first.** Nothing on any page may hide or delay a new order (the banner and sound follow the owner everywhere, 03 §4–§5).
3. **One money figure per context.** Live tickets: Order value (+ "Your offer" when Feature 5 applies). Sales: sales. Earnings page: the statement-style breakdown. The customer's total never appears.
4. **Status is never colour alone.** Every status has a label and an icon.
5. **Reuse, don't redesign.** New pages use the shared primitives; the live board keeps its structure; Reviews is untouched.
6. **Owner code stays lazy** (customers never download it); each new page is its own chunk (≤ 15 kB gzip).

## 2. Navigation and information architecture

### 2.1 Routes

| Route | Page | Tab |
|---|---|---|
| `/dashboard` | Live orders + Today strip (Dashboard Overview) | **Orders** |
| `/dashboard/orders` | Order history and search | **History** |
| `/dashboard/orders/:id` | Order details (sheet over history; full page when opened directly) | History |
| `/dashboard/menu` | Menu management (05) | **Menu** |
| `/dashboard/sales` | Sales analytics | **Sales** |
| `/dashboard/earnings` | Financial overview | **Earnings** |
| `/dashboard/offers`, `/new`, `/:id` | Offers list, editor, details | **Offers** |
| `/dashboard/reviews` | Reviews (unchanged) | **Reviews** |

All are children of one layout route `<ProtectedRoute role="owner"><OwnerShell/></ProtectedRoute>` (RD30).

### 2.2 Owner shell

```
┌────────────────────────────────────────────┐
│ RedLotus logo                    ☰ / Log out│  Navbar (existing component)
├────────────────────────────────────────────┤
│ Sharma Dhaba  ● Live   🔔   [Open ●]        │  RestaurantHeader (compact on non-live pages)
│ Orders  History  Menu  Sales  Earnings  …   │  OwnerTabs: horizontal scroll, current tab underlined
├────────────────────────────────────────────┤
│ 🔔 New order #3F9A1C2B · ₹420  [View]       │  NewOrderBanner (not on /dashboard)
│                                            │
│ <page content>                             │
└────────────────────────────────────────────┘
```

- `OwnerTabs` is a `nav` with links; the current one has `aria-current="page"`; tabs are 44 px tall; the row scrolls horizontally on narrow screens and shows all tabs from 768 px.
- The open / closed switch and the bell stay reachable on every page (compact header), because owners close the kitchen from wherever they are.
- `Navbar` for owners shrinks to the logo and the account menu; the section links move into `OwnerTabs` (RD30).
- No bottom navigation for owners (`shouldShowBottomNav()` keeps returning false for owners).

### 2.3 Android back

| From | Back does |
|---|---|
| `/dashboard` | Minimise the app (existing rule) |
| Another owner tab root (`/dashboard/menu`, `/sales`, …) | Go to `/dashboard` (mirrors "other tabs go to Home" for customers) |
| A sheet or dialog | Close it first (`backStack`) |
| Order details, offer details, offer editor | History back |

`decideBackAction()` in `src/lib/navigation.ts` gains the owner tab roots.

## 3. Shared building blocks

| Block | Built from | Used by |
|---|---|---|
| `OwnerRestaurantProvider` | One `restaurants` read by `owner_id` | Every owner page (replaces three separate fetches) |
| `OwnerOrdersProvider` | Channel, live sections, alert | Shell, live board, banner |
| `PeriodPicker` | `SegmentedControl` + `Sheet` with presets and two date inputs | Sales, Earnings, offer performance |
| `KpiTile` | `Card`, `Skeleton`, `ComparisonDelta` | Overview strip, Sales, Earnings, offer details |
| `OwnerStatusBadge` | `Badge` + lucide icon + label | Live cards, history, details |
| `MoneyLine` | Label, signed amount, words for deductions | Earnings, order details |
| Owner toast queue | Existing `Toast` restyled with tokens; queued, not replaced | All owner pages |
| States | `Skeleton`, `EmptyState`, `InlineNotice` | All pages |

### 3.1 Status presentation

| Status | Owner label | Icon (lucide) | Badge tone |
|---|---|---|---|
| `pending` | New | `BellRing` | warning |
| `accepted` | Accepted | `CircleCheck` | neutral |
| `preparing` | Preparing | `ChefHat` | warning |
| `out_for_delivery` | Out for delivery | `Bike` | success |
| `completed` | Delivered | `PackageCheck` | success |
| `declined` | Declined (+ by RedLotus when `closed_by = admin`) | `CircleX` | danger |
| `expired` | No response | `Clock` | neutral |
| `cancelled` | Cancelled by customer / by RedLotus | `Ban` | neutral |

## 4. Dashboard Overview and live orders (`/dashboard`)

**Layout (phone):**

```
┌ Today ─────────────────────────────────────┐
│ Sales ₹4,320 ▲12%   Orders 18   AOV ₹240   │  Today strip (tap → Sales)
│ Completed 89%                              │
└────────────────────────────────────────────┘
New orders (2)
┌────────────────────────────────────────────┐
│ #3F9A1C2B · 7:42 PM            ⏱ 11:42     │
│ 🔔 New                                       │
│ Rahul S. · 2.1 km                           │
│ 2 × Paneer Tikka                 ₹300       │
│ 1 × Lassi                        ₹40        │
│ Order value ₹340 · Cash on delivery         │
│ (Your offer −₹6)                            │
│ 📝 Less spicy                               │
│ [ Decline ]              [ Accept ]         │
└────────────────────────────────────────────┘
In kitchen (3)      Accepted / Preparing cards with tracker and one next-step button
With rider (1)      Out for delivery cards
Today's history ▾   (IST day) · See all orders →
```

- **Data:** provider state (pending, active, today's history), `owner_sales_overview('today')` for the strip.
- **Loading:** skeleton cards per section; the strip shows skeleton tiles.
- **Empty:** "No new orders. New orders ring and appear here." (sound state shown next to it).
- **Error:** restaurant load error → full-page retry (existing); section refetch errors keep the old list and show the connection pill.
- **Interactions:** Accept → ETA dialog (shared `Dialog`); Decline → reasons dialog; next-step button; bell → Alert settings sheet; open / closed switch.
- **Responsive:** one column below 1024 px; from 1024 px three columns (New · In kitchen · With rider) so the whole flow is visible at a glance.
- **Accessibility:** each card is an `article` labelled "Order #3F9A1C2B, New, order value ₹340"; the countdown has an `aria-label` (existing); new orders announced through a polite live region; Accept is disabled with a visible "Expired" label at 00:00.

## 5. Order history (`/dashboard/orders`)

```
┌────────────────────────────────────────────┐
│ [🔍 Order number, e.g. 3F9A          ]     │
│ (Last 7 days ▾) (Status ▾)                  │
│ ✓ Declined ×   ✓ No response ×   Clear all │  applied filters: green chips
│ 1,204 orders                                │
├────────────────────────────────────────────┤
│ #3F9A1C2B   Fri 27 Nov, 7:42 PM   ₹340     │
│ Rahul S. · 3 items         [Delivered]      │
├────────────────────────────────────────────┤
│ #91AC03FE   Fri 27 Nov, 7:10 PM   ₹220     │
│ Anita K. · 1 item          [Declined]       │
│ Item out of stock · by you                  │
├────────────────────────────────────────────┤
│              [ Load more ]                  │
└────────────────────────────────────────────┘
```

Desktop: a table (Order, Placed, Customer, Items, Order value, Status, Closed by / reason) with the details panel on the right.

**Order details sheet**

```
Order #3F9A1C2B                       [Delivered]
Placed Fri 27 Nov 2026, 7:42 PM · Cash on delivery
──────────────────────────────────────────────
2 × Paneer Tikka (₹150)                  ₹300
1 × Lassi (₹40)                           ₹40
Order value                              ₹340
Your offer PIZZA50                        −₹6
──────────────────────────────────────────────
Timeline
 7:42 PM  Placed
 7:44 PM  Accepted · promised 30 min
 7:51 PM  Preparing
 8:05 PM  Out for delivery
 8:16 PM  Delivered · on time
Customer: Rahul S.   Note: "Less spicy"
```

- **Data:** §6 of 03 (list and details queries).
- **Loading:** row skeletons; details skeleton inside the sheet.
- **Empty:** "No orders match these filters" + Clear filters; for search: "No order starts with 3F9A".
- **Error:** `EmptyState tone="error"` + Try again.
- **Interactions:** typing in search filters after 300 ms (4+ characters); filters staged in a sheet and applied with "Show results" (the customer filter pattern); Load more; row → details; "Copy order number".
- **Accessibility:** list of links; badges with text; the result count announced politely; the sheet traps focus and restores it to the row.

## 6. Menu (`/dashboard/menu`)

Specified in [05](05-menu-management-ui-redesign.md). Frontend only.

## 7. Sales analytics (`/dashboard/sales`)

```
[ Today | This week | This month | More ▾ ]
This week · 23–28 Nov · Live
┌──────────────┬──────────────┐
│ Sales        │ Orders       │
│ ₹18,240      │ 71           │
│ ▲ ₹3,130 +21%│ ▲ 11 +18%    │
├──────────────┼──────────────┤
│ AOV          │ Completed    │
│ ₹285         │ 92.8%        │
│ ▲ ₹10 +3.7%  │ ▲ 1.1 pts    │
└──────────────┴──────────────┘
Sales by day                     [View as table]
 ▇  ▅  ▆  █  ▃  ▂
 M  T  W  T  F  S
Outcomes: 64 delivered · 2 in progress · 3 declined · 1 no response · 1 cancelled  →
Best sellers            [Quantity | Sales]
 1  Paneer Tikka        212   ₹31,800   32%
 2  Aloo Tikki Burger   180   ₹14,400   15%
    (sold earlier as Veg Burger)
```

- **Data:** `owner_sales_overview`, `owner_top_items` in parallel.
- **Loading / empty / error:** 04 §9.2.
- **Interactions:** period change (URL `?period=`), custom dates, chart bar tap, table toggle, outcome links into filtered history, best-seller sort.
- **Responsive:** 2 × 2 tiles on phones, 4 in a row from 1024 px; chart full width; best sellers as a list below 480 px.
- **Accessibility:** chart `role="img"` with a summary label plus the table; deltas spoken as "up 21 percent compared with last week".

## 8. Financial overview (`/dashboard/earnings`)

```
[ This month | Last month | More ▾ ]
Last month · 1–31 Oct
┌ Orders received (menu value) ─────────────┐
│ ₹61,250 · 214 orders                       │
│ ████████████████████░░  Delivered ₹54,100 │
│ Not fulfilled ₹7,150 · In progress ₹0      │
│ This is not what you earn — see below.     │
└───────────────────────────────────────────┘
┌ Your earnings ────────────────────────────┐
│ Delivered orders            ₹54,100.00    │
│ Commission (12%)           −₹6,492.00     │
│ Your offers                 −₹0.00        │
│ Earnings                    ₹47,608.00    │
│ How this is calculated ▾                  │
└───────────────────────────────────────────┘
ⓘ Before your monthly subscription and any adjustments.
  Your monthly statement from RedLotus shows the final payout.
Orders (189)                                  
 #3F9A1C2B  31 Oct  ₹400  −₹47.28  −₹6  ₹346.72
 …                                  [Load more]
```

- **Data:** `owner_financial_summary`, `owner_earnings_orders`.
- **Loading:** skeleton cards and rows. **Empty:** "No delivered orders in this period." **Error:** `InlineNotice` + Try again.
- **Interactions:** period change; "How this is calculated" disclosure; row → order details.
- **Responsive:** stacked cards; the order list becomes two-line rows below 480 px.
- **Accessibility:** deductions read as "Commission, minus 6,492 rupees"; amounts in a table with headers on desktop.

## 9. Offers and promotions (`/dashboard/offers`)

### 9.1 Terms (first visit)

A single screen with the terms in plain language (who pays, how it shows on earnings, limits, that RedLotus can pause offers), a checkbox "I agree on behalf of <restaurant>", and "Accept and continue". When offers are not yet switched on: "Thanks — RedLotus will switch offers on for your restaurant."

### 9.2 List

```
[+ Create offer]                       3 of 3 running
Active
┌──────────────────────────────────────────┐
│ ₹50 off on ₹299+          PIZZA50 [Active]│
│ Fri–Sun, 6–11 PM · until 31 Dec          │
│ 37 of 200 used · ₹3,150 budget left       │
│ 33 orders · ₹12,480 sales     [Pause] [›] │
└──────────────────────────────────────────┘
Scheduled · Paused · Sold out · Expired · Archived (collapsed groups)
```

### 9.3 Editor (create / edit)

```
Offer type   ( % off ) ( ₹ off )            (5b: Buy 1 get 1)
Discount     [ 10 ] %   up to ₹ [ 60 ]
Minimum order ₹ [ 299 ]   (items only, before discounts and fees)
Who          ( Everyone ) ( New to my restaurant )
When         Starts [ 5 Dec, 12:00 AM ]  Ends [ 1 Jan, 12:00 AM ]
             Days [M][T][W][T][F][S][S]   Hours [ 6 PM ]–[ 11 PM ]
Limits       Per customer [ 1 ]  Total uses [ 200 ]  Budget ₹ [ 5,000 ]
Code         [ PIZZA50 ]  [Generate]
Show in RedLotus offers  [●]
Title        [ Weekend pizza deal ]
──────────────────────────────────────────
Customers will see: "10% off up to ₹60 on orders above ₹299"
Example: a ₹450 order gets ₹45 off. You pay ₹45, or less during
RedLotus festival discounts.
[ Cancel ]                         [ Create offer ]
```

- Locked fields after first use show a lock icon and "Duplicate to change".
- Server refusals map to the field (`OFFER_INVALID` + `field`).

### 9.4 Details and performance

```
₹50 off on ₹299+   PIZZA50   [Active]   [Pause] [Edit] [Duplicate]
[ All time | This month | … ]
Applied 120 · Orders 61 · Delivered 52 · Failed 6
Offer sales ₹19,870 · AOV ₹382 · Redemption 43%
Discount ₹2,600 = your share ₹1,980 + RedLotus ₹620
New customers 21
Budget ███████░░░ ₹1,850 of ₹5,000 used · 37 of 200 uses
```

- **Data:** `owner_offer_settings`, `owner_list_offers`, `owner_get_offer`, `owner_offer_performance`.
- **Loading / empty / error:** list skeleton; "No offers yet — create your first offer"; `InlineNotice` with retry.
- **Accessibility:** form labels on every field, errors linked with `aria-describedby`, weekday toggles as a group of checkboxes, the preview announced politely as it changes.
- **Responsive:** editor as a full page on phones (long form), two columns (form | live preview) from 1024 px.

## 10. Reviews

Unchanged; only moved under the shell so it gets the tabs, the banner and the sound.

## 11. Copy and formatting

- Plain English, short sentences; "Decline", "Accept", "Delivered", "No response".
- Rupees: `formatRupees` (₹1,234 for whole amounts, ₹346.72 otherwise); deductions with a minus sign **and** a word.
- Times: IST, "7:42 PM"; dates "Fri 27 Nov"; with the year when not the current year.
- Order numbers always "#" + 8 upper-case characters.

## 12. Accessibility standards (all owner pages)

WCAG 2.1 AA contrast (token pairs already meet it); 44 px touch targets (`--rl-size-touch-min`); full keyboard use; visible focus ring (from `base.css`); dialogs and sheets through `useOverlay` (focus trap, restore, Escape, Android back); live regions for new orders, connection changes and result counts; charts with text alternatives; reduced motion honoured (`base.css`); no information by colour alone.

## 13. Performance

- Each page is a lazy chunk; the shell and providers are in the owner chunk, so customers download nothing new.
- Skeletons appear within one frame; no layout shift when data arrives (fixed tile heights).
- Requests per page view: live board 3 reads + channel; history 1–2; sales 2; earnings 2; offers 2–3.

## 14. Not redesigned

Login pages, marketing pages, customer screens, Reviews content, the alert sound itself, the order card's core content and actions (only additions and styling move to tokens).
