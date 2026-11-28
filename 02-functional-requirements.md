# 02 — Functional Requirements

> Documentation only. Each requirement has an ID (`FR-<feature>.<n>`), user stories and testable acceptance criteria (AC). Where a requirement depends on a decision, the decision ID (RDn, see [14](14-open-questions-and-decisions.md)) is named and the criteria assume the **recommended** answer.

Actors:

- **Owner** — a restaurant partner signed in at `/partner/login` (`users.role = 'owner'`, exactly one restaurant). Owners often share the login with kitchen staff on one Android phone.
- **Customer** — a phone-verified customer.
- **Admin** — Ankit, working in the Supabase Dashboard (there are no `/admin` routes).
- **System** — cron jobs and Edge Functions (`service_role`).

---

## Feature 1 — Advanced Order Management

### FR-1.1 Live incoming orders

**User stories**

- As an owner, I want new orders to appear on my screen without refreshing, so I can start cooking quickly.
- As an owner, I want to hear and see a new order on **any** dashboard page, so I don't miss it while editing my menu or checking sales.
- As an owner, I want to know when my screen is not receiving live updates, so I don't trust a stale screen.

**Acceptance criteria**

1. With a healthy connection, a new order appears on `/dashboard` within 3 seconds of `place_order` committing.
2. On any other owner page (`/dashboard/orders`, `/menu`, `/sales`, `/earnings`, `/offers`, `/reviews`), a new order rings and shows a banner "New order #3F9A1C2B · Order value ₹420 — View" that links to `/dashboard`.
3. If the Realtime channel reports an error or timeout, a status pill shows **Reconnecting…** within 5 seconds, and pending orders are re-fetched every 20 seconds while the page is visible, until the channel is subscribed again.
4. After the app returns from the background or the network comes back, all live sections are re-fetched once (no duplicate cards).
5. Each card shows: short order ID (`#` + first 8 characters of the ID, upper-case), time placed (IST), customer name, every item with quantity and line value, **Order value** (RD2), payment method label "Cash on delivery — collected by the RedLotus rider" (RD3), special instructions, and distance. Phone and address follow RD1.
6. New, Accepted, Preparing and Out for delivery are distinguished by **text label, icon and colour together** (never colour alone), and each section shows its count.
7. An order appears in exactly one section at a time, and never appears twice in a section.
8. An order the owner accepted or declined never reappears as pending, even if a refetch that started earlier finishes later.

### FR-1.2 Accept orders

**User stories**

- As an owner, I want to accept an order and promise a delivery time, so the customer knows when to expect it.

**Acceptance criteria**

1. Accept opens the ETA dialog (20 / 30 / 45 / 60 min, 30 preselected); confirming sends one request.
2. An order can be accepted only while it is `pending` **and** its 15-minute window has not ended (RD5). After the window, Accept is disabled and the card says "Expired — waiting to clear".
3. If another device, the customer or the expiry job changed the order first, the owner sees "This order was already handled or cancelled. Refreshing…", and the card moves to where it belongs.
4. A network failure keeps the dialog open with "Couldn't accept. Check your connection." and a working retry.
5. Double taps never send two requests.

### FR-1.3 Reject (decline) orders with a reason

**User stories**

- As an owner, I want to reject an order with a reason from a short list, so I can do it quickly and the customer gets a clear, polite message.
- As Ankit, I want reasons stored in a structured way, so I can see why orders fail.

**Acceptance criteria**

1. Decline opens a dialog with the reasons from RD6 (for example "Item out of stock", "Kitchen too busy", "Closing soon", "Address outside our area", "Can't confirm this order", "Other"). Choosing one is required.
2. An optional note (≤ 200 characters) can be added; for "Other" the note is required (3–200 characters).
3. The customer sees the reason's standard customer message, followed by the note if one was written.
4. The stored order keeps: status `declined`, the reason code, the customer-facing text, who declined it (`restaurant`), and when.
5. If the order is no longer pending, the owner sees the lost-race message and nothing is written.
6. Validation errors appear inside the dialog; the dialog never closes on an error.

### FR-1.4 Order status management

**User stories**

- As an owner, I want one clear button that moves an order to its next step, so the customer's tracker stays accurate.

**Acceptance criteria**

1. The owner-facing lifecycle is New → Accepted → Preparing → Out for delivery → Delivered, mapped 1:1 to `pending → accepted → preparing → out_for_delivery → completed`. No new status is introduced.
2. Only the next step is offered. Skipping (Accepted → Delivered), going back, or changing a closed order is impossible, both in the UI and in the database (transition trigger).
3. While a step is saving, its button shows a spinner and every other step button on that card is disabled.
4. Each step's time is recorded by the server clock (`accepted_at`, `preparing_at`, `out_for_delivery_at`, `completed_at`) and shown in the order details.

