# 05 — Menu Management UI Redesign (Feature 3)

> Documentation only. **This feature is frontend-only.** No migration, RPC, RLS policy, grant, Storage rule, Edge Function or business-logic change is part of it (§9 proves each item). It improves the existing `/dashboard/menu`; it does not create a second menu system.

## 1. Constraints carried over unchanged

| Rule | Source | Effect on the UI |
|---|---|---|
| Owners may INSERT / UPDATE only `name`, `description`, `price`, `is_veg`, `is_available`, `image_url` (+ `restaurant_id` on insert) | 024 | The form has exactly these fields |
| No DELETE (no policy; `order_items.menu_item_id` is `ON DELETE RESTRICT`) | 007, owner menu plan §2.2 | No Delete button; "Out of stock" is how a dish leaves the menu |
| Name ≤ 80, description ≤ 300, price > 0 with ≤ 2 decimals, veg / non-veg required | `validateDraft()`, DB CHECKs | Same validation and messages |
| Pure Veg restaurants cannot have an available non-veg dish | 031 triggers, `PURE_VEG_RESTAURANT:` | Non-veg stays disabled with the same explanation |
| Images: JPEG / PNG / WebP, compressed under 115 KB, `menu-images/{restaurant_id}/{item_id}.{ext}` | `imageCompression.ts`, 007–009 | Same uploader logic |
| Row first, then image (an image failure never loses the dish) | `MenuItemEditor` | Same save sequence |
| No menu categories in v1 | CLAUDE.md v2 list | No sections or category picker |

## 2. Current UI analysis

**Layout.** Marketing `Navbar`; a sticky white header (back link to Dashboard, "Manage Menu", restaurant name, "Add Dish"); a single column (max 720 px) of dish rows sorted by name; a centred modal for add and edit; owner `Toast`.

**Row.** 56 px thumbnail, veg mark, name, "Out of stock" chip, description, price, an availability switch with no visible text, and an Edit button.

**What works well:** one-tap availability with optimistic update and rollback; the row-then-image save order; compression that copes with phone photos; the Pure Veg guard; clear validation.

**Problems found:**

| # | Problem | Impact |
|---|---|---|
| U1 | No search or filters | Real menus run to 60–150 dishes; finding one during a rush means scrolling |
| U2 | Available and out-of-stock dishes are mixed | Hard to see what is currently off |
| U3 | The switch has no visible label ("In stock" / "Out of stock" exists only for screen readers) | Kitchen staff misread the state |
| U4 | Only one availability change at a time (`togglingId` blocks every other switch) | Marking five dishes out of stock waits on five round trips in sequence |
| U5 | The editor is a hand-rolled modal: no focus trap; Android back leaves the page instead of closing it; closing loses typed changes without warning | Lost edits on phones |
| U6 | No overview: no counts, nothing shows dishes without a photo or description | Photos and descriptions help customers choose; owners can't see the gaps |
| U7 | Hard-coded colours instead of `--rl-*` tokens | Inconsistent with the customer app; harder to maintain |
| U8 | A failed toggle only shows a toast that disappears in 3 s | Easy to miss which dish failed |
| U9 | No preview of how the dish looks to customers | Owners guess how text and photos render |

## 3. Data available without any backend change

| Data | Column / source | Owner can read today because | Used for |
|---|---|---|---|
| Dish fields | `menu_items.*` (incl. unavailable dishes) | `menu_items_owner_select` | List, editor |
| Last change | `menu_items.updated_at` | same | "Recently updated" sort, "Updated 2 h ago" |
| Ratings | `menu_items.rating_avg`, `rating_count` (019) | same | Rating pill, rating sort |
| Popularity | `menu_item_stats.popularity_score` (032, a 0–100 percentile, never a raw count) | public read policy | "Popular" badge, popularity sort |
| Pure Veg | `restaurants.is_pure_veg` | `restaurants_owner_select` | Non-veg guard |

Everything the redesign shows is computed in the browser from these rows (counts, filters, sorts). Nothing new is fetched from the server beyond one extra read of `menu_item_stats` for this restaurant's dishes.

## 4. Proposed UI

### 4.1 Layout

Phone (< 768 px):

