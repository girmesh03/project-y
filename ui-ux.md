# UI/UX Specification — Report Builder

Derived from `user-stories.md` and `theme/*` tokens. Every surface is
responsive across **xs (<600) · sm (600–899) · md (900–1199) · lg (1200–1535) · xl (≥1536)** plus the
sanctioned landscape-short qualifier. Sections are appended per owner-approved item — one
plan→review→build cycle each.

---

## Canonical Naming & Alignment Notes

- **App.jsx is the application root.** It owns the four app-wide root concerns — theme
  application (`AppTheme`), the single global style reset (`CssBaseline`), one render-error boundary
  with its own non-routing fallback, and the single mounted toast container. No `RootLayout`
  component exists; pages never duplicate any of these concerns.
- Composition:

  ```text
  App.jsx              ← theme · reset · error boundary · toast container
  ├── PublicLayout      ← public bar + scrolling outlet   (Landing · SignIn · SignUp)
  └── ProtectedLayout   ← sidebar + bar + scrolling outlet (9 working surfaces)
  ```

- The anonymous entry surface is named **Landing** (`/`). Where `user-stories.md` said
  "introduction page", read **landing page** (corpus already aligned).
- App bars use **MUI's stock Toolbar heights**: 56px when viewport <600px, 64px at ≥600px. No custom
  header-height constant exists or may be introduced; `theme/layoutConfig` exposes only
  `drawerWidth` (240), `mobileBreakpoint` ("md"), and `contentMaxWidth` (680).
- Reusable belt components carry the `Mui` prefix and live in **`client/src/reusable/`**.
- Pages live in **`client/src/pages/<Name>.jsx`** with **no Page suffix**. Each page's non-reusable
  (domain) components are **identified during that page's own cycle** from its requirements and land
  in **`client/src/components/<domain>/`** (kebab-case folders, PascalCase component files named for
  their single export). Nothing domain-level is pre-declared here.
- Belt items dropped from pre-declaration (re-identifiable per page if a requirement demands):
  status badges, registry-value renderer, dot stepper, report preview renderer.

---

## Frozen Inventory (owner-approved 2026-08-26)

### Layouts (2)
| # | Component | File | Serves |
|---|---|---|---|
| L1 | `PublicLayout` | `client/src/layouts/PublicLayout.jsx` | `/`, `/sign-in`, `/sign-up` |
| L2 | `ProtectedLayout` | `client/src/layouts/ProtectedLayout.jsx` | all authenticated routes |

### Pages (12)
| # | Page | Route | Layout |
|---|---|---|---|
| P1 | `Landing` | `/` | Public |
| P2 | `SignIn` | `/sign-in` | Public |
| P3 | `SignUp` | `/sign-up` | Public |
| P4 | `Dashboard` | `/dashboard` | Protected |
| P5 | `Reports` | `/reports` | Protected |
| P6 | `ReportCreate` | `/reports/new` | Protected |
| P7 | `ReportEdit` | `/reports/:reportId/edit` | Protected |
| P8 | `ReportDetails` | `/reports/:reportId` | Protected |
| P9 | `Branches` | `/branches` | Protected |
| P10 | `BranchDetails` | `/branches/:branchId` | Protected |
| P11 | `Profile` | `/profile` | Protected |
| P12 | `NotFound` | `*` catch-all | static, both shells |

Chat, recording, review, exports and search are embedded inside pages — never routes.

### Reusable Belt (23 → `client/src/reusable/`)
| Group | Components |
|---|---|
| Form | `MuiButton` · `MuiTextField` · `MuiSelect` · `MuiDatePicker` · `MuiTimePicker` |
| Data | `MuiDataGrid` · `MuiPagination` |
| Feedback | `MuiSpinner` · `MuiSkeleton` · `MuiEmptyState` · `MuiToastHost` |
| Overlays | `MuiDialog` · `MuiConfirmDialog` · `MuiSearchDialog` |
| Chrome | `MuiAppBar` · `MuiPageHeader` · `MuiThemeToggle` |
| Content | `MuiRichTextEditor` |
| Domain-capable | `MuiRecorderStrip` · `MuiAudioPlayer` · `MuiDropZone` · `MuiProviderSelect` · `MuiChatPanel` |

### Domain Components
Declared nowhere upfront. Identified from page requirements when the page enters its cycle;
documented inside that page's section and placed in `client/src/components/<domain>/`.

---

