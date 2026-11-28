# 03 — Order Management: Technical Design (Feature 1)

> Documentation only. SQL and TypeScript below are illustrative, not migrations or code to run. Schema details are consolidated in [08](08-database-schema-design.md), operation contracts in [09](09-api-and-service-specification.md).

## 1. Summary of changes

| Area | Change | Layer |
|---|---|---|
| Alerts and Realtime on every owner page | Move the orders channel and `useNewOrderAlert` from the `OwnerDashboard` page into an `OwnerOrdersProvider` mounted by a new owner layout route | Frontend |
| Connection status and fallback | Show Live / Reconnecting / Offline; poll while not live; 2-minute safety re-read | Frontend |
| Card content | Short order ID, payment-method label, clearer status styling, customer block per RD1 | Frontend |
| Accept eligibility | Refuse accepting after `expires_at` (`ORDER_EXPIRED:`), and disable the button at 00:00 | Database trigger + frontend |
| Structured rejection | New `order_cancellation_reasons` table and `decline_order()` RPC | Database + backend + frontend |
| Who / when / why closed | New `orders.closed_at`, `closed_by`, `close_reason_code`, stamped by trigger | Database |
| Audit trail | New `order_status_events` table written by an AFTER trigger | Database |
| Admin cancellation | `private.admin_cancel_order()` helper and an admin-only transition (RD7) | Database + customer copy + `send-push` |
| History and search | New `/dashboard/orders` page using existing RLS reads; IST ranges; short-ID search; keyset pagination | Frontend + one index |
| Today's History | Use IST midnight instead of the device's | Frontend |

Unchanged: the eight statuses, the transition rules for owners and customers, `place_order`, `cancel_order`, the accept and progress write paths (direct conditional `PATCH`), the push and SMS backstops, the alert sound.

## 2. The existing order lifecycle (kept as is)

### 2.1 Owner-facing labels

| `order_status` | Owner label (new) | Customer label (`ORDER_STATUS`) | Group on the live board |
|---|---|---|---|
| `pending` | **New** | Order placed | New orders |
| `accepted` | **Accepted** | Confirmed | In kitchen |
| `preparing` | **Preparing** | Preparing | In kitchen |
| `out_for_delivery` | **Out for delivery** | On the way | With rider |
| `completed` | **Delivered** | Delivered | History |
| `declined` | **Declined** | Declined | History |
| `expired` | **No response** | Expired | History |
| `cancelled` | **Cancelled** (by customer / by RedLotus) | Cancelled | History |

No status is added, renamed or removed. "Reject" in the requirements is the existing `declined` status; the UI keeps the word **Decline** because customers already see "Declined by the restaurant" (wording can change without a data change).

### 2.2 Transition matrix

| From \ To | accepted | preparing | out_for_delivery | completed | declined | expired | cancelled |
|---|---|---|---|---|---|---|---|
| **pending** | owner, before `expires_at` (ETA required) | ✗ | ✗ | ✗ | owner or admin | system (cron) | customer (`cancel_order`), admin |
| **accepted** | — | owner | ✗ | ✗ | ✗ | ✗ | admin only (RD7) |
| **preparing** | ✗ | — | owner | ✗ | ✗ | ✗ | admin only (RD7) |
| **out_for_delivery** | ✗ | ✗ | — | owner | ✗ | ✗ | admin only (RD7) |
| **completed / declined / expired / cancelled** | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ (terminal) |

Prohibited and raising an error: skipping steps, moving backwards, leaving a terminal status, owner cancellation, customer cancellation after acceptance, accepting after `expires_at` (new). "Owner" means a session whose `auth.uid()` owns the order's restaurant; the column grant (025) and RLS (`orders_owner_update`) already restrict owners to their own orders and to `status`, `eta_minutes`, `decline_reason`.

### 2.3 Customer details on cards (RD1)

The requirement says "customer information (name only)". Today both live cards show name, phone with a Call button, address, distance and a Navigate link.

- **Recommended:** New (pending) cards show **name and distance only**. Accepted cards keep phone, address and Navigate behind a "Delivery details" disclosure **only if** riders or kitchens rely on them (Ankit to confirm the rider workflow). History never shows phone or address (already a Phase 2 rule).
- **Limit:** this is a UI decision. Owners can still read `customer_phone` and the address through the API, because `orders` has one table-level SELECT grant for `authenticated`, shared by owners and customers. Hiding those columns from owners at the database level would need owner reads to move behind a SECURITY DEFINER function or view; that is a larger change and is not proposed.