```
┌──────────────────────────────────────┐
│ ‹ Dashboard        Menu      [+ Add] │  sticky header
│ 42 dishes · 38 in stock · 4 off      │  summary (tappable chips)
│ 9 without a photo                    │
├──────────────────────────────────────┤
│ [🔍 Search dishes                  ] │
│ (All) (In stock) (Out of stock)      │  status chips (one at a time)
│ (Veg) (Non-veg) (No photo)  Sort ▾   │  more filters + sort
├──────────────────────────────────────┤
│ [img] ● Paneer Tikka          ₹150   │
│       ★ 4.4 (31) · Popular           │
│       In stock  [====●]   Edit       │
├──────────────────────────────────────┤
│ [img] ▲ Chicken Biryani       ₹220   │
│       Out of stock [●====]  Edit     │  dimmed row, label in text
└──────────────────────────────────────┘
```

Desktop (≥ 1024 px): the same toolbar above a dense list with columns Dish · Type · Price · Rating · Updated · In stock · Edit; the editor opens as a right-hand side panel so the list stays visible.

### 4.2 Summary bar

"42 dishes · 38 in stock · 4 out of stock · 9 without a photo". Each count is a button that applies the matching filter. Counts are derived from the loaded list.

### 4.3 Toolbar

- **Search** (`SearchField`, input mode): matches name and description, case-insensitive, all words (reuses `normalize()` / `matchesAllTokens()` from `src/lib/search.ts`), 150 ms debounce.
- **Status chips** (one at a time): All, In stock, Out of stock.
- **More filters** (any combination): Veg, Non-veg, No photo, No description. Applied filters are green (`Chip tone="success"`), each removable, with "Clear all".
- **Sort**: Name A–Z (default), Price low–high, Price high–low, Recently updated, Most popular, Best rated.
- Filters and search live in the URL (`?q=&status=&type=&missing=&sort=`, written with `replace`), so leaving and coming back keeps them.

### 4.4 Dish row

- 64 px thumbnail (72 px on desktop) or a "No photo" placeholder with an "Add photo" link that opens the editor at the photo field.
- `VegMark` + name + price on the first line; rating (`RatingPill`, only when `rating_count > 0`) and a "Popular" badge (`popularity_score ≥ 80`) on the second.
- Availability: a switch **with a visible text label** ("In stock" / "Out of stock") and a 44 px touch target.
- Out-of-stock rows are dimmed (not hidden) and keep full contrast for text.
- Edit button (pencil icon + text).

### 4.5 Availability changes

- Each row tracks its own busy state, so several dishes can be switched at once (U4). The existing `setAvailability()` call is unchanged.
- Optimistic switch with per-row rollback. On failure the row shows a short inline error under the switch ("Couldn't update. Tap to try again."), in addition to the toast (U8). `PURE_VEG_RESTAURANT:` keeps its current message.
- No "mark all out of stock" bulk action in this release: it would be many sequential writes with partial-failure states; it can come later as a frontend loop if owners ask.

### 4.6 Add / edit sheet

- Shared `Sheet` (phones, full-height) or side panel / `Dialog` (desktop): focus trap, Escape, backdrop, Android back through `backStack`, scroll lock (U5).
- Sections: **Basics** (name with counter, description with counter), **Price and type** (₹-prefixed price with `inputMode="decimal"`; veg / non-veg as a `SegmentedControl`; non-veg disabled with the Pure Veg note), **Photo** (existing `ImageUploader`), **Availability** (edit mode only).
- **Customer preview**: a non-interactive render of the dish as customers see it (name, veg mark, price, description, photo), updating as the owner types (U9). Implemented with a read-only variant of the existing menu `DishRow`, or a small local preview component if adding a prop to `DishRow` is not wanted.
- **Unsaved changes guard**: closing with edits asks "Discard changes?" (shared `Dialog`, default focus on "Keep editing").
- Footer: Cancel / Save (Add dish). Saving keeps today's order: row, then image; an image failure saves the dish and shows the same warning.

### 4.7 States

| State | Shown |
|---|---|
| Loading | Six row skeletons (`Skeleton`) under the header |
| Restaurant not set up | Existing `OnboardingIncomplete` |
| Load error | `EmptyState tone="error"` with Try again (today: full-page reload) |
| Empty menu | `EmptyState` "No dishes yet" with "Add your first dish" |
| No results | "No dishes match these filters" with "Clear filters" |
| Saving | Spinner in the Save button; fields disabled |

### 4.8 Styling

