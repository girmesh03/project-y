# Findings — UI/UX Specification

## Product
Report Builder: Area Supervisor speaks Amharic narration of supervision days → clips → merged
transcription → AI-generated fixed eight-line Amharic report → chat refinement → export
(PDF/TXT/CSV/XLSX/Google-Docs). Single user type; boss consumes exports only.

## Design Tokens (from theme/*)
- Motif: flat paper-white "ruled desk", hairline rules; cards border-defined, shadows overlays only.
- Roles: brand blue = interaction/focus only · gray neutrals · orange = audio/warning ONLY ·
  green/red = success/error only. Components consume roles, never primitives.
- Type: Inter for all English chrome; `typography.contentBody` = 'Noto Serif Ethiopic' → Inter,
  lineHeight 1.75 for Amharic content (report body, transcription, chat).
- shape.borderRadius 8; light+dark schemes via data-mui-color-scheme, seeded by system preference;
  disableTransitionOnChange. ONE animation: hero waveform (static under reduced motion).
- layoutConfig now: drawerWidth 240 · mobileBreakpoint "md" · contentMaxWidth 680 (headerHeight removed per D-06).

## Responsive Mapping (§45 ↔ MUI)
xs <600 · sm 600–899 · md 900–1199 · lg 1200–1535 · xl ≥1536 (+ landscape-short qualifier).
Fixed full-height shells, independent scroll areas; labels→tooltiped icons at xs/sm for CHROME only;
primary controls keep icon+text full-width; dialogs fullscreen <sm & short landscape; menus/popovers
bottom sheets at xs; 44px touch floors <sm.

## UX Protocol (§60)
loading (skeleton/spinner) → empty (MuiEmptyState + inline primary action) → error (toast + inline
retry re-running same call) → success (render + exactly ONE toast per deliberate mutation).
Toasts: bottom-right desktop / top full-width narrow; max 4 stacked; 5s success / 8s error-warning.

## Key API/UI Facts
- Routed surfaces fixed by US-41.03; chat/recording/review/export/search embedded, never routed.
- Sign-out: DELETE {API}/auth/logout idempotent; clear local state regardless of outcome; replace→/sign-in.
- Active nav marking exact-match on four top destinations only.
- Search dialog: no debounce, fires on enter/action; clear button pure-CSS presence.
- Chat: @mui/x-chat ChatBox thread-only (layoutMode auto <600px); margin-notes metaphor.
- DataGrid toolbar: columns/filter/density/CSV-selected; priority column collapse <900px.

## Inventory (owner-frozen 2026-08-26)
2 layouts · 12 pages · 23 reusable belt (client/src/reusable/) · domain components declared per page
(client/src/components/<domain>/). See task_plan.md Decisions D-01…D-08 and ui-ux.md.
Dropped from pre-declared belt (re-identifiable per page): MuiStatusBadge, MuiRegistryValue,
MuiDotStepper, MuiReportPreview.

## Binding Writing Rules (owner-mandated)
- R1 ZERO-REFERENCES: ui-ux.md uses no cross-reference symbols or IDs (no section markers, no story
  IDs). Statements are self-contained; rationale lives in working files instead.
- R2 LOGIC-OVER-TRANSCRIPTION: never merely restate source docs. Resolve every behavioral detail by
  walking all relevant state combinations (auth state × surface × viewport × lifecycle stage) to a
  single definitive answer. Silence in the corpus = decide logically + record the decision here.
- Practical consequence: sections open with an explicit Authentication-State Matrix (or equivalent
  state table) before any composition details.
