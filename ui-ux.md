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
