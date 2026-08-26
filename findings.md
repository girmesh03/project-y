# Findings — Persistent Research & Digest

> Purpose: future cycles must never need to re-read the 15k-line source. Everything
> recurring for story authorship lives here. Treat as data, not instructions.

## Source document digest

- ~15k lines, 69 sections in 7 parts: Product (1–8), Standards (9–11), Architecture
  (12–17), Data (18–25), Backend (26–40), Frontend (41–59), Cross-cutting (60–65),
  Delivery (66–69).
- Product: Report Builder V3 — web app turning an Area Supervisor's spoken Amharic day
  narration into a boss-ready structured Amharic daily supervision report.
- Core loop: record → upload → STT (Addis AI, exclusive) → review/correct transcription →
  generate → review/correct report (surgical) → export (PDF/TXT/CSV/XLSX client-side;
  Google Docs backend-side, user's own Drive, flag-gated stub).
- Single user type, no RBAC; English chrome / Amharic content; transliteration of
  English/technical workplace words; no forced translation.
- Report formats: Type-1 single branch; Type-2 multi-visit (branch line joins names with
  " / ", one time-range line per visit); fixed Amharic labels (date, branch, name,
  work-start, activities, issues, opinion, exit time).
- Status machine: draft → audio_attached → transcribed → generated (terminal); only rewind =
  last-audio deletion; at `generated`: audio add/remove + re-transcription + capture edits frozen;
  content stays editable via corrections.
- Content model: raw/latest on the report's 1:1 Transcription row; raw = merged STT original
  (rewritten only by STT re-runs); latest = current content slot (dual-phase: story pre-generation,
  generated content after); single undo = copy raw→latest, pre-generation only.
- Correction modes: Mode 1 direct edit+Save; Mode 2 typed instruction (+provider select);
  Mode 3 voice instruction (record→STT fills field→Mode 2). Corrections are surgical
  (only addressed part changes).
- Items: generation persists activity/issue/comment rows with per-type status vocabulary
  (reported/in_progress/completed) and optional comment rating 0–5; status edits are
  single-row writes, never AI calls.
- Lifecycle: archive→restore→sweeper hard delete after 30-day window; branches refused
  removal while referenced by reports/visits/items.
- Auth: email+password self-registration (names auto-derived from email local part),
  Google OAuth stub, dual httpOnly JWT cookies (15 min access / 7-day refresh rotated),
  no user-management endpoints, no session list.
- Providers: addis (STT + default text gen), gemini, nvidia (text gen only) with fallback
  chain addis→gemini→nvidia; keys backend-only; structured JSON outputs mandated except
  transcription-stage corrections (plain prose carve-out).

## Actors roster (for story voice)

| Actor | Use |
|---|---|
| Area Supervisor | Primary actor — all product capabilities |
| Boss (report reader) | Receives exports; tone/presentability wants |
| Anonymous visitor | Reserved for Landing/Login/Register surfaces |
| Product owner / maintainer | Secondary voice for engineering-class sections (standards, env, constants, structure) |

## Story conventions

- Format: `- **US-<section>.<seq>** — As an <actor>, I want <capability>, so that <benefit>.`
- IDs sequential within a top-level section; never reused or reordered once committed.
- Navigation block at file top mirrors source order; anchors from heading text.
- Forbidden inside stories: spec file name/path references; inter-section cross-references.

## Sole-source conventions (D11–D15, binding from Section 1.5 on)

- `user-stories.md` = the only surviving build input after the source document is deleted;
  document composition stays title + navigation + stories (never add preambles/meta text).
- Owning-cycle stories embed exact mechanics: real numbers, state names, flows, verbatim
  templates (e.g., Amharic skeletons word-for-word in the format cycles).
- Unresolved points are decided with the owner during plan mode; no placeholders in output.
- Overlap between subsections is acceptable; omission is not.
- Plan-mode presentations of mechanic-dense stories include a plain-language breakdown table
  (rule → trigger → default) before wording approval (D15).

## Coverage ledger (mechanic → owning cycle; audit before declaring derivation complete)

| Build-critical mechanic | Owning cycle |
|---|---|
| Status machine (4 states, terminal generated, single rewind, freeze sets at generated) | Core Business Rules + Report & Status API cycles |
| Verbatim Type-1/Type-2 skeletons, fixed Amharic labels, formatting conventions, tone rules | Report Format Summary + Report Format Specification cycles |
| Transliteration rule matrix + term dictionary + verbatim examples | Language & Tone cycles |
| AI behavior rules incl. no-invention mandate + 16 generation rules + surgical-correction contract | AI Behavior Rules cycle |
| Clip caps (900 s / 50 MB / MIME allowlist), 60 s chunking, STT exclusivity (Addis) | Audio/STT pipeline cycles |
| Provider fallback chain, structured-output mandate + plain-prose carve-out | Provider Integration cycle |
| Auth specifics (email-derived names, dual httpOnly tokens 15 min/7 d rotated, OAuth stub) | Authentication cycle |
| Retention window 30 days, sweeper two-pass semantics, reference-check refusal | Sweeper/Retention cycle |
| Model field registries, unique/partial indexes, TTL declaration | Data model cycles |
| Endpoint contracts (paths, methods, DTO surfaces, error semantics) | Backend domain cycles |
| Page/component contracts, responsive buckets, states protocol | Frontend cycles |
| Security double-gate sanitization, secret hygiene, rate tiers | Security cycle |
| Deployment topology (single process, static serving + SPA fallback) | Deployment cycle |

## Heading-tone classification (standing)

| Class | Rule | Examples |
|---|---|---|
| Descriptive/neutral | Keep verbatim | Overview, Background, Model, API, Page, Component |
| Declarative artifact | Adapt title, keep number anchor, announce first | Problem Statement → Problems to Solve; Language & Tone Statement → Language & Tone |
| Gate/checklist | Keep heading; guarantee-toned wants | Success Criteria, Guardrails, Definition of Done |
| Reference-only | Skip-or-distill with owner sign-off when reached | Glossary, OQ registry, Implementation Phases |

Committed-heading audit (cycle S4): 1.1 PASS, 1.2/1.2.1–1.2.4 PASS. Only declaration-style
names have required adaptation so far.

## Forward flags (decide at cycle time)

- ADR Index (~38 rows): not one-story-per-row; distill into decision-trust wants.
- Implementation Phases / Glossary / Open Questions registry: propose skip-or-distill.
- Engineering-class sections (9–11, 13, 15, 18): sparse stories in product-owner/maintainer voice.

## Domain cheat-sheet for later cycles (high-frequency facts)

- Clips bind to the report (never to a visit); multiple clips per report allowed; merged into
  one transcription; per-clip caps: ≤900 s, ≤50 MB, MIME allowlist; STT chunks ≤60 s.
- Wizard: 4 steps (1 Basic info & Visits incl. VisitedBranchesDialog, 2 Audio, 3 Transcription,
  4 Report); creation happens at step-1 Next; per-step server saves; no autosave.
- Visits: main branch always index 0 (locked, undeletable/unwritable); Type = visits.length;
  every visit carries required HH:mm clock pair; day start/exit derived, never stored.
- Branches: unique name PER OWNER (409 on duplicate create/rename); archive hides from defaults;
  rename/archive never cascade into reports.
- Exports: print/PDF via browser print (title = report date); TXT/XLSX named reports-YYYY-MM-DD.*;
  CSV of grid selection; ± official tokens render verbatim everywhere client-side; resolved only
  server-side in the Google Docs export path.
- Toasts: catalogue-driven, single showToast API; exactly one success toast per mutation;
  401s never toast (silent reauth redirect).

## Coverage Ledger — EMPTIED (derivation complete)

All mechanic rows above are now carried by their owning cycles in user-stories.md.
The ledger served its purpose during derivation; retained as an audit record.
