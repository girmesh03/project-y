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

**Sub-section:** NONE — derivation complete (Sections 1–67; 68/69 skipped per D09)
**State:** All rounds shipped this window under D17 single-pass directive; coverage ledger empty
**Next Step:** owner review of the complete document; post-hoc amendments per feedback

## Phases (one per top-level section; cycles are per sub-section)

| # | Section | Status | Commit |
|---|---------|--------|--------|
| 1 | 1. Introduction, Background & Problem Statement | in_progress | partial |
|   | — 1.1 Product Overview | complete | 2688f1c |
|   | — 1.2 Background (incl. 1.2.1–1.2.4) | complete | 0e0520d |
|   | — 1.3 Problems to Solve | complete | 84e0b63 (files) / 1e36352 |
|   | — 1.4 Solution Objectives | complete | 9f35173 |
|   | — Section 1 completeness amendments (US-1.21, US-1.28) | complete | this window |
|   | — 1.5 System Overview | complete | f52b786 |
|   | — 1.6 Report Format Summary | complete | 3017c84 |
|   | — 1.7 Language & Tone | complete | this window |
|   | **Section 1 — COMPLETE (US-1.01 … US-1.38)** | done | — |
|   | — 1.5 System Overview | pending | — |
|   | — 1.6 Report Format Summary | pending | — |
|   | — 1.7 Language & Tone | pending (adapted name) | — |
| 2 | Goals, Objectives & Success Criteria | pending | — |
| 2 | Goals, Objectives & Success Criteria | in_progress | partial |
|   | — 2.1 Primary Goal | complete | this window |
|   | — 2.2 Supporting Goals + 2.3 Objectives (batch A) | complete | this window |
|   | — 2.4 Success Criteria + 2.5 Guardrails + 2.6 DoD (batch B) | complete | this window |
|   | **Section 2 — COMPLETE (US-2.01 … US-2.20)** | done | — |
| 3 | Scope, Users | 3 | Scope, Users & Personas | in_progress | partial | Personas | complete | 0504b09 / 0db8fb4 |
|   | — Batch A: scope capabilities (identity, branches, report mgmt, views, chat, analytics) | complete | this window |
|   | — Batch B: boundaries & access | complete | this window |
|   | **Section 3 — COMPLETE (US-3.01 … US-3.27; Google-stub story dropped by owner ruling)** | done | — |
| 4 | Deferred Features & Non-Goals | complete | this window |
| 5 | Core Business Rules | complete | this window |
| 6 | Report Format Specification | complete | this window |
| 7 | Language & Tone Requirements | complete | this window |
| 8 | AI Behavior Rules | complete | this window |
| 9–11 | Standards / Environment / Constants | complete | this window |
| 12–17 | Architecture, Stack, ADR-distill, Structure, Providers, Data System | complete | this window |
| 18–25 | Data models + mock/seeding rules | complete | this window |
| 26–40 | Backend foundation + domains | complete | this window |
| 41–47 | Frontend foundation, network, theme, responsive, components, layout | complete | this window |
| 48–59 | Page-level sections — REMOVED per owner directive D18; UI detail moves to a dedicated UI document | removed | — |
| 60–65 | Cross-cutting (UX, security, retention, testing, perf, deploy) | complete | this window |
| 66–69 | Phases distilled + risks (glossary/registry skipped per D09) | complete | this window |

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
| D11 | **Sole-source bar**: the source specification will be deleted after derivation; `user-stories.md` is the only surviving build input. Stories embed ALL necessary mechanics inline (exact values, statuses, flows, verbatim templates at their owning cycles). Document composition stays pure title + navigation + stories — zero preamble or meta text | 1.5 |
| D12 | Planning working files are process-only; the future builder AI consumes solely `user-stories.md` | 1.5 |
| D13 | Unresolved source points become owner decisions taken during plan mode — no placeholders survive into stories | 1.5 |
| D14 | Overlap between subsections tolerated over omission: no constraint vanishes because a neighboring story mentions the topic | 1.5 |
| D15 | Plan-mode presentation convention: mechanic-dense stories are accompanied by a plain-language breakdown (what each rule encodes, triggers, defaults) before wording approval | 1.5 |
| D16 | Cadence rule: default to whole-section cycles; split into batches only on volume (>~15 expected stories) or mixed altitude (capability wants vs gate-class guarantees), always announced before planning starts. Section 2 runs as two approved batches (A: 2.2+2.3; B: 2.4+2.5+2.6) | 2.2 |

## Errors Encountered

| Error | Attempt | Resolution |
|-------|---------|------------|
| 1.2.3 stories misframed (memory-reconstruction angle instead of the manual-writing-in-tools pain) | 1st draft of 1.2 | Owner corrected: current process = preparing reports by handwriting in MS Word / Google Docs / Telegram / WhatsApp; rewritten US-1.06–US-1.09, IDs re-flowed (Amharic STT became US-1.10) |
| Heading/tone mismatch at 1.3 ("Problem Statement" vs want-shaped stories) | 1st draft of 1.3 | Owner flagged; resolved by D04/D05 after logical audit of all committed headings |
| US-1.21 packed three extraction rules into one nested sentence — owner could not parse it | 1.4 amendment round | Rewritten as four plain sentences (one per record type with explicit triggers); lesson: dense mechanics always get plain-sentence treatment per D15 |
| Sole-source reminder arrived mid-derivation; earlier cycles risked intent-only altitude | Session 6 | Gap audit of committed blocks → surgical patch approved (US-1.21 rating clause, US-1.28 example); forward coverage ledger opened in findings.md so every deferred mechanic has a named owning cycle |

| D17 | Single-pass completion: owner waived per-round review for Sections 4–67 ("all rounds in one go and commit"); corrections handled post-hoc as amendments | S4+ |
| D18 | Page-level UI sections 48–59 removed from user-stories.md by owner directive; a separate detailed UI document will own screen-level design. Capability wants remain in Section 3 scope; behavioral contracts remain in Sections 30–40/60. ID gaps at 48–58 ranges are permanent (stable-ID policy) | S-removal |
