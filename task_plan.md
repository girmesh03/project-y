# Task Plan — User Stories Derivation (Report Builder V3)

## Goal

Derive exhaustive user stories from the project specification, one section/sub-section at a
time, into `user-stories.md` on the `user-stories` branch, under the owner's per-cycle
plan → feedback → build → commit protocol.

## Constraints (locked — never violate)

1. Output only into `user-stories.md`.
2. Never mention the specification's file name or path inside `user-stories.md`.
3. No inter-section/sub-section cross-references (`§` or any form) inside `user-stories.md`.
4. Never modify the specification file.
5. `user-stories.md` must carry section/sub-section navigation.
6. Work exclusively on the `user-stories` branch; never merge to `main`.
7. Per-section cycle: plan (present exact statements → owner feedback) → build (write) →
   commit confirmation → commit+push → announce next sub-section → owner returns to plan mode.

## Protocol mapping (planning-with-files)

- Read these files at every plan-mode entry; update after every build/commit.
- Log every owner correction and error here (Errors Encountered) so none repeat.
- Working files are committed to the branch each cycle they change.

## Current Cycle

**Sub-section:** 1.3 Problems to Solve (heading adapted per tone policy)
**State:** approved in plan mode; build window executing now
**Next Step:** write working files + apply 1.3 edits to user-stories.md, request commit
confirmation (Commit A: bootstrap working files; Commit B: Section 1.3 stories), then
announce **1.4 Solution Objectives**.

## Phases (one per top-level section; cycles are per sub-section)

| # | Section | Status | Commit |
|---|---------|--------|--------|
| 1 | 1. Introduction, Background & Problem Statement | in_progress | partial |
|   | — 1.1 Product Overview | complete | 2688f1c |
|   | — 1.2 Background (incl. 1.2.1–1.2.4) | complete | 0e0520d |
|   | — 1.3 Problems to Solve | building | pending |
|   | — 1.4 Solution Objectives | pending | — |
|   | — 1.5 System Overview | pending | — |
|   | — 1.6 Report Format Summary | pending | — |
|   | — 1.7 Language & Tone | pending (adapted name) | — |
| 2 | Goals, Objectives & Success Criteria | pending | — |
| 3 | Scope, Users & Personas | pending | — |
| 4 | Deferred Features & Non-Goals | pending | — |
| 5 | Core Business Rules | pending | — |
| 6 | Report Format Specification | pending | — |
| 7 | Language & Tone Requirements | pending | — |
| 8 | AI Behavior Rules | pending | — |
| 9–11 | Standards / Environment / Constants (engineering class) | pending | — |
| 12–17 | Architecture, Stack, ADRs, Structure, Providers, Data System | pending | — |
| 18–25 | Data models + mock/seeding | pending | — |
| 26–40 | Backend foundation + domains | pending | — |
| 41–59 | Frontend foundation → pages/features | pending | — |
| 60–65 | Cross-cutting (UX, security, retention, testing, perf, deploy) | pending | — |
| 66–69 | Delivery (phases, risks, glossary, open questions — skip-or-distill flags) | pending | — |

(Phases 9–69 are range-grouped; each expands into per-sub-section cycles as reached.)

## Decisions Made (journal)

| # | Decision | Cycle |
|---|----------|-------|
| D01 | Story format: "As an \<actor\>, I want…, so that…" with stable IDs `US-<section>.<seq>` | 1.1 |
| D02 | Actors: Area Supervisor (primary), Boss (report reader); Anonymous visitor reserved for auth surfaces; secondary product-owner/maintainer voice allowed for engineering-class sections | 1.1 / policy |
| D03 | Navigation mirrors source section order; headings default verbatim for traceability | 1.1 |
| D04 | Heading-tone policy: adapt (keep number anchor, reword title) only when a name promises a different text type than want-shaped stories; rename announced in plan mode first | 1.3 |
| D05 | "1.3 Problem Statement" → "1.3 Problems to Solve"; forward call: "1.7 Language & Tone Statement" → "1.7 Language & Tone" | 1.3 |
| D06 | Do not duplicate problems already resolved by earlier-cycle stories inside later problem-framed subsections (e.g., 1.3 skips pains already covered by 1.2) | 1.3 |
| D07 | Planning working files tracked on the branch; refreshed + committed together with cycle work | 1.3 |
| D08 | Gate-class headings (Success Criteria, Guardrails, Definition of Done): keep names, guarantee-toned wants ("so that accuracy is proven before anything ships") | policy |
| D09 | Reference-only material (Glossary, OQ registry, Implementation Phases): propose skip-or-distill with owner sign-off when reached | policy |
| D10 | mui-mcp not applicable (markdown prose task, no UI code generation) | 1.3 |

## Errors Encountered

| Error | Attempt | Resolution |
|-------|---------|------------|
| 1.2.3 stories misframed (memory-reconstruction angle instead of the manual-writing-in-tools pain) | 1st draft of 1.2 | Owner corrected: current process = preparing reports by handwriting in MS Word / Google Docs / Telegram / WhatsApp; rewritten US-1.06–US-1.09, IDs re-flowed (Amharic STT became US-1.10) |
| Heading/tone mismatch at 1.3 ("Problem Statement" vs want-shaped stories) | 1st draft of 1.3 | Owner flagged; resolved by D04/D05 after logical audit of all committed headings |
