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
- [4. Deferred Features & Non-Goals](#4-deferred-features--non-goals)
- [5. Core Business Rules](#5-core-business-rules)
  - [Reporting-Day Rules](#reporting-day-rules)
  - [Workflow & Status Rules](#workflow--status-rules)
  - [Editing & Versioning Rules](#editing--versioning-rules)
  - [Lifetime Rules](#lifetime-rules)
- [6. Report Format Specification](#6-report-format-specification)
- [7. Language Rules](#7-language-rules)
- [8. AI Behavior Rules](#8-ai-behavior-rules)
- [9. Code Standards & Engineering Discipline](#9-code-standards--engineering-discipline)
- [10. Environment & Configuration](#10-environment--configuration)
- [11. Constants & Status Semantics](#11-constants--status-semantics)
- [12. System Architecture](#12-system-architecture)
- [13. Technology Stack](#13-technology-stack)
- [14. Decision Register Discipline](#14-decision-register-discipline)
- [15. Project Structure](#15-project-structure)
- [16. AI Provider Integration](#16-ai-provider-integration)
- [17. Data System Overview](#17-data-system-overview)
- [18. Data Model Conventions](#18-data-model-conventions)
- [19. User Model](#19-user-model)
- [20. Branch Model](#20-branch-model)
- [21. Report Model](#21-report-model)
- [22. Audio Model](#22-audio-model)
- [23. Transcription Model](#23-transcription-model)
- [24. Chat Conversation Model](#24-chat-conversation-model)
- [24A. Item Model](#24a-item-model)
- [25. Mock Content Rules](#25-mock-content-rules)
- [26. Backend Foundation](#26-backend-foundation)
- [27. Global Backend Concerns](#27-global-backend-concerns)
- [28. Authentication Domain](#28-authentication-domain)
- [29. Validation Layer](#29-validation-layer)
- [30. Branch API](#30-branch-api)
- [31. Report & Status API](#31-report--status-api)
- [32. Audio Upload & Storage](#32-audio-upload--storage)
- [33. Speech-to-Text Pipeline](#33-speech-to-text-pipeline)
- [34. Report Generation Service](#34-report-generation-service)
- [35. Correction Service](#35-correction-service)
- [36. Conversation API](#36-conversation-api)
- [37. Export Surface](#37-export-surface)
- [38. Analytics API](#38-analytics-api)
- [39. Global Search API](#39-global-search-api)
- [40. Mock Data Endpoints](#40-mock-data-endpoints)
- [41. Frontend Foundation](#41-frontend-foundation)
- [42. Network Layer](#42-network-layer)
- [43. Design & Theme System](#43-design--theme-system)
- [44. Theme Customizations](#44-theme-customizations)
- [45. Responsive System](#45-responsive-system)
- [46. Reusable Component Library](#46-reusable-component-library)
- [47. Layout System](#47-layout-system)
- [48. Public Pages](#48-public-pages)
- [49. Dashboard Page](#49-dashboard-page)
- [50. Reports List Page](#50-reports-list-page)
- [51. Report Details Page](#51-report-details-page)
- [52. Report Creation Wizard](#52-report-creation-wizard)
- [53. Editor Surfaces](#53-editor-surfaces)
- [54. Correction Modes Interface](#54-correction-modes-interface)
- [55. Conversation Panel](#55-conversation-panel)
- [56. Branches Pages](#56-branches-pages)
- [57. Profile Page](#57-profile-page)
- [58. Export Features](#58-export-features)
- [59. Global Search & Not-Found](#59-global-search--not-found)
- [60. Universal UX Protocol](#60-universal-ux-protocol)
- [61. Security & Reliability](#61-security--reliability)
- [62. Sweeper & Retention Mechanics](#62-sweeper--retention-mechanics)
- [63. Verification Strategy](#63-verification-strategy)
- [64. Performance Posture & Official Tokens](#64-performance-posture--official-tokens)
- [65. Deployment](#65-deployment)
- [66. Implementation Phases](#66-implementation-phases)
- [67. Risk Register](#67-risk-register)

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

---

## 4. Deferred Features & Non-Goals

#### Postponed Capabilities

- **US-4.01** — As the product owner, I want every postponed capability to carry its exact door back in — spoken-aloud output returning only when a concrete use is presented and audio output joins the platform; live speech-to-text returning only once streaming is properly designed and its speed expectations are agreed; phone applications returning only through their own separate client delivered via app stores; multiple account roles returning only through a genuine redesign of accounts and access; automatic translation returning only once a translation provider and a language policy both exist — so that reopening any of them is always a deliberate, well-prepared act and never an accident.
- **US-4.02** — As the product owner, I want every postponed feature to be truly absent — no half-built screens, no dead menu entries, no unused dependencies waiting quietly — and anything still awaiting a decision to remain just as absent until that decision exists, so that what is missing is honestly missing and can mislead neither the people using the product nor the ones building it.

#### Permanent Locks

- **US-4.03** — As the product owner, I want the technology exclusions held as permanent locks rather than current preferences — remaining purely JavaScript, framework-free, utility-styling-free, hand-validated and test-suite-free — reversible only when every governing standard changes together under my explicit approval, so that no convenience ever quietly dismantles the project's foundations.
- **US-4.04** — As the product owner, I want "translation service" permanently struck from what this product could become — whatever languages flow through it daily, the system stays a faithful reporter of what was said and never a converter of it — so that the product's identity never blurs into an adjacent tool.

---

## 5. Core Business Rules

### Reporting-Day Rules

- **US-5.01** — As an Area Supervisor, I want every report tied to the working date I declare for it rather than whatever the device clock says, so that a report always describes the day it documents, however late it is finished or edited.
- **US-5.02** — As an Area Supervisor, I want one report anchored to exactly one branch of mine while every visit of the day — that main branch first and fixed in place, further branches after it, and even repeat returns to the main branch — recorded in visit order, so that the day's true route is preserved and the report kind follows simply from how many visits happened.

### Workflow & Status Rules

- **US-5.03** — As an Area Supervisor, I want every report to move through its life in one direction only — captured, then carrying audio, then transcribed, then generated and finished there for good — so that work never silently slips backwards, with the single exception that deleting a day's last recording steps the report back to match what physically remains.
- **US-5.04** — As an Area Supervisor, I want generation to land as one complete act — the produced report and its extracted activity, issue and comment records saved together or not at all — with no extra approval step demanded of me afterwards, so that a generated report is simply there, ready for refinement.

### Editing & Versioning Rules

- **US-5.05** — As an Area Supervisor, I want editing to remain possible at every stage of a report's life while the parts that belong to earlier stages fall naturally silent — speech refinement before generation, and after generation only the report itself, its records' states, and nothing touching recordings or re-listening — so that what I can change always matches what the stage means.
- **US-5.06** — As an Area Supervisor, I want the restore-to-original rescue available while a report is still being prepared and to yield gracefully once generation has happened, so that the safety net exists exactly where it makes sense and never fights the finished report.

### Lifetime Rules

- **US-5.07** — As an Area Supervisor, I want true deletion to exist nowhere except the automatic cleaner acting after the full thirty-day grace window counted from archiving, with no hidden shortcut anywhere in the system, so that removal is always slow, visible and survivable.
- **US-5.08** — As an Area Supervisor, I want every exported copy to mirror exactly what the report says at the moment I export it, so that what my boss receives always matches what I see.

---

## 6. Report Format Specification

#### The Canonical Skeleton

- **US-6.01** — As an Area Supervisor, I want every generated report to reproduce this exact skeleton byte-for-byte in structure — these fixed Amharic lines, this blank-line rhythm, these dash-led bullets — with nothing added, removed or renamed:

  ```text
  ቀን: [ቀን]
  ብራንች: [ብራንች ስም]
  ስም: [ሙሉ ስም]
  ስራ የገባሁበት ሰዓት: [ሰዓት]

  የተሰሩ ስራዎች:
   - [ስራ 1]
   - [ስራ 2]

  መፍትሄ የሚፈሉ ጉዳዮች:
   - [ችግር 1]
   - [ችግር 2]

  አጠቃላይ አስተያየት:
   - [አስተያየት 1]

  ከስራ የወጣሁበት ሰዓት: [ሰዓት]
  ```

#### Field Sources & Fallbacks

- **US-6.02** — As an Area Supervisor, I want every header and closing value drawn first from what I captured on the form — date, branch(es), working times, visit ranges — falling back to my refined speech only where the form is empty, and rendering blank or "not specified" when neither holds it, so that the format is fed deliberately rather than guessed.
- **US-6.03** — As an Area Supervisor, I want the ስም line to show my profile's full name joined fresh at reading time — never copied onto the report — so that renaming myself corrects every report at once without touching any of them.

#### Multi-Visit Mechanics

- **US-6.04** — As an Area Supervisor, I want multi-visit days rendered precisely — range lines sorted by each visit's start time, a revisited branch shown as separate range lines yet listed only once on the ብራንች line — so that even repeated returns read cleanly and without duplication.

#### Formatting Conventions

- **US-6.05** — As an Area Supervisor, I want strict notation throughout — twenty-four-hour zero-padded times, numeric DD-MM-YY dates, bullets written as " - " lines, every label as its fixed Amharic word followed by a plain colon and space — with the organization's own samples honored exactly wherever they differ, treated as style references rather than templates to copy blindly.

#### Content Routing

- **US-6.06** — As an Area Supervisor, I want everything I said routed to its rightful section — completed checks, follow-ups, instructions given and verified repairs into የተሰራዎች ስራዎች; unresolved problems, urgent matters and missing items into መፍትሄ የሚፈሉ ጉዳዮች; overall and improvement impressions into አጠቃላይ አስተያየት — with branch-specific facts kept attached to their branch names inside the body, so that no piece of information ever lands in the wrong place.

#### Recording Binding

- **US-6.07** — As an Area Supervisor, I want one recording surface per report — clips bound to the whole day, never to individual visits, merging into the day's single transcription regardless of the order they were recorded — so that capturing stays simple however many takes the day needed.
- **US-6.08** — As an Area Supervisor, I want narrations that mention other branches to stay exactly that — narration enriching the day's story — never splitting the report or relocating its extracted records, which always belong to the report's own branch and date, so that one working day remains one report no matter how many names crossed my lips.

#### Extracted Records Discipline

- **US-6.09** — As an Area Supervisor, I want at most one general comment per report — its rating optional from zero to five and simply absent when I gave none — so that my overall verdict stays singular and honest.
- **US-6.10** — As an Area Supervisor, I want record states changing instantly through direct updates — never by re-asking the AI — while record wording is never edited row by row, flowing instead through ordinary report editing and corrections, so that tracking and authoring each keep their own clean path.

#### Organization Sample Reports (verbatim reference)

- **US-6.11** — As an Area Supervisor, I want generated output held to the structure and voice of these four preserved sample days, reproduced here exactly as the standard they set:

  ```text
  ቀን: 29-10-18
  ብራንች: መድኃኒዓለም / ኤርፖርት
  ስም: ቤዛ አያሌው
  ስራ የገባሁበት ሰዓት: 2:30
  ከ02:30 - 07:40 መድኃኒዓለም ብራንች
  ከ07:55 - 12:20 ኤርፖርት ብራንች

  የተሰሩ ስራዎች:
  በቼክሊስቱ መሰረት የዕለት ተዕለት የአሰራር ሂደቶችን፣ የንፅህና ሁኔታዎችን እና የሰራተኞችን ዝግጁነት አረጋግጫለሁ።
  ትናንት ሪፖርት የተደረጉት ሁሉም የጥገና ችግሮች አሁን ላይ ተስተካክለዋል።
  የአዲሶቹ ሶፋዎች እግሮች መሰበራቸውን ለቶማስ አሳውቄው፤ እሱም ነገ ቴክኒሻን እንደሚልክ ገልጾልኛል።

  መፍትሄ የሚፈሉ ጉዳዮች:
  የወንዶች ሎከር ጣሪያ አሁንም እያፈሰሰ ነው፤ ይህ ችግር ከዚህ ቀደም (13-10-18) ሪፖርት የተደረገ ሲሆን እልባት አላገኝም። በተጨማሪም በኪችን ውስጥ ያለው የጭስ ማስወጫ ኤግዝስት ፋን መጽዳት ይፈልጋል፣ የበርገር ሥጋው መጠኑ አነስተኛ ሲሆን ከዳቦ ጋር የተመጣጠነ አይደለም። ስለሆነም እነዚህ ችግሮች መፍትሄ እንዲያገኙ እጠይቃለሁ።

  አጠቃላይ አስተያየት:
  የሥራ እንቅስቃሴው ጥሩ ነበር።

  ከስራ የወጣሁበት ሰዓት: 12:20
  ```

  ```text
  ቀን: 26-10-18
  ብራንች: ኤርፖርት / መድኃኒዓለም / ቡልቡላ
  ስም: ቤዛ አያሌው
  ስራ የገባሁበት ሰዓት:
  ከ01:50 - 04:10 ኤርፖርት ብራንች
  ከ04:20 - 07:30 መድኃኔዓለም ብራንች
  ከ08:05 - 12:30 ቡልቡላ ብራንች

  የተሰሩ ስራዎች:
  በቼክሊስቱ መሠረት የዕለት ተዕለት የአሠራር ሂደቶችን፣ የንፅህና ሁኔታዎችን እና የሠራተኞችን ዝግጁነት አረጋግጫለሁ።
  በቡልቡላ ብራንች በተዘጋጀው የካሸሮች ሥልጠና ላይ ተሳትፌያለሁ።

  መፍትሄ የሚፈሉ ጉዳዮች:
  ለሳምቡሳ ዝግጅት የሚያስፈልጉ ግብዓቶች ስቶር ባለመኖራቸው፣ ወደ ብራንቹ ሳምቡሳ አልተላከም። ስለዚህ በተቻለ ፍጥነት ግብዓቶቹ እንዲሟሉ እጠይቃለሁ።
  የግሪሉ ግማሽ ክፍል አይሠራም። በመሆኑም ማቲያስ በተቻለ ፍጥነት እንዲጠግነው ጥሪ አድርጌ ነበር፤ ነገር ግን ሥራ እንደበዛበት አስታውቆኛል፣ ቢሆንም አሁንም እንዲስተካከል እጠይቃለሁ።

  አጠቃላይ አስተያየት:
  በአጠቃላይ በሦስቱም ቅርንጫፎች የሥራ እንቅስቃሴው ጥሩ ነበር።

    ከስራ የወጣሁበት ሰዓት: 12:30
    ```

    ```text
    ቀን: 22-10-18
    ብራንች: መድኃኒዓለም
    ስም: ቤዛ አያሌው
    ስራ የገባሁበት ሰዓት: 01:55

    የተሰሩ ስራዎች:
    በቼክሊስቱ መሰረት በመድኃኒዓለም ቅርንጫፍ የሚከናወኑ መደበኛ የአሰራር ሂደቶች፣ የንፅህና አጠባበቅ ሁኔታ እና የሰራተኞች ዝግጁነት በተገቢው መልኩ መሆናቸውን አረጋግጫለሁ።
    ኤፍሬም በህመም እረፍት ላይ ስለነበር የእሱን የሥራ ቦታ ሸፍኜያለሁ።

    መፍትሄ የሚፈሉ ጉዳዮች:
    በዋናው መግቢያ በር ላይ የሚቀመጠው ምንጣፍ (ካርፔት) እንዲገዛልን ቀደም ሲል ጠይቄ የነበረ ሲሆን አሁንም በተቻለ ፍጥነት እንዲሟላልን እጠይቃለሁ።

    አጠቃላይ አስተያየት:
    በአጠቃላይ የሥራ እንቅስቃሴው ጥሩ ነበር።

    ከስራ የወጣሁበት ሰዓት: 09:30
    ```

    ```text
    ቀን: 09-11-18
    ብራንች: ጎላጉል እና ብስራተ ገብርኤል ብራንች
    ስም: ቤዛ አያሌው
    ስራ የገባሁበት ሰዓት:
    ከ1:05 እስከ 2:20 በጎላጉል ብራንች
    ከ3:30 እስከ 9:20 በብስራተ ገብርኤል ብራንች
    ከ9:55 እስከ 12:00 በጎላጉል ብራንች

    የተሰራ ስራዎች:
    በጎላጉል እና በብስራተ ገብርኤል ብራንቾች በቼክሊስቱ መሰረት የሚከናወኑ የዕለት ተዕለት ተግባራትን፣ የአሰራር ሂደቶችን፣ የንጽህና አጠባበቅ ሁኔታዎችን እና የሰራተኞችን ዝግጁነት ተከታትዬ አረጋግጫለሁ።
    በጎላጉል ብራንች በአንዳንድ ሰራተኞች ላይ የአሰራር ስርዓት ክፍተት ስለነበረ፤ እነዚህን ሰራተኞች እና ሱፐርቫይዘሩን ጨምሮ ያየሁትን የስራ አሰራር ክፍተት በድጋሚ እንዳይፈጽሙ መመሪያ ሰጥቻቸዋለሁ።
    በጎላጉል ብራንች ማክሰኞ ሪፖርት ተደርጎ የነበረውን የእቃ ማጠቢያ ሲንክ ድሬኔጅ (ሲንፎን) በማትያስ አማካኝነት እንዲስተካከል አድርጌያለሁ።
    በብስራተ ገብርኤል ብራንች ከዚህ ቀደም ተጠይቆ የነበረውን ኢንሴክት ኪለር በማትያስ አማካኝነት እንዲሰቀል አድርጌያለሁ።

    መፍትሄ የሚፈልጉ ጉዳዮች:
    በብስራተ ገብርኤል ብራንች ያለው የዲፕ ፍራየር ኮንታክተር ተበላሽቶ ስለነበር ለማትያስ አሳውቄዋለሁ፤ ነገ መጥቶ እንደሚያስተካክለው አረጋግጦልኛል።
    በብስራተ ገብርኤል በእግር ተረግጦ የሚሰራው የእጅ መታጠቢያ በህንፃው ላይ ባሉ የሌሎች ድርጅት ሰራተኞች ጭምር ጥቅም ላይ እየዋለ ይገኛል። በዚህም የተነሳ ከፍተኛ የሳሙና እና የውሃ ብክነት ከመኖሩም በላይ እጅ መታጠቢያው ቶሎ ቶሎ እየተበላሸ በመሆኑ፣ ከህንፃው አስተዳደር ጋር በመነጋገር አፋጣኝ መፍትሄ ሊሰጠው ይገባል።
    በጎላጉል ብራንች የላሉ ሶኬቶች እና ማብሪያ ማጥፊያዎች ስላሉ ለማትያስ አሳውቄዋለሁ፤ ነገ መጥቶ እንደሚያስተካክል ነግሮኛል።

    አጠቃላይ አስተያየት:
    በአጠቃላይ በሁለቱም ብራንቾች ያለው የስራ እንቅስቃሴ ጥሩ ነው።

    ከስራ የወጣሁበት ሰዓት: 12:00
    ```

---

## 7. Language Rules

#### Boundary Details

- **US-7.01** — As an Area Supervisor, I want every chrome surface without exception carrying English copy — page headings and section titles, table and grid headers, filters and controls, dialogs and confirmations, toasts and every empty/error/success message, even the editor toolbar and the date picker's month names — so that no Amharic string is ever authored for the interface itself.
- **US-7.02** — As an Area Supervisor, I want exactly two kinds of Amharic permitted anywhere in the interface — the fixed report-label strings shown inside report previews, editing and exports, and my own or the AI's content itself — so that the boundary stays crisp rather than leaky.
- **US-7.03** — As an Area Supervisor, I want Ethiopian dates always displayed numerically as DD-MM-YY with English day and month names — the extra thirteenth month shown simply as "Pagume" — and times as zero-padded twenty-four-hour values, so that dates read consistently everywhere without invented calendar words.

#### Transliteration Discipline

- **US-7.04** — As an Area Supervisor, I want every English or technical workplace word handled word-by-word through one clear rule — written in its common Amharic workplace pronunciation when one exists, left in plain English spelling only when no such form is in everyday use, and never literally translated under any circumstance — so that mixed-language speech survives into reports the way people actually talk.
- **US-7.05** — As an Area Supervisor, I want the known workplace vocabulary carried as a frozen reference drawn strictly from the organization's own sample reports — checklist, exhaust fan, locker, kitchen, burger, technician, sofa, grill, store and carpet each in their established Ethiopic spellings — so that the commonest terms are always spelled identically.
- **US-7.06** — As an Area Supervisor, I want branch names, person names, captured dates and captured times never transliterated or translated — passed through exactly as recorded — so that proper nouns stay sacred.

#### Pipeline Policy

- **US-7.07** — As an Area Supervisor, I want Amharic as the standing language of every speech and report stage with English awareness retained where it helps the AI, two further regional languages reserved quietly for the future but entirely inactive, and any translation ability a provider happens to expose never once invoked anywhere in the pipeline — so that my content's language is preserved end to end.

---

## 8. AI Behavior Rules

#### Output Discipline

- **US-8.01** — As an Area Supervisor, I want the AI's report output to contain the report and nothing else — never an explanation of how it was produced, never unrelated conversation picked up from the recording, and never a second person's questions except where their answer carries real report information — so that the deliverable is pure report text.

#### Conversation-to-Report Transformation

- **US-8.02** — As an Area Supervisor, I want casual spoken narration rewritten into formal report language rather than repeated — for example, saying "እኔ ዛሬ መድኃኒዓለም ሄጄ ቼክሊስቱን አይቼ ነበር" becoming "በቼክሊስቱ መሰረት በመድኃኒዓለም ቅርንጫፍ የሚከናወኑ መደበኛ የአሰራር ሂደቶችን አረጋግጫለሁ።" — so that the report sounds professional while meaning exactly what I said.

#### Spoken Review Instructions

- **US-8.03** — As an Area Supervisor, I want to correct a generated report just by asking in natural Amharic — moving a problem into the issues section, setting the exit time, relocating a remark into the general opinion, deleting a passage, or rewording a phrase — and receive a report where precisely that happened, so that review feels like talking to a diligent assistant.

---

## 9. Code Standards & Engineering Discipline

- **US-9.01** — As the maintainer, I want every source file following one identical style — modern ES module syntax exclusively, semicolons, single quotes, trailing commas, two-space indentation, hundred-character lines, LF endings and UTF-8 encoding — so that the codebase reads as if written by one careful hand.
- **US-9.02** — As the maintainer, I want naming to be law — camelCase for variables and functions, PascalCase for components, kebab-case for files and routes, route parameters always suffixed like reportId never a bare id, document references carrying plain names without suffixes, constants in screaming snake case, reusable components prefixed Mui, intentional non-use marked by an underscore prefix, and every record keyed only by its underscore id — so that meaning is readable from any name.
- **US-9.03** — As the maintainer, I want documentation living in JSDoc on every module and function — parameters, returns, thrown errors, object shapes and framework types annotated — since type editors are the only typing we allow ourselves.
- **US-9.04** — As the maintainer, I want logging flowing exclusively through the structured logger with per-domain child labels and daily-rotated files kept thirty days, raw console output banned outright in server code, and a strict deny list ensuring passwords, tokens, cookies, API keys, audio content and full transcripts or report texts never touch a log line — provider calls logging only provider, model, status and timing — so that diagnostics never become leaks.
- **US-9.05** — As the maintainer, I want interface code bound to one component library styled only through its theme APIs, forms built on one hook library registering fields directly with blur-time validation, custom controllers reserved solely for pickers with written justification, cross-field rules through value lookups rather than watchers, server errors always surfacing as toasts never as field setters, and submit buttons small, loading-aware and flex-stable — so that UI code stays uniform and predictable.
- **US-9.06** — As the maintainer, I want every change passing the same closing ritual — syntax checks across every server file, a zero-error production build of the interface followed by deleting its output, a sweep for unused imports, variables, parameters and dead code, and confirmation that no shorthand id access exists anywhere — so that debt never accumulates silently.
- **US-9.07** — As the product owner, I want all work happening on dedicated feature branches through a fixed six-step protocol ending in my explicit approval before anything merges, with commits titled by phase and never amended after pushing — so that integration is always deliberate.

---

## 10. Environment & Configuration

- **US-10.01** — As the maintainer, I want environment files gitignored and example files never created at all, with every AI provider key living only in the backend's own environment file — never in client code, browser-exposed variables, local storage, application state or logs — and the client reading exclusively its own prefixed variables — so that secrets have exactly one home.
- **US-10.02** — As the maintainer, I want exactly one configuration module reading the process environment, exporting a single validated, defaults-applied, deeply frozen settings object that everything else consumes, with new variables entering through one documented three-step path — so that configuration has one throat to choke.
- **US-10.03** — As the maintainer, I want variable resolution walking a fixed chain — live process environment, then the predefined environment file, then both backend and client environment files, then the declared default — and the application refusing to boot entirely when a required variable resolves nowhere, so that misconfiguration fails loudly at startup instead of mysteriously at runtime.
- **US-10.04** — As the maintainer, I want the backend's required-without-default secrets enumerated exactly — database URI, both JWT signing secrets, and all four provider credentials including the NVIDIA endpoint URL — alongside optional tunables for runtime mode, port, client origin, AI timeout and the audio conversion binaries' paths — so that deployment knows precisely what must be supplied.
- **US-10.05** — As the maintainer, I want the client declaring just its API base address and display name as prefixed variables, so that nothing else can leak toward the browser.

---

## 11. Constants & Status Semantics

- **US-11.01** — As the maintainer, I want every non-environment literal owned by a named constant in the shared constants files or mapped through the status-name module — declared inline nowhere else, grouped deeply frozen so mutation is impossible, and any new literal entering through the files rather than call sites — so that product truth has singular addresses.
- **US-11.02** — As the maintainer, I want a tiny tolerated-literal whitelist — zero and one in arithmetic, the empty string, null and undefined, booleans, and structural markup — with everything else resolving by name, so that sweeps for magic values stay mechanical.
- **US-11.03** — As the maintainer, I want the operational numbers carried as named constants — clip duration capped at nine hundred seconds and size at fifty megabytes over an explicit MIME allowlist; speech chunked at sixty-second pieces; password hashing at twelve rounds; avatars capped at five megabytes over three image types; access tokens fifteen minutes and refresh seven days; generation and correction temperatures, output ceilings, sampling bounds, retry counts and backoff base; conversation history bounded at twenty entries and chat messages at four thousand characters; rate tiers of one hundred per quarter-hour globally, twenty for authentication, ten per minute for AI calls; thirty-day retention with an hourly sweeper heartbeat; pagination at page one, limit ten, ceiling one hundred — so that tuning means editing one table.
- **US-11.04** — As the maintainer, I want domain vocabularies registered once — the four report statuses, the three item types with their per-type allowed statuses, the three AI providers, active Amharic and English language codes with two regional codes reserved, the per-provider model registry carrying default and reasoning-capability flags, the four reasoning efforts defaulting off, and the three message roles — so that enums are data, not scattered strings.
- **US-11.05** — As the maintainer, I want HTTP outcomes referenced strictly by semantic name — success, creation, empty success, partial content for range streaming, bad request, unauthorized, forbidden lifecycle blockers, not found, conflict, unsatisfiable range, validation failure, too many requests, server error and upstream gateway failure — with numeric codes banned on both sides of the wire and any new code registered before first use — so that responses read as intent.
- **US-11.06** — As the maintainer, I want every shared vocabulary the interface renders mirrored into the client constants with perfect parity — a mirror without a source or a registry change without its mirror both failing review — while genuinely server-side sets stay deliberately unmirrored — so that both ends never drift apart.

---

## 12. System Architecture

#### Principles

- **US-12.01** — As the product owner, I want the whole product to remain exactly one web application — one browser-first interface, one server process, no satellite tools or second codebases — running an asynchronous request-and-response pipeline with no live streaming anywhere, so that complexity has nowhere to hide.
- **US-12.02** — As the product owner, I want three structural absolutes enforced forever — artificial-intelligence traffic originating solely from the backend with keys never near the browser, the protective request pipeline kept in one fixed unchanging order, and every API route registered through a single registry mounted at one versioned prefix — so that security and discoverability never depend on memory.
- **US-12.03** — As the maintainer, I want every multi-document write wrapped in an explicit database transaction that commits or aborts as a unit inside a finally-closed session, while read paths run free of transactions, so that data can never tear halfway through an operation.
- **US-12.04** — As the maintainer, I want the browser holding nothing authoritative — only ephemeral interface state plus a refetchable cache — so that the server remains the single source of record and staleness self-heals.
- **US-12.05** — As the product owner, I want archived records to outlive their resources gracefully — archiving merely marks and hides, true removal belonging exclusively to the timed cleaner after the grace window, with a database-level expiry acting purely as a missed-deadline safety net — so that user data outlives accidents.

#### Backend Shape

- **US-12.06** — As the maintainer, I want requests flowing through one strict layer order — fixed protection pipeline, single route registry, declarative validation chains, thin controllers wrapped for async, domain services owning remote calls and business work, session-aware models — where controllers never validate or parse identities themselves, errors always travel one global handler path, responses always wear the standard envelope, user-facing messages stay plain human sentences with technical detail confined to logs, background work stays logging-only, and no job queues exist anywhere — so that every request behaves identically end to end.

#### Frontend Shape

- **US-12.07** — As the maintainer, I want the interface organized as one public layout branch and one authenticated shell, a single query descriptor through which every server call flows with automatic re-authentication on expiry, envelope unwrapping and error normalization happening in exactly that layer, cached entities keyed by their underscore id, and server failures surfacing as toasts never as form setters — so that data access has one spine.
- **US-12.08** — As the maintainer, I want sessions carried as two short-lived HTTP-only cookies — a quarter-hour access token scoped to the API and a seven-day refresh token scoped narrower — rotated on every refresh, with the client's single retry chain owning expiry handling and silent redirection, and forty-one-style expiry never toasted — so that authentication is invisible when healthy.
- **US-12.09** — As the maintainer, I want the AI boundary shaped identically for every call — one exclusive speech provider through its official SDK and two text-generation providers through plain HTTP, tried in fixed order with bounded retries before failing over, speech always chunked before sending, and every generation turn recording which provider, model and reasoning effort produced it — so that intelligence failures degrade gracefully rather than catastrophically.

#### Data & Operations

- **US-12.10** — As the maintainer, I want MongoDB as the sole system of record with audio binaries kept as ordinary files outside it — documents carrying metadata only, file paths never serialized outward — exports generated transiently in the browser or placed into my own cloud drive, retention enforced by the timed cleaner, and mock seeding strictly development-gated — so that storage boundaries stay honest.
- **US-12.11** — As the maintainer, I want operations boring by design — two development processes, one production process serving both the interface build and the API from the same origin, configuration validated before listening, structured logs rotating daily, health checkable without touching the database, and shutdown draining connections, stopping the cleaner and closing storage gracefully — so that running the product is never the hard part.

---

## 13. Technology Stack

- **US-13.01** — As the maintainer, I want the package manifests treated as the sole version authority — this document never overriding them, both packages declaring module syntax, lockfiles committed for reproducible installs, and any conflict resolving manifest-first with the record updated alongside — so that truth lives where installs happen.
- **US-13.02** — As the maintainer, I want the dependency surface kept minimal and honest — one official SDK for the exclusive speech provider, plain HTTP clients for the text providers, no second AI SDK ever, no streaming or realtime dependencies, no external object stores, and no browser-side provider credentials possible — so that supply-chain risk stays tiny.
- **US-13.03** — As the maintainer, I want dependencies entering only through protocol — justified in their owning section, approved with the phase, installed with updated lockfile, recorded against the stack inventory, removed through hygiene when unused, versions preserved verbatim, and no package added that platform behavior already covers — so that the stack grows only deliberately.

---

## 14. Decision Register Discipline

- **US-14.01** — As the product owner, I want every architectural decision numbered once and permanently in a single register — each carrying an explicit status of approved, temporarily approved, or retired with date — where the governing section's text always outranks the register row, amendments move row and text together in the same change, retired decisions leave no orphan behavior, and numbering is never reused — so that history explains the present without contradicting it.

---

## 15. Project Structure

- **US-15.01** — As the maintainer, I want the repository split into exactly two application trees whose folder meanings are fixed — server-side configuration, pure utilities, middleware, route definitions, controllers, validation chains, schemas, services, jobs, mocks and scripts with gitignored upload folders for audio and avatars; client-side entry, theme, utilities, hooks, store slices, reusable components, domain components and routed pages — filenames kebab-case except component files named for their single exported component, and each file exporting one primary artifact — so that every file has exactly one right home.
- **US-15.02** — As the maintainer, I want import boundaries enforced physically — server modules importing only within the server tree with one file alone reading raw environment access and binaries touched only through their upload path; client modules importing only within source with the network layer the only place an HTTP call leaves the app; pages composing purely from shared layers without private leaf implementations — so that architecture survives refactoring.
- **US-15.03** — As the maintainer, I want the tree treated as a living contract — structural changes landing in the same change that makes them, unused modules deleted along with their entries, runtime artifacts never listed as committed files, and the routed-page set decided by the page designs rather than pre-committed — so that structure and reality never diverge.

---

## 16. AI Provider Integration

#### Roles & Registry

- **US-16.01** — As the maintainer, I want exactly three named providers with locked roles — the Amharic specialist as the exclusive speech-to-text engine and default text generator, two generalists reserved purely for text generation — with any request naming an unregistered provider refused at validation — so that intelligence routing is closed, not open-ended.
- **US-16.02** — As the maintainer, I want selectable models governed by one registry — each entry carrying its identifier, default flag and reasoning capability — every generation turn carrying exactly one provider-model-effort triple validated against it, and the speech provider's registry entry treated as display metadata since its SDK deliberately sends no model field — so that model drift cannot enter through code.
- **US-16.03** — As the maintainer, I want the browser transmitting nothing but a provider's name — credentials living solely in backend configuration, the speech SDK instantiated exactly once there with retries and timeout pre-pinned and injected into adapters, and secrets excluded from every log line — so that the proxy rule has no exceptions to audit.

#### Call Contracts

- **US-16.04** — As the maintainer, I want every report generation and generated-report correction to demand structured JSON through each provider's strongest mechanism, treating unparsable or schema-invalid responses as provider failures rather than best-effort text — while corrections made before generation deliberately return plain corrected prose without any schema — so that accuracy gates apply exactly where structure exists.
- **US-16.05** — As the maintainer, I want every provider call bounded and patient in the right ways — a configurable timeout on each attempt, a fixed number of retries spaced exponentially for network faults and outages, rate-limit responses honored up to a bounded wait — while unretryable credential faults surface immediately and an out-of-credits response maps to a clear top-up message that still allows falling onward — so that failure behavior is predictable rather than desperate.
- **US-16.06** — As the maintainer, I want text generation falling through a fixed provider order when one exhausts its attempts — each provider's own registered model used on fallback, reasoning riding only where the target model supports it, speech never falling back at all, and total exhaustion surfacing as one clean gateway error with a human sentence — so that a single vendor outage never blocks my reporting day.
- **US-16.07** — As the maintainer, I want truncated or content-filtered generations treated identically to outright failures — retried, then fallen back, never quietly accepted — so that half answers never become reports.
- **US-16.08** — As the maintainer, I want reasoning effort translated precisely per provider — mapped to each family's documented mechanism, silently omitted where unsupported, and any provider-side reasoning text neither surfaced to the client nor stored anywhere — so that deeper thinking costs nothing in cleanliness.

---

## 17. Data System Overview

- **US-17.01** — As the maintainer, I want the persisted world limited to seven collections — accounts, branches, reports, audio metadata, the merged transcription, extracted item rows and per-report conversations — every row bound to its owning account server-side, nothing shared between users, and child documents like visit blocks and messages embedded rather than collection-ized — so that the system of record stays enumerable.
- **US-17.02** — As the maintainer, I want relationships held exactly as declared — reports referencing one branch plus ordered visit references, audio rows carrying their report binding once at upload, one transcription per report enforced uniquely yet null-tolerantly before first speech, one conversation per report similarly keyed, items joined to their report — so that cardinality is structural, not conventional.
- **US-17.03** — As the maintainer, I want deletion to cascade atomically inside sessions — removing a report removing its clips' documents, transcription, items and conversation together, with physical files unlinked only after commit and failed unlinks retried by the cleaner — so that partial states are impossible.
- **US-17.04** — As the maintainer, I want clip removal to respect the status machine — deleting the final clip stepping a prepared report back down, any clip removal at the merged stage discarding that merge cleanly, and nothing removable at all once generated — so that material changes and status always agree.
- **US-17.05** — As the maintainer, I want each status implying exact persisted artifacts — a draft being a bare row, prepared meaning at least one clip, transcribed requiring the merged row with both slots filled equally, generated requiring content plus extracted records — violations counted as integrity errors — so that the database mirrors truth at every instant.
- **US-17.06** — As the maintainer, I want branch connections kept alive and honest — plain references joined at read time, renaming visible instantly, removal refused while anything still points at a branch, and no copied names or tombstones existing anywhere — so that history can never dangle.

---

## 18. Data Model Conventions

- **US-18.01** — As the maintainer, I want every collection sharing the same skeleton truths — managed creation and update timestamps stored as UTC, a single underscore id as the only key, strict schema mode rejecting undeclared fields, computed virtuals serialized but never persisted or queried, camelCase fields over pluralized collections, dates typed as dates and references as object ids, and enum-valued fields constrained by named constant arrays — so that seven schemas feel like one dialect.
- **US-18.02** — As the maintainer, I want indexes declared deliberately at schema level rather than scattered field options — an owner-routing index on every collection, additional indexes only where a read path proves them, and uniqueness asserted only where its section proves it — so that indexing stays evidence-based.
- **US-18.03** — As the maintainer, I want exactly one expiry index in the entire system — on the report's archive timestamp matching the retention window, acting solely as a missed-deadline safety net that cannot cascade or use sessions — while branches deliberately declare none since unconditional expiry would dangle references, and no deleted-at marker exists on any model — so that lifetime mechanics have exactly one automatic actor.
- **US-18.04** — As the maintainer, I want serialization owned by each schema's deterministic transform — keeping the underscore id, deleting the derived id and version key, excluding credential-bearing fields regardless of caller, adding read-side joins without ever mutating stored documents, and choosing plain projections versus full documents based on whether computed names are needed — so that output shapes are predictable everywhere.
- **US-18.05** — As the maintainer, I want every multi-document write flowing through one explicit session template with model helpers joining the caller's transaction rather than opening their own, reads running sessionless, mock injection committing atomically like any write, and all async middleware returning promises so boundaries never break — so that writes are indivisible.
- **US-18.06** — As the maintainer, I want schema middleware kept purely mechanical — validating shape and maintaining invariants only — with business state machines, cascades, notifications, analytics, filesystem work and logging banned from hooks entirely, living instead in services — so that surprise behavior has nowhere to nest.
- **US-18.07** — As the maintainer, I want shared shapes held once — required ownership reference on everything except the account root, plain branch references without copied names, content carried only as the paired original-and-current slots on the merged transcription row, statuses stored from constant values never literals, and every chat message carrying its provider-model-effort triple — so that cross-cutting contracts stay singular.
- **US-18.08** — As the maintainer, I want schema validation confined to shape while domain rules live in validators and services, constant references replacing literals inside schemas, and mock data never hard-coded into any model — seeding belonging exclusively to the dedicated mechanisms — so that layers respect their borders.

---

## 19. User Model

- **US-19.01** — As the maintainer, I want accounts holding exactly this surface — a unique lowercase email, an optional password existing only for email-created users, required first and last names derived automatically from the email's local part at creation and never collected on forms, an optional avatar file path under the gitignored upload area, an optional free-text workplace position that confers no permissions, and automatic timestamps — with no role field, no lifecycle markers and no self-reference — so that identity stays minimal and honest.
- **US-19.02** — As the maintainer, I want passwords protected mechanically — hashed automatically on creation or change at the configured round count, unchanged hashes never rehashed, passwordless documents skipping the branch entirely — plus a compare method returning a boolean where passwordless means simply false, plaintext never stored compared or logged — so that credentials behave correctly without ceremony.
- **US-19.03** — As the maintainer, I want exactly one query path loading the hash field explicitly while every other read uses safe projections, and a computed full-name virtual joining both required names with a space — guaranteed complete because both sources are required — serialized alongside stored fields but never persisted or indexed — so that display names derive, never duplicate.
- **US-19.04** — As the maintainer, I want serialized accounts stripping bookkeeping keys and the hash unconditionally while preserving the computed full name, consumed only through the response layer and profile view — so that raw documents never leak outward.

---

## 20. Branch Model

- **US-20.01** — As the maintainer, I want branches holding exactly five meaningful fields — owner, free-form Amharic-capable name as the single display identity, required location text for management display, an archive flag defaulting false, and the archive timestamp null while active — with no code, city or address fields beyond this table — so that branch identity stays lean.
- **US-20.02** — As the maintainer, I want three deliberate indexes — one serving owner-scoped listing filtered by archive state and ordered by name, one enforcing per-owner name uniqueness so no supervisor holds duplicate names while different supervisors may, backed by a transaction-scoped pre-check returning a friendly conflict message with the index as race backstop, and exactly one text index over name and location powering global search — with deliberately no expiry index since unconditional removal would dangle references — so that lookups are fast and safe.
- **US-20.03** — As the maintainer, I want branch documents living in exactly three states — active by default everywhere, archived hiding from defaults while opening the grace window and permitting restore which clears both markers, and permanently removed only by the cleaner after reference checks pass — with no earlier hard delete permitted anywhere — so that lifecycle is uniform and survivable.
- **US-20.04** — As the maintainer, I want the branch-to-report coupling to flow one way — reports and visits and items holding plain references resolved live at read time, renames applying instantly without snapshots, archiving never touching history, and removal refused while any reference exists so lookups never miss — while location text remains a management-only surface that never joins reports — so that renaming is safe and deletion is honest.

---

## 21. Report Model

- **US-21.01** — As the maintainer, I want report rows carrying precisely this registry — owner; the declared business date stored UTC-midnight and displayed numerically, never taken from any clock; exactly one branch reference; the day clock pair as zero-padded display strings with no ordering enforcement; the visits block as positional embedded rows each holding a required branch reference plus required start and end times, the main visit always first and immutable there, return visits allowed at later positions, count deciding single versus multi-branch form; status from the four-value enum defaulting to draft; the transcription link null until speech completes; and the archive pair — with no content fields, no stored supervisor name, no accept or export timestamps, and nothing outside this table persisted — so that the report row is pure identity and capture.
- **US-21.02** — As the maintainer, I want header lines and their kind derived deterministically from these captured values at render time — the joined branch line, per-visit range lines in chronological order, day start and exit computed from earliest and latest times — never stored as copies anywhere — so that editing capture instantly corrects every future view.
- **US-21.03** — As the maintainer, I want six purposeful indexes on reports — the list path ordering active rows newest-day-first with creation tiebreak, the branch filter path, a multikey index over visited branches, date-range bucketing, status filtering, and a partial unique index enforcing at most one transcription link while tolerating every pre-speech null — plus the system's single expiry index on the archive timestamp — so that every query the interface makes has a named lane.
- **US-21.04** — As the maintainer, I want capture metadata written once from the wizard's form with the reviewed transcript as documented fallback and blank when neither provides, every visit carrying its required pair auto-set from day clocks on single-visit days, all capture edits applied inside single writes and forbidden outright once generated so extracted records can never go stale — so that what headers print from is always deliberate.

---

## 22. Audio Model

- **US-22.01** — As the maintainer, I want each recorded clip represented by a metadata-only document — owner; the owning report written once at upload and never moved, binding clips to reports never to visits; the server-internal file path kept out of every serialized response and log; MIME constrained to the recorded allowlist; byte size; an informational duration verified server-side — with deliberately no status, no archive markers, and no ordering field since chronology is creation time — so that binaries stay outside the database and documents stay pure.
- **US-22.02** — As the maintainer, I want two indexes serving clips — mandatory owner scoping and the per-report listing pair — with no expiry index because lifetime is inherited entirely from the owning report — so that queries resolve through ownership first.
- **US-22.03** — As the maintainer, I want clip insertion to validate inside its transaction that the target report exists, belongs to the caller, and has not yet been generated, with the physical file written after commit and failures retried by the cleaner; removal cascading the merged transcription when a deleted clip invalidates it and rewinding status per the machine's single backward rule while frozen outright once generated; report-level cascade removing documents in-session then unlinking files afterward — so that document truth and disk truth converge.
- **US-22.04** — As the maintainer, I want consumers reaching audio bytes exclusively through authenticated streaming endpoints while serialized output exposes only identity, binding, type, size and duration — never paths — so that the filesystem stays invisible.

---

## 23. Transcription Model

- **US-23.01** — As the maintainer, I want exactly one transcription row per report carrying the day's whole merged speech — owner; uniquely keyed report link; the original slot holding the raw merged plain-text result rewritten solely by speech re-runs; the current slot initialized equal, holding either the refined story or after generation the finished report itself; the language code defaulting Amharic; and an audit block storing only the provider request id, any echoed voice model, and the internal ledger of which clips this merge already covers, kept out of every API response — so that one row holds the day's entire spoken truth.
- **US-23.02** — As the maintainer, I want no status field existing here by design — presence and locks expressed purely through the owning report's machine — plus no archive markers, no version history of any kind, and no parallel corrected-text field since corrections write the current slot directly — so that the content model cannot fork.
- **US-23.03** — As the maintainer, I want creation to happen once at successful completion of every chunk, writing both slots equally, filling audit data and pointing the report's back-reference within one atomic session; review edits overwriting only the current slot while the original stays untouched; re-transcription rewriting the row in place for every status except generated using the ledger to skip already-heard clips and merge new ones in order; clip deletion cascading this row when the merge covered it; and restore copying original onto current permitted only before generation — so that the single-undo story has mechanical teeth.
- **US-23.04** — As the maintainer, I want serialized output exposing identity, report link, language, both slots and the request audit — excluding the internal ledger and never logging full texts anywhere — so that internals stay internal.

---

## 24. Chat Conversation Model

- **US-24.01** — As the maintainer, I want exactly one conversation per report — owner; uniquely keyed report link; a standing reasoning effort defaulting off and changeable through the interface, governing every text request of that conversation; and an embedded message list where each entry carries its role from the fixed enum, content in whatever language was used, and the provider-model-effort triple actually used plus its own timestamp — with reasoning text itself never stored, no usage statistics declared here, and no lifecycle markers since conversations live and die with their report — so that the audit trail of every AI exchange is complete and compact.
- **US-24.02** — As the maintainer, I want three indexes serving conversations — owner scoping, the unique per-report key doubling as its read path, and chronological ordering by message time — while order on read always re-sorts by timestamps rather than trusting array position — so that history renders faithfully.
- **US-24.03** — As the maintainer, I want conversation documents created lazily at the first saved turn inside that turn's session, every append being a validated push against the registries with nothing updated in place or reordered, cascade removal alongside the report, and reads resolving display values through the report's own joins rather than any copied snapshot — so that conversations stay append-only and reference-clean.

---

## 24A. Item Model

- **US-24A.01** — As the maintainer, I want each extracted statement persisted as a first-class row — owner; report link; the report's branch and date captured at generation so they can never go stale since capture freezes then; type from activity-issue-comment; wording required except comments may be null when none voiced; status null for comments otherwise drawn from the type's allowed set; rating permitted only on comments as integer zero-to-five or null — with defaults written by generation rather than schema, statuses settable afterward to any allowed value in any direction through single-row atomic updates manually validated, and row wording never directly editable since text flows only through report editing and corrections — so that tracking stays truthful without ever forking authorship.
- **US-24A.02** — As the maintainer, I want five purposeful indexes — owner scoping, the per-report join feeding detail views, branch-date-type-status serving filtered browsing, type-status-date serving dashboard counts, and a partial unique index permitting at most one comment per report — so that both management surfaces have dedicated lanes.
- **US-24A.03** — As the maintainer, I want item rows born only from generation inside the same atomic session as the content write — failing generation rolling everything back — never touched by corrections or capture edits, cascading away with their report, their presence required at generated status, and serialized flat without invented groupings — so that extraction is atomic, stable and honest.

---

## 25. Mock Content Rules

- **US-25.01** — As the maintainer, I want mock data flowing exclusively through dedicated seed mechanisms — zero fixtures hard-coded into models — with seeded clips carrying metadata and synthetic paths but never physical files, transcriptions written validly with equal slots and Amharic language, every seeded report satisfying its status's presence requirements including extracted records on generated ones, and export deliverables never persisted anywhere — so that development data behaves indistinguishably from real data structurally.
- **US-25.02** — As the maintainer, I want fixtures honoring the language boundary — Amharic content on content surfaces, English copy on chrome — using only the sample persona and sample branch names with verbatim sample bodies, never real people places or recordings — so that realism never costs privacy.
- **US-25.03** — As the maintainer, I want injection and wipe running session-aware and atomic, idempotent re-seeding replacing the prior scope deterministically, wipe performing full reset in reverse dependency order, and the entire mechanism development-only so production never runs it — so that the dev loop stays fast and safe.

---

## 26. Backend Foundation

- **US-26.01** — As the maintainer, I want server boot to be strict and legible — configuration validated through the frozen settings object first, the database connection attempted with bounded exponential retry before a visible failure exit, then the HTTP listener starting and logging readiness — so that startup problems announce themselves immediately.
- **US-26.02** — As the maintainer, I want one structured logger instance with per-domain child labels powering every log line, rotating daily into gitignored files retained thirty days, honoring the safe-list deny rules, and replacing raw console output everywhere in server code — so that observability has exactly one instrument.
- **US-26.03** — As the maintainer, I want the application module wiring protection middleware in its fixed immutable order, mounting exclusively the single versioned route registry, and adding nothing else — no public static file serving, no direct route registration, uploads served only through authenticated endpoints — followed by the catch-all not-found handler and the single global error handler — so that the request path is fully enumerable.
- **US-26.04** — As the maintainer, I want every domain route module mounted through that one registry in declared order, each pairing its validation chain before its controller, with parameter naming following the suffixed-id convention — so that adding an API surface means touching exactly one registry.
- **US-26.05** — As the maintainer, I want an unauthenticated health endpoint under the API prefix reporting status and uptime without touching the database or consuming rate limits, plus graceful shutdown on termination signals — stop accepting connections, clear the cleaner timer, close storage, flush logs, exit cleanly with a forced timeout backstop, the cleaner timer itself starting only once listening — so that lifecycle events are handled rather than survived.

---

## 27. Global Backend Concerns

- **US-27.01** — As the maintainer, I want three rate-limit tiers applied by factory from constants — global coverage for ordinary endpoints, tighter for authentication, tightest per-minute for provider-calling endpoints chosen by method where reads stay global — with health exempt and violations answered through the standard error envelope — so that abuse pressure never reaches providers.
- **US-27.02** — As the maintainer, I want every response wearing the standard envelope — success flag, plain human message, data payload with paginated lists carrying docs-page-limit-totals via the pagination plugin at defaults page one limit ten ceiling one hundred — list payloads stripping heavy fields unless named otherwise, and controllers mapping model output through per-domain transform functions only — so that clients consume one predictable shape.
- **US-27.03** — As the maintainer, I want errors converging on one global handler through next-calls alone — a custom error type carrying semantic status name and user-facing message with optional field details, duplicate-key and cast errors mapped to conflicts and bad requests, stack traces confined to development, unknown paths answering a standard not-found envelope, and no layer ever responding directly to or swallowing an error — so that failure handling has exactly one story.
- **US-27.04** — As the maintainer, I want every write handler using the canonical transaction template verbatim while read-only endpoints never open transactions and lean projections versus full documents chosen by whether computed names are needed — so that concurrency safety is uniform.

---

## 28. Authentication Domain

- **US-28.01** — As an Area Supervisor, I want to register with just my credentials and receive a created confirmation that sends me to sign-in rather than straight inside, duplicate addresses refused clearly — so that account creation is deliberate.
- **US-28.02** — As an Area Supervisor, I want sign-in verifying my credentials against the hashed value and setting both session cookies identically-worded whether the address is known or not — so that enumeration learns nothing.
- **US-28.03** — As the maintainer, I want refresh issuing a brand-new refresh cookie every time with the presented one retired, purely as cookie mechanics with no server-side store — documented acceptance that stolen tokens work until natural expiry — while logout clears both cookies idempotently even without a live session, and no session listing or forced-logout endpoints exist anywhere since none are needed — so that session handling stays stateless and simple.
- **US-28.04** — As the maintainer, I want profile updates accepting position and both name fields through JSON or an avatar upload through multipart within declared limits and types, returning the fresh serialized account; avatars stored under their gitignored folder and streamed only through an authenticated retrieval endpoint never a public mount — with derived names unlocked for editing after any manual rename — so that identity management stays contained.
- **US-28.05** — As the maintainer, I want request authentication reading the access cookie, verifying signature-type-expiry, loading the account plainly and attaching its identity for downstream ownership checks — no optional variant existing anywhere — with register and login skipping it deliberately — so that protected surfaces share one gate.
- **US-28.06** — As the maintainer, I want a Google entry point answering honestly that this sign-in is not offered in the current version, with no Google configuration present anywhere — real integration remaining a registered open decision — so that the future path exists without pretending it works.
- **US-28.07** — As the maintainer, I want expired refresh cookies answered with a clean rejection that redirects clients silently to sign-in, and duplicate registrations surfacing the friendly conflict copy through duplicate-key detection — so that edge cases feel designed.

---

## 29. Validation Layer

- **US-29.01** — As the maintainer, I want declarative rule chains per domain mounted before controllers behind one shared harness — running aggregated checks, answering failures with the standard envelope plus per-field detail messages in plain language, and attaching matched-and-sanitized body-parameter-query bundles for controllers on success — so that invalid input never reaches business code.
- **US-29.02** — As the maintainer, I want shared cross-domain rules applied uniformly — every resource parameter validated as a proper object id failing as validation not missingness, pagination bounds enforced numerically, clock fields matching the hour-minute pattern, enum fields checked against constant arrays, transitions never judged here since guards own them, and text security escaping applied at this gate — so that mechanical correctness is centralized.

---

## 30. Branch API

- **US-30.01** — As an Area Supervisor, I want my branches listed page by page active by default with archived appearing only on explicit request and sortable by name, plus single-branch reads that answer identically whether a record belongs to someone else or does not exist — so that listing is calm and privacy absolute.
- **US-30.02** — As an Area Supervisor, I want one call delivering everything a branch's own page needs — the branch itself, its reports newest-first through standard pagination, its computed analytics covering totals, current-month count, all four statuses zero-filled in order, outstanding issue count, completed activity count, remark count and a thirty-day daily trend — and its extracted records grouped into activities, issues and comments — so that the page renders from a single honest request.
- **US-30.03** — As an Area Supervisor, I want branch creation requiring both a name within one hundred characters and a location within two hundred, rejecting names duplicating another of my own branches after trimming with a clear already-exists conflict while permitting identical names across different supervisors — so that my registry stays tidy without false collisions.
- **US-30.04** — As an Area Supervisor, I want edits accepting either field with empty submissions refused, renames colliding with a sibling name answered by the same conflict copy, archived branches remaining editable, and changes never cascading anywhere since displays join live — so that editing is safe at any life stage.
- **US-30.05** — As an Area Supervisor, I want archiving setting both markers in one transaction and refusing when already archived, restoring clearing them and refusing when not archived, foreign records answering plain not-found — so that lifecycle transitions stay strict.
- **US-30.06** — As an Area Supervisor, I want deletion expressed honestly as entering the grace window — the endpoint archiving on the spot and explaining permanent removal comes later — with physical removal owned solely by the timed cleaner after thirty days once references permit — so that no button ever destroys anything immediately.

---

## 31. Report & Status API

#### Creation & Capture

- **US-31.01** — As an Area Supervisor, I want report creation accepting my branch, optional declared date, the day clock pair and a required visit list whose first entry must be that same main branch — violations answered with field-level detail naming the offending visit — every referenced branch validated as active and mine, times accepted as display strings without ordering enforcement, and no supervisor-name field accepted at all since headers join my profile — so that creation encodes the visits model exactly.
- **US-31.02** — As an Area Supervisor, I want the whole visit block replaceable under those identical rules and individual visits editable or removable by position — except the main entry which is locked against both writing and deletion outright — with all capture edits refused once generated, so that the route structure stays truthful to what happened.
- **US-31.03** — As an Area Supervisor, I want header fields editable through a targeted patch — date and clocks freely while pre-generation, branch swaps re-validating the main-visit lock and permitted only before any speech exists — so that early corrections stay cheap.

#### Reads

- **US-31.04** — As an Area Supervisor, I want reports listed page by page filterable by status, branch and archive state with newest working day first, heavy content excluded from list rows, and single reports fetched fully only when explicitly asked for content — so that lists stay light and details complete.
- **US-31.05** — As an Area Supervisor, I want foreign reports indistinguishable from missing ones on every read path — so that privacy needs no special handling.

#### Status Machine (the one authority)

- **US-31.06** — As the maintainer, I want exactly one transition authority in the system: capture-to-audio on first clip; audio-to-transcribed when the merged row exists with its original set; transcribed-to-generated when generation completes writing content plus records together, generation itself terminal so regeneration never runs again from there; backward movement existing solely as material-removal rewinds — last clip downgrading prepared reports, any clip removal at merged stage discarding the merge and stepping back; edits never rewinding anything; archiving orthogonal to status yet guards still applying within archived rows for content changes — so that services, validators and screens all obey one table without private copies.

#### Content & Corrections

- **US-31.07** — As an Area Supervisor, I want full-content saves replacing the current slot directly at any status including generated — sanitized server-side, original untouched, no AI involved — so that manual editing is immediate everywhere.
- **US-31.08** — As an Area Supervisor, I want instruction-based corrections accepting typed text or voice clips with an optional provider choice, returning the corrected snapshot as an ephemeral candidate I then keep through an explicit save rather than auto-applying anything — unknown providers refused, provider exhaustion surfacing cleanly — so that AI assistance never bypasses my consent.
- **US-31.09** — As an Area Supervisor, I want spoken instructions transcribed through a dedicated speech-only endpoint returning just the recognized text for review — persisting nothing, mutating nothing, refusing missing or disallowed clips with specific guidance — so that voice input stays a safe front door.
- **US-31.10** — As an Area Supervisor, I want revert restoring the original over current while they differ, idempotent when equal, available only before generation — after which corrections are simply the editing path — so that undo has precise boundaries.

#### Extracted Records

- **US-31.11** — As an Area Supervisor, I want a report's records fetched as one flat ordered set — activities then issues then the single comment — deliberately unpaginated since reports are bounded, distinct from analytics listing shapes — so that review surfaces render from one honest call.
- **US-31.12** — As an Area Supervisor, I want status and rating updates landing as single-row atomic writes with per-type membership validated by fetching the row first — any direction allowed, ratings confined to comments zero through five or cleared, foreign rows answering not-found, violations refused with specifics — so that tracking edits are instant and safe.

#### Generation & Lifecycle

- **US-31.13** — As an Area Supervisor, I want generation triggered only from transcribed reports carrying their merged speech and never while archived or already generated, executing provider work then writing content plus extracted rows atomically before advancing status, returning everything in one round-trip so no refetch is needed, failures persisting nothing at all — so that the terminal step is all-or-nothing.
- **US-31.14** — As an Area Supervisor, I want archiving and restoring available at every status including generated with mismatched states refused, deletion behaving as grace-window entry exactly like branches, hard removal owned solely by the timed cleaner cascading everything in-session afterward — so that lifecycle stays uniform across my resources.
- **US-31.15** — As the maintainer, I want concurrent report writes guarded by conditional state-checked updates whose misses answer a clear changed-report conflict inviting retry rather than silent overwrites, and every write in this domain running inside the session template — so that two tabs can never corrupt one day.

---

## 32. Audio Upload & Storage

- **US-32.01** — As an Area Supervisor, I want clip uploads accepting one audio file plus language per request — MIME checked against the allowlist, size against the fifty-megabyte cap at the parser, duration against nine hundred seconds verified by probing, video files refused outright with a clear only-audio message — so that only real voice recordings enter the pipeline.
- **US-32.02** — As an Area Supervisor, I want uploads refused entirely once generated while landing fine earlier, storing files under generated names in the gitignored folder with sanitized extensions and no user input in filenames, writing binding documents inside the session, and answering with full metadata minus any server path — so that storage stays disciplined.
- **US-32.03** — As an Area Supervisor, I want a report's clips listed chronologically oldest-first as plain pages with empty results returning cleanly rather than erroring, individual metadata fetchable, and playback streaming through an authenticated range-capable endpoint honoring the stored type with private caching and honest not-found when bytes are gone — so that review playback just works.
- **US-32.04** — As an Area Supervisor, I want clip deletion removing document then file after commit with failed unlinks retried by the cleaner, cascading the merged transcription when applicable, applying exactly the machine's rewind rules, and refusing deletion outright once generated — so that material changes stay rule-abiding.
- **US-32.05** — As the maintainer, I want aborted or failed uploads cleaned within the same request with anything leaked beyond it reclaimed by the orphan sweep, and no public mount ever serving recorded files — so that temp leakage has two nets.

---

## 33. Speech-to-Text Pipeline

- **US-33.01** — As an Area Supervisor, I want one idempotent transcribe call creating-or-replacing my report's merged transcription — walking clips in creation order, skipping ones already contributing via the internal ledger, converting non-PCM uploads to mono sixteen-kilohertz WAV first, splitting into silence-aware pieces no longer than sixty seconds, sending chunks sequentially in order with deterministic single-space joins and zero post-processing — so that accuracy is architectural, not hopeful.
- **US-33.02** — As an Area Supervisor, I want speech handled exclusively by the Amharic specialist through its official SDK with the language parameter always Amharic, SDK-managed retries and timeouts, rate-limit waits honored, and absolutely no fallback to text providers for listening — so that quality never trades down silently.
- **US-33.03** — As an Area Supervisor, I want chunk failures marked per-audio without aborting siblings, completion advancing status only when every chunk succeeded, re-calls retrying just the failed remainder idempotently, provider exhaustion surfacing as a clean gateway error inviting retry, and all-silence accepted as a valid empty result — so that partial luck never becomes partial truth.
- **US-33.04** — As an Area Supervisor, I want success writing original and current slots equally with audit fields from the response, pointing the report's back-reference atomically, and advancing the machine — confidence scores deliberately never persisted — so that the merge lands whole.
- **US-33.05** — As an Area Supervisor, I want a read endpoint returning the day's merged row whenever it exists and a clear none-yet answer when it does not — so that screens never guess.
- **US-33.06** — As an Area Supervisor, I want voice instructions for corrections flowing through this same pipeline as an ephemeral clip-plus-duration call answered with recognized text only — nothing stored, nothing listed — so that speaking a fix costs nothing afterward.

---

## 34. Report Generation Service

- **US-34.01** — As an Area Supervisor, I want generation preconditions enforced server-side — status exactly transcribed, the merged row present with its original, report not archived — answering synchronously only after everything persisted, so that triggers are honest.
- **US-34.02** — As the maintainer, I want prompts assembled from registry data rather than free-text literals — the skeleton with each slot named, field semantics, single versus multi-visit handling, tone guidance, strict no-invention clause; content blocks carrying my full name, declared date, live branch names, clock pairs, visit ranges and the reviewed story; conversation context included only when regeneration needs it, bounded to recent entries; and the structured output contract appended — so that prompt construction is auditable.
- **US-34.03** — As an Area Supervisor, I want every provider asked for machine-checkable JSON matching one owned schema — header text, per-branch sections with activities, unresolved issues and opinion, day summary, exit time and overall assessment, plus extracted record lists with the comment carrying optional rating — parsed strictly before anything proceeds, invalid payloads retried then fallen back like any failure, truncation or filtering never accepted as success — so that structure is guaranteed before persistence.
- **US-34.04** — As an Area Supervisor, I want the provider tried in fixed order with per-provider retries and reasoning riding only where supported, the chosen triple recorded on the conversation for audit with the row created lazily at that first turn, and all providers failing surfacing as one clean gateway error — so that intelligence has a ladder.
- **US-34.05** — As an Area Supervisor, I want success writing the generated body into the current slot while the original stays forever untouched by generation, persisting extracted rows with my branch and date captured onto each and defaults applied per type, advancing status in the same session atomically — a failure anywhere rolling back everywhere — so that generated means whole.
- **US-34.06** — As an Area Supervisor, I want regeneration refused outright from generated reports since corrections are the editing path, allowed again only via re-transcription's world where content overwrites and records rewrite leaving the original alone, and validation-rejected output posting an explanatory note into the conversation while persisting nothing — so that terminal really is terminal.

---

## 35. Correction Service

- **US-35.01** — As an Area Supervisor, I want three correction paths sharing one engine — direct saves bypassing AI entirely through sanitized replacement at any status; typed instructions against prepared reports returning full corrected prose without schema; typed instructions against generated reports prompting surgical partial edits returning only changed sections with reasons merged client-side into an editable candidate — so that each stage gets the right kind of help.
- **US-35.02** — As the maintainer, I want the surgical contract enforced by diff verification — untouched parts returned byte-identical or the correction rejected as provider failure and retried — with official-format tokens never resolved stripped or silently deleted, deletions of marked blocks accepted only when explicitly named and verified, tokens returned verbatim always — so that surgery is proven not promised.
- **US-35.03** — As the maintainer, I want correction calls running the same provider chain mechanics under dedicated gentler temperature and token constants, structured partial schema binding only generated-report corrections, reason sentences coming solely from the server vocabulary never invented client-side, and standing reasoning applied per capability rules — so that corrections inherit all transport discipline.
- **US-35.04** — As an Area Supervisor, I want candidates never auto-persisted — the service returning snapshots only, the server keeping no pending-edit store, persistence happening exclusively through my explicit save call which completes the correction turn, revert discarding drafts or restoring original within its window, and item records never touched by any correction write — so that consent separates suggestion from truth.
- **US-35.05** — As an Area Supervisor, I want spoken instructions sharing the speech pipeline verbatim — clips ephemeral never becoming listed recordings, recognized text filling the instruction for review before applying — with corrupt clips refused before reaching any provider and the instruction optionally quoted into the conversation for audit — so that voice corrections leave no residue.
- **US-35.06** — As the maintainer, I want correction failures behaving predictably — exhaustion surfacing clean gateway errors while client drafts survive locally, schema-invalid output retried then fallen back, surgical diff failures retrying once then refusing with the diff reason — so that retries are bounded and visible.

---

## 36. Conversation API

- **US-36.01** — As an Area Supervisor, I want my report's conversation readable at any time — an empty history answering as a clean empty list rather than missingness — messages surfacing exactly their role, text, provider triple and timestamp in chronological order — so that the audit trail renders faithfully.
- **US-36.02** — As an Area Supervisor, I want sending a message creating the conversation lazily if needed and appending my turn atomically — length capped at four thousand characters, roles restricted to user on this path, provider-model-effort validated against registries with non-members refused before storage — while the assistant side is appended by the correction or generation services rather than this endpoint ever calling providers itself — so that the chat records truth without performing it.
- **US-36.03** — As the maintainer, I want reasoning effort optional on append — absent meaning the standing default applies, present meaning validated then persisted as the new standing default for the whole conversation — every message recording the effort actually governing it so the audit never shows nulls — so that one selection governs consistently.
- **US-36.04** — As the maintainer, I want prompt history projected server-side from user-and-assistant turns only, bounded to recent entries, system notes excluded, computed inside generation and correction services rather than shipping raw conversations to clients — plus concurrent first-turn creators resolving race-safe through the unique key with conflicts answered raw for natural client retry, and no update or delete endpoints existing anywhere since lifetime equals the report's — so that history is append-only by construction.

---

## 37. Export Surface

- **US-37.01** — As an Area Supervisor, I want exports requiring actual content — drafts without generated material answered with a clear nothing-to-export refusal — while archived reports remain exportable and generation status not required since editable current content always counts, nothing about exporting ever written back onto any record — so that delivery reads live truth.
- **US-37.02** — As an Area Supervisor, I want a Google-Docs creation endpoint specified against my own Drive with drive-scoped tokens held server-side only — currently dormant behind a disabled flag rendering the route absent and the menu item showing its coming-soon state — flipping live without page changes once real integration lands — so that the future path is wired but honest today.
- **US-37.03** — As the maintainer, I want official-format tokens resolved at export time by the backend alone within the exported artifact only when that path activates — stored content never rewritten, no resolved-copy fields ever existing, language untouched — so that resolution stays format-only.
- **US-37.04** — As an Area Supervisor, I want a single content-retrieval call handing the browser exactly what client-side formats need — current content plus date, branch name and visit summaries — tokens returned verbatim for client formats, content sanitized as stored, so that print and downloads always describe the same report.

---

## 38. Analytics API

- **US-38.01** — As an Area Supervisor, I want one dashboard payload computing everything server-side over my records — monthly report count bucketed by Ethiopian calendar month, open-state count across the three unfinished statuses, generated count, active branch count, optional trend deltas versus the prior month appearing only when computable — personally scoped everywhere and excluding archived rows — so that my overview is served rather than assembled.
- **US-38.02** — As an Area Supervisor, I want chart series built honestly — status distribution emitting all four statuses zero-filled so slices never vanish, activity-by-branch joining live branch names for the top eight ordered descending, issues trend counting extracted issue rows daily across thirty days with zero days emitted rather than dropped — so that charts cannot lie by omission.
- **US-38.03** — As an Area Supervisor, I want filtered browsing of my extracted records across all reports — by branch, type, status, date window and free-text match within the window — paginated through the standard shape reading stored rows only with derivation and model calls banned inside this path, statuses drawn strictly from the per-type vocabulary — so that finding patterns is queryable not manual.
- **US-38.04** — As the maintainer, I want aggregations running as scoped match-group pipelines bounded by owner indexes, dates interpreted through Ethiopian month boundaries server-side, empty accounts returning all-zero payloads rather than special cases, and pipelines confined to exactly two named homes — the dashboard-items controller and the branch-detail aggregate — with no client-side reduction over lists anywhere — so that computation has addresses and limits.

---

## 39. Global Search API

- **US-39.01** — As the maintainer, I want search powered by exactly one scoped text index over branch name and location — reports never text-indexed since they hold references not names, found instead by resolving matched branches through their live links including visit memberships; dates never indexed; transcript content, file paths and record wording deliberately excluded from search entirely — so that the index story stays small and private.
- **US-39.02** — As an Area Supervisor, I want one query endpoint accepting a trimmed non-empty term up to a hundred characters with quotes stripped before matching, optional type narrowing to reports or branches, standard pagination, and results carrying entity id, display title, subtitle, status where applicable and which fields matched for highlighting — zero matches answering an empty success not an error — so that finding feels forgiving.
- **US-39.03** — As an Area Supervisor, I want ranking by match strength with stable tiebreaks — branches then by name, reports by their resolving branch's strength then newest day — multi-word terms ORing naturally without fuzzy guessing, archived rows hidden unless explicitly included, and regex construction from my input banned outright — so that search is fast, safe and predictable.
- **US-39.04** — As the maintainer, I want pagination computed manually over the merged two-source result set with branches grouped first — respecting ownership everywhere — so that mixed-type pages stay deterministic.

---

## 40. Mock Data Endpoints

- **US-40.01** — As a developer, I want development-only seed and wipe endpoints producing the canonical fixture set deterministically — two placeholder accounts that can never authenticate plus fully-owned branches including one archived, reports in every status carrying real-shaped visits, metadata-only clips, merged rows where statuses demand them, extracted records on generated fixtures, and one registry-valid conversation — everything written or removed inside single atomic sessions returning honest counts — so that integration practice mirrors production shape.
- **US-40.02** — As the maintainer, I want mock routes mounted conditionally at boot in development alone — absent otherwise, falling through to the standard not-found handler with no special copy — wipe removing only signature-matched mock rows leaving real data untouched, seed-after-wipe and empty wipes both answering zeros as no-ops, and play requests for fileless mocks failing gracefully while surfaces survive — so that the dev loop is deterministic and leak-proof.

---

## 41. Frontend Foundation

- **US-41.01** — As the maintainer, I want one entry module mounting everything in fixed order — font loading, strict-mode root, then provider nesting of store, date localization and router — so that composition is deterministic.
- **US-41.02** — As the maintainer, I want routes declared as one flat lazy-loaded array owned by that entry — every routed page code-split with literal import specifiers keeping static analysis intact, guard wrappers and error surfaces shipping statically so unguarded flashes are impossible, the catch-all shipping statically too for instant not-found rendering — so that navigation never flickers half-built.
- **US-41.03** — As an Area Supervisor, I want exactly these working surfaces — introduction, sign-in, sign-up, dashboard, reports list, report creation, report editing, report details, branches, branch details, profile, plus the catch-all — with chat, recording, review, exports and search embedded inside pages rather than being routes — so that the map stays small and purposeful.
- **US-41.04** — As an Area Supervisor, I want protected surfaces waiting on a visible spinner while my session initializes, redirecting me to sign-in with a return memory when absent, public auth surfaces bouncing me to the dashboard when already signed in, and the introduction page browsable by everyone either way — redirects always to fixed destinations — so that movement between states feels choreographed.
- **US-41.05** — As the maintainer, I want the root layout owning theme application, the single global style reset, one render-error boundary with its own fallback distinct from not-found, and the single toast container — nothing page-level duplicating any of these — plus a store holding one query descriptor with domain slices carrying only interface state, entity caching keyed by underscore id, tag-based invalidation instead of manual refetches, and selectors exported rather than raw store paths consumed — so that cross-cutting UI has singular owners.

---

## 42. Network Layer

- **US-42.01** — As the maintainer, I want exactly one API descriptor defining the base address from configuration with credentials included on every call — public ones included since sessions live in cookies — domain endpoint sets injected once each by their consuming modules, mutations landing in cache purely through tags so manual refetching never appears — so that server access has one door.
- **US-42.02** — As the maintainer, I want session expiry handled by one reauth chain — non-expiry responses passing through, expiry triggering exactly one refresh attempt with concurrent requests queued behind it and no second refresh while one flies, success retrying the original once, failure clearing session state and letting guards land me on sign-in silently — the refresh call itself never re-triggering, anonymous failures passing through without loops — so that expiry is invisible when recoverable and graceful otherwise.
- **US-42.03** — As the maintainer, I want successes unwrapped in this layer handing pages their payload directly, every non-expiry error normalized into a toast-ready message plus field details for validation failures keyed off the envelope, technical internals and provider names never crossing outward, client logs never printing cookies tokens or content — so that errors speak human everywhere.
- **US-42.04** — As the maintainer, I want request lifecycle left to the query engine's own semantics — no custom timeout heuristics, navigation unsubscribing and aborting naturally, multipart uploads and long pipeline calls flowing through the same descriptor with credentials intact — so that long operations need no special casing.

---

## 43. Design & Theme System

- **US-43.01** — As an Area Supervisor, I want a design language grounded in my actual artifact — flat paper-white surfaces with hairline rules, quiet English chrome, and the empty ruled desk as the one repeated identity motif — so that the product feels like my paperwork brought alive rather than a generic dashboard.
- **US-43.02** — As an Area Supervisor, I want committed color roles applied mode-aware — brand blue reserved for interaction and focus, paper neutrals for backgrounds and text, orange strictly for audio and warnings never as decoration, green and red only for success and failure, status chips deriving from those same roles — with components consuming semantic roles and never raw palette values — so that recoloring means editing tokens not screens.
- **US-43.03** — As an Area Supervisor, I want typography split by duty — Inter across all interface chrome at a committed scale, Noto Serif Ethiopic carrying Amharic content with Latin runs falling back gracefully inside the same stack — installed with the theme so screens never assume unloaded faces — so that reading Amharic feels first-class.
- **US-43.04** — As the maintainer, I want the theme composed exactly once exporting both light and dark schemes switched at runtime via data attribute, seeded by system preference, with shadows confined to overlays and cards staying border-defined without elevation — plus one signature animation only, the low-opacity waveform traced once across the hero's ruled desk, fully static under reduced-motion preference — so that motion stays meaningful and rare.
- **US-43.05** — As an Area Supervisor, I want per-surface identity expressed through one metaphor — ledger bands on the dashboard, a sign-in sheet on login, an intake sheet revealing my derived name while typing, date-stub index and file-tab cards on reports, document masthead with filing stamps on details, pre-printed form lines in the wizard, registry signboards for branches, an ID card for profile, margin-notes styling for chat, ruled index for search — each surface showing its single Amharic moment against English chrome, data presented through tabular numerals and hairlines rather than icon decoration — so that every screen feels authored for supervision reporting specifically.

---

## 44. Theme Customizations

- **US-44.01** — As the maintainer, I want all component theming centralized in the customization files spread into the theme — inputs defining ripple-off touch floors, ink-gradient primary buttons, icon-button sizing, toggle groups, rounded checkboxes, padded outlined inputs with standard adornment slots and caption labels; data display tuning lists chips tables pagination and icons; feedback shaping alerts dialogs and linear progress; navigation styling menus selects links drawers pagination items and tab surfaces; surfaces flattening papers cards and accordions with elevation reserved for overlays; data grid styling headers footers overlays and action columns; date pickers shaping poppers calendars and day cells; charts styling axes grids tooltips — so that no page ever writes its own theme overrides.
- **US-44.02** — As the maintainer, I want every override mode-aware through both color schemes and components never importing primitives directly — so that dark mode is inherited rather than re-authored.
- **US-44.03** — As an Area Supervisor, I want new overrides entering only by extending their owning customization file and re-exporting through the index — so that styling has one front door.

---

## 45. Responsive System

- **US-45.01** — As an Area Supervisor, I want five named width buckets governing every layout decision — under six hundred, six hundred to eight-ninety-nine, nine hundred to eleven-ninety-nine, twelve hundred to fifteen thirty-five, and fifteen thirty-six plus — expressed through theme breakpoints in style props or matched hooks with inline pixel guesses forbidden, plus exactly one sanctioned landscape-height qualifier — so that responsiveness is systematic.
- **US-45.02** — As an Area Supervisor, I want anything larger than an icon carrying its label on small screens and landscape-short widths, labels collapsing to tooltiped icons only for chrome actions at the smallest buckets while primary content controls keep icon-plus-text full-width always — so that touch targets stay honest where it matters.
- **US-45.03** — As the maintainer, I want a fixed viewport skeleton — layouts wrapping in full-height non-scrolling shells with fixed chrome and independently scrolling content areas using committed drawer and header measures — text ellipsizing within single lines or capped clamps rather than overflowing, content columns never horizontally scrolling — so that every bucket feels designed not squeezed.
- **US-45.04** — As an Area Supervisor, I want dialogs going fullscreen below six hundred pixels or in short landscape with radius removed on fullscreen paper, menus and popovers becoming bottom sheets when tiny, the search dialog following its own size matrix, interactive elements enforcing forty-four-pixel touch floors on small viewports, two-action rows keeping both actions tappable even when labels collapse — so that small screens lose density but never usability.
- **US-45.05** — As an Area Supervisor, I want keyboard focus always visible through a strong outline convention with no invisible-focus escapes, and reduced-motion preferences disabling decorative animation including the hero waveform rendered fully drawn instead, while functional feedback like spinners and live timers persists — so that accessibility is structural.

---

## 46. Reusable Component Library

#### Library Conventions

- **US-46.01** — As the maintainer, I want raw library widgets imported nowhere except inside the reusable belt — every screen composing from it, unlisted props passing through while contracts pin the essentials, buttons using their native loading state rather than local spinners, icon coloring through style tokens never the color prop, imports tree-shaken per component, grid using its size property, and deprecated patterns banned outright — so that the belt is a true boundary.

#### Form Primitives

- **US-46.02** — As an Area Supervisor, I want one button everywhere small by default with native loading indicators and submit buttons that never shrink on flex; one text field handling single-line multiline and passwords with an internal eye toggle that never shifts layout, forwarding refs to the real input and reserving helper-text space so errors appear without reflow, every text input carrying a start adornment; and one bordered arrowed select with a capped dropdown height — so that forms feel identical across every page.

#### Pickers

- **US-46.03** — As an Area Supervisor, I want date picking on the Ethiopian calendar rendered numerically with English month names including Pagume shown as itself, time picking on a true twenty-four-hour dial where tapping twelve means noon, both presenting as button-style fields opening their picker with open-and-clear icons owned by the picker itself, conversions flowing through one local utility pages never reimplementing, desktop popper versus mobile dialog chosen by width, controller-based wiring documented with justification comments — so that capture dates match how my world actually counts days.

#### Data Display

- **US-46.04** — As an Area Supervisor, I want pagination trusting server totals never computing locally with compact wrapping buttons on small screens; one data grid serving every table — server-driven paging against total counts, rows keyed by underscore id, checkbox selection translating internally to the library's model, built-in toolbar offering columns filter density and CSV export of selected rows, per-domain action columns coloring icons through tokens, columns collapsing by explicit priority below nine hundred pixels, and custom loading and empty overlays filling the body — so that every list behaves identically.

#### Dialogs & Status

- **US-46.05** — As an Area Supervisor, I want one dialog wrapper carrying title divided content and action slots going fullscreen on small screens and short landscape; confirmations speaking full plain sentences about consequences with destructive actions colored accordingly and escape or backdrop always meaning no; status badges rendering read-only color-coded chips for report stages and branch activity with a fixed role-to-color mapping — so that irreversible moments always pause for a clear sentence.
- **US-46.06** — As an Area Supervisor, I want centered spinners for page section and route-transition loading with optional messages, plus skeleton shapes for tables lists forms and conversations so that every pending state has a designed placeholder — so that waiting never renders blank.
- **US-46.07** — As the maintainer, I want one app bar in public and protected variants with avatar sizing by breakpoint, and one page header as the hairline-strip motif — title ellipsized on a single line, subtitle auto-hiding when narrow, actions pinned right without crowding — so that chrome stays consistent everywhere.

#### Search Dialog & Editor

- **US-46.08** — As an Area Supervisor, I want a self-contained search dialog — back-arrow clearing and closing, clear button appearing only while text exists via pure CSS without re-renders, firing on enter or action with no debounce, results grouped into collapsible sections over a full-height area showing prompt then no-results states, fullscreen at small buckets and sized papers above — so that finding anything feels instant and calm.
- **US-46.09** — As an Area Supervisor, I want one rich-text editor powering report bodies transcription review and read-only rendering — toolbar fixed to bold italic underline a paragraph-and-heading select a small font-size bucket ladder bullet and numbered lists four alignments and undo-redo guarded by capability; values moving as sanitized HTML cleaned on both write and render; typing costing zero re-renders through an internal dirty flag with hosts reading content only at save-type boundaries and external refreshes deferred until blur so my typing is never clobbered; candidates landing imperatively as editable drafts; the Ethiopic stack applied inside; its box scrolling within a capped height; a borderless variant where card frames suffice; and the known font-size defect tracked explicitly as open with live-flow diagnosis mandated before any further static fix attempts — so that writing is fast, safe and honestly supported.
- **US-46.10** — As the maintainer, I want purpose-built additions completing the belt — an empty-state surface with icon title description and inline action used by every screen; an audio player driven by metadata-only records streaming through authenticated endpoints; a recorder strip with circular record button live minute-second timer take chips re-record discard and add flowing into uploads with permission failures toasted alongside the file-input fallback; provider and reasoning selects fed purely from registries label-less with aria labels, reasoning gated by model capability and persisting conversation defaults; a multi-file drop-zone mirroring allowlists rejecting oversize duplicates with toasts; a stat card available off-dashboard only; a dot-style stepper clickable only to visited steps collapsing labels when narrow; and one registration-value renderer showing stored labels verbatim archived entities included with dashes for missing keys — so that every repeated interaction owns exactly one component.

---

## 47. Layout System

- **US-47.01** — As an anonymous visitor, I want a public shell of fixed full-width app bar over an independently scrolling content area — logo leading home, theme toggle plus log-in and sign-up actions when guest, a logout action when already signed in, bar actions collapsing to icons with tooltips when narrow — rendering passed children in place of routed content when a page hands them over — so that public pages feel welcoming either way.
- **US-47.02** — As an Area Supervisor, I want one authenticated shell — sidebar beside a content column holding the sixty-four-pixel app bar then my page's own header then the scrollable area — the bar carrying search theme-toggle and avatar without any title text, the navigation hamburger living in the bar only on small screens and inside the sidebar header from medium up, route transitions swapping content for a spinner while chrome stays put, full-height overflow-hidden wrappers throughout — so that working surfaces share one steady frame.
- **US-47.03** — As an Area Supervisor, I want the sidebar showing my four destinations — dashboard reports branches profile — each icon-plus-label, divider then logout at the bottom hovering red; selected items tinted with a left accent border and bolder weight while icons color-shift; temporary overlay below nine hundred pixels closing on backdrop selection or escape, permanent docked at full width above it, collapsible to an icon rail with hover tooltips after toggling, its header carrying logo application name and the menu toggle only when permanent — so that navigation adapts without losing identity.
- **US-47.04** — As an Area Supervisor, I want the protected app bar wiring search opening the global dialog, the theme pair switching schemes, and my avatar opening a menu to profile and logout at breakpoint-sized avatar dimensions, the logo itself navigating to dashboard when signed in otherwise home — so that every control has one obvious behavior.
- **US-47.05** — As an Area Supervisor, I want active-state marking exact-matching only the four top destinations — wizard details and sub-pages deliberately not lighting their parents — actions navigating programmatically while nav items use real links, and sign-out clearing local session state after the server call regardless of its outcome then landing me on sign-in — so that orientation is always truthful.

---

## 48. Public Pages

#### Landing

- **US-48.01** — As an anonymous visitor, I want an introduction page selling one idea through the ruled dictation desk — a frameless hairline expanse traced once by a low waveform that persists and renders fully drawn under reduced motion — followed by a branches strip, a plain-language how-it-works strip mirroring my daily loop, a closing call-to-action band, and a quiet footer carrying the application name — headline beside the desk reading "Daily supervision reports, in Amharic" with sign-up and log-in calls stacked full-width when narrow and paired when wide, regions restacking across buckets — so that within one screenful I understand exactly what this product does for me.
- **US-48.02** — As the product owner, I accept the landing composition as delivered pending a later polish window, so that launch sequencing beats pixel perfection here.

#### Sign-In & Sign-Up

- **US-48.03** — As an Area Supervisor, I want signing in to feel like entering a ledger — a centered paper card carrying today's Ethiopian date as a small-caps datum, a full-height margin hairline, labeled email and password fields with start adornments and plain-language resolver messages, empty submits marking both fields and focusing the first without any request, the sole saturated element being the full-width log-in button showing logging-in state, success navigating to my remembered destination or dashboard with a welcome-back toast, wrong credentials toasting the server's identical-for-everyone message rather than setting field errors, expiry-family arrivals staying silent, and a static brand panel appearing beside the card only on large screens — so that returning to work takes one glance and one click.
- **US-48.04** — As a new supervisor, I want sign-up collecting exactly email password and confirmation — minimum eight characters, match confirmed by value comparison — a serif caption revealing the name my address will produce while my email is valid and marked approximate since the server decides finally, empty submits marking all three and focusing email, success toasting that my account was created and landing me on sign-in without ever auto-entering, duplicate addresses toasting the server copy while failures keep my values intact, submission disabled while in flight guarding double clicks, and post-registration return-memory deliberately ignored — so that joining is fast, honest and impossible to misunderstand.
- **US-48.05** — As the maintainer, I want both pages sharing one presentation family and one component for each repeated piece — cross links between them styled as animated-underline links, every server error reaching toasts with client rules staying inline, neither page calling field setters for server outcomes, and signed-in visitors bounced silently by guards before pages render any checks of their own — so that the pair behaves as twins.

---

## 49. Dashboard Page

- **US-49.01** — As an Area Supervisor, I want the dashboard opening on a header pairing its title and subtitle with a prominent new-report action in creation color, above the day's ledger — one flat hairline-ruled band whose leading cell holds TODAY over today's Ethiopian date in the content serif as the page's single Amharic moment, followed by four data cells separated by vertical hairlines in tabular numerals — month count, in-progress count, generated count, active branch count — trend captions rendering only when the payload provides real deltas, cells stacking two-by-two when narrow and running one row with a wider date cell from medium up — so that my day's state reads in one glance without a single icon chip.
- **US-49.02** — As an Area Supervisor, I want three charts beneath the ledger fed purely by served aggregates — a status donut keeping all four slices even at zero, an activity-by-branch horizontal bar naming branches through live joins capped at eight descending, and an issues trend line whose vertical domain starts at zero explicitly with non-finite values guarded into gaps — each chart degrading individually to its own empty state and showing compact skeletons while pending — so that trends are visible without ever being fabricated client-side.
- **US-49.03** — As an Area Supervisor, I want a latest-reports band listing my five most recent active reports as compact rows — date, live branch name, status badge, updated time — each linking straight into its details, the band passing explicit active-only filtering and owning its empty state inviting my first day — plus the header's new-report action and the band's first row doubling as open-latest — so that momentum back into work is always one click away.
- **US-49.04** — As an Area Supervisor, I want dashboard failures surfacing as a toast with an inline retry over the chart band rather than dead panels — so that recovery is self-serve.

---

## 50. Reports List Page

- **US-50.01** — As an Area Supervisor, I want the reports page opening on a header that renders only from medium up, its action row holding filter with an active-count badge, a list-and-cards view pair exclusive to larger screens, and a create button in success color — below medium the group shrinking to filter plus create right-aligned on its own row — so that the management surface adapts without losing its verbs.
- **US-50.02** — As an Area Supervisor, I want the filter button opening an honest placeholder explaining filtering is coming, the list query meanwhile carrying only paging parameters with no hidden state — so that nothing pretends to work before it works.
- **US-50.03** — As an Area Supervisor, I want two views of the same data — a grid showing date rendered as the serif date-stub, live branch name, status badge and updated stamp with view edit archive-or-restore actions per row; or cards as file-tab-notched papers with the date title on its projecting tab, branch ellipsized, status stamp, updated caption on its own line and the action row right-aligned beneath — cards one-per-row when narrow growing to four columns large, the grid never rendering at all below medium, neither view allowing row-click navigation since view buttons exist, checkboxes enabling selection only in grid mode — so that browsing scales from phone to desk unchanged in meaning.
- **US-50.04** — As an Area Supervisor, I want row actions matching each report's state — active rows offering archive with its confirm sentence, archived rows offering restore or deletion whose confirmation explains permanent removal after the grace period and colors the button destructive — deletions entering the same safe two-path lifecycle as everything else, confirmations closing without acting on escape, successes toasting once while cache tags refresh the rows silently, fresh pages listing exactly what the server returns including archived rows reachable for their restore and delete verbs — so that lifecycle power lives right in the list.
- **US-50.05** — As an Area Supervisor, I want the grid toolbar exporting my selected rows to CSV while card mode omits toolbars entirely pointing exports at the details page instead, pagination fully server-driven through standard page sizes, loading shown as grid overlay or card skeletons, emptiness offering the create action inline, errors toasting with inline retry over the surface, archived branches still resolving their names through live joins, last-page deletions refetching cleanly, and deep links to vanished reports landing on not-found handling — so that every edge lands somewhere designed.

---

## 51. Report Details Page

- **US-51.01** — As an Area Supervisor, I want the details page opening on a document masthead — the Ethiopian date set large in the content serif as the page's one Amharic moment above the supervisor letterhead line joined live from profile, filing stamps on the right showing the derived single-versus-multi-visit label never stored anywhere alongside the status badge — header title pairing the date with my name's chrome label — so that each report presents like a filed document.
- **US-51.02** — As an Area Supervisor, I want the body area honest about stage — before generation an empty state explaining no generated content exists yet with a continue-in-wizard action; after generation the full content rendered read-only through the sanitized editor as reference — switching into editing happening through the edit action or wizard rather than accidental clicks, corrections entering beside the body by reusing the shared correction components verbatim with saves refreshing via cache tags and extracted records never touched — and every HTML render passing sanitization first — so that viewing is safe and entry points are unambiguous.
- **US-51.03** — As an Area Supervisor, I want metadata sections beneath — visits as a compact table of live branch names with clock pairs, derived day totals never rendered as if stored; audio clips grouped with players built on metadata-only records plus type-size-duration captions, re-transcription entry visible except once generated, and deleting the final clip warning me precisely which rewind will follow; transcription state showing original-versus-current with the restore-original action gated to pre-generation; and a correction-chat launcher opening the conversation panel — so that every artifact of the day sits within one scroll.
- **US-51.04** — As an Area Supervisor, I want the header action row obeying the one status table verbatim — edit always available re-entering the wizard at the matched step; correct when content exists; chat always; export when content exists; archive and restore with their confirms; delete destructive-colored naming the retention truth then navigating back to the list on success — generated reports staying editable through corrections while recordings freeze and vanish from the toolbar — so that availability itself teaches the workflow.
- **US-51.05** — As an Area Supervisor, I want detail-page edges handled gracefully — loading spinner, fetch failure toasting, missing reports hitting not-found surfaces, foreign reports toasting and redirecting to the list, archived reports showing a read-only banner hiding edit correct and export while keeping lifecycle actions, concurrent edits refreshing through invalidation with any server conflict surfacing as a toast never silent overwrite — so that unusual states feel handled rather than broken.

---

## 52. Report Creation Wizard

#### Step Model & Modes

- **US-52.01** — As an Area Supervisor, I want one wizard component serving both creating and editing through four chrome-labeled steps — basic information with visits, audio, transcription, report — a dot-style stepper showing completion and clickable only to visited steps, previous-and-next navigation blocking advance while the current step is invalid, and the final button reading Create when new or Finish when editing — so that one mental model covers both journeys.
- **US-52.02** — As an Area Supervisor, I want step one's next action actually creating my report as a draft before anything else, failures keeping me there with server messages applied to their fields; later steps attaching takes and saving through their own endpoints as I complete them with no client-side autosave anywhere; editing entering directly at the step matching the report's current stage with existing values prefilled and visit names resolved back through my active branches — so that progress is saved truth every step of the way.
- **US-52.03** — As an Area Supervisor, I want leaving mid-flow to be drama-free — nothing existing yet meaning silently dropped, an existing report meaning the server already owns every completed step so browser-back simply works with no confirmation prompts ever — plus a closed-browser draft recoverable from the reports list or recent band — so that interruptions cost nothing.

#### Step One — Basic Information & Visits

- **US-52.04** — As an Area Supervisor, I want the opening step presenting my name as a pre-printed form line in the Ethiopic face rather than a disabled input, an Ethiopian-calendar date picker storing midnight-normalized values, my active branches as a single required choice, and required day clock fields — with no coordinate or country questions anywhere — so that the form reads like the organization's own paperwork.
- **US-52.05** — As an Area Supervisor, I want visits managed through one dialog opened from a trigger line — the main branch shown locked-checked carrying its automatic day pair, further active branches selectable each demanding their own ordered start-end pairs, applying blocked until every selection completes in order, the committed list rendering as a ruled numbered summary whose final line reopens for adjustments, derived day start and exit displayed as helper text beneath, both times required on every row including single-visit days where the pair simply is the day — so that multi-stop days are captured completely or not at all.

#### Step Two — Audio

- **US-52.06** — As an Area Supervisor, I want the audio step accepting multiple files and device recordings alike as whole-day clips — a grid mirroring everything attached, play and delete flowing from shared components, non-audio files rejected with clear messaging and video never accepted — so that gathering the day's voice has no friction or surprises.

#### Step Three — Transcription

- **US-52.07** — As an Area Supervisor, I want the transcription step composed of two cards — a takes ledger headed by the day's title and a heard-count tabulation listing takes in a bounded scroll box whose single transcribe act covers only unheard takes while the card pulses until ready and hides entirely without clips; and the day's story as a borderless persistent editor with its toolbar, a circular correction opener disabled until ready, the persistent save-state footer with revert and save carrying error-while-dirty then success-after-save colors, and an honest empty state until every take is heard — attaching toasts confirming takes joined, readiness derived from data rather than status so a fresh take relocks the step even late, corrections arriving through one dialog offering typed instructions or spoken ones whose recognized words fill the same field for review before applying, closing on success staying open with text intact on failure — so that refining speech feels like conducting one instrument.
- **US-52.08** — As the maintainer, I want the story editor seeded from draft-or-story never changing while typing, external refreshes clearing drafts for honest reseeding, candidates landing imperatively, and boundary reads always agreeing with the live document — so that zero-lag typing never costs correctness.

#### Step Four — Report

- **US-52.09** — As an Area Supervisor, I want the report step behaving as a posture machine — prepared reports meeting a generation desk offering the act itself with provider and reasoning selections appearing once a conversation exists to remember them; generated reports meeting the finished body card with token-guidance strip, staleness notice when underlying content moved, footer and correction opener; anything earlier meeting an honest empty state with no editor pretending otherwise; finish guarded by save-if-dirty, an empty body blocking with the field highlighted, and a still-prepared report refusing finish with a generate-first toast before navigating to the details page — so that the last step is a doorway not a maze.
- **US-52.10** — As an Area Supervisor, I want validation happening on demand at blurs and step completions with a top summary line admitting issues exist, next-actions posting through real endpoints so server failures keep me in place with toasts and focused fields, field-error mapping reading the normalized network shape so highlighting actually highlights, and client-side mirrors limited strictly to required-field protocol plus the visits clock rule needed for derivations — so that the client trusts the server as the single rulebook.

---

## 53. Editor Surfaces

- **US-53.01** — As an Area Supervisor, I want editing surfaces assembled in one order everywhere — a header naming the object and its status with a way back; the editor itself seeded from current content never the raw original; the official-token guidance strip appearing exactly when tokens exist; field errors beneath per protocol; the fixed toolbar; and the save affordance with record-state chips as the only extras on review surfaces — so that every writing context feels familiar instantly.
- **US-53.02** — As the maintainer, I want editor usage governed by contract — one implementation anywhere, values always current-slot, divergence arriving only as a dirty boolean while hosts read live documents at controlled boundaries, empty documents reporting honestly as empty rather than markup-shaped truthiness, host callbacks stable so seeding effects never churn, and official tokens rendered as-is with leave-this-untouched guidance since resolution belongs solely to export — so that editors behave identically wherever mounted.
- **US-53.03** — As an Area Supervisor, I want read-only rendering through the same sanitized surface with tokens visible verbatim and genuinely empty content showing designed emptiness rather than fabricated placeholders — plus a chrome helper line reminding me to type naturally — so that reading and writing share one visual language.
- **US-53.04** — As an Area Supervisor, I want the persistent footer beneath active editors telling the truth about state — saved time after writes, unsaved notice while dirty, saving indicator in flight, a brief just-saved confirmation, and no-changes before first saves — copy sourced from the shared catalogue, reflowing to stacked columns on small screens with status left and actions right, revert enabled whenever original exists or drafts are dirty restoring through the endpoint or reseeding joined text before any save, saves loading then toasting then refreshing content, empty stories rejected locally before any request with genuine validation failures highlighting the editor and clearing on any further edit save revert transcribe or candidate apply, refs reaching the actual editor through plain passing, and success messages sourced from catalogue constants rather than vanished envelope fields — so that the footer is the single source of editing truth.

---

## 54. Correction Modes Interface

- **US-54.01** — As an Area Supervisor, I want correction reduced to two honest elements — one persistent always-editable surface with its footer serving typed saves directly, and one dialog for AI assistance holding the instruction field provider select and microphone act — with absolutely no mode selectors or chips anywhere — so that correcting never requires deciding how to correct.
- **US-54.02** — As an Area Supervisor, I want dialog behavior protecting my intent — apply disabled while empty or busy carrying spinner states, success closing with the candidate visibly filling the live editor as a dirty draft awaiting my save, failures toasting while keeping the dialog open and text intact, the input owning its value locally so typing re-renders nothing else and live text reads imperatively at apply time, closing discarding drafts deliberately while failed applies keep everything, provider defaulting sensibly riding each request and returning in the trail, reasoning reading and writing the conversation's standing default gated by capability and never sent where unsupported — so that AI help never loses my words.
- **US-54.03** — As an Area Supervisor, I want spoken instructions flowing through the dialog's microphone — idle icon becoming a pulsing stop then a transcription spinner, recognized words landing in the same instruction field for review before applying, clips staying ephemeral never joining recordings, size and type rejections messaging clearly and returning the mic to idle, permission denial toasting while keeping typed paths open — so that speaking corrections costs nothing extra.
- **US-54.04** — As an Area Supervisor, I want candidates obeying strict rules — full corrected snapshots never snippets of my own instruction, landing as editable drafts in the live editor rather than separate viewers, persisting only through explicit saves, reverting discarding them or restoring originals within the pre-generation window, reasons displayed verbatim in English chrome from server vocabulary, item rows never touched by any correction flow, and whether wording becomes official remaining entirely the server's judgment — so that suggestions and truth stay separated by design.
- **US-54.05** — As the maintainer, I want correction state held minimally — the host's single current-edit object plus dialog openness, session-scoped memory never persisted, staleness handled by notices and boundary reseeds that never clobber active typing, concurrent write safety delegated server-side, and item status or rating edits persisting exclusively through their dedicated row updates never content saves — so that complexity stays out of the interface.

---

## 55. Conversation Panel

- **US-55.01** — As an Area Supervisor, I want the conversation panel floating beside my work — collapsible and dismissible restoring its height without jumps, header carrying Correction Chat chrome with the report's Ethiopian date in serif as the day marker and a close icon, styled as margin notes on the page's paper with a hairline top edge, built on the chat library's message list date dividers typing indicator and scroll-to-bottom rather than hand-rolled internals, placed by whichever host opened it — so that discussion lives beside the document it shapes.
- **US-55.02** — As an Area Supervisor, I want messages rendered verbatim from stored truth — roles and relative timestamps from the contract, sanitized before touching the page, sending appending optimistically with rollback on failure while the composer disables awaiting confirmation keeping one writer per report, the correction dialog deferring the composer whenever it holds the pen — so that history remains trustworthy.
- **US-55.03** — As an Area Supervisor, I want panel edges designed — skeleton rows while loading, toast plus inline retry on error, empty conversations greeting me with a start hint and focused input, missing branches impossible by construction since names resolve live, unsent drafts lost on close as session memory by rule — so that even empties feel intentional.

---

## 56. Branches Pages

- **US-56.01** — As an Area Supervisor, I want the branches page opening on a header with subtitle and a uniform button group holding filter plus new-branch, beneath which a grid presents name in the serif signboard face as its own column, location as its own column never merged into names, an active-or-archived stamp, created date, and view edit archive-or-restore delete actions — small screens rendering signboard cards instead with stacked details and right-aligned action rows — row clicks never navigating since view buttons and the name link exist, pagination appearing only past one page, and every read staying server-paged — so that my registry scales gracefully.
- **US-56.02** — As an Area Supervisor, I want branch filtering provisional-but-honest — one working show-archived switch defaulting to active-only resetting to page one on change, further filter ideas acknowledged under design until decided — plus grid toolbar subsets for columns density and CSV of selected rows through the shared export surface — so that the honest control works fully today.
- **US-56.03** — As an Area Supervisor, I want create and edit sharing one dialog with required name and location fields validated against mirrored length rules, submissions flowing through the network layer, successes toasting while cache tags refresh, and duplicate-name conflicts surfacing the server's clear message without invented client logic — so that registry edits stay consistent everywhere.
- **US-56.04** — As an Area Supervisor, I want each branch owning a details page served by its single aggregate call — a signboard header setting the name large in serif over the location caption with the activity stamp at right and deliberately no action slot since lifecycle lives on rows; its reports rendered through exactly the standard reports surface including full actions selection and CSV with the one honesty deviation that paging is server-fixed to a first slice shown via caption and view-all intent rather than lying inert controls; analytics rendered with dashboard conventions; items grouped by type with their own states — unknown or removed branches answering inline not-found bands with back-to-branches before any global fallback — so that per-branch review is complete, honest and self-contained.
- **US-56.05** — As an Area Supervisor, I want branch row verbs behaving identically to reports — edit prefilling dialogs even for archived branches, archive confirms explaining that existing reports keep referencing read-only, restore confirming simply, delete explaining archive-now removal-later with success toasting and cache refreshing, conflicts rendering server truth through toasts while rows stay put — so that lifecycle feels identical across resources.

---

## 57. Profile Page

- **US-57.01** — As an Area Supervisor, I want my profile presenting as a staff ID card — a forty-eight-pixel avatar centered with a camera-stamp edit affordance opening the file input enforcing type and size with toast feedback, my full name beneath in the content serif as the page's one Amharic-capable moment, my position as title line closed by a hairline — then the working form below for position and both names, editable since derived names unlock after manual renames — submitted through the profile endpoint with successes toasting and failures keeping entered values — so that my identity card is both display and instrument.
- **US-57.02** — As an Area Supervisor, I want avatar changes saving immediately on selection without any save button, validation mirroring server constants client-side first — so that pictures update in one gesture.
- **US-57.03** — As an Area Supervisor, I want sign-out available from the header action performing the server call then dropping local session state and landing on sign-in without confirmation dialogs — reversibility making ceremony pointless — while pending states show spinners and failures retry per card — so that leaving is as clean as arriving.

---

## 58. Export Features

- **US-58.01** — As an Area Supervisor, I want export entry points exactly where I work — the reports grid toolbar offering CSV of selected rows disabled when none are selected; report details offering print-or-save-as-PDF plus TXT and XLSX downloads once content exists; the wizard's finished surface carrying the same menu live for its formats with others visibly coming-soon rather than hidden — so that delivery is always contextual.
- **US-58.02** — As an Area Supervisor, I want printing to produce exactly what the server authored — read-only sanitized content with a header block of date supervisor name and visit summary, document titled by the report's date so browser saves inherit it, A4 styling hiding application chrome through print media, no PDF library invented or imported — so that paper output equals screen truth.
- **US-58.03** — As an Area Supervisor, I want file downloads serializing fetched export payloads faithfully — official tokens verbatim never resolved client-side, dates as text strings never spreadsheet numbers, CSV quoting per standard with full untruncated branch names and carriage-return line endings, filenames following the reports-with-date convention per format — so that files open correctly everywhere.
- **US-58.04** — As an Area Supervisor, I want export edges handled politely — missing content disabling the action entirely, blocked print dialogs toasting informationally with menus staying open, zero-selection exports impossible rather than silently empty, printed dates always business dates and branch names resolved fresh at print time — so that delivery failures are visible not mysterious.

---

## 59. Global Search & Not-Found

- **US-59.01** — As an Area Supervisor, I want search triggered from the header icon or keyboard shortcut opening a dialog keeping focus in its field, firing on enter or action with no debounce against the server endpoint, results grouped into reports and branches as a ruled index whose titles wear the serif face, every group showing key display text plus status badges where applicable — so that finding is one gesture away from anywhere.
- **US-59.02** — As an Area Supervisor, I want result clicks navigating straight to details or branch pages including drafts, with removed targets impossible by construction since references keep branches alive and concurrent removals resolving through normal not-found handling — so that navigation always lands somewhere real.
- **US-59.03** — As an Area Supervisor, I want the dialog's edges designed — empty queries prompting type-to-search, loading showing skeletons, no matches stating it plainly with my query echoed, server errors toasting while keeping last results, escape closing instantly, clearing resetting groups immediately, state wholly ephemeral never persisted — so that search stays lightweight.
- **US-59.04** — As any visitor, I want unmatched paths landing on a designed not-found page rendered inside whichever layout matches my session — an illustration in a bordered box without card pretension, Page not found title, an honest subtitle, and two actions Home returning to the introduction and Back returning whence I came — so that dead ends still feel like exits.

---

# Part E — Cross-Cutting Behavior

## 60. Universal UX Protocol

- **US-60.01** — As an Area Supervisor, I want every surface enumerating the same four states identically — loading through skeletons or spinners never blank renders; emptiness through the shared empty-state component carrying chrome copy plus the page's primary inline action; errors through toasts plus inline retries re-running the same call; success as full render plus exactly one toast per deliberate mutation — transitions never skipping states and retries re-entering loading — so that every screen answers what's happening the same way.
- **US-60.02** — As an Area Supervisor, I want exactly one toast surface mounted once at the root with exactly one trigger function used everywhere — variant icons owned by the variant itself suppressing defaults, long titles and messages wrapping safely rather than overflowing, catalogue strings single-sourced so each appears exactly once in code — so that feedback is consistent by construction.
- **US-60.03** — As an Area Supervisor, I want toasts placed bottom-right on desktop and full-width-top when narrow stacking at most four with older auto-dismissing, five-second successes versus eight-second errors and warnings, manual close icons, reduced-motion respected, exactly one success toast per user-initiated change and never any for passive refreshes, error retries re-showing once without spamming, confirm dialogs staying silent themselves since their outcomes speak once — so that attention is spent only where earned.
- **US-60.04** — As an Area Supervisor, I want the message catalogue covering my whole journey verbatim — report created generated archived restored deleted; branch created updated archived-restored deleted-with-window; clip deleted plus rewind sentence; transcription ready saved reverted; generation ready-for-review; correction generated-ready; export ready; authentication welcome-back account-created logged-out session-ended; generic something-went-wrong and offline notices; search no-results echoing my query — with validation summaries pointing at highlighted fields below — so that the application speaks one voice throughout.
- **US-60.05** — As the maintainer, I want render crashes caught by one boundary rendering its own fallback screen distinct from routing not-found, logging references without unmounting shared chrome — boundaries never being toasts since toasts are for recoverable flows — so that catastrophic failures stay contained and explainable.

---

## 61. Security & Reliability

- **US-61.01** — As the product owner, I want every threat answered by a named control — stored scripting in server-authored content defeated by sanitizing identically on write and on render with raw-HTML insertion only on already-clean values and toasts never carrying markup; session theft and cross-site tricks defeated by HTTP-only same-site cookies over short rotations; operator injection defeated by query-sanitizing middleware ahead of validation; secret exposure defeated by single-homed keys frozen config and the deny-list logger; upload attacks defeated by allowlists and caps enforced before processing with metadata-only documents and unreachable paths; brute force defeated by strong hashing plus the three tiers; forged AI output defeated by schema gates refusing best-effort text; information leaks defeated by human-only messages with internals staying server-side — so that security is a map, not a mood.
- **US-61.02** — As the maintainer, I want rich-text HTML passing both gates always — server-side before any persistence within the same request path as validation, client-side before any DOM insertion across viewer details final-surface correction chat and print surfaces, double-sanitizing treated as policy not accident, one shared allowlist configuration matching exactly the editor scope with scripts styles handlers frames and media excluded while Amharic text tokens and plain structure pass untouched, validators never trusting sanitizer output nor vice versa — so that markup can never smuggle behavior.
- **US-61.03** — As the product owner, I want certain data never leaving the server under any circumstance — provider keys, audio bytes themselves, full transcripts or report texts in logs, refresh material visible to scripts, coordinate fields which do not even exist — so that the trust boundary is enumerable.
- **US-61.04** — As an Area Supervisor, I want reliability behaving as designed — provider calls bounded retried then fallen back never storing half-answers; upload failures confined pre-processing with temp reclamation; client crashes contained by the boundary with offline states toasted and retries rerunning identical calls; background work logging-only never throwing into requests; sessions making writes atomic so stores never hold half-applied state — so that failures degrade instead of corrupting.
- **US-61.05** — As the maintainer, I want edge cases enumerated rather than discovered — malicious markup already stored rendered inert as text, sanitizer-stripped-to-empty handled by normal empty rules, token-only or Amharic-only segments passing unchanged, oversized styling bounded by length validation and toolbar scope, pre-editor plain content rendering through the same surfaces harmlessly — so that weirdness has written answers.

---

## 62. Sweeper & Retention Mechanics

- **US-62.01** — As an Area Supervisor, I want permanent removal governed by one clock — reports becoming eligible once their archive age passes thirty days, branches removed only when archived and fully unreferenced regardless of age, dependents living and dying strictly with their parents, and exactly one database expiry index acting solely as missed-deadline insurance while the cleaner wins all races by deleting parents first transactionally — so that nothing disappears early and nothing lingers forgotten.
- **US-62.02** — As the maintainer, I want pass one removing expired parents per-document sessionally — reports cascading their clips' documents merged row items and conversation with binaries unlinked only after commit; archived branches deleted only after live-reference counts across report visit and item rows come back empty, referenced ones skipped logged and rechecked next run — restore attempts after deadline refused with window messaging until removal completes — so that retention is contract not chance.
- **US-62.03** — As the maintainer, I want pass two reclaiming leftovers without touching live parents — retrying failed unlinks then deleting orphaned clip documents, removing race-orphaned dependents whose parents expired via the safety net, reclaiming abandoned upload temporaries by convention, everything logged with nothing ever throwing into request paths — so that residue self-heals.
- **US-62.04** — As the maintainer, I want ordering idempotency and races specified — parents before dependents each committed individually, double-deletes answering standard missingness, restore-beating-window always winning before deadline, clean-store runs logging no-ops, mid-run crashes leaving completed work committed and interrupted parents retried next pass, edits racing windows losing to deadlines by contract — so that concurrent reality is accounted for line by line.
- **US-62.05** — As the product owner, I want clear boundaries on the cleaner — no log deletion belonging to rotation, no backups existing by scope, no touching exported artifacts or Drive documents, no notifications since interfaces learn through normal missingness, no account removal ever — seeded fixtures entering the same windows as production data — so that the sweeper does exactly one job.

---

## 63. Verification Strategy

- **US-63.01** — As the product owner, I want correctness enforced through gates rather than test suites — build and syntax checks on every change, a consolidated inventory of structural greps covering logger discipline status-name usage magic-value absence key doctrine client-path exposure forbidden fields transition-table singularity editor singularity token discipline toast API network-layer exclusivity mock gating sweeper timing TTL count and secret hygiene, owner-mirror checks keeping sections and their consumers in sync same-commit, plus manual acceptance walks with real artifacts at named phase gates — so that done is demonstrable.
- **US-63.02** — As an Area Supervisor, I want acceptance proven against reality — real Amharic recordings walked through capture transcription and review with re-transcription working; generated output compared against the four organization samples for both structure and tone across single and multi-visit days; corrections verified surgical leaving unrelated sections byte-identical; the complete loop exercised end-to-end for both day shapes; all five delivery formats producing usable results with the Google path showing honest stub or live behavior; engineering and security gates swept fully — so that success criteria are witnessed not asserted.
- **US-63.03** — As the product owner, I want quantitative honesty enforced — no accuracy percentage latency figure or throughput target anywhere unless requirements supplied it, only requirement-derived bounds appearing as constants, future metrics registered by decision before adoption — so that claims never outrun evidence.
- **US-63.04** — As the maintainer, I want terminal verification scripts per sub-phase printing every request response verdict and summary line to standard output exiting non-zero on failure, structured per endpoint with single-endpoint filters, writing through safe output calls preserving logger gates, and commands engineered to return promptly without backgrounding tricks or long sleeps since timed-out commands count as failures — so that verification is watchable and respectful of tooling.
- **US-63.05** — As the product owner, I want the specification itself audited standalone — citations resolving, no planning-note leakage, contents complete against promises, no external dependence — re-run at every phase gate — so that the source of truth stays sovereign.

---

## 64. Performance Posture & Official Tokens

- **US-64.01** — As the product owner, I want performance governed by bounds rather than benchmarks — every consuming operation capped by a named constant or rate tier from clip lengths through chunk sizes call timeouts retry schedules pagination ceilings and retention windows, synchronous request-response everywhere with no streaming transport, scale arriving free because one supervisor's volume is bounded by construction — so that speed claims are unnecessary and behavior predictable.
- **US-64.02** — As the maintainer, I want concurrency posture explicit — writes serialized through session transactions, reauthentication single-flight with queued resumes, zero queues or worker pools the cleaner being the sole background actor, AI tiers guarding provider quotas primarily with provider-side waits honored secondarily within caps, and clients never aggregating full datasets since lists and charts arrive served — so that load has a ceiling by design.
- **US-64.03** — As an Area Supervisor, I want official-format tokens marked with the ± prefix carrying exact mappings for each fixed report label, the vocabulary exhaustive and growable only alongside its label owner in the same change, the prefix itself a named constant — so that entitled text is machine-recognizable.
- **US-64.04** — As an Area Supervisor, I want resolution decided once — the server replacing tokens solely inside exported Google documents at export time, stored content never rewritten, everything else everywhere keeping tokens verbatim including downloads print previews editors and corrections, unknown legacy tokens passing through untouched rather than guessed, blank-backed tokens resolving to blanks never fabricated content — so that officialness is applied exactly once by exactly one actor.

---

## 65. Deployment

- **US-65.01** — As the product owner, I want production topology boring — one Express process serving both built interface files and the versioned API from a single origin, MongoDB external per configuration, health checkable unauthenticated, no containers CDN or orchestration anywhere — so that operations need no architecture degree.
- **US-65.02** — As the maintainer, I want static serving enabled only in production mode with SPA fallback answering unknown non-API paths while the API mount and health endpoint always resolve first and can never be shadowed, fingerprinted assets cached immutably with the entry document served fresh — so that deep links work and updates propagate instantly.
- **US-65.03** — As the maintainer, I want production environment strictness — required variables validated before listening with secure cookie attributes flipped on, mock routes provably absent, the Google-Docs flag remaining off until its decision closes, logs rotating under retention with deny-lists active — so that production differs from development exactly where it must.
- **US-65.04** — As the product owner, I want releases event-driven per completed reviewed phase — checklist enforcing build gates full sweeps required environment presence healthy status and smoke walks of the two flagship scenarios, runtime bound to the environment's current Node LTS never pinned in-repository, deployment-target unknowns explicitly blocking production sign-off while everything else runs against development honestly — so that go-live is a checklist, not a leap.

---

# Part F — Delivery Discipline

## 66. Implementation Phases

- **US-66.01** — As the product owner, I want execution organized into eight ordered phases — foundations then design system then frontend foundation with auth pages against fixtures then feature pages then readiness hardening then backend foundation through domain APIs then real transport integration with live acceptance walks then deployment hardening — each phase following six fixed steps from branch creation through my explicit approval gate before any merge, with working files carrying task findings and progress across sessions so context survives interruptions — so that the build advances deliberately and resumably.
- **US-66.02** — As the maintainer, I want phase mechanics binding — frontend phases verifying end-to-end against fixture adapters mirroring contracts exactly until deleted at real integration, planned dependencies installing only within their owning phases with no section assuming uninstalled behavior, deferred features re-admitting only through new phases amending their records, protocol chain ordering standing instructions then this specification then reasoning then implementation with conflicts resolving toward the specification and genuine gaps becoming registered decisions — so that process protects the product.

---

## 67. Risk Register

- **US-67.01** — As the product owner, I want named risks carried with owned mitigations — provider outages met by fallback chains never by storing half-truths; contract drift isolated inside adapters; chunk failures contained per-audio with clean re-runs; quota storms guarded first by our own tiers then provider signals; token theft bounded by rotation windows; expiry loops prevented by single-flight rules; disk growth answered by orphan sweeps; deletion permanence contracted through windows; corrupt binaries failing visibly toward re-recording; offline states pausing work gracefully; editor reversal following a standing replacement path; scripting residual minimized by double gates; database outages failing fast and visibly; write conflicts surfacing as retries never overwrites; list growth bounded by server paging; data-loss-without-backups accepted openly as exposure; platform EOL tracked; deployment unknowns blocking production sign-off until closure; Google integration stubbed honestly; export fidelity watched for browser variance; credit exhaustion surfacing top-up messages while speech blocks visibly; calendar conversion centralized and gated by sample walks; speech accuracy gated by real-audio proof; SDK dependency isolated behind one adapter — so that risk is managed, not merely acknowledged.
- **US-67.02** — As the product owner, I want risk hygiene disciplined — qualitative only with numbers banned absent registration, undecided controls becoming registered questions rather than silent prose, register changes following amendment protocol with owning sections moving first, the register revalidated whenever touched by a phase — so that the register stays alive.
