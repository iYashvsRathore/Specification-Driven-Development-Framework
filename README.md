# Specification-Driven Development (SDD) Frameworks for Claude Code and GitHub Copilot

This repository ships **one Specification-Driven Development framework in two native implementations**:

| Implementation | Folder | Runs in | Entry point (always loaded) | Full guide |
|---|---|---|---|---|
| **GitHub Copilot** | [`.github/`](.github/) | VS Code with GitHub Copilot Chat (agent mode) | [`.github/copilot-instructions.md`](.github/copilot-instructions.md) | [`.github/README.md`](.github/README.md) |
| **Claude Code** | [`.claude/`](.claude/) | Claude Code CLI, desktop app, or the VS Code / JetBrains extensions | [`.claude/CLAUDE.md`](.claude/CLAUDE.md) | [`.claude/README.md`](.claude/README.md) |

Both implementations have the **same behavior**: the same phases, human gates, slash commands, roles, helper skills, templates, evidence rules, and the same outputs in `specs/` and `docs/`. Only the plumbing differs, because each assistant has its own customization mechanisms. Pick the one that matches your tool, or keep both so a team can mix assistants on the same project.

The framework moves every piece of work through:

**Constitution → Product Planning → Technology → Architecture → (per feature) Plan → Design → Build → Test → Review → App-level Test & Review → Reflection**

A **human approval gate** sits between phases. Every AI interaction is logged, and material ones become **`Evidence E-<phase>-<number>`** records. All approved content rolls up into six published documents in `docs/`.

> This root README is the overview and the comparison of the two implementations. Each framework folder has its own detailed guide (about 800 lines) with the full stage descriptions, a worked example, and troubleshooting. Where this README summarizes, it links to those guides.

---

## Table of Contents

