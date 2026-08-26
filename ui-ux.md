# UI/UX Specification — Report Builder

Derived from `user-stories.md` (§41–§47, §60, §43–§45) and `theme/*` tokens. Every surface is
responsive across **xs (<600) · sm (600–899) · md (900–1199) · lg (1200–1535) · xl (≥1536)** plus the
sanctioned landscape-short qualifier (§45.01). Sections are appended per owner-approved item — one
plan→review→build cycle each.

---

## Canonical Naming & Alignment Notes

- **App.jsx is the application root.** It owns the four app-wide concerns of US-41.05 — theme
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
- Reusable belt components carry the `Mui` prefix (US-9.02) and live in **`client/src/reusable/`**.
- Pages live in **`client/src/pages/<Name>.jsx`** with **no Page suffix**. Each page's non-reusable
  (domain) components are **identified during that page's own cycle** from its requirements and land
  in **`client/src/components/<domain>/`** (kebab-case folders, PascalCase component files named for
  their single export, US-15.01). Nothing domain-level is pre-declared here.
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

Chat, recording, review, exports and search are embedded inside pages — never routes (US-41.03).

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
each numbered by its inventory ID. First cycle not yet started.