### FR-1.5 Order history and search

**User stories**

- As an owner, I want to look up any past order by the number the customer quotes, so I can answer questions.
- As an owner, I want to filter my past orders by status and date, so I can review what happened on a given day.

**Acceptance criteria**

1. `/dashboard/orders` lists orders newest first, 25 per page, with **Load more** (or Next / Previous). Each row shows short ID, date and time (IST), customer name, item count, order value, status badge and, for unfulfilled orders, who closed it and why.
2. Searching accepts the 8-character ID with or without `#`, in any case, and also its first 4–7 characters. Characters other than 0–9 and A–F show "Order numbers use 0–9 and A–F".
3. Status filter: any combination of New, Accepted, Preparing, Out for delivery, Delivered, Declined, No response (expired), Cancelled.
4. Date filter: Today, Yesterday, Last 7 days, This month, Last month, Custom (two IST dates, inclusive). Default: Last 7 days.
5. The **payment status** filter is not shown, because every order is cash on delivery and no payment status is recorded (RD3). It will be added when a second payment method exists.
6. Applied filters show as green chips (`Chip tone="success"`), each removable; "Clear all" resets them. Filters and search live in the URL, so Back and refresh keep them.
7. Selecting a row opens the order details (sheet on phones, side panel on desktop): items with the name and price **as ordered**, order value, payment method, timeline, ETA promised vs. actual delivery time, reason and actor for unfulfilled orders, the restaurant offer used (Feature 5), and special instructions. Customer phone and address are not shown in history (Phase 2 rule: no operational need once an order is closed).
8. With 10,000 orders for one restaurant, the first page loads in under 1 second on a 4G connection (server time under 150 ms).

### FR-1.6 Cancellation reasons and metadata

**User stories**

- As Ankit, I want to know whether the restaurant, the customer, RedLotus or the expiry timer ended an order, and why.

**Acceptance criteria**

1. Every unfulfilled order records `closed_by` ∈ {`restaurant`, `customer`, `admin`, `system`}, `closed_at` (server time) and, where one exists, a reason code.
2. Expired orders get reason `no_response`, `closed_by = system`. Customer cancellations get `closed_by = customer` with no reason (customers are not asked, per `v2_deferred_issues.md` §5.3).
3. An admin decline or cancellation made in the Supabase Dashboard is recorded as `closed_by = admin` (RD7 defines whether admins can cancel after acceptance).
4. The original order (items, prices, fees, customer snapshot) is never modified by a cancellation.
5. History and analytics can group unfulfilled orders by actor and reason.
6. Every status change is written to an audit log with actor role, actor ID (where there is one), from-status, to-status and time.

### FR-1.7 Sound alerts for new orders

**User stories**

- As an owner, I want a loud sound when a new order arrives, so I notice it in a busy kitchen.
- As an owner, I want to turn the sound off and on, and have that choice remembered.

**Acceptance criteria**

1. A new pending order rings once when it first appears. While any order waits, the alert repeats every 30 s until it is accepted, declined, cancelled or expired, or the bell is muted (RD4; the owner can switch the repeat off in alert settings).
2. Orders already handled, expired or in history never ring.
3. A reconnect or refetch rings only for orders the screen had not shown yet.
4. On the web, sound starts working after the first tap anywhere; the bell shows a pulsing "Tap to enable sound" state until then.
5. If playback fails while the page is visible, a visible banner and (where supported) a vibration still announce the order; the screen-reader live region announces "New order #…, order value ₹…".
6. While the tab is hidden, the tab title shows the number of waiting orders.
7. Mute and repeat choices persist per device.
8. The alert works on every owner page (FR-1.1 AC2).

---

## Feature 2 — Sales and Revenue Analytics

Definitions referenced below are in [04 §3](04-sales-analytics-technical-design.md).

### FR-2.1 Today's sales

- As an owner, I want to see today's sales so far.
- **AC:** "Sales today" = sum of the **order value** of today's **completed** orders (IST day, by time placed, RD10–RD12). It updates within 5 seconds after an order is marked Delivered while the page is open. Declined, expired, cancelled and in-progress orders are never included.

### FR-2.2 Total orders

- **AC:** "Orders" = number of orders placed in the period, every status. The tile also shows the split: Delivered, In progress, Not fulfilled.

### FR-2.3 Average order value

