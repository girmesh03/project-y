# Task Plan — UI/UX Specification Build-Out

## Goal
Produce `ui-ux.md` incrementally via the owner's plan→review→build protocol: exhaustive analysis
done; each approved layout/page/component section appended one cycle at a time, committed to the
`ui-ux` branch, never merged without explicit owner approval.

## Source of Truth
- `user-stories.md` (§1–§67) · `theme/*` tokens · MUI v9 + X Chat/DataGrid/DatePickers/Charts docs
- Owner rulings logged in Decisions below and in `findings.md`.

## Phases

### Phase 0 — Setup & Alignments — Status: complete
- [x] Exhaustive analysis of user-stories.md + theme/* + MUI MCP grounding
- [x] Inventory frozen with owner (2 layouts · 12 pages · 23 reusable; domain per-page)
- [x] Remove `headerHeight` from theme/themePrimitives.js layoutConfig
- [x] Rename introduction→landing in user-stories.md (US-3.22 ×2, US-41.03, US-41.04)
- [x] Create ui-ux.md skeleton (canonical notes + inventory)
- [x] Initialize planning files (this fileset)

### Phase 1..N — One phase per inventory item (awaiting owner selection) — Status: pending
Each cycle: plan-mode draft → owner feedback loop → build: append section to ui-ux.md →
commit+push `ui-ux` branch → notify next item.
Candidate order (owner may override): PublicLayout → ProtectedLayout → Landing …

## Decisions Made
| # | Decision | Date |
|---|----------|------|
| D-01 | Layouts named PublicLayout / ProtectedLayout; App.jsx is root (no RootLayout component) | 2026-08-26 |
| D-02 | Belt keeps US-9.02 `Mui` prefix; lives in client/src/reusable/ | 2026-08-26 |
| D-03 | Pages drop Page suffix: client/src/pages/<Name>.jsx; domain components client/src/components/<domain>/ identified per page during that page's cycle | 2026-08-26 |
| D-04 | C6 renamed MuiDataGrid; dropped from pre-declared belt: MuiStatusBadge, MuiRegistryValue, MuiDotStepper, MuiReportPreview (re-identifiable per page) | 2026-08-26 |
| D-05 | Report surfaces share components/report/; BranchDetails shares components/branch/ | 2026-08-26 |
| D-06 | AppBar uses MUI stock Toolbar heights (56 <600px / 64 ≥600px); headerHeight constant deleted | 2026-08-26 |
| D-07 | Anonymous entry surface = Landing (user-stories wording aligned) | 2026-08-26 |
| D-08 | ProtectedLayout outlet = MuiPageHeader + content as ONE scroll unit under fixed bar/sidebar chrome | 2026-08-26 |

## Errors Encountered
| Error | Attempt | Resolution |
|-------|---------|------------|
| (none yet) | | |

## Next Step
Owner selects the first inventory item to enter its plan→review cycle (recommended: PublicLayout).