1. [What SDD is and why this framework exists](#1-what-sdd-is-and-why-this-framework-exists)
2. [Which implementation should I use?](#2-which-implementation-should-i-use)
3. [Repository layout](#3-repository-layout)
4. [Quick start: GitHub Copilot](#4-quick-start-github-copilot)
5. [Quick start: Claude Code](#5-quick-start-claude-code)
6. [The lifecycle at a glance](#6-the-lifecycle-at-a-glance)
7. [Workflow anatomy: how every command runs](#7-workflow-anatomy-how-every-command-runs)
8. [Command reference](#8-command-reference)
9. [Roles (agents)](#9-roles-agents)
10. [Helper skills](#10-helper-skills)
11. [Scoped rules, templates, and seeds](#11-scoped-rules-templates-and-seeds)
12. [Artifacts: `specs/` vs `docs/`](#12-artifacts-specs-vs-docs)
13. [App Profile: one framework, any app](#13-app-profile-one-framework-any-app)
14. [Evidence model](#14-evidence-model)
15. [Component map: where code is written](#15-component-map-where-code-is-written)
16. [Multi-developer workflow](#16-multi-developer-workflow)
17. [Hard rules and guardrails](#17-hard-rules-and-guardrails)
18. [Platform differences in detail](#18-platform-differences-in-detail)
19. [Starting a new project](#19-starting-a-new-project)
20. [Maintaining both implementations](#20-maintaining-both-implementations)
21. [Troubleshooting](#21-troubleshooting)
22. [FAQ](#22-faq)

---

## 1. What SDD is and why this framework exists

**Specification-Driven Development** means no code is written until a human has approved *what* to build (the spec) and *how* to build it (the design). AI assistants are fast but will happily guess, skip steps, and report success they never verified. This framework turns an AI coding assistant into a disciplined SDLC team by giving it:

| Principle | What it means in practice |
|---|---|
| **Specification before code** | A feature's spec, low-level design (LLD), and task list must be approved before the builder writes a line. |
| **Human gates** | Every phase ends with a *Gate Summary* and waits for the human to reply `APPROVE`. Phase commands can only be started by the human. |
| **Honesty over polish** | The AI never invents decisions, timings, test results, or rejections. Facts only the human knows are asked for, or left as `TODO(human)`. |
| **Single source of truth** | Each shared decision lives in exactly one file. Later changes update the earlier artifact, and `/sync-check` detects drift. |
| **Simple first** | Local, free/open-source, no unnecessary services or abstractions. Core requirements before enhancements. |
| **App-agnostic** | A project's **App Profile** (web app, CLI, API, LLM app, …) switches which stack layers, security checks, smoke checks, and accessibility checks apply. |
| **Constitution-governed** | `specs/constitution.md` holds the non-negotiable principles. Every role checks against it at every gate. |
| **Scales to teams and repos** | After architecture is approved, features are independent units owned by different developers. `component-map.json` supports monorepo and multi-repo layouts. |

It was first built for an AI-SDLC course assignment (a *Personal Bookmark Manager with Tagging*, which the worked examples in the framework guides still use) and generalized so any project can drive it through a **seed** file.

---

## 2. Which implementation should I use?

Use the one that matches the assistant you work in. Behavior is equivalent; the experience differs slightly.

| Consideration | GitHub Copilot (`.github/`) | Claude Code (`.claude/`) |
|---|---|---|
| Where you work | VS Code chat panel | Terminal (`claude`), desktop app, or IDE extension |
| How commands appear | `/` menu in Copilot Chat (agent skills) | `/` menu in Claude Code (skills) |
| Global rules file | `.github/copilot-instructions.md` | `.claude/CLAUDE.md` |
| Role selection | Command reads `.github/agents/<role>.agent.md`; optionally pick the role in the agents picker | Command reads `.claude/agents/<role>.md`; roles can also be launched as non-interactive subagents |
| Scoped rules | `.github/instructions/*.instructions.md` with `applyTo:` | `.claude/rules/*.md` with `paths:` |
| Status dashboard | `/sdd-status` | `/sdd-status` (`/status` is a Claude Code built-in) |
| Multi-repo code | VS Code **multi-root workspace** folders | Extra directories via `/add-dir` or `--add-dir` |
| Tool permissions | VS Code / Copilot tool approvals | Claude Code permission prompts; can pre-approve commands in `.claude/settings.json` |

**Using both on one project** works because both read and write the same `specs/` and `docs/` files with the same formats. A developer on Copilot and a developer on Claude Code can each own different features. See [§20](#20-maintaining-both-implementations) for keeping the two framework copies aligned.

---

## 3. Repository layout

```
.
├── README.md                      ← this overview (both frameworks)
│
├── .github/                       ← GitHub Copilot implementation
│   ├── README.md                  ← full Copilot guide
│   ├── copilot-instructions.md    ← always-on global rules
│   ├── agents/                    ← 5 roles: planner, architect, builder, tester, reviewer (*.agent.md)
│   ├── skills/                    ← 16 command skills (slash commands) + 11 helper skills
│   ├── instructions/              ← 6 scoped rule files (applyTo globs)
│   ├── templates/                 ← 21 templates (6 docs, specs, architecture, evidence, seed)
│   ├── seeds/                     ← project domain seed(s)
│   └── _legacy-prompts-backup/    ← older *.prompt.md versions of the commands (reference only, not loaded)
│
├── .claude/                       ← Claude Code implementation
│   ├── README.md                  ← full Claude Code guide (includes migration notes)
│   ├── CLAUDE.md                  ← always-on global rules
│   ├── agents/                    ← 5 roles / subagents (*.md)
│   ├── skills/                    ← 16 command skills (slash commands) + 11 helper skills
│   ├── rules/                     ← 6 path-scoped rule files (paths globs)
│   ├── templates/                 ← 21 templates (identical content, .claude paths)
│   └── seeds/                     ← project domain seed(s)
│
│   ── created by the workflows when you use the framework ──
├── specs/                         ← working source of truth (constitution, product spec, backlog,
│   │                                technology, architecture, per-feature folders, evidence)
├── docs/                          ← published rollup: 01-planning.md … 06-reflection.md + assets/
└── src/ (or as declared)          ← application code; paths come ONLY from component-map.json
```

`specs/`, `docs/`, and application code don't exist in a fresh copy. `/constitution` scaffolds `specs/` and `docs/`, and `/architecture` declares where code lives.

---

## 4. Quick start: GitHub Copilot

**Prerequisites:** VS Code with the GitHub Copilot and Copilot Chat extensions, signed in, with agent mode available.

1. Open this folder (the one containing `.github/`) in VS Code.
2. Open Copilot Chat and start a new session in agent mode.
3. Type `/`. You should see the 16 framework commands (`/constitution`, `/plan-phase`, …, `/sdd-status`). If not, check **Chat: Open Customizations → Skills**.
4. Run `/constitution`. Answer the questions (≤5 per round), reply `GO` to the execution preview, then `APPROVE` at the gate.
5. Type the next command the agent names at the end of each phase. Follow the [canonical order](#canonical-order).
6. Whenever you're unsure what's next, run `/ask-framework what next?` or `/sdd-status`.

Full guide: [.github/README.md](.github/README.md) (see §14 there for troubleshooting).

---

## 5. Quick start: Claude Code

**Prerequisites:** Claude Code installed and authenticated.

1. Start Claude Code **from this folder** (the one containing `.claude/`): run `claude` in a terminal, or open the folder in VS Code / JetBrains with the Claude Code extension. `.claude/CLAUDE.md` loads automatically.
2. Type `/`. You should see the 16 framework commands. Run `/memory` to confirm `CLAUDE.md` is loaded and `/agents` to see the five roles.
3. Run `/constitution`. Answer the questions, reply `GO` to the preview, then `APPROVE` at the gate.
4. At the end of each phase Claude prints the next command. **Type it yourself**; Claude never starts the next phase.
5. Use `/ask-framework what next?` or `/sdd-status` any time.
6. Optional: pre-approve read-only tools and your project's build/test commands (for example `npm test`, `uv run pytest`) in `.claude/settings.json` to reduce permission prompts during `/build-feature` and `/test-phase`. A permission prompt is never a `GO` or `APPROVE`.

Full guide: [.claude/README.md](.claude/README.md) (see §14 for troubleshooting and §15 for migration notes).

---

## 6. The lifecycle at a glance

```mermaid
flowchart TB
  subgraph Foundation["Foundation (once, app-level)"]
    C["/constitution<br/>planner"] --> PA["/plan-phase app<br/>planner"]
    PA --> T["/technology<br/>architect"]
    T --> A["/architecture<br/>architect<br/>HLD · data model · ER · component-map.json"]
  end

  subgraph Loop["Feature loop (per feature, parallel across developers)"]
    PF["/plan-phase Fnn<br/>planner"] --> DF["/design-feature Fnn<br/>architect (LLD + tasks)"]
    DF --> BF["/build-feature Fnn<br/>builder<br/>code + format/lint/build/run"]
    BF --> TF["/test-phase Fnn<br/>tester<br/>RUN tests"]
    TF --> RF["/review-phase Fnn<br/>reviewer"]
    TF -. failures .-> BF
    RF -. accepted fixes .-> BF
  end

  subgraph Close["Close-out (once)"]
    TA["/test-phase app<br/>regression + NFR checks"] --> RA["/review-phase app<br/>final readiness"] --> RX["/reflect"]
  end

  A --> PF
  RF --> TA
  DF -. needs shared change .-> AM["/amend-architecture"] -.-> DF

  X1["/clarify"]:::x
  X2["/log-evidence"]:::x
  X3["/sync-check"]:::x
  X4["/sdd-status"]:::x
  X5["/ask-framework"]:::x
  X6["/ask-project"]:::x
  classDef x fill:#eef,stroke:#88a
```

| Stage | Command | Role | Produces | Rolls up into |
|---|---|---|---|---|
| 0 Constitution | `/constitution` | planner | `specs/constitution.md` (App Profile + principles, **no tech stack**), scaffold of `specs/` and `docs/` | – |
| 1 Product planning | `/plan-phase app` | planner | `specs/product-spec.md` (R-IDs, feature split, NFRs, edge cases, risks), `specs/backlog.md` | `docs/01-planning.md` |
| 2 Technology | `/technology` | architect | `specs/technology.md`: ≥2 options per layer, **human picks**, tooling commands recorded | `docs/02-design.md` |
| 3 Architecture | `/architecture` | architect | `hld.md`, `data-model.md`, `er-diagram.md`, `component-map.json` | `docs/02-design.md` |
| 4a Feature plan | `/plan-phase Fnn-slug` | planner | `features/Fnn/spec.md`: stories, Given/When/Then AC, edge cases | `docs/01-planning.md` |
| 4b Feature design | `/design-feature Fnn-slug` | architect | `lld.md` (≥2 alternatives), `tasks.md`; or an amendment proposal | `docs/02-design.md` |
| 4c Build | `/build-feature Fnn-slug` | builder | Code in component-map paths, verified after every task | `docs/03-build.md` |
| 4d Test | `/test-phase Fnn-slug` | tester | Tests written **and run**, actual results recorded | `docs/04-testing.md` |
| 4e Review | `/review-phase Fnn-slug` | reviewer | Findings with severity, human decisions, verified fixes | `docs/05-review.md` |
| 5 App close-out | `/test-phase app`, `/review-phase app` | tester, reviewer | Full regression, one check per NFR, dependency audit, Final Readiness Check | `docs/04`, `docs/05` |
| 6 Reflection | `/reflect` | default | Time per phase, lessons, declaration in the human's own words | `docs/06-reflection.md` |

Architecture approval **unlocks parallel feature development**. Shared artifacts (technology, HLD, data model, component map) can only change afterwards through `/amend-architecture`.

---

## 7. Workflow anatomy: how every command runs

Every slash command follows the same nine steps, defined in the global rules file of each implementation.

| Step | Name | What happens |
|---|---|---|
| 0 | Detect mode | Decide what kind of run this is (CREATE, REVISE, CHANGE, RESUME, FIX, STOP, …) and state it in the first line. |
| 1 | Check preconditions | Upstream gates, required files, blocking statuses. A failure stops the run with the exact fix command. |
| 2 | Load context | Read every source in the command's context table. A missing required source stops the run. |
| 3 | Build the context brief | Facts (with source IDs), gaps, and conflicts. Conflicts are quoted, never silently resolved. |
| 4 | Clarify and preview | ≤5 questions per round, each with a recommended default. Then an **execution preview**. Nothing is written until the human replies **`GO`**. |
| 5 | Execute | Fill artifacts from templates, following the skills the command names. |
| 6 | Validate | Run the command's checklist plus the template's *Completion checklist*. Unresolved failures are reported. |
| 7 | Log evidence | Append to the interaction log; draft evidence records for material interactions; ask the human for their fields. |
| 8 | Gate and handoff | Show the **Gate Summary**. On **`APPROVE`**: record the gate, roll up into `docs/`, name the next command. |

```mermaid
sequenceDiagram
  actor H as Human
  participant P as Command + role
  participant S as specs/
  participant D as docs/
  H->>P: /<command> <scope>
  P->>H: Mode + context brief + ≤5 questions (with defaults)
  H->>P: answers
  P->>H: execution preview: "Reply GO"
  H->>P: GO
  P->>S: write artifacts, validate, log evidence
  P->>H: evidence questions (decision, verification, time, learning)
  H->>P: answers (or skip → TODO(human))
  P->>H: Gate Summary: "Reply APPROVE"
  H->>P: APPROVE
  P->>S: record gate in status.md / backlog.md
  P->>D: roll up under exact ## headings
  P->>H: exact next command (human types it)
```

- **`GO` vs `APPROVE`:** `GO` approves the execution preview *inside* a phase. `APPROVE` passes the phase gate. Neither is ever assumed.
- **REVISE markers:** write `<!-- REVISE: <comment> -->` anywhere in a draft artifact. The next run of the owning command detects it, applies it, removes the marker, and lists what changed.
- **Read-only commands** (`/sdd-status`, `/ask-framework`, `/ask-project`) skip the preview and gate.

Gate Summary format (end of every phase):

```
## Gate: <phase> (<scope>)
- Mode: <mode>
- Produced/updated: <files>
- Validation: <n>/<m> checklist items passed | Failed: <items and reason>
- Evidence logged: <IDs> | Pending TODO(human): <IDs/fields>
- Constitution check: <pass / violations>
- Open questions: <≤5>
Reply APPROVE to proceed to <next command>, or tell me what to change.
```

---

## 8. Command reference

All 16 commands exist in both implementations with identical names and arguments.

| # | Command | Arguments | Role | Kind | Purpose |
|---|---|---|---|---|---|
| 1 | `/constitution` | `[amend <change>]` | planner | phase | Ratify the App Profile and non-negotiable principles; scaffold `specs/` and `docs/` |
| 2 | `/clarify` | `<app\|technology\|architecture\|Fnn-slug> [topic]` | planner | phase | Resolve ambiguity (≤5 questions) into the scope's Clarifications table |
| 3 | `/plan-phase` | `app` \| `Fnn-slug` | planner | phase | Product planning (app) or feature planning (stories, AC, edge cases) |
| 4 | `/technology` | `[change <layer>]` | architect | phase | Interactive stack selection, ≥2 options per layer |
| 5 | `/architecture` | – | architect | phase | HLD, data model, ER diagram, component map |
| 6 | `/design-feature` | `Fnn-slug` | architect | phase | Feature LLD with alternatives, plus the task list |
| 7 | `/amend-architecture` | `propose <Fnn> <summary>` \| `apply AMD-nnn` \| `reject AMD-nnn` | architect | phase | Controlled change to shared architecture |
| 8 | `/build-feature` | `Fnn-slug [Fnn-Txx]` \| `Fnn-slug fix <IDs>` | builder | phase | Implement tasks one at a time with the build-verify loop |
| 9 | `/test-phase` | `Fnn-slug [retest]` \| `app` | tester | phase | Write and run tests; NFR checks at app level |
| 10 | `/review-phase` | `Fnn-slug [verify]` \| `app` | reviewer | phase | Review findings, human decisions, fix verification, readiness |
| 11 | `/reflect` | – | default | phase | Final reflection from logs and human answers |
| 12 | `/log-evidence` | `<phase> <scope> <summary>` \| `complete E-<phase>-<n>` | default | utility | Capture an evidence record or complete its `TODO(human)` fields |
| 13 | `/sync-check` | `[app\|Fnn-slug]` | default | utility | Consistency checks C1–C12 across `specs/` and `docs/`; fixes only after approval |
| 14 | `/sdd-status` | `[Fnn-slug]` | default | utility | Dashboard: gates, feature × phase matrix, evidence counts, readiness, next command |
| 15 | `/ask-framework` | `<question>` | default | utility | Read-only Q&A about the process and your progress |
| 16 | `/ask-project` | `<question>` | default | utility | Read-only Q&A about the app, tracing spec ↔ LLD ↔ task ↔ code ↔ test |

- **Phase** commands set `disable-model-invocation: true`: only the human can start them.
- **Utility** commands can also be invoked by the assistant when a plain-language request matches ("what's the status?").

### Canonical order

```
/constitution → /plan-phase app → /technology → /architecture
  → for each feature: /plan-phase Fnn → /design-feature Fnn → /build-feature Fnn → /test-phase Fnn → /review-phase Fnn → /sync-check
→ /test-phase app → /review-phase app → /sync-check → /reflect → /sdd-status
```

### Fix loops

- Test failures: `/test-phase Fnn` → `/build-feature Fnn fix <test IDs>` → `/test-phase Fnn retest`
- Accepted review findings: `/review-phase Fnn` → `/build-feature Fnn fix <finding IDs>` → `/review-phase Fnn verify`
- Shared design change needed: `/design-feature Fnn` → `/amend-architecture propose …` → human approval → `/amend-architecture apply AMD-nnn` → `/design-feature Fnn`

---

## 9. Roles (agents)

Five roles. Each phase command names its role; the assistant reads the role file and acts as that role **in the main conversation**, so `GO` and `APPROVE` reach the human.

| Role | Commands | Copilot tools | Claude Code tools | Must never |
|---|---|---|---|---|
| **planner** | `/constitution`, `/clarify`, `/plan-phase` | read, search, edit, todo | Read, Grep, Glob, Edit, Write, Skill | Design, choose technology, or write code |
| **architect** | `/technology`, `/architecture`, `/design-feature`, `/amend-architecture` | read, search, edit, web, todo | + WebSearch, WebFetch | Pick a stack without a human choice; write app code |
| **builder** | `/build-feature` | + **execute** | + **Bash, PowerShell** | Write outside component-map paths; suppress errors; exceed 3 fix attempts |
| **tester** | `/test-phase` | + **execute** | + **Bash, PowerShell** | Record a Pass without running the test; invent failures |
| **reviewer** | `/review-phase` | + **execute** | + **Bash, PowerShell** | Edit app code; decide for the human; mark a fix done without verifying it |

Role files: [.github/agents/](.github/agents/) (`*.agent.md`) and [.claude/agents/](.claude/agents/) (`*.md`, `model: inherit`).

In Claude Code the same files also work as **subagents** for delegated, non-interactive work (an independent review read, a long test run). A subagent can't talk to the human, so it never passes a gate; it returns its output to the main conversation.

---

## 10. Helper skills

Eleven reusable procedures, identical in both implementations, hidden from the `/` menu (`user-invocable: false`) and loaded when a command or role names them.

| Skill | Used by | Purpose |
|---|---|---|
| `requirements-analysis` | planner | Features, user stories, Given/When/Then AC, measurable NFRs, risks, traceability |
| `edge-case-discovery` | planner, tester | Lens-based edge cases (invalid input, boundaries, concurrency, failures, security) with an honest source tag |
| `technology-selection` | architect | Layers per App Profile, ≥2 options each, license and constitution fit, tooling commands |
| `design-alternatives` | architect | ≥2 options per decision, trade-off table, human choice; never accept the first design |
| `secure-input-handling` | architect, builder, tester, reviewer | `core` rules plus App Profile modules: `web-output` (XSS), `database`, `url-input`, `outbound-fetch` (SSRF), `llm`, `file-system`, `cli`, each with test probes |
| `component-resolution` | builder, tester, reviewer, sync | Resolve component ids → paths and commands via `component-map.json`; stop if undeclared |
| `build-verify-loop` | builder | Format → lint → build → start → smoke (`http`/`command`/`none`) → tests; **max 3 fix attempts** |
| `test-design` | tester | AC → test cases, Test Matrix with actual results, NFR checks, Fail → Fix → Retest |
| `accessibility-review` | architect, reviewer | Checklist per interface (browser, terminal, API) |
| `evidence-logging` | all | Log every interaction; promote material ones; ask the human; `TODO(human)` |
| `doc-sync-consistency` | rollups, `/sync-check`, `/sdd-status` | Rollup map from `specs/` into `docs/`, checks C1–C12 |

Every helper skill has the same shape: **When used / Inputs → Procedure → Validation checklist → Common errors**.

---

## 11. Scoped rules, templates, and seeds

### Scoped rules

Six rule files load automatically when the assistant works on matching files. Copilot uses `.github/instructions/*.instructions.md` with `applyTo:`; Claude Code uses `.claude/rules/*.md` with a `paths:` list. The globs are the same.

| Rule | Applies to | Enforces |
|---|---|---|
| `docs-format` | `docs/**/*.md` | Exact `##` headings and order, minimum evidence counts, Feature Evidence Matrix, Test Matrix, Findings table |
| `evidence-format` | `docs/**/*.md`, `specs/**/evidence/**` | Exact evidence template, phase codes, numbering, AI-vs-human fields |
| `specs-format` | `specs/**` | Layout, IDs, ownership, shared-file governance, status values |
| `coding-standards` | source files | Component-map paths, simplicity, boundary validation, lint/format/build hygiene |
| `testing-standards` | test folders, `*.test.*`, `*.spec.*` | Tests must run; record actual results; deterministic tests |
| `security` | source, architecture, LLDs, design/review docs | Untrusted-input handling, App Profile security modules, dependency audit |

### Templates (21 per implementation)

- **Six docs:** `01-planning` … `06-reflection`
- **Project specs:** `constitution`, `product-spec`, `backlog`, `technology`, `evidence-record`
- **Architecture:** `hld`, `data-model`, `er-diagram`, `component-map.template.json`, `amendment`
- **Per feature:** `feature-spec`, `lld`, `task-list`, `feature-status`
- **Seed:** `seed.template.md`

Markdown templates carry `<!-- GUIDE: … -->` comments that say what to fill and from which source, and a closing `<!-- Completion checklist: … -->` validated in Step 6. Workflows remove both once a section is complete.

### Seeds

A seed holds the project's domain knowledge: the **App Profile**, requirement IDs, constraints, suggested feature split, seed edge cases, NFR targets, security concerns, and a submission checklist. The current seed in both implementations is `seeds/ai-engineering-week1.seed.md` (a context-aware LLM *Knowledge Assistant*). See [§19](#19-starting-a-new-project) to create your own.

---

## 12. Artifacts: `specs/` vs `docs/`

| | `specs/` (working) | `docs/` (published) |
|---|---|---|
| Purpose | Source of truth the roles and developers work from | Curated report of the whole SDLC |
| Granularity | Shared app-level files + **one folder per feature** | **One file per phase**, covering all features |
| Content | Full detail: specs, LLDs, task lists, build-verify logs, every evidence record, the full interaction log | Rollup under exact mandatory `##` headings, with `### Fnn` sub-sections |
| Who writes | The phase role for that scope | Only the **rollup step** after a gate is approved |
| Consistency | Authoritative | Must match `specs/`; `/sync-check` enforces it |

```
specs/
├── constitution.md   product-spec.md   backlog.md   technology.md
├── architecture/     hld.md  data-model.md  er-diagram.md  component-map.json  amendments/AMD-nnn-*.md
├── evidence/         app-level E-records + interaction-log.jsonl
└── features/Fnn-<slug>/
    ├── spec.md  lld.md  tasks.md  status.md
    └── evidence/     feature E-records + interaction-log.jsonl

docs/
├── 01-planning.md  02-design.md  03-build.md  04-testing.md  05-review.md  06-reflection.md
└── assets/          screenshots / transcripts (synthetic data only)
```

**Rollup map:** product spec and feature specs → `01`. Technology, HLD, data model, ER diagram, LLDs → `02`. Tasks and build results → `03`. Test results → `04`. Review results → `05`. Interaction logs and human answers → `06`.

---

## 13. App Profile: one framework, any app

The framework has no built-in app type. The **App Profile** starts in the seed, is confirmed by the human during `/constitution`, and is ratified as `specs/constitution.md` §0.

| App Profile property | What it switches |
|---|---|
| App type, user interface | Stack layers offered by `/technology`; accessibility checklist (browser, terminal, API, none); the HLD's UI flow |
| Persistence | Constitution rules, the data model's persistence section, reliability NFR checks |
| External services | Outbound-call rules; stubbing in tests (automated tests never call paid or shared APIs) |
| Security modules | Which `secure-input-handling` modules and probes apply (`core` always) |
| Smoke check kind | `http` (start a server, request URLs), `command` (run a one-shot command, check exit code/output), or `none` |
| Mandated stack | Layers `/technology` records as `Mandated (<source>)` instead of offering options |

---

## 14. Evidence model

```mermaid
flowchart LR
  I[Every AI response in a workflow] --> L[interaction-log.jsonl<br/>one line each]
  L --> M{Material?<br/>shaped a decision, feature,<br/>test, fix or review}
  M -- no --> L
  M -- yes --> R[E-phase-n.md draft<br/>AI fills session facts]
  R --> Q[Ask human ≤5:<br/>decision · change & why ·<br/>verification · minutes · learning]
  Q --> C{All answered?}
  C -- yes --> OK[Complete: counts toward minimum]
  C -- no --> TODO[TODO human: listed by /sdd-status]
  OK --> G[Gate APPROVE → copied verbatim into docs AI Interactions]
  TODO --> G
```

- **Every interaction is logged** to `interaction-log.jsonl`; only **material** ones become `### Evidence E-<phase>-<number>` records using the exact template in `templates/evidence-record.template.md`.
- **Phase codes:** `planning`, `design`, `build`, `testing`, `review`.
- **Field ownership:** the AI fills Activity, Task, Context, Prompt, AI response summary, Iteration, and a draft Outcome. **Only the human** supplies Decision, What changed and why, Verification (unless observed in-session), Approx. time, and Learning. Unanswered fields stay `TODO(human)`.
- **Collision-free numbering:** app level uses `001–099`; feature `Fnn` uses `nn×100 + seq` (F01 → `E-build-101`, F04 → `E-testing-401`).
- **Minimums (complete records only):** `01` ≥3, `02` ≥3, `03` ≥5, `04` ≥3, `05` ≥3. `/sdd-status` shows the gaps.

---

## 15. Component map: where code is written

`/architecture` writes `specs/architecture/component-map.json`. Every workflow that touches code resolves paths and commands **only** from this file. If a component or its workspace root is missing, the role stops and asks; it never guesses a path.

```json
{
  "version": 1,
  "repoLayout": "monorepo",
  "components": [
    {
      "id": "web-app",
      "type": "fullstack",
      "workspaceRoot": ".",
      "path": "src",
      "repo": null,
      "commands": { "format": "npm run format", "lint": "npm run lint", "build": null,
                    "start": "npm start", "test": "npm test", "audit": "npm audit" },
      "smoke": { "baseUrl": "http://localhost:3000", "checks": [{ "method": "GET", "path": "/", "expectStatus": 200 }] }
    }
  ]
}
```

| Layout | Copilot | Claude Code |
|---|---|---|
| **Monorepo** | `workspaceRoot: "."` | `workspaceRoot: "."` |
| **Multi-repo** | Each repo is a folder in a VS Code **multi-root workspace**, named after its `workspaceRoot` | Each repo is a directory reachable from the session (`/add-dir ../api` or `claude --add-dir ../api`); `workspaceRoot` is a path relative to the orchestrator root |

`specs/` and `docs/` always live in the **orchestrator** repo (the one containing `.github/` or `.claude/`). New components or path changes go through `/amend-architecture`.

---

## 16. Multi-developer workflow

```mermaid
flowchart LR
  subgraph Lead["Lead (once)"]
    C[/constitution/] --> P[/plan-phase app/] --> T[/technology/] --> A[/architecture/]
  end
  A --> D1["dev-1: F01<br/>plan→design→build→test→review"]
  A --> D2["dev-2: F02<br/>plan→design→build→test→review"]
  A --> D3["dev-3: F03<br/>…"]
  D1 --> S[/sync-check before each docs commit/]
  D2 --> S
  D3 --> S
  D2 -. needs shared change .-> AMD[/amend-architecture propose/] --> H{Human approves} --> Apply[/amend-architecture apply/]
```

- Each developer claims backlog rows with a pseudonymous handle (`dev-1`) and writes only in their own `specs/features/Fnn-*/` folder.
- Shared artifacts are read-only during feature work; changes go through amendment proposals, which block only the affected features.
- Evidence IDs never collide thanks to the `nn×100` ranges.
- Developers can use different assistants (Copilot or Claude Code) on different features; the artifacts are identical.
- Run `/sync-check` before committing `docs/`.

---

## 17. Hard rules and guardrails

These apply to every command, role, and chat in both implementations.

| # | Hard rule | Enforced by (examples) |
|---|---|---|
| 1 | **Honesty over polish:** never fabricate interactions, results, failures, timings, or approvals | Evidence field ownership, `TODO(human)`, tester ("Not run" ≠ Pass), reviewer (no unverified fix), `/reflect` declaration in the human's words |
| 2 | **Evidence format:** exact `E-<phase>-<number>` template | Evidence template, `evidence-format` rule, `/log-evidence`, `/sync-check` |
| 3 | **Exact headings** in `docs/0X-*.md` | Doc templates, `docs-format` rule, `/sync-check`, `/sdd-status` |
| 4 | **Keep files in sync:** later changes update earlier artifacts | `doc-sync-consistency`, `/sync-check`, `/amend-architecture`, `> Changed` notes |
| 5 | **Confidentiality and licensing:** synthetic data only, free/OSS tools, no copied proprietary code | Constitution, `coding-standards`, `technology-selection` license column, `/sync-check` PII/secret scan |
| 6 | **Simple first:** no features, abstractions, or dependencies the spec doesn't need | Constitution, `design-alternatives` (always include the simplest option), builder scope limits |
| 7 | **Human gates:** `APPROVE` between phases, ≤5 questions per round | Gate Summary format, `disable-model-invocation: true`, gates recorded in `status.md` / `backlog.md` |
| 8 | **Component map:** never write code outside declared paths | `component-resolution`, builder preconditions, `coding-standards` |
| 9 | **Log every interaction** | `evidence-logging` skill at Step 7 of every command |

**Source-of-truth order:** `specs/constitution.md` → `specs/product-spec.md` + `specs/backlog.md` → `specs/technology.md` + `specs/architecture/*` → `specs/features/<id>/*` → `docs/*`. If a request conflicts with the constitution, the assistant stops, quotes the clause, and asks.

**Definition of Done (feature):** spec, LLD, and tasks approved; code only in component-map paths; lint/format/build clean and smoke check passed; tests run with actual results; review findings decided and accepted fixes verified; evidence logged; Feature Evidence Matrix updated; `/sync-check` clean; `status.md` = `done`.

---

## 18. Platform differences in detail

The Claude Code implementation was migrated from the Copilot one. Behavior is unchanged; this table shows how each concept maps.

| Concept | GitHub Copilot (`.github/`) | Claude Code (`.claude/`) |
|---|---|---|
| Global rules | `copilot-instructions.md` | `CLAUDE.md` (adds a section on roles, subagents, and handoffs) |
| Slash commands | `skills/<command>/SKILL.md` (agent skills) | `skills/<command>/SKILL.md` |
| Command arguments | Text typed after the command | `$ARGUMENTS` |
| Role files | `agents/*.agent.md` with `tools: [read, search, edit, execute, web, todo]` | `agents/*.md` with `tools: Read, Grep, Glob, Edit, Write, Bash, PowerShell, WebSearch, WebFetch, Skill` and `model: inherit` |
| Running as a role | Command reads the role file; optionally select the role in the agents picker | Command reads the role file; roles can also run as subagents for non-interactive work |
| Handoffs | Each role ends with a *Handoffs* table; the agent names the next command | No handoff buttons; Claude ends with the exact next command for the human to type |
| Fix / retest / verify loops | Explicit arguments (`fix`, `retest`, `verify`) | Same explicit arguments |
| Scoped rules | `instructions/*.instructions.md`, `applyTo: "glob,glob"` | `rules/*.md`, `paths:` YAML list |
| Status dashboard | `/sdd-status` | `/sdd-status` (`/status` is reserved by Claude Code) |
| Asking questions | Chat questions (≤5 per round) | Plain text or AskUserQuestion (max 4 per call) |
| Multi-repo | VS Code multi-root workspace folders | `/add-dir`, `--add-dir` |
| Legacy | `_legacy-prompts-backup/*.prompt.md` (older prompt-file versions, kept for reference) | – |
| Templates, seeds | `templates/`, `seeds/` | Same content, with `.claude/` paths |

---

## 19. Starting a new project

1. Copy `templates/seed.template.md` to `seeds/<project>.seed.md` in the implementation you use (`.github/` or `.claude/`; copy to both if your team uses both).
2. Fill it from your brief: **App Profile** (app type, interface, persistence, external services, security modules, smoke check kind, any mandated stack), requirement IDs, constraints, suggested feature split, edge cases, NFR targets, security concerns, and the submission checklist.
3. Run `/constitution` and point it at the new seed when asked.
4. Continue with the [canonical order](#canonical-order).

Use synthetic data only (`https://example.com`, `dev-1`, …): no personal data, client material, internal URLs, or secrets.

---

## 20. Maintaining both implementations

The two folders are parallel copies. When you change framework behavior, make the same change in both, adjusting only the platform plumbing:

| Change in `.github/` | Mirror in `.claude/` |
|---|---|
| `copilot-instructions.md` | `CLAUDE.md` |
| `agents/<role>.agent.md` | `agents/<role>.md` (map tool names) |
| `skills/<name>/SKILL.md` | `skills/<name>/SKILL.md` (`.github/` → `.claude/` paths, arguments → `$ARGUMENTS`) |
| `instructions/<name>.instructions.md` (`applyTo`) | `rules/<name>.md` (`paths:` list) |
| `templates/*`, `seeds/*` | `templates/*`, `seeds/*` |
| `README.md` | `README.md` |

A quick way to spot drift is to diff the content that should be identical:

```powershell
git diff --no-index --stat .github/templates .claude/templates
git diff --no-index --stat .github/skills .claude/skills
```

Differences in skills and rules should be limited to paths and platform-specific wording.

---

## 21. Troubleshooting

| Symptom | Copilot fix | Claude Code fix |
|---|---|---|
| Slash commands aren't listed | Start a new chat session; check **Chat: Open Customizations → Skills**. Each folder name must match the `name` in its `SKILL.md` (lowercase letters, digits, hyphens). | Start Claude Code in the folder containing `.claude/`; check each command's `SKILL.md` has no `user-invocable: false`; restart the session. |
| The assistant won't start a phase from a plain-language request | Working as designed: phase commands are `disable-model-invocation: true`. Type the slash command. | Same. |
| `/status` shows the wrong screen | – | Expected: `/status` is Claude Code's built-in. Use `/sdd-status`. |
| A command doesn't act as its role | Check `.github/agents/<role>.agent.md` exists, or select the role in the agents picker. | Check `.claude/agents/<role>.md` exists; `/agents` lists the roles. |
| A rule doesn't seem to apply | Check the `applyTo` glob matches the file. | Rules load when a file matching `paths:` is read or edited; ask Claude to read the rule explicitly. |
| Builder refuses to write code | Check `status.md` gates, `component-map.json`, and that the component's workspace folder is open. | Check `status.md` gates, `component-map.json`, and that every `workspaceRoot` is reachable (`/add-dir`). |
| Builder stopped after 3 attempts | Working as designed. Read the report, decide, then re-run `/build-feature Fnn-slug Fnn-Txx`. | Same. |
| `/sdd-status` says evidence is incomplete | Run `/log-evidence complete E-<phase>-<n>` and answer the `TODO(human)` fields. | Same. |
| `docs/` disagrees with `specs/` | Run `/sync-check` and approve the proposed fixes. | Same. |

---

## 22. FAQ

**Do I need both folders?**
No. Keep only the one for your assistant. Keep both if team members use different assistants on the same project.

**Can the AI skip a gate if I tell it to "just continue"?**
`GO` and `APPROVE` must be explicit. Phase commands can't be started by the model, and the next phase always begins with you typing its command.

**What if I don't know an answer the framework asks for (time spent, what I learned)?**
Skip it. The field is recorded as `TODO(human)`, the record doesn't count toward minimums, and `/sdd-status` lists it so you can complete it later with `/log-evidence complete …`.

**Can I change the tech stack or architecture after approval?**
Yes, but only through `/technology change <layer>` or `/amend-architecture`. The earlier artifact is updated to the final position and a `> Changed` note records what changed and why.

**Is it only for web apps?**
No. The App Profile supports browser UIs, terminal/CLI apps, APIs, and LLM applications, and switches the relevant security, accessibility, smoke, and NFR checks.

**Where do I ask "what should I do next?"**
`/ask-framework what next?` for a quick answer, or `/sdd-status` for the full dashboard.

---

## Further reading

- GitHub Copilot implementation guide: [.github/README.md](.github/README.md)
- Claude Code implementation guide: [.claude/README.md](.claude/README.md)
- Global rules: [.github/copilot-instructions.md](.github/copilot-instructions.md) · [.claude/CLAUDE.md](.claude/CLAUDE.md)
- Evidence template: [.github/templates/evidence-record.template.md](.github/templates/evidence-record.template.md) · [.claude/templates/evidence-record.template.md](.claude/templates/evidence-record.template.md)
- Seed template: [.github/templates/seed.template.md](.github/templates/seed.template.md) · [.claude/templates/seed.template.md](.claude/templates/seed.template.md)
