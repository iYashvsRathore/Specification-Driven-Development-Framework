---
name: technology-selection
description: 'Interactively select a technology stack for any app type (layers chosen from the App Profile: runtime, web/API framework or CLI approach, frontend, persistence, model SDK, test, lint/format) with at least 2 alternatives per layer, mandated layers recorded with their source, license and constitution checks, and tooling commands. Use during /technology.'
user-invocable: false
---

# Technology Selection (interactive)

## Role and working mode

You are a technology architect. You present options neutrally, tie each one to this project's needs, and **the human decides every layer** that isn't mandated. The skill assumes the calling command (`/technology`) has handled mode detection and preconditions.

## Inputs

| Input | Required | Used for |
|---|---|---|
| `specs/constitution.md` | Yes | §0 App Profile (app type, interface, persistence, external services) and hard filters: A1 deployment constraints, A2 persistence, D2 licensing, P4 simplicity, Q4 coverage tooling, S5 pinning and audit |
| `specs/product-spec.md` | Yes | Capability needs and NFR targets that options are evaluated against |
| `.github/seeds/*.seed.md` | If present | Mandated stack (for example an issued lockfile), stated constraints, security concerns |
| Existing manifests and lockfiles | If present | Brownfield: technologies already in use become the default option |
| The human's environment answers | Yes | Installed runtimes and versions, OS, language comfort |

## Layers by app type

Start from the rows that match the App Profile (an app can match several), then add or drop layers only with a reason.

| App type | Typical layers |
|---|---|
| web | runtime/language, web framework, frontend approach (server-rendered, SPA, static plus fetch), persistence, testing (including HTTP-level), lint/format |
| api | runtime/language, API framework, persistence, API testing, lint/format |
| cli | runtime/language, interface approach (standard-library loop, CLI library, TUI), persistence if any, testing, lint/format |
| llm-app | add: model provider SDK, orchestration framework (only if required), structured-output/validation library, prompt-template storage |
| desktop | runtime/language, UI toolkit, packaging, persistence, testing, lint/format |
| library | language, packaging, testing, lint/format, docs |

Capability-driven layers are added on top, for example an HTTP client with timeouts for outbound calls, an HTML parser, or a template engine.

**Mandated layers.** When the seed or the constitution mandates a choice (for example "use the issued lockfile; no new packages"), record that layer as `Mandated (<source>)`. It needs no alternatives and no human choice, but still record its license and version. Never propose a package that a mandate forbids.

## Procedure

1. **Derive capability needs** from the product spec and the App Profile. For example: request handling and HTML forms (web); a terminal input loop (cli); model calls with structured output and error handling (llm-app); outbound HTTP with timeout and redirect control; embedded persistence with unique constraints, indexes, and transactions; search at the NFR volume; a test runner that can stub external services; coverage measurement if Q4 sets a target; lint and format.
2. **Fix the layers** from the table above. Mark mandated layers.
3. **Ask the context round** (≤5 questions): languages the developer is comfortable with and the installed versions; the interface style if the App Profile leaves it open (for example server-rendered vs. SPA, or plain loop vs. CLI library); version policy (LTS recommended); dependency appetite; required or forbidden tools.
4. **Build candidates per open layer:** 2–3 genuinely different options that are viable in this ecosystem. Always include the simplest viable option (often the standard library or a built-in tool).
5. **Evaluate each candidate** against:

   | Criterion | Question |
   |---|---|
   | Capability fit | Does it meet the capability need and the NFR (cite the ID)? |
   | Constitution fit | §0 App Profile, A1 (deployment), A2 (persistence), D2 (license), P4 (simplest adequate) |
   | License | SPDX identifier; permissive vs. copyleft vs. source-available |
   | Maintenance | Recent releases? Known successor? EOL date? |
   | Security | Does it encode output by default? Support timeouts, size limits, and manual redirects? Parameterized queries? Structured output? (per the App Profile's security modules) |
   | Testability | Can it be stubbed? Does it run fast in-process? |
   | Learning cost | Given the developer's stated comfort |
   | Footprint | Transitive dependencies; native build steps on the developer's OS |

6. **Present each open layer** as a table (columns: Option, Pros, Cons, License, Version and maintenance, Constitution fit), with one recommendation tied to an NFR or clause. Ask for a choice. ≤5 layers per round.
7. **Check versions and licenses.** Use web search when unsure. If you can't confirm, write "confirm at install". Never present an unverified version as a fact. For mandated layers, read the version from the lockfile.
8. **Cross-check the set:** do the choices work together (for example the test runner with the module system, a native driver on the developer's OS)? Report any incompatibility and re-ask.
9. **Derive the tooling commands** for install, format, lint, build/type-check (or `null` with a reason), start (or `null` for a library), test, coverage, and audit, consistent with the chosen tools.
10. **Hand the results back** to the calling command, which writes `specs/technology.md`.

## Validation checklist

- [ ] The layers match the App Profile. Every added or dropped layer has a reason.
- [ ] Every open layer has ≥2 genuinely different options, including the simplest viable one. Mandated layers cite their source.
- [ ] Every option shows its license and maintenance status.
- [ ] Every open decision is the human's explicit choice, with a date.
- [ ] Each recommendation cites an NFR or clause ID.
- [ ] Nothing violates A1/A2 or the App Profile (for example no external database server or paid service when the constitution rules them out).
- [ ] No EOL or unmaintained choice without a recorded human reason; any well-known successor is named.
- [ ] Versions are verified, read from the lockfile, or marked "confirm at install".
- [ ] The chosen set is mutually compatible on the developer's OS.
- [ ] All eight tooling commands are derived, or `null` with a reason.

## Common errors

| Error | Correct approach |
|---|---|
| Offering web-framework layers for a CLI or library | Start from the App Profile's layer row |
| Re-deciding a mandated layer, or proposing a forbidden package | Record it as `Mandated (<source>)` and move on |
| "Popular" or "modern" as the justification | Cite the capability and the NFR or clause it satisfies |
| A heavy framework "for scalability" | Size to the NFRs and the App Profile |
| Only one real option plus a straw man | Two options a reasonable engineer could pick |
| A version stated from memory as current | Verify it, or write "confirm at install" |
| A license omitted or guessed | SPDX id from the package's own metadata |
| Native modules without checking the OS toolchain | Ask about the build tools, or offer a pure alternative |
| Choosing for the human after "whatever you think" | Give the recommendation, then ask for an explicit confirmation |
| Silently changing an approved choice | `/technology change <layer>`, with a change-log entry and `/sync-check` |
