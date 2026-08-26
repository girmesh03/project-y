# Report Builder V3 — User Stories

## Navigation

- [1. Introduction, Background & Problem Statement](#1-introduction-background--problem-statement)
  - [1.1 Product Overview](#11-product-overview)
  - [1.2 Background](#12-background)
    - [1.2.1 The daily supervision role](#121-the-daily-supervision-role)
    - [1.2.2 The end-of-day reporting obligation](#122-the-end-of-day-reporting-obligation)
    - [1.2.3 Current process](#123-current-process)
    - [1.2.4 The Amharic-language gap](#124-the-amharic-language-gap)
  - [1.3 Problems to Solve](#13-problems-to-solve)
  - [1.4 Solution Objectives](#14-solution-objectives)
  - [1.5 System Overview](#15-system-overview)
  - [1.6 Report Format Summary](#16-report-format-summary)
  - [1.7 Language & Tone](#17-language--tone)
- [2. Goals, Objectives & Success Criteria](#2-goals-objectives--success-criteria)
  - [2.1 Primary Goal](#21-primary-goal)
  - [2.2 Supporting Goals](#22-supporting-goals)
  - [2.3 Objectives](#23-objectives)
  - [2.4 Success Criteria](#24-success-criteria)
  - [2.5 Guardrails](#25-guardrails)
  - [2.6 Definition of Done](#26-definition-of-done)
- [3. Scope, Users & Personas](#3-scope-users--personas)
  - [3.1 Scope](#31-scope)
  - [3.2 Users & Actor Model](#32-users--actor-model)

---

## 1. Introduction, Background & Problem Statement

### 1.1 Product Overview

- **US-1.01** — As an Area Supervisor, I want to record spoken Amharic narrations of my supervision day in a web application and receive a boss-ready, professionally structured Amharic daily supervision report, so that I stop writing daily reports by hand in conventional document tools.
- **US-1.02** — As an Area Supervisor, I want the whole product delivered as one web application usable entirely from the browser, so that nothing needs installing and no native mobile app is required.
- **US-1.03** — As an Area Supervisor, I want a single user type with no roles or permission levels, so that every capability is available to me directly as the sole professional user.

### 1.2 Background

#### 1.2.1 The daily supervision role

- **US-1.04** — As an Area Supervisor, I want my routine branch-visit work — checking daily operations, cleanliness and employee readiness, following the checklist, observing urgent problems, communicating with staff or responsible people, following up previously reported issues, taking action or giving instructions, forming performance opinions, and identifying immediate-attention and improvement items — to be captured simply by speaking about it, so that the reporting burden never distorts how I do my job.

#### 1.2.2 The end-of-day reporting obligation

- **US-1.05** — As an Area Supervisor, I want every finished report to cover the date, the visited branch(es), working time, completed activities, unresolved issues, my general opinion, and the work exit time, so that my boss receives everything the daily supervision report must contain.

#### 1.2.3 Current process

- **US-1.06** — As an Area Supervisor, I want the application to free me from preparing the daily report by manually writing it out myself in tools such as Microsoft Word, Google Docs, Telegram and WhatsApp, so that report production no longer consumes my personal time after the working day.
- **US-1.07** — As an Area Supervisor, I want to stop reconstructing the day's activities by handwriting when preparing the report, so that missed details and inaccuracies disappear from my reporting.
- **US-1.08** — As an Area Supervisor, I want my conversational, unorganized narration converted into the required report structure automatically instead of through labor-intensive, error-prone manual rewriting, so that omissions, inconsistencies, formatting errors and inaccuracies are engineered out of the process.
- **US-1.09** — As an Area Supervisor, I want branches, daily supervision reports, transcriptions, generated reports, AI conversations and historical records held in one centralized system instead of being kept separately or managed manually, so that organizing, searching, updating, retrieving and reviewing them across many branches over long periods strengthens operational efficiency, historical-performance monitoring, recurring-issue identification and informed decision-making.

#### 1.2.4 The Amharic-language gap

- **US-1.10** — As an Area Supervisor, I want speech-to-text that is specialized for Amharic, so that my narrations are transcribed accurately enough to anchor professional business reporting.

### 1.3 Problems to Solve

- **US-1.11** — As an Area Supervisor, I want to capture narration during the working day and keep it attached to the same day's report, so that nothing depends on post-day recall and submission is never delayed.
- **US-1.12** — As an Area Supervisor, I want the audio-to-report transformation fully automated — including the report's fixed structure — so that information I already stated verbally is never rewritten by hand and quality no longer varies with how carefully I format.
- **US-1.13** — As an Area Supervisor, I want a day covering several branches to produce one consistent report with a working-time range per branch, so that multi-branch reporting stops being complex and error-prone to format.
- **US-1.14** — As an Area Supervisor, I want speech-to-text and AI that handle Amharic properly rather than general-purpose tools with poor Ethiopian-language support, so that transcription accuracy is high and AI-assisted reporting is actually worth adopting.
- **US-1.15** — As an Area Supervisor, I want built-in export to multiple formats, so that producing the deliverable never depends on external editing tools.

### 1.4 Solution Objectives

- **US-1.16** — As an Area Supervisor, I want to record one or more audio clips per working day directly in the browser and attach every clip to that same day's report, so that capturing the day requires nothing beyond my voice and the application.
- **US-1.17** — As an Area Supervisor, I want every clip transcribed automatically while the transcription itself remains raw material — a source I refine, never something presented to me as the finished report — and re-transcribable at any clip whenever accuracy is in doubt, so that verification always stays available.
- **US-1.18** — As an Area Supervisor, I want to edit the transcription directly, save my edits, and revert at any moment back to the untouched original, so that manual fixing stays simple and fully recoverable.
- **US-1.19** — As an Area Supervisor, I want to instruct the AI to fix the transcription by typing the instruction — or by speaking it aloud, letting its transcription fill the same field for me to review before applying — so that corrections never force typing when my voice is faster.
- **US-1.20** — As an Area Supervisor, I want report generation to combine the metadata the report format defines — everything behind the header lines and the closing work-exit line, such as date, branches and working times — with the transcription I refined, so that the produced report carries both what I recorded about the day and what I said about it.
- **US-1.21** — As an Area Supervisor, I want my spoken content sorted into trackable records automatically at generation, without me filling anything in. What I describe doing becomes an activity, starting as completed unless I present it as still ongoing. What I report as a problem becomes an issue, starting as reported, moving to in progress when my own words promise a fix, and reaching completed only when they confirm one. My overall impression becomes a single general comment that never carries a status and takes a rating out of five only when I gave one.
- **US-1.22** — As an Area Supervisor, I want to converse with the AI whenever the generated report is not yet the way I want it, so that every exchange adjusts exactly what I address while sections that are already correct come out unchanged.
- **US-1.23** — As an Area Supervisor, I want the generated report to remain fully editable afterwards with the original transcription always kept intact behind it, so that improving the report is a safe, reversible act rather than a destructive rewrite.
- **US-1.24** — As an Area Supervisor, I want delivery through PDF, TXT, CSV and XLSX alongside a Google document created straight into my own Drive, so that every channel my boss expects is served from inside the application under my own account.
- **US-1.25** — As an Area Supervisor, I want to browse the activities, issues and comments recorded for any of my branches through filters — by branch, period and, for activities and issues, their current status — so that reviewing what happened at a branch takes seconds instead of report digging.
- **US-1.26** — As an Area Supervisor, I want to update the status of any activity or issue I previously recorded, moving it freely among its allowed states as reality on the ground changes, so that follow-up tracking stays truthful over time.
- **US-1.27** — As an Area Supervisor, I want to export a branch's activities and issues in a clean structured format, so that I can put a professional summary of outstanding matters in front of my boss.
- **US-1.28** — As an Area Supervisor, I want English and technical workplace terms written in natural Amharic workplace pronunciation — 'deep fryer' as ዲፕ ፍራየር, never the literal translation ጥልቅ መጥበሻ and never raw English spelling — so that reports read exactly the way professionals actually speak.

### 1.5 System Overview

- **US-1.29** — As an Area Supervisor, I want the whole journey to run as one continuous loop inside the same application — speaking my day into clips, hearing them back as transcriptions, refining those, generating the structured Amharic report, conversing the report into its final shape, and delivering it in the format my boss expects — so that a working day travels from voice to deliverable in one place and one sitting, never hopping between tools.
- **US-1.30** — As an Area Supervisor, I want every artifact produced along the way — the day's clips, their transcriptions, my refinements, the generated report, and my exchanges with the AI — kept together as part of that same day's record, so that each stage always resumes from where the previous one ended and nothing has to be recreated.

### 1.6 Report Format Summary

- **US-1.31** — As an Area Supervisor, I want every generated report laid out on the same eight fixed Amharic lines — ቀን (the date), ብራንች (the branch), ስም (my name), ስራ የገባሁበት ሰዓት (the work-start time), then the three bulleted sections የተሰሩ ስራዎች (completed activities), መፍትሄ የሚፈሉ ጉዳዮች (unresolved issues) and አጠቃላይ አስተያየት (general opinion), closed by ከስራ የወጣሁበት ሰዓት (the work-exit time) — so that every report my boss receives carries exactly the shape the organization expects.
- **US-1.32** — As an Area Supervisor, I want a day spent at one branch rendered in the single-branch form — one branch name on the branch line and one plain work-start time — so that simple days stay simple.
- **US-1.33** — As an Area Supervisor, I want a day covering several visits rendered in the multi-branch form — all visited branches joined with " / " on the branch line, and one time-range line per visit reading ከ[HH:mm] - [HH:mm] followed by the branch name and ብራንች, ordered by when each visit started, with the day starting at the earliest clock-in and ending at the latest clock-out — so that even the busiest day reads unambiguously.
- **US-1.34** — As a Boss receiving an exported report, I want professional, direct, clear Amharic written from the supervisor's point of view in the style of the organization's sample reports, so that every submission reads finished and presentable without edits.
- **US-1.35** — As an Area Supervisor, I want each activity in the generated report written in my first-person voice with wording shaped by the kind of work it was — a check reported as verifying, a repair follow-up as arranging, a directive as instructing — and every issue written as an open matter asking for its solution, so that each line reads like me reporting my own day rather than loose narration.

### 1.7 Language & Tone

- **US-1.36** — As an Area Supervisor, I want every piece of interface text — the application shell, navigation, page titles, labels, buttons, validation messages and helper guidance — written in English, so that the tooling around my work stays uniform and professional no matter which language my content uses.
- **US-1.37** — As an Area Supervisor, I want my audio, transcriptions, AI conversations and generated reports kept exactly in the language I used — Amharic, English or a mix of both — with the system never translating anything on its own and any translation ability existing only as a separate future choice rather than part of this application, so that my words survive the whole journey verbatim.
- **US-1.38** — As an Area Supervisor, I want every recording I make treated as Amharic speech by definition, so that transcription arrives tuned for my language on each and every clip.

---

## 2. Goals, Objectives & Success Criteria

### 2.1 Primary Goal

- **US-2.01** — As an Area Supervisor, I want to describe my working day once, aloud in Amharic, and receive the finished, professionally structured Amharic daily supervision report back with only minimal effort from me along the way, so that producing the report becomes a natural by-product of speaking rather than a task I must sit down and perform.
- **US-2.02** — As an Area Supervisor, I want our way of reporting transformed — away from hand-writing reports in Microsoft Word, Google Docs, Telegram or WhatsApp and into an AI-assisted digital process that carries the work for me — so that daily documentation no longer leans on typing stamina, free evenings or perfect recall.

### 2.2 Supporting Goals

- **US-2.03** — As an Area Supervisor, I want transcription accuracy treated as the one thing nothing else may outrank — every design choice favoring it over convenience, speed or simplicity, any change that degrades it handled as a breaking defect to be undone immediately, and its quality proven against real Amharic audio before anything ships — so that everything built on top of the spoken word stands on solid ground.
- **US-2.04** — As an Area Supervisor, I want report generation locked to my organization's exact report shape rather than any free-form layout the model might prefer, so that output consistency never depends on the AI's mood.
- **US-2.05** — As an Area Supervisor, I want the surgical promise held as an inviolable rule on every correction path, typed or spoken, so that a fix for one line can never quietly become a rewrite of the whole report.
- **US-2.06** — As an Area Supervisor, I want the current version of my report to be the one that always wins while its original remains recoverable behind it, so that improvement and safety coexist after generation.
- **US-2.07** — As an Area Supervisor, I want the reporting day to work identically whether it covered one branch or several, so that the workflow never branches into special cases I must remember.
- **US-2.08** — As an Area Supervisor, I want branches, daily reports, transcriptions, generated reports, AI conversations, my profile and reporting analytics all managed from within this one application, so that nothing about my supervision record lives anywhere else.
- **US-2.09** — As an Area Supervisor, I want every delivery format my boss accepts available without leaving the application, so that finishing a report never opens another tool.
- **US-2.10** — As an Area Supervisor, I want Amharic treated as a core requirement of the product rather than an optional extra, so that the system is built for my language from the ground up instead of adapting to it later.
- **US-2.11** — As an Area Supervisor, I want the verify-and-refine workflow guaranteed on every single recording — hear it back, correct it, re-run it until I am satisfied — so that trust in the final report is earned clip by clip, never assumed.

### 2.3 Objectives

- **US-2.12** — As the product owner, I want the platform locked to a single web application written purely in JavaScript with its interface built on the MUI community edition — no native mobile apps, no TypeScript, no framework takeover such as Next.js, and no Tailwind CSS — so that the codebase stays simple, consistent and maintainable for its whole life.

### 2.4 Success Criteria

- **US-2.13** — As an Area Supervisor, I want the system to leave anything missing exactly that way — a blank line or an explicit "not specified" when a date, branch name, time, action, person, problem or opinion was never captured — so that my reports contain only what really happened and never a confident invention.
- **US-2.14** — As an Area Supervisor, I want the complete journey — speak, transcribe, refine, generate, adjust, deliver — proven working start to finish on both a single-branch day and a multi-branch day, so that "it works" means my real days, not just easy examples.
- **US-2.15** — As an Area Supervisor, I want every export to hand me a genuinely usable file in return, and the Google Docs option to place the document straight into my own Drive and give me its link to open, so that delivery succeeds rather than merely claiming to.
- **US-2.16** — As the product owner, I want the codebase held to visible engineering discipline at all times — the interface building cleanly with zero errors and passing lint, every server file passing syntax checks, all logging flowing through the proper logger instead of raw console output, every limit and label living as a named frozen constant rather than an inline guess, and outcomes reported by their meaning names rather than bare numbers — so that quality is structural, not cosmetic.
- **US-2.17** — As the product owner, I want security guaranteed by construction — AI provider keys existing only in the backend's private environment and never reaching browser code, storage, state or logs; sensitive entry points both login-protected and rate-limited; the browser never speaking to any AI provider directly, always through our backend; and the protective request chain kept in one fixed order that is never reordered — so that trust in the system does not depend on vigilance.
- **US-2.18** — As the product owner, I want no performance, accuracy or timeline number claimed anywhere unless it was actually supplied, and any future measurable target adopted only after being registered by decision first, so that the project's promises remain honest by design.

### 2.5 Guardrails

- **US-2.19** — As the product owner, I want the accepted constraints held without exception — no automated test frameworks introduced, field validation written by hand rather than delegated to a schema-validation library, and the codebase kept purely JavaScript — so that the project keeps its deliberately small, fully understood surface.

### 2.6 Definition of Done

- **US-2.20** — As the product owner, I want nothing declared finished until it truly is — every promised behavior implemented exactly, the engineering and security guarantees passing, the generated output compared against the organization's sample reports, and speech understanding proven on real Amharic recordings — so that "done" always means verified, never assumed.

---

## 3. Scope, Users & Personas

### 3.1 Scope

#### Identity & Profile

- **US-3.01** — As an Area Supervisor, I want to create my own account myself, without depending on any administrator to set me up, so that starting with the application takes minutes on my own.
- **US-3.02** — As an Area Supervisor, I want to sign in to reach my workspace and sign out when I am done, staying signed in comfortably between visits, so that access feels natural day after day.
- **US-3.03** — As an Area Supervisor, I want a dedicated place to add or change my profile picture and workplace position whenever I like, so that my account reflects who I am as my role evolves.

#### Branch Management

- **US-3.04** — As an Area Supervisor, I want to add new branches with their details and edit existing ones at any time, so that the system always mirrors the restaurants I actually supervise.
- **US-3.05** — As an Area Supervisor, I want to retire a branch safely — archiving it so it disappears from daily use while remaining restorable, with true removal happening only after a grace window — so that mistakes are reversible and history is never destroyed in one click.
- **US-3.06** — As an Area Supervisor, I want active branches presented everywhere by default while archived ones surface only when I explicitly ask for them, so that everyday choices stay clean without hiding what I might still need.
- **US-3.07** — As an Area Supervisor, I want a dedicated page for each branch where everything about that branch comes together — its reports and every activity, issue and comment recorded across its days — so that reviewing a single restaurant never means hunting across dates.

#### Report Management

- **US-3.08** — As an Area Supervisor, I want a clear starting point for a brand-new day's report that walks me through capturing it step by step, so that beginning a day never requires figuring out where to begin.
- **US-3.09** — As an Area Supervisor, I want a manageable list of all my reports — browsable page by page, each showing its date, branch and status — so that finding any working day takes seconds.
- **US-3.10** — As an Area Supervisor, I want to act on any report straight from that list — opening it, continuing where I left off, archiving it when superseded, restoring it within the grace window, or removing it into that same safe removal path — so that managing my history happens in one place with no dead ends.
- **US-3.11** — As an Area Supervisor, I want a details page where one report's whole record lives together, so that reviewing a specific day never means piecing screens together.
- **US-3.12** — As an Area Supervisor, I want a single search that finds any report or branch from wherever I am, so that retrieval never depends on remembering where something lives.
- **US-3.13** — As an Area Supervisor, I want wrong or outdated links to land on a clear not-found page instead of a dead end, so that the application always feels guided.

#### Correction Chat

- **US-3.14** — As an Area Supervisor, I want my ongoing conversation with the AI available right beside the report as a persistent chat panel built on the dedicated MUI X Chat component library — complete message history, a proper composer input, typing indicator and scroll-to-bottom behavior included — so that shaping a report feels like one continuous discussion rather than scattered requests.

#### Analytics

- **US-3.15** — As an Area Supervisor, I want my records turned into ready-made insight — counts, statuses and activity per branch served to me — so that spotting patterns never requires manual tallying.

#### Accepted Exclusions (this version)

- **US-3.16** — As the product owner, I accept that this version reads silently — reports and transcriptions stay as text with nothing spoken aloud — so that the build stays focused on producing reports rather than voicing them.
- **US-3.17** — As the product owner, I accept that transcription happens after a clip is uploaded rather than live while speaking, so that accuracy work keeps its full pipeline instead of a rushed stream.
- **US-3.18** — As the product owner, I accept that everything happens in the browser with no native phone applications, so that one codebase serves every device I work from.
- **US-3.19** — As the product owner, I accept that everyone uses the same single kind of account with no special roles or permission levels, so that the application remains simple for exactly the professional it serves.

#### Permanent Non-Goals

- **US-3.20** — As the product owner, I want this product to remain a supervision-reporting tool and nothing more — never drifting into being a general document editor or word processor — so that every feature keeps serving the daily report.
- **US-3.21** — As the product owner, I want the boundaries of this product held firmly — one company's supervision world, not a multi-company platform; reporting, not payroll, inventory or sales; a workplace tool behind sign-in, never a public consumer app — so that scope discipline survives success.

### 3.2 Users & Actor Model

- **US-3.22** — As an anonymous visitor, I want exactly three places available to me — the introduction page plus sign-in and sign-up — while every working surface waits behind an account, so that the boundary between browsing and working stays obvious; and once signed in, I may still revisit the introduction page, seeing a sign-out affordance there instead of entry buttons.
- **US-3.23** — As a Boss receiving my supervisor's reports, I want to do so entirely through the delivered files and documents — with no account of my own anywhere in the system — so that reading a report never requires joining anything.
- **US-3.24** — As an Area Supervisor, I want sign-up to ask only for my email and password while my display name forms itself from my address, leaving picture and position for my profile page afterwards, so that joining takes seconds without questionnaires.
- **US-3.25** — As an Area Supervisor, I want everything I create — branches, reports, recordings, transcriptions, conversations and analytics — to belong to me alone and stay invisible to every other account, with nothing ever shared or visible across accounts, so that my workspace is truly mine.
- **US-3.26** — As an Area Supervisor, I want records connected to their branches by a living link whose removal is refused while anything still points at them, so that history can never dangle or break through an early deletion.
- **US-3.27** — As the product owner, I want each account to belong to exactly one person with no shared logins, so that accountability for every report is never in doubt.