## Document Roadmap
Sections append below as cycles complete: `1. Layouts` → `2. Pages` → `3. Reusable Components`,
each numbered by its inventory ID.

---

## 1. Layouts

### 1.1 PublicLayout — L1

**Metaphor:** welcoming lobby — quiet English chrome over paper white.
**File:** `client/src/layouts/PublicLayout.jsx`

Serves the three anonymously reachable surfaces — `Landing` (`/`), `SignIn` (`/sign-in`),
`SignUp` (`/sign-up`) — plus Landing revisited while already signed in.

#### Structure
A fixed, full-width app bar sits above an independently scrolling content column. The shell is
full-height and never scrolls itself (`display:flex; flexDirection:column; height:100dvh;
overflow:hidden`); only the content column scrolls (`overflow-y:auto`). The bar uses MUI's stock
Toolbar sizing: **56px below a 600px-wide viewport, 64px at 600px and wider**. Each routed page owns
its entire outlet — its own page header (if any) plus body scroll together as one unit beneath the
bar; the layout pins nothing else.

```text
lg / xl (guest)
┌────────────────────────────────────────────────────────────────┐
│ ◉ ReportBuilder            [☾]  Log in   Sign up               │ ← AppBar (fixed)
├────────────────────────────────────────────────────────────── ▲│
│                                                                │ │ outlet =
│                routed page / page-handed children              │ │ page header
│                                                                │ ▼+ content,
└────────────────────────────────────────────────────────────────┘   one scroll unit
```

#### Authentication-State Matrix (the single authority for bar composition)

| Visitor state | On `/` (Landing) | On `/sign-in` | On `/sign-up` |
|---|---|---|---|
| Guest (no session) | Wordmark · ThemeToggle · **Log in** · **Sign up** | Same guest set | Same guest set |
| Authenticated | Wordmark · ThemeToggle · **Log out** — entry buttons never appear | Redirected to `/dashboard` before render | Redirected to `/dashboard` before render |
| Session initializing | Bar renders immediately; outlet shows centered spinner until the guard resolves | Spinner in outlet, then redirect decision | Spinner in outlet, then redirect decision |

An authenticated visitor therefore always sees exactly one account action — **Log out** — and never
Log in/Sign up, anywhere in this layout.

#### App Bar Composition
| Slot | Element | Source |
|---|---|---|
| Leading | Wordmark Button (logo text) | inline |
| Trailing | Theme toggle IconButton | `reusable/MuiThemeToggle` |
| Trailing | `Log in` text Button → `/sign-in` | `reusable/MuiButton` (guest only) |
| Trailing | `Sign up` contained Button → `/sign-up` | `reusable/MuiButton` (guest only) |
| Trailing | `Log out` text Button | `reusable/MuiButton` (authenticated only) |

No avatar, no search, no title beyond the wordmark. No footer — deferred features stay honestly absent.