### 2.4 Money and payment method on cards (RD2, RD3)

- The card keeps **"Order value"** (`menuValue()`), not the customer's `total_amount`. The customer total includes RedLotus's fees and is never shown to owners (CLAUDE.md). With Feature 5, a restaurant-funded offer adds one line: "Your offer −₹X".
- The payment method shows as a fixed label: **"Cash on delivery — collected by the RedLotus rider"**, from one frontend constant. No `payment_method` column is added while COD is the only method. The day a second method exists, `orders.payment_method` and `orders.payment_status` are added together with the gateway work.

### 2.5 Short order ID

`shortOrderId(id) = "#" + id.slice(0, 8).toUpperCase()`, the format customers already see (`OrderStatus.tsx:320`). It goes into a shared pure helper (`src/lib/shortOrderId.ts`) used by customer and owner screens so the two can never differ.

## 3. Status transition validation

### 3.1 Where validation lives

| Check | Layer | Status |
|---|---|---|
| Only the owner's restaurant's orders | RLS `orders_owner_update` + RPC ownership checks | Existing |
| Only `status`, `eta_minutes`, `decline_reason` writable by owners | Column grant (025) | Existing |
| Allowed transitions | `enforce_status_transition()` | Existing (+ admin branch, §3.4) |
| ETA on accept, `accepted_at` stamp | `stamp_order_accept()` | Existing (+ expiry, §3.3) |
| Progress stamps | `stamp_order_progress()` | Existing |
| Closing stamps, actor, reason consistency | `private.stamp_order_close()` | **New** (§7.3) |
| Audit | `private.log_order_status_event()` | **New** (§8) |
| UI offers only the next step | `NEXT_STEP` in `utils.ts` | Existing |

### 3.2 The conditional-update guard (kept)

Accept and progress keep the existing request shape, which is both the eligibility check and the race guard:

```ts
// illustrative — the existing pattern in OwnerDashboard.tsx
const { data, error } = await supabase
  .from("orders")
  .update({ status: next })
  .eq("id", orderId)
  .eq("status", expected)            // only if nobody changed it meanwhile
  .select("id, status");
// error            → show the mapped error (§10)
// data.length === 0 → lost race: toast + refetch
```

### 3.3 Refuse accepting after the window (RD5)

Today an order whose `expires_at` has passed stays `pending` until the next cron run (up to about a minute) and can still be accepted. Proposed:

```sql
-- illustrative change inside public.stamp_order_accept()
IF OLD.status = 'pending' AND NEW.status = 'accepted' THEN
  IF OLD.expires_at <= now() THEN
    RAISE EXCEPTION 'ORDER_EXPIRED: the 15 minutes to accept this order are up';
  END IF;
  IF NEW.eta_minutes IS NULL THEN
    RAISE EXCEPTION 'ETA_REQUIRED: eta_minutes must be set when accepting an order';
  END IF;
  NEW.accepted_at := now();
  RETURN NEW;
END IF;
```

Frontend: `PendingOrderCard` disables Accept when `remaining().msLeft <= 0` and shows "Expired — waiting to clear". The server check covers wrong device clocks. Declining an expired-but-not-yet-flipped order stays allowed (closing it is harmless).

### 3.4 Admin cancellation after acceptance (RD7)

Today an order that cannot be fulfilled after acceptance (rider problem, kitchen accident) has no legal exit: it can only be marked Delivered (false data) or left in Active forever. Recommended: an admin-only transition, used from the SQL Editor through a helper.

```sql
-- illustrative addition to public.enforce_status_transition()
IF NEW.status = 'cancelled'
   AND OLD.status IN ('pending', 'accepted', 'preparing', 'out_for_delivery')
   AND (
     public.get_user_role() = 'admin'                                   -- admin signed in to the app
     OR (auth.uid() IS NULL AND coalesce(auth.jwt() ->> 'role', '') <> 'service_role')  -- SQL / Table Editor
   ) THEN
  RETURN NEW;
END IF;
```

The trigger function is SECURITY INVOKER and fires for owners and customers, so it must not call anything in `private` (no USAGE for API roles); the inline check above uses only `public.get_user_role()`, `auth.uid()` and `auth.jwt()`, which every role can execute.

`private.admin_cancel_order(p_order_id uuid, p_reason_code text, p_note text)` (SQL Editor only) validates an `admin` reason, writes `status = 'cancelled'`, `close_reason_code`, and a customer message into `decline_reason`, in one conditional UPDATE. Consequences to handle in the same release:

- Customer `OrderStatus`: today `cancelled` always reads "You cancelled this order". It must branch on `closed_by`: admin → "RedLotus cancelled this order" plus the message.
- `send-push`: today skips every `cancelled`. It must push when `closed_by = 'admin'`.
- Coupons: the use is released automatically (a cancelled order is not live). No apology code is issued (028 only reacts to `declined` / `expired`); whether admin cancellations should get one is part of RD7.
- Owner board: an admin cancellation of an accepted order removes it from Active with a toast "RedLotus cancelled order #…".

If RD7 is declined, admins can still decline **pending** orders, and those are recorded as `closed_by = 'admin'` (§7.3).

## 4. Real-time subscription strategy

### 4.1 Move the subscription to the owner shell

Today the channel and the sound live inside the `/dashboard` page component. Leaving that page stops both, and Android does not show the owner push in the foreground (no `pushNotificationReceived` handler; presentation options are iOS-only per `capacitor.config.ts`, to be verified on a device). The new pages make that gap far more likely, so:

```
<ProtectedRoute role="owner">
  <OwnerShell>                                 (layout route for /dashboard/*)
    <OwnerRestaurantProvider>                  resolves the restaurant once
      <OwnerOrdersProvider>                    channel + live sections + handlers + alert
        Navbar, OwnerTabs, ConnectionPill
        <NewOrderBanner/>                      on every page except /dashboard
        <Outlet/>                              /dashboard, /dashboard/orders, /menu, /sales, …
```

- The provider subscribes once per session and survives navigation between owner pages (no re-fetch, no re-subscribe on every tab change).
- `/dashboard` renders the sections from the provider's state; the other pages render only the banner.
- Accept / Decline dialog state stays in the provider (so `waitingOrders` can exclude the order being handled) and is reset when the `/dashboard` page unmounts.
- Sign-out unmounts the provider, which removes the channel.
- The owner code-split invariant holds: the shell and provider live in owner chunks.

### 4.2 Channel lifecycle and connection state

```
               subscribe()
  ┌──────────┐ ───────────► SUBSCRIBED ──► state = live
  │ connecting│                 │   ▲
  └──────────┘   CHANNEL_ERROR / │   │ SUBSCRIBED again (auto-rejoin)
                 TIMED_OUT       ▼   │   → catchUp()
                            state = reconnecting  ──► fallback polling every 20 s (visible only)
  navigator offline ───────► state = offline       ──► no polling; catchUp() on 'online'
```

- `live`: green dot, "Live".
- `reconnecting`: amber, "Reconnecting… new orders may be delayed". Polls pending every 20 s and active every 60 s while `document.visibilityState === 'visible'`.
- `offline`: grey, "Offline". Re-reads everything on the `online` event.
- Changes are announced politely (`aria-live="polite"`); the pill sits in `RestaurantHeader`.

### 4.3 When the board re-reads the server

| Trigger | Re-reads | Exists today |
|---|---|---|
| First `SUBSCRIBED` | pending | Yes |
| Any later `SUBSCRIBED` (reconnect) | pending, active, today's history | Yes |
| App resume / tab visible (`onAppResume`) | all three | Yes |
| `online` event | all three | **New** |
| Not live and visible | pending every 20 s, active every 60 s | **New** |
| Safety net while live and visible | pending every 2 min | **New** |
| UPDATE for an order not in local state | pending + active, debounced 500 ms | **New** (today ignored) |

`catchUp()` keeps its existing single-flight behaviour (one run at a time; a request during a run schedules exactly one more). Each re-read is one indexed query (`idx_orders_restaurant_status`) returning a handful of rows.

Why the safety net: Realtime delivers at most once and never replays. Today a silently lost INSERT is caught only by the push, the 1-minute SMS or a later reconnect. A 2-minute re-read bounds the in-app miss at about 30 requests per hour per open dashboard.

### 4.4 Event handling and ordering races

| Race | Today | Proposed |
|---|---|---|
| INSERT event, then the row is accepted on another device before the INSERT's follow-up fetch returns | The fetch may return the old `pending` row and add a stale card that rings | Keep a `latestStatus` map from UPDATE payloads (`id → {status, updated_at}`); when the INSERT fetch resolves, drop it if a newer status was seen or the ID is in `handledOrderIdsRef` |
| UPDATE for an order the screen never saw (missed INSERT) | Ignored | Debounced re-read of pending and active |
| Our own accept / decline echo | Existence checks make it a no-op | Unchanged |
| A refetch started before the owner acted finishes after | `handledOrderIdsRef` filters it | Unchanged |
| Out-of-order UPDATEs | Not possible within one channel in practice | Compare `updated_at`; ignore older payloads |