New and changed menu CSS uses the `--rl-*` tokens only (no hex), the shared primitives (`Button`, `Chip`, `Badge`, `SearchField`, `SegmentedControl`, `Sheet`, `Dialog`, `Skeleton`, `EmptyState`, `VegMark`, `RatingPill`) and the type scale. The owner `Toast` stays until owner toasts are unified (11 §8).

## 5. Component hierarchy

```
MenuManager (route /dashboard/menu, lazy owner chunk)
├── MenuHeader                    back link, title, Add dish
├── MenuSummary                   derived counts → filter shortcuts
├── MenuToolbar
│   ├── SearchField
│   ├── StatusChips               All / In stock / Out of stock
│   ├── FilterChips               Veg / Non-veg / No photo / No description
│   └── SortMenu
├── MenuList
│   └── MenuItemRow × n           thumbnail, VegMark, name, price, RatingPill, Popular badge,
│                                 AvailabilitySwitch (per-row busy + inline error), Edit
├── MenuItemSheet                 shared Sheet / Dialog
│   ├── DishFormFields            validateDraft() unchanged
│   ├── ImageUploader             unchanged logic
│   ├── DishPreview               read-only customer view
│   └── DiscardChangesDialog
└── Toast
```

Pure helpers (unit-tested, no React): `filterMenu(items, filters)`, `sortMenu(items, sort, stats)`, `menuCounts(items)`, `menuFiltersFromUrl()` / `menuFiltersToUrl()`.

## 6. Responsive behaviour

| Width | Behaviour |
|---|---|
| < 480 px | One-column rows; filter chips scroll horizontally; sort in a sheet; editor full-height sheet |
| 480–767 px | Same, with wider rows |
| 768–1023 px | Toolbar on one line; editor as a centred dialog |
| ≥ 1024 px | Dense list with columns; editor as a right-hand side panel; list keeps its scroll position |

No horizontal page scroll at any width; the toolbar's chip row scrolls on its own.

## 7. Accessibility

- Switches: `role="switch"`, `aria-checked`, a visible text label, 44 px targets.
- Chips: buttons with `aria-pressed`; the result count is announced politely ("12 dishes shown").
- Search has a visible label (or `aria-label`) and a clear button.
- The editor uses `useOverlay` (focus trap, focus return to the opener, Escape, Android back); errors are linked with `aria-describedby`; the first invalid field receives focus on save.
- Veg / non-veg is never colour only (`VegMark` carries an accessible name).
- Reduced motion: no list animations.

## 8. Data flow

- Load: `listMenuItems(restaurantId)` (unchanged) and one read of `menu_item_stats` for these dish IDs (`.in("menu_item_id", ids)`, public read). If the stats read fails, popularity sort and badge are hidden; nothing else is affected.
- Writes: `createMenuItem`, `updateMenuItem`, `setAvailability`, `uploadMenuImage`, `removeMenuImage` (all unchanged).
- The restaurant comes from `OwnerRestaurantProvider` (11 §3) once the owner shell exists; until then the page keeps its own fetch.

## 9. Confirmation that no backend change is required

| UI capability | Implemented with | Backend change |
|---|---|---|
| Search, filters, sort, counts | Client-side over the already-loaded list | None |
| Ratings, popularity | Existing readable columns (019, 032) | None |
| Concurrent availability toggles | Existing `setAvailability()` per row | None |
| Inline errors, preview, discard guard | Pure UI | None |
| Shared Sheet / Dialog with Android back | Existing `useOverlay` / `backStack` | None |
| Token-based styling | `tokens.css` (one proposed chart token is for Feature 2, not this feature) | None |
| URL-kept filters | `useSearchParams` | None |

Deliberately **not** included because each would need backend work: menu categories, deleting or archiving dishes, drag-to-reorder (no sort column), bulk import, price scheduling, multiple photos per dish, a single "bulk availability" endpoint.

## 10. Testing

- Unit: `filterMenu`, `sortMenu`, `menuCounts`, URL round trips, existing `validateDraft` and `mapMenuError` (unchanged tests still pass).
- Render: row shows the text label for both states; two switches can be busy at once; per-row rollback and inline error; editor traps focus, closes on Escape and on a simulated Android back, asks before discarding; Pure Veg disables Non-veg; no Delete control anywhere.
- Manual: 360 px Android app (keyboard over the sheet, photo picker), desktop Chrome; a 150-dish menu scrolls smoothly; a slow 3G profile shows skeletons, not a blank page.