- **AC:** AOV = sales ÷ number of completed orders, to 2 decimals, shown in whole rupees. With no completed orders it shows "—", never ₹0 or an error.

### FR-2.4 Completed vs cancelled

- **AC:** Shows completed count, unfulfilled count (with the split declined / no response / cancelled by customer / cancelled by RedLotus), completion rate and cancellation rate. The two rates use closed orders as the denominator and add up to 100 % (RD15). With no closed orders, both show "—".

### FR-2.5 Daily, weekly and monthly revenue

- **AC:** A chart and an accessible table of sales per day (ranges up to 31 days), per week (Monday–Sunday, RD13; up to 26 weeks) or per month (longer ranges). Days with no sales show as zero, not as gaps. The date range can be any period up to 366 days. Weeks and months are IST calendar weeks and months.

### FR-2.6 Best-selling items

- **AC:** Top 10 dishes (expandable to all) by quantity sold or by sales, for the chosen period, from completed orders. Each row: rank, dish name, quantity, sales, share of total sales. A dish renamed later still shows correct history (RD16). Ties are ordered by sales, then name.

### FR-2.7 Previous-period comparison

- **AC:** Today vs yesterday, this week vs last week, this month vs last month, and a custom range vs the equal-length range before it. For periods still in progress, the comparison uses the same elapsed time (RD14), e.g. "today until 2:05 PM vs yesterday until 2:05 PM". Each metric shows the absolute difference and the percentage change; when the previous value is 0, the percentage is replaced by "New" (or "—" if both are 0). No division by zero, no "Infinity %".

---

## Feature 3 — Menu Management UI enhancement

### FR-3.1 Find and manage dishes faster

- As an owner, I want to find a dish quickly, see which dishes are off or missing photos, and change availability in one tap.
- **AC**
  1. A summary bar shows total dishes, available, out of stock and without a photo.
  2. A search box filters by dish name and description as the owner types (client-side).
  3. Filter chips: All, Available, Out of stock, Veg, Non-veg, No photo. Sort: Name (default), Price low–high, Price high–low, Recently updated.
  4. Availability changes stay one tap, with a clear "In stock / Out of stock" label next to the switch.
  5. Add and Edit open in the shared `Sheet` (phones) or `Dialog` (desktop) with a focus trap, Escape and Android back to close, and the same fields, limits and validation messages as today.
  6. Pure Veg restaurants still cannot choose Non-veg, with the same explanation.
  7. There is no Delete button (dishes with orders cannot be deleted; "Out of stock" hides a dish).

### FR-3.2 No backend change

- **AC:** The redesign calls only the existing `menuApi.ts` functions and reads only columns owners can already read (`menu_items` incl. `rating_avg`, `rating_count`, `updated_at`; `menu_item_stats.popularity_score`; `restaurants.is_pure_veg`). No migration, RPC, policy, grant or Edge Function changes.

---

## Feature 4 — Restaurant Financial Overview

Definitions are in [06 §3–§4](06-financial-overview-technical-design.md).

### FR-4.1 Total order value

- As an owner, I want to see the value of all orders I received in a period, and how much of it turned into delivered orders.
- **AC:** Total order value = sum of order values of all orders placed in the period, split into Delivered, In progress and Not fulfilled; the three parts add up exactly to the total. It excludes RedLotus's delivery, platform and surge fees, and is **not** reduced by RedLotus-funded discounts. It is labelled so it cannot be mistaken for earnings.

### FR-4.2 Restaurant earnings

- As an owner, I want to see what I actually earn from delivered orders.
- **AC:** Earnings = delivered order value − commission (per-order snapshot) − restaurant-funded discounts (Feature 5; ₹0 until then). Shown with each deduction as its own line. Subscription fees, taxes, adjustments and payouts are not tracked in the app and are named as such ("Settled on your monthly statement").

### FR-4.3 Traceability

- **AC:** A paginated list shows every delivered order in the period with short ID, date, order value, commission rate, commission, restaurant-funded discount and earnings. The list's totals equal the summary to the paisa. Every figure equals the same order's figures in `order_settlement`.

### FR-4.4 Date filtering

- **AC:** Same period picker as Feature 2. A period still in progress is labelled "Live — figures change until the period ends".

### FR-4.5 Old orders

- **AC:** Orders placed before the commission cutover (16 Sep 2026, 22:09 IST) are excluded from earnings and counted in a note ("N earlier orders are not included", RD18).

---

## Feature 5 — Offers and Promotions Manager