### 4.5 Duplicate prevention summary

| Duplicate | Prevented by |
|---|---|
| Same order twice in a list | ID checks before every insert into state |
| Same order ringing twice as "new" | `alertedIdsRef` in `useNewOrderAlert` (only IDs not seen before count as new) |
| Handled order reappearing | `handledOrderIdsRef` + `latestStatus` |
| Two devices accepting the same order | Conditional update on `status = 'pending'`; the loser gets 0 rows |
| Double tap | Buttons disabled while a request runs; dialogs keep `submitting` state |
| Decline after the customer cancelled | `decline_order` updates only `WHERE status = 'pending'` and reports the actual status |

## 5. Sound notification architecture

### 5.1 What stays

`useNewOrderAlert(waitingOrders)` keeps its proven design (1.1.2 fix): driven by the list of waiting orders rather than events, module-level audio singleton, native priming without a gesture, web unlock on the first gesture, the three-state bell with `pressBell()`, the one-time mute repair, title flash while hidden, 1-second debounce, `hasLiveOrder()` stops ringing once every waiting order has expired.

### 5.2 What changes

| Change | Why | How |
|---|---|---|
| Hook moves into `OwnerOrdersProvider` | Ring on every owner page (FR-1.1, FR-1.7) | Same hook, new mount point |
| Repeat becomes a setting (RD4) | The requirement asks to avoid repeated sounds; the repeat exists because owners missed orders | `localStorage["redlotus_owner_alert_repeat"]`, default **on**; `isRingDue()` returns false when off. The first ring per order is unaffected. |
| Visible fallback when playback fails | Today a rejected `play()` while the page is visible is silent | The hook exposes `playbackBlocked`; the shell shows a sticky `InlineNotice` "New order — sound is blocked. Tap here to turn sound on." whose tap calls `pressBell()` |
| New-order banner on other pages | See FR-1.1 | `NewOrderBanner` (count, first order's short ID and value, "View" → `/dashboard`) |
| Screen-reader announcement | Accessibility | Polite live region: "New order #3F9A1C2B, order value ₹420" |
| Vibration (web only) | Kitchens are loud | `navigator.vibrate?.([400, 200, 400])` on Android browsers. In the Android app it needs the `VIBRATE` permission, i.e. a store build, so it belongs with the native Stage 2 alarm work, not this release |
| Desktop notifications (optional) | A desktop tab hidden behind other windows | `Notification` API, permission asked only from a button in Alert settings; not available in the Android WebView |
| Alert settings sheet | One place for mute, repeat, test sound, notification permission | Uses the shared `Sheet`; "Test sound" calls `playChime()` |

### 5.3 What never rings

- Orders already in history, or handled on this screen.
- Orders whose 15 minutes are up (`hasLiveOrder()`), even if the cron has not flipped them.
- A reconnect or refetch re-reading orders already shown (IDs already alerted).

### 5.4 Escalation ladder (unchanged)

In-app ring (0 s, repeating) → owner push on the `owner_orders` channel (0 s, works with the app closed) → one SMS (about 1–2 min) → expiry (15 min). The native alarm channel (Stage 2: `USAGE_ALARM`, insistent notification) remains a separate store-build project.

## 6. Order history and search

### 6.1 Data access: existing RLS reads, no new RPC

Owners already hold `SELECT` on their restaurant's `orders` and `order_items` (RLS). Every requirement except payment status can be met with PostgREST queries, so the history page needs **no new backend function**. It needs one index (§6.7) and, for exact dish names, the item snapshot from Feature 2 (RD16).

### 6.2 IST date ranges

`istDayStart()` uses the device's midnight. All owner date ranges move to a pure helper that writes explicit `+05:30` offsets, so the device's time zone never matters:

```ts
// illustrative — src/lib/istRange.ts
export type HistoryPreset = "today" | "yesterday" | "last7" | "thisMonth" | "lastMonth";
/** [from, to) as ISO strings with +05:30, e.g. "2026-11-28T00:00:00+05:30". */
export function istRange(preset: HistoryPreset, now: Date): { from: string; to: string };
export function istCustomRange(fromDay: string, toDayInclusive: string): { from: string; to: string };
```

The device clock decides which day is "today" for history presets. That is acceptable for browsing history; analytics resolve periods on the server (04 §4) because there the exact boundary matters for money.

### 6.3 Short-ID search without a schema change

Postgres compares `uuid` values byte by byte, and the canonical text form prints those bytes in order. So "the ID starts with `3f9a1c2b`" is exactly a range on the primary key:

```ts
// illustrative — src/lib/shortOrderId.ts
export function shortIdToUuidRange(input: string): { lo: string; hi: string } | null {
  const hex = input.replace(/^#/, "").replace(/-/g, "").toLowerCase();
  if (!/^[0-9a-f]{4,32}$/.test(hex)) return null;        // 4+ characters
  const pad = (c: string) => (hex + c.repeat(32)).slice(0, 32);
  const fmt = (h: string) =>
    `${h.slice(0, 8)}-${h.slice(8, 12)}-${h.slice(12, 16)}-${h.slice(16, 20)}-${h.slice(20)}`;
  return { lo: fmt(pad("0")), hi: fmt(pad("f")) };
}
// query: .gte("id", lo).lte("id", hi)   — a primary-key range scan
```

Fewer than 4 characters is refused (too many matches). A pasted full UUID is an exact match. The helper is pure and unit-tested against `left(id::text, n)` semantics.

### 6.4 Pagination: keyset, newest first

- Order: `created_at DESC, id DESC`. Page size 25.
- Next page: `created_at < c OR (created_at = c AND id < i)` from the last row, expressed with PostgREST `or=(created_at.lt."<c>",and(created_at.eq."<c>",id.lt.<i>))` (timestamps quoted because they contain reserved characters).
- Why keyset: new orders arrive at the top while the owner pages down; offset pagination would show duplicates. Status changes cannot shift a keyset page either.
- Total count: one `{ count: "exact", head: true }` request when the filters change, shown as "1,204 orders". It is skipped while a search term is active (the result is tiny).

### 6.5 Filters to query

| Filter | Query |
|---|---|
| Restaurant (always) | `.eq("restaurant_id", rid)` — also enforced by RLS |
| Date range | `.gte("created_at", from).lt("created_at", to)` |
| Status | `.in("status", [...])` |
| Search | `.gte("id", lo).lte("id", hi)` (date filter ignored while searching, so an old order can be found) |
| Payment status | Not offered (RD3) |

List columns (no phone, address or pin):

```ts
const HISTORY_LIST_SELECT = `
  id, created_at, status, customer_name,
  total_amount, discount_amount, delivery_fee, platform_fee, surge_fee,
  closed_at, closed_by, close_reason_code, decline_reason,
  restaurant_funded_discount,
  order_items(quantity)`;
```

`order_value` is computed per row with `menuValue()` for display only; no client-side total is shown as a money figure.

### 6.6 Order details

```ts
const ORDER_DETAIL_SELECT = `
  id, created_at, status, customer_name, special_instructions,
  total_amount, discount_amount, delivery_fee, platform_fee, surge_fee,
  delivery_distance_km, eta_minutes, accepted_at, preparing_at,
  out_for_delivery_at, completed_at, closed_at, closed_by,
  close_reason_code, decline_reason, coupon_code, restaurant_funded_discount,
  order_items(id, quantity, unit_price, item_name, free_quantity, menu_items(name, is_veg))`;
```

Phase note: these select strings show the final shape. `item_name` arrives with Phase 2, `restaurant_funded_discount` with Phase 5 and `free_quantity` with Phase 5b; each phase adds its column to the select list in the same release that creates it, because selecting a column that does not exist yet fails the whole query.

- Dish name: `item_name` (snapshot) when present, else the live `menu_items.name` with a note "current name".
- Timeline: Placed (`created_at`), Accepted, Preparing, Out for delivery, Delivered, or Closed (`closed_at`, actor, reason). Steps without a stamp (orders before 2 Nov 2026) show no time.
- Promise: `accepted_at + eta_minutes` vs `completed_at`, as "On time" / "12 min late".
- `coupon_code` is shown only when `restaurant_funded_discount > 0` (the restaurant's own offer); RedLotus-funded coupons stay invisible to owners as today.

### 6.7 Indexes

| Index | Used by |
|---|---|
| `orders (restaurant_id, created_at DESC, id DESC)` | History pages, keyset, date filters, analytics |
| `order_items (order_id)` | Embedded `order_items(...)`, the `order_items` RLS policy, analytics joins |

At 10,000 orders for one restaurant, a 25-row page is an index range scan of 25 rows plus 25 small item lookups: well under 50 ms on the server. Without the first index the same query sorts every order of the restaurant on each page.

### 6.8 URL state

`/dashboard/orders?from=2026-11-01&to=2026-11-28&status=declined,expired&q=3F9A`. Written with `replace` (like the customer filters), so Back leaves the page rather than stepping through filter changes. Opening an order pushes `/dashboard/orders/:id`, so Android back closes the details.

## 7. Cancellation and rejection reasons

### 7.1 Data model

| Object | Purpose |
|---|---|
| `public.order_cancellation_reasons` | Reference list: `code`, `actor` (`restaurant` / `admin` / `system` / `customer`), `owner_label`, `customer_message`, `requires_note`, `sort_order`, `active`. Dashboard-editable like the other config tables. Readable by `authenticated`. |
| `orders.close_reason_code` | FK to the list. Written only together with the closing transition. Immutable. |
| `orders.closed_by` | `restaurant` / `customer` / `admin` / `system`, derived by trigger. Immutable. |
| `orders.closed_at` | Server time of the terminal transition (all four terminal statuses). Immutable. |
| `orders.decline_reason` | Unchanged meaning: the text the customer sees. Now composed by the server. |

Initial reasons (RD6):

| Code | Actor | Owner label | Customer message | Note |
|---|---|---|---|---|
| `item_unavailable` | restaurant | Item out of stock | Some items in your order aren't available right now. | optional |
| `kitchen_busy` | restaurant | Kitchen too busy | The restaurant is too busy to take more orders right now. | optional |
| `closing_soon` | restaurant | Closing soon | The restaurant is closing and can't prepare your order. | optional |
| `outside_area` | restaurant | Address outside our area | The restaurant can't deliver to this address. | optional |
| `cannot_confirm` | restaurant | Can't confirm this order | The restaurant couldn't confirm this order. | optional |
| `other_restaurant` | restaurant | Other | (the note itself) | **required** |
| `no_response` | system | No response in 15 min | The restaurant didn't respond in time. | — |
| `customer_cancelled` | customer | Cancelled by customer | — | — |
| `admin_customer_request` | admin | Customer asked RedLotus | RedLotus cancelled this order at your request. | optional |
| `admin_delivery_problem` | admin | Delivery problem | RedLotus couldn't deliver this order. | optional |
| `admin_restaurant_problem` | admin | Restaurant problem | The restaurant couldn't complete this order. | optional |
| `admin_other` | admin | Other (RedLotus) | (the note itself) | **required** |

### 7.2 The decline path

New SECURITY DEFINER RPC `public.decline_order(p_order_id, p_reason_code, p_note)` (contract in 09 §5). In one statement it checks ownership, validates the reason (`actor = 'restaurant'`, active, note rules), composes the customer message, and runs:

```sql
UPDATE public.orders
   SET status = 'declined', decline_reason = v_message, close_reason_code = v_code
 WHERE id = p_order_id AND status = 'pending';
```

It returns `{"ok": true}` or `{"ok": false, "status": "<current status>"}`, so the owner gets an exact message ("The customer cancelled this order" rather than a generic one).

**Backward compatibility.** Android bundles that have not received the OTA still decline with the old direct `PATCH` (`status`, `decline_reason`). That path keeps working: the column grant stays, the trigger stamps `closed_at` / `closed_by`, and `close_reason_code` stays NULL (reported as "Not specified"). Revoking `UPDATE (decline_reason)` later is optional hardening, only after `device_tokens.app_version` shows no old owner bundles.

### 7.3 Deriving the actor

`private.stamp_order_close()` (BEFORE UPDATE, SECURITY DEFINER, `search_path = ''`, name sorts between `stamp_order_accept` and `stamp_order_progress`) stamps on the transition into any terminal status and keeps the three columns immutable afterwards. The actor comes from `private.order_actor(status, customer_id)`:

| Situation | `auth.uid()` | `auth.jwt() ->> 'role'` | Result |
|---|---|---|---|
| New status `expired` | any | any | `system` |
| Customer via `cancel_order` | customer's ID (= `customer_id`) | authenticated | `customer` |
| Owner via `decline_order` or `PATCH` | owner's ID | authenticated | `restaurant` |
| Admin signed in to the app | admin's ID | authenticated | `admin` |
| Edge Function / script with the service key | NULL | `service_role` | `system` |
| SQL Editor, Table Editor, `private.admin_cancel_order()` | NULL | NULL | `admin` |

Inside a SECURITY DEFINER function `current_user` is the function owner, so the role is read from the JWT claims, which do not change. The trigger also raises `INVALID_REASON:` if a reason code's `actor` does not match the derived actor (an admin reason on an owner decline, for example), and clears a `close_reason_code` written without a closing transition.

**Old orders.** No backfill (the 030 doctrine: no guessed values). Reports derive a fallback for pre-feature rows from the status: `declined` → restaurant, `cancelled` → customer, `expired` → system, labelled "before tracking".

### 7.4 Side effects that already exist

| Effect | Trigger | Change needed |
|---|---|---|
| Coupon use released | An unfulfilled order is not "live" | None |
| Apology code | 028 trigger on `pending → declined/expired` | None (admin cancellations: part of RD7) |
| Customer push | `send-push` on UPDATE | Admin cancellation copy (§3.4) |
| Customer screen | `OrderStatus.tsx` shows `decline_reason` | Show the message for admin cancellations too |
| Owner board | Realtime UPDATE | Toast names the actor ("Cancelled by the customer", "Cancelled by RedLotus") |

## 8. Audit trail

`public.order_status_events` gets one row per status change, written by `private.log_order_status_event()` (AFTER INSERT OR UPDATE OF status, SECURITY DEFINER):

| Column | Value |
|---|---|
| `order_id`, `restaurant_id` | from the row |
| `from_status` | `OLD.status` (NULL on insert) |
| `to_status` | `NEW.status` |
| `actor_role` | `NEW.closed_by` on closing, else `private.order_actor()`; `customer` on insert |
| `actor_id` | `auth.uid()` (NULL for system and Dashboard) |
| `reason_code` | `NEW.close_reason_code` |
| `created_at` | `now()` |

- **Never blocks an order.** Like the 028 coupon trigger, the insert is wrapped in an exception handler that raises a WARNING. A verify query checks for orders whose latest status has no matching event.
- **No client grant.** Admin reads it in the SQL Editor; owner timelines use the stamps on `orders`.
- **Why:** the 2026-09-25 audit found an order whose `customer_id` had been changed, actor unknown (`phone_otp_login_plan.md` §2.5). Optional later extension: a second trigger logging changes to identity and money columns made outside `place_order` (only service_role and the Dashboard can make them now).

## 9. Race-condition prevention

| Race | Mechanism |
|---|---|
| Accept vs expiry cron | Conditional update (`status = 'pending'`) + `ORDER_EXPIRED:` check in the trigger |
| Accept vs customer cancel | Both conditional on `pending`; whichever commits first wins; the loser sees 0 rows or `false` |
| Accept on two devices | Conditional update |
| Decline vs accept on two devices | `decline_order` is conditional on `pending` and reports the winner's status |
| Progress twice | Conditional on the expected current status; button disabled while saving |
| Admin cancel vs owner progress | Both conditional; the transition trigger rejects anything out of order |
| Realtime INSERT fetch vs UPDATE | `latestStatus` map + `handledOrderIdsRef` (§4.4) |
| Refetch vs optimistic move | `handledOrderIdsRef` (existing) |
| Coupon side effects in the same transaction | 028 trigger swallows its own errors (existing) |

## 10. Error handling

| Source | Condition | Owner sees | Then |
|---|---|---|---|
| Accept `PATCH` | 0 rows | "This order was already handled or cancelled. Refreshing…" | Close dialog, re-read pending + active |
| Accept `PATCH` | `ORDER_EXPIRED:` | "This order's 15 minutes ran out." | Close dialog, mark card expired |
| Accept `PATCH` | `ETA_REQUIRED` | "Choose a delivery time." | Stay in dialog (a bug if reached) |
| Progress `PATCH` | 0 rows | "This order changed on another device. Refreshing…" | Re-read active |
| `decline_order` | `ok: false, status: cancelled` | "The customer cancelled this order." | Close dialog, move card |
| `decline_order` | `ok: false, status: accepted/…` | "This order was already accepted on another device." | Close, re-read |
| `decline_order` | `ok: false, status: expired` | "This order's 15 minutes ran out." | Close, move card |
| `decline_order` | `INVALID_REASON:` | Field message in the dialog | Stay in dialog |
| any | `NOT_RESTAURANT_OWNER:` | "You can't change this order." | Log `[supabase-error]` |
| any | network | "Couldn't reach RedLotus. Check your connection and try again." | Keep dialog, enable retry |
| History | query error | `EmptyState tone="error"` with Try again | — |

New prefixes are added to a small owner error map (`src/pages/dashboard/ownerErrors.ts`), following `mapMenuError()` and `couponErrorStatus()`.

## 11. Security and authorization

- Reads: RLS (own restaurant only). Writes: column grant + conditional updates (accept, progress); `decline_order` checks `restaurants.owner_id = auth.uid()` itself because SECURITY DEFINER bypasses RLS.
- New functions: `search_path = ''`, every reference schema-qualified, `REVOKE ALL … FROM PUBLIC, anon`, `GRANT EXECUTE … TO authenticated` (023/027 doctrine). Trigger functions live in `private` and are SECURITY DEFINER; nothing in `private` is referenced by an index, CHECK or default on `orders`.
- `order_cancellation_reasons`: SELECT for `authenticated`, writes for `service_role` only.
- `order_status_events`: RLS on, no client grant.
- Full threat model: [10](10-security-and-data-integrity.md).

## 12. Frontend components

| Component | New / changed | Responsibility |
|---|---|---|
| `OwnerShell` | New | Layout route: `Navbar`, `OwnerTabs`, `ConnectionPill`, `NewOrderBanner`, `<Outlet/>` |
| `OwnerRestaurantProvider` | New | Resolve the restaurant once; open / closed toggle |
| `OwnerOrdersProvider` + `useOrdersChannel` | New (logic moved from `OwnerDashboard`) | Live sections, channel state, polling, handlers, alert |
| `OwnerDashboard` | Changed | Renders sections from the provider; Today KPI strip (04) |
| `PendingOrderCard`, `ActiveOrderCard` | Changed | Short ID, payment label, RD1 customer block, status icon + label, Accept disabled at 00:00 |
| `AcceptOrderDialog` | Changed (on shared `Dialog`) | Same ETA chips, plus Android back and focus trap |
| `DeclineDialog` | Replaces `DeclineModal` | Reasons radio list, note, calls `decline_order` |
| `AlertSettingsSheet` | New | Mute, repeat, test sound, desktop notifications |
| `NewOrderBanner`, `ConnectionPill` | New | §4.2, §5.2 |
| `HistorySection` | Changed | IST day, "See all orders →" |
| `OrderHistoryPage`, `HistoryFilters`, `HistoryList`, `OrderDetailsSheet` | New | §6 |
| `src/lib/shortOrderId.ts`, `src/lib/istRange.ts`, `historyQuery.ts` | New, pure, tested | §2.5, §6.2–§6.4 |

## 13. Backend and database changes (summary)

| Object | Change | Details |
|---|---|---|
| `orders` | + `closed_at`, `closed_by`, `close_reason_code` | 08 §3.1 |
| `order_cancellation_reasons` | New table + seed | 08 §3.2 |
| `order_status_events` | New table | 08 §3.3 |
| `enforce_status_transition()` | + admin cancel branch (if RD7) | §3.4 |
| `stamp_order_accept()` | + `ORDER_EXPIRED:` (RD5) | §3.3 |
| `private.stamp_order_close()`, `private.order_actor()`, `private.log_order_status_event()` | New | §7.3, §8 |
| `decline_order()` | New RPC | 09 §5 |
| `private.admin_cancel_order()` | New SQL Editor helper (if RD7) | 09 §7 |
| Indexes | `orders (restaurant_id, created_at DESC, id DESC)`, `order_items (order_id)` | 08 §5 |
| `send-push` | Admin-cancellation push (if RD7) | §3.4 |

## 14. Key test scenarios

Full list in [12](12-testing-strategy.md). The ones that matter most:

1. Order placed while the owner is on `/dashboard/menu` → rings and the banner appears.
2. Network dropped for 60 s while an order arrives → pill shows Reconnecting, the order appears within 20 s of the network returning, rings once.
3. Two devices accept the same order → exactly one succeeds, the other shows the lost-race message.
4. Accept at 15:00:30 on an order that expired at 15:00:00 and the cron has not run → `ORDER_EXPIRED:`.
5. Customer cancels while the owner's decline dialog is open → `decline_order` returns `status: cancelled`; message names the customer.
6. Old bundle declines via `PATCH` → order declined, `closed_by = restaurant`, `close_reason_code` NULL, audit row written.
7. Expiry cron → `closed_by = system`, `close_reason_code = no_response`, audit row with `actor_id` NULL.
8. History search `3f9a` matches exactly the orders whose IDs start with `3f9a`, only for this restaurant.
9. Another owner's order ID in the URL `/dashboard/orders/<id>` → "Order not found" (RLS returns no row).
10. Audit trigger forced to fail (in a test transaction) → the status change still commits, a WARNING is logged.
