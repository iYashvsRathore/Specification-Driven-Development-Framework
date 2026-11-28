<!-- GUIDE: Copy this file to .github/seeds/<project>.seed.md and fill it from the assignment or brief. Workflows read it: /constitution (App Profile, constraints), /plan-phase app (requirements, matrix rows, feature split, edge cases, NFRs), /technology (mandated stack), /architecture and the security skill (security concerns). Keep only facts from the source; mark anything you inferred as "(proposed)". Delete this comment when done. -->
# Project Seed: <project name>

> Domain knowledge seeded from "<source document, version/date>". Workflows read this file so nothing is missed. For a different project, replace this seed and run `/constitution`.

## App Profile

<!-- GUIDE: Ratified into specs/constitution.md §0 by /constitution. It decides which rules, stack layers, smoke checks, accessibility checks and security modules apply. -->

| Property | Value |
|---|---|
| App type | <web | api | cli | desktop | library | llm-app, or a combination> |
| User interface | <browser UI | terminal | API only | none> |
| Runs where | <e.g. locally on the developer machine; no cloud, no Docker> |
| Persistence | <survives restart | in-memory per session, by design | none> |
| External services | <none | e.g. an LLM provider API through the developer's own key> |
| Security modules | <core + any of: web-output, database, url-input, outbound-fetch, llm, file-system, cli> |
| Smoke check kind | <http | command | none> |
| Mandated stack | <none | e.g. "Python 3.12 with the issued lockfile; no new packages"> |

## Functional Requirements (source: <section>)

| ID | Requirement | Acceptance criteria |
|---|---|---|
| R01 | <name> | <source wording> |

Feature Evidence Matrix row names (03-build.md): <comma-separated list, one per mandatory requirement, in order>.

## Technical Constraints (source: <section>)

- <constraint>

## Suggested Feature Split (to be confirmed in `/plan-phase app`)

| Feature | Primary requirement | Also contributes to |
|---|---|---|
| F01-<slug> | R01 | <R-IDs> |

## Seed Edge Cases

<list, separated by ·>

## Seed Non-Functional Targets

| ID | Category | Target |
|---|---|---|
| NFR-01 | Performance | <number, volume, method> |
| NFR-02 | Reliability/Persistence | <target> |
| NFR-03 | Usability/Accessibility | <target> |
| NFR-04 | Security | <target> |

## Seed Security Concerns

- <concern, and which security module it maps to>

## Deliverables Checklist (source: <section>)

- <deliverable>