Definitions are in [07](07-offers-promotions-technical-design.md). Requirements assume RD21 (restaurant-funded offers allowed) is approved.

### FR-5.1 Terms and enablement

- **AC:** Before the first offer, the owner reads and accepts the offer terms (who pays, how it is deducted from earnings, limits). The acceptance is stored with time, user and terms version. Ankit can switch offers off for a restaurant; then the owner can view but not create or resume offers, and existing offers stop applying.

### FR-5.2 Create an offer

- As an owner, I want to create "10% off up to ₹60 on orders above ₹299" or "₹50 off on ₹299+" in under a minute.
- **AC**
  1. Fields: title, type (percent / flat), value, cap (percent only, required), minimum order (item subtotal), start and end date-time (IST), optional days of week and daily hours, audience (everyone / new to my restaurant / returning), per-customer limit, total uses or budget (at least one required), code (owner-chosen or generated), show in RedLotus offers (yes / no).
  2. The form previews the customer-facing text and a worked example before saving.
  3. The server rejects invalid offers with a field-level reason: percent outside 1–50, flat or cap below ₹10, cap or flat value not below the minimum order, any discount above the restaurant's per-order ceiling (default ₹200, never above the engine's ₹500), end before start, end in the past, missing both limit and budget, too many active offers, code taken or malformed. (Limits from [07 §5.3](07-offers-promotions-technical-design.md), RD27.)
  4. Codes are 4–16 characters, letters and digits only, stored upper-case; customers can type them in any case, with spaces or dashes.

### FR-5.3 Activate, deactivate, archive

- **AC:** Pause stops new orders using the offer immediately (orders already placed keep their discount). Resume works only before the end date and while the restaurant's offers are enabled. Archive hides a non-active offer from the list; it stays in reports.

### FR-5.4 View offers

- **AC:** Lists offers by state: Active, Scheduled, Paused, Sold out, Expired, Archived. Each card shows the customer-facing text, dates, usage ("37 of 100 used"), budget left and quick metrics.

### FR-5.5 First-order offers

- **AC:** "New to my restaurant" means the customer has no order at this restaurant that is in progress or delivered, matched by account or phone number. Declined, expired and cancelled orders do not count. Checked on the server at the moment the order is placed, so two simultaneous "first orders" cannot both use it.

### FR-5.6 BOGO (Phase 5b)

- **AC:** "Buy 1 get 1 free" on chosen dishes: in each pair of eligible units, the cheaper one is free; at most N free units per order; the discount is shown on the bill and the free units on the owner's ticket. Not combinable with other offers.

### FR-5.7 Campaign performance

- **AC:** For each offer and for all offers together: customers who applied the code, orders placed with it, delivered orders, failed orders, sales from delivered offer orders, total discount, the restaurant's share of the discount, AOV of delivered offer orders, redemption rate and new customers won. A cancelled, declined or expired order is never counted as a successful redemption.

### FR-5.8 Editing rules

- **AC:** Before the first use, every field can be edited. After the first use, only title, description, end date (not earlier than now), limits (not below what is used) and listing can change; anything that changes the discount itself requires a new offer ("Duplicate").

---

## Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-1 | **Security.** An owner can read or change only their own restaurant's data. All money and eligibility logic runs on the server. See [10](10-security-and-data-integrity.md). |
| NFR-2 | **Performance.** Owner page chunks stay lazy; each new page chunk ≤ 15 kB gzip (charts hand-drawn, no chart library). Analytics RPCs answer in < 300 ms at 10,000 orders per restaurant. |
| NFR-3 | **Reliability.** No new feature may block or slow order placement, acceptance or status changes. Audit and coupon side effects never roll back a status change. |
| NFR-4 | **Accessibility.** WCAG 2.1 AA contrast, 44 px touch targets, keyboard access, focus trap in dialogs, text alternatives for charts, status never shown by colour alone, reduced motion respected. |
| NFR-5 | **Devices.** Works in the Android app on low-end phones (360 px wide) and on desktop browsers; no horizontal page scroll. |
| NFR-6 | **Time.** All dates and times are IST (`Asia/Kolkata`), computed on the server, independent of the device clock and time zone. |
| NFR-7 | **Money.** Amounts are `numeric(10,2)` on the server; the client never adds up money it displays as a total. |
| NFR-8 | **Release safety.** Every change is backward compatible with Android bundles that have not received the OTA yet. |

## Out of scope

Online payments and refunds; rider tracking and rider payouts; menu categories; owner replies to reviews; staff accounts or multiple users per restaurant; owners with more than one restaurant; an admin web panel; GST invoices; push campaigns created by owners.