#### Page-Handed Children Slot
When the active page hands children to the layout (Landing's hero), those children render in place
of the routed outlet region beneath the bar so the hero can own the viewport. Otherwise the router
outlet renders normally.

#### Interaction Contracts (exhaustive)

**IC-P1 · Wordmark**
1. Activation: pointer click, or keyboard Tab-focus followed by Enter/Space (focus ring visible first).
2. Router pushes `/`; zero network calls; zero state mutation.
3. Outlet swaps to Landing; outlet scroll resets to 0; browser history gains an entry so Back returns
   to the previous surface.
4. Edge — already on `/`: no-op; no remount, no history entry.

**IC-P2 · MuiThemeToggle**
1. Pointer click or Enter/Space.
2. Reads the current scheme from the interface-state slice, boot-seeded from the operating system's
   light/dark preference.
3. Writes the opposite value; the container's scheme attribute flips; CSS variables swap instantly —
   no reload, no transition animation.
4. Choice lasts for the browser session only: never persisted to storage or server; a reload re-seeds
   from the system preference.
5. Icon swaps moon/sun; accessible label reads "Switch to dark theme"/"Switch to light theme";
   pressed-state reflects dark mode.
6. Edge — rapid clicks: each click flips synchronously; final state equals click parity; no race.

**IC-P3 · Log in**
1. Pointer click or Enter/Space.
2. Router pushes `/sign-in`; zero network calls; history entry added.
3. SignIn mounts inside the same shell; outlet scroll resets to 0; document focus moves to the page
   heading.
4. Guard runs pre-mount: if a valid session exists, silent redirect to `/dashboard` — SignIn never
   flashes.
5. Browser Back returns to the previous public surface.

**IC-P4 · Sign up**
Identical contract to IC-P3 targeting `/sign-up`, including the same signed-in bounce to `/dashboard`.

**IC-P5 · Log out**
1. Pointer click or Enter/Space; the button disables immediately (double-fire guard).
2. Exactly one network call: `DELETE {API}/auth/logout` with cookies attached. The endpoint is
   idempotent — it clears both session cookies even without a live session.
3. On response — success OR any failure (expired, server error, offline): identical continuation —
   auth state resets, cached entities purge, transient selections clear.
4. Router replaces to `/sign-in`; Back cannot resurrect an authenticated view.
5. Success-variant toast: "You have been logged out." — bottom-right on ≥sm viewports,
   full-width along the top below sm; auto-dismisses after five seconds with a manual close icon.

#### Responsive Matrix
| Bucket | Bar | Actions | Outlet |
|---|---|---|---|
| xs <600 | 56px tall, 16px side gutter | All actions collapse to 44px icon buttons with tooltips | Full-width scroll column, 16px padding |
| sm 600–899 | 64px tall | Icon buttons with tooltips | 24px padding |
| md 900–1199 | 64px | Buttons show labels | 32px padding |
| lg 1200–1535 | 64px | Labels shown | Content centered, max width 1200 |
| xl ≥1536 | 64px | Labels shown | Content centered, max width 1200 |
| Landscape-short | Unchanged | Unchanged | Qualifier affects downstream dialogs/popovers only |

Label-collapse applies only to these chrome actions; controls inside page content always render
icon-plus-text at full available width on small screens.

#### States & Guards
- Initializing session on an auth page: centered spinner fills the outlet until the guard resolves.
- Valid session on an auth page: instant redirect to `/dashboard` — no flash, no toast.
- Landing renders identically for guests and authenticated visitors except bar composition per the
  Authentication-State Matrix.

#### Accessibility
Every control shows the themed focus outline (`3px solid` primary at half opacity). The first Tab
press reveals skip-to-content; pressing Enter focuses the main landmark. Icon-only actions carry
accessible labels mirroring their tooltips, shown on hover AND keyboard focus. Landmarks: banner
(bar), main (scroll column). Reduced-motion preference leaves the shell static; the one waveform
signature belongs to Landing's hero.

#### MUI Inventory
AppBar · Toolbar · Box — plus belt components `MuiButton`, `MuiThemeToggle`, `MuiSpinner`, and
library `Tooltip`, `IconButton`. All styling flows through the theme customizations; zero
page-level overrides.

### 1.2 ProtectedLayout — L2

**Metaphor:** steady desk frame — one chrome, many working papers.
**File:** `client/src/layouts/ProtectedLayout.jsx`
**Shell-owned domain components:** `client/src/components/shell/` — `NavSidebar`, `NavItemLink`,
`RailToggle`.

Serves all nine authenticated surfaces: Dashboard, Reports list, ReportCreate wizard, ReportEdit,
ReportDetails, Branches, BranchDetails, Profile — plus NotFound rendered inside this shell whenever
an unknown path is opened while signed in.

#### Structure
A sidebar sits beside a content column. Fixed chrome = sidebar + app bar — nothing else is pinned.
Beneath the bar lies the **outlet**: the incoming page's `reusable/MuiPageHeader` followed by that
page's content, composed as ONE scrollable unit — the header scrolls away with its content; neither
is sticky. Every wrapper is full-height with hidden overflow (`height:100dvh; overflow:hidden`);
only the outlet scrolls (`overflow-y:auto`). Sidebar geometry at md and wider: **collapsed icon-rail
~72px by DEFAULT**, expandable to 240px via its toggle. Bar height follows MUI stock Toolbar sizing
(56px below 600px viewport width, 64px at 600px+).

```text
md / lg / xl — sidebar permanent, RAIL BY DEFAULT
┌──────┬───────────────────────────────────────────────────────────┐
│  ◉ ⋮≡│ [⌕]                                              [☾][◍]   │ ← AppBar (fixed, no logo)
├──────┼────────────────────────────────────────────────────── ▲──┤ ╮
│ ● ☐  │ Page Title ………………………………………… [actions]                    │ │ OUTLET =
│ ○ ≣  │ ──────────────────────────────────────────────           │ │ page header +
│ ○ ⌂  │                                                          │ │ content,
│ ○ ◎  │                page content                              │ │ ONE scroll unit
│ ──── │                                                          │ │
│ ⎋    │                                                   ▼      │ ╯
└──────┴───────────────────────────────────────────────────────────┘
 ~72px rail (icons + tooltips)         flex 1
        ⇄ expands to 240px with labels via IC-A9
```

```text
xs / sm — sidebar temporary overlay
┌─────────────────────────────────────┐   ┌─────────────────────┐
│ [☰] [⌕]                  [☾][◍]     │   │ ◉ ReportBuilder  ✕  │ ← drawer header
├─────────────────────────────────────┤ ╮ │                     │    carries logo
│ Page Title …………………… [actions]    ▲  │ │ │  ● Dashboard        │
│ ────────────────────────────────    │◄──│  ○ Reports          │
│          page content               │ │ │  ○ Branches         │
│                                     │ │ │  ○ Profile          │
│                                  ▼  │ ╯ │  ──────────────     │
└─────────────────────────────────────┘   │  Logout             │
   outlet = header + content,             └─────────────────────┘
   one scroll unit                        closes: ✕ · backdrop · Escape · selection
```

#### Authentication-State Matrix (the single authority for rendering)

| Visitor state | Rendering |
|---|---|
| Authenticated (valid session) | Full shell: sidebar (rail by default) + bar + requested page in the outlet |
| Session initializing | Chrome frames immediately (sidebar + bar visible); outlet shows a centered spinner until the guard resolves — the screen never renders blank |
| No session / refresh chain exhausted | Guard silently replaces to `/sign-in`, remembering the attempted route; successful sign-in returns the visitor to it |
| Render crash inside any page | The root-level error boundary fallback fills the outlet region only; sidebar and bar survive untouched |

#### Sidebar Composition
- Four destinations as icon-plus-label links: **Dashboard · Reports · Branches · Profile** — real
  anchor elements, not scripted buttons. In default rail mode labels are hidden and each icon
  exposes its name through hover/focus tooltips.
- Divider, then **Logout** pinned at the bottom; its hover state renders in the error color — the
  only red anywhere in chrome.
- Selected destination: tinted background + 3px left accent border in primary + bold weight; its
  icon shifts to primary.
- Active marking is **exact-match only**: ReportCreate, ReportEdit, ReportDetails, BranchDetails and
  every other nested path never light up their parent destination.
- Header row while permanent: logo mark + rail toggle; the application name appears beside the logo
  ONLY in the expanded 240px state. Below the md breakpoint the sidebar becomes a temporary overlay
  whose drawer header carries logo + application name + close affordance.

#### App Bar Composition (no logo, no title text — at every viewport)
| Slot | Element | Visibility | Source |
|---|---|---|---|
| Leading | Hamburger IconButton | below md only | inline |
| Leading | Search IconButton | always | opens `reusable/MuiSearchDialog` |
| Trailing | Theme toggle pair | always | `reusable/MuiThemeToggle` |
| Trailing | Avatar (32px below md, 40px at md+) opening Profile/Logout menu | always | library Avatar |

#### Interaction Contracts (exhaustive)

**IC-A1 · Hamburger (below md only)**
1. Pointer click, or Tab-focus then Enter/Space.
2. Temporary drawer slides in from the left over a scrim; background stops receiving pointer events;
   keyboard focus traps inside the drawer; hamburger reports expanded state.
3. Dismissal paths: Escape key, scrim click, the drawer's close affordance, or selecting any item.
4. On dismissal: drawer slides out, scrim fades, focus returns to the hamburger, expanded state clears.

**IC-A2 · Search**
1. Pointer click or Enter/Space.
2. Opens `reusable/MuiSearchDialog` — fullscreen below sm, sized paper above; input autofocused;
   background scroll freezes.
3. Close via Escape or back-arrow: dialog unmounts, focus restores to the search button, background
   scroll resumes. Query semantics belong to that component's own future section.

**IC-A3 · Theme toggle pair**
Same semantics everywhere in the product: reads scheme from the interface-state slice
(boot-seeded from system preference), flips instantly via the container scheme attribute with no
transition, session-only persistence, moon/sun swap with accessible labels and pressed state,
rapid-click safe.

**IC-A4 · Avatar**
1. Pointer click or Enter/Space.
2. Menu anchors below-left of the avatar with two items: **Profile**, **Logout**; focus enters the menu.
3. Escape, Tab-out, or outside click closes; focus returns to the avatar.
4. Choosing Profile executes IC-A6 toward `/profile`. Choosing Logout executes the sign-out
   contract IC-A7.

**IC-A5 · Sidebar nav item (Dashboard / Reports / Branches / Profile)**
1. Pointer click or Enter/Space.
2. If the drawer was temporary: it closes first (per IC-A1 dismissal), then navigation proceeds.
3. Router pushes the destination; history entry added.
4. During load the ENTIRE outlet — incoming page header plus content — swaps to a centered spinner;
   sidebar and bar hold perfectly still; chrome never remounts.
5. On arrival the header tops the fresh outlet; outlet scroll position is 0; active styles recompute
   by exact-match against the four canonical paths.
6. Edge — clicking the already-active destination: same-route push resolves without remount; no
   spinner; scroll position preserved.

**IC-A6 · Profile**
Closes the avatar menu if open, then performs IC-A5 targeted at `/profile`.

**IC-A7 · Sign-out (sidebar bottom action OR avatar-menu Logout — identical behavior)**
1. Pointer click or Enter/Space; triggering control disables immediately (double-fire guard).
2. Exactly one network call: `DELETE {API}/auth/logout` with cookies attached; endpoint idempotent,
   clearing both session cookies even without a live session.
3. On response — success OR any failure (expired, server error, offline): identical continuation —
   auth state resets, cached entities purge, transient UI selections clear.
4. Router replaces to `/sign-in`; Back cannot resurrect the authenticated shell.
5. Success-variant toast: "You have been logged out." — bottom-right ≥sm, full-width top <sm,
   five-second auto-dismiss, manual close icon.

**IC-A8 · Logo (sidebar header when permanent; drawer header when temporary)**
Router pushes `/dashboard` under the same mechanics as any nav item — history entry, outlet-swap
spinner, scroll reset; no-op when already exactly there.

**IC-A9 · Rail/expand toggle (md and wider only)**
1. Pointer click or Enter/Space.
2. Sidebar animates ~72px ↔ 240px over ~100ms ease; labels show/hide; application name appears in
   or leaves the header row; tooltips disappear when expanded.
3. **Rail is the resting default:** every fresh browser session at md+ opens collapsed; an
   expansion persists across in-session navigation via the interface-state slice but never reaches
   storage or server, and resets to rail next session.
4. The outlet reflows fluidly; bar and header rows never shift.

#### Responsive Matrix
| Bucket | Sidebar | Bar | Outlet |
|---|---|---|---|
| xs <600 | Temporary overlay (drawer header carries logo) | 56px; hamburger + search + theme + 32px avatar; 44px touch floors | Full-width; header actions wrap; primary buttons full-width icon-plus-text |
| sm 600–899 | Temporary overlay | 64px; hamburger remains | 24px padding |
| md 900–1199 | Permanent, **rail by default** ⇄ expanded 240px; hamburger leaves the bar — toggle lives in sidebar header | 64px | Two-column geometry |
| lg 1200–1535 | Permanent rail-by-default (expansion honored in-session) | 64px; 40px avatar | 32px gutters |
| xl ≥1536 | Permanent rail-by-default | Standard | Pages apply their own max widths |
| Landscape-short | Unchanged | Unchanged | Dialogs opened from within render fullscreen |

Label-collapse below sm applies to chrome actions only; controls inside pages keep icon-plus-text
at full available width.

#### Accessibility
Drawer traps focus while open; focus returns to the hamburger on dismissal. Rail-mode icons expose
accessible names via tooltips on hover AND focus — collapsing never removes information, only
visual density. Landmarks: navigation (sidebar), banner (bar), main (outlet — the skip-link target,
since the page header lives inside it). Exact-match active destination sets current-page semantics.
All dismissal paths are keyboard-reachable; no invisible focus escapes anywhere.

#### MUI Inventory
Drawer (temporary/permanent variants) · AppBar · Toolbar · Box · Backdrop (via Drawer) — plus belt
components `MuiThemeToggle`, `MuiSpinner`, `MuiPageHeader` (mounted by pages into the outlet slot),
`MuiSearchDialog` (opened from the bar), and library `IconButton`, `Tooltip`, `Avatar`, `Menu`,
`MenuItem`, `Divider`, `List`, `ListItemButton`, `CircularProgress`. Styling flows exclusively
through theme customizations; zero layout-level overrides.
