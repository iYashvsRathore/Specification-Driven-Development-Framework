<!-- GUIDE: Filled by /plan-phase app (planner agent; requirements-analysis, edge-case-discovery skills). Sources: specs/constitution.md and the requirement source (.github/seeds/*.seed.md or the human's brief). Never add requirements the source doesn't state. Remove every GUIDE comment once its section is filled. -->
# Product Specification

**Project:** <name>
**Version:** <n>
**Status:** draft | approved
**Constitution version:** <x.y.z>

## 1. Problem Understanding

- **Problem:** <in plain words>
- **Target user:** <persona, synthetic>
- **Value delivered:** <why it matters>

## 2. Functional Requirements

<!-- GUIDE: Keep the source wording in the acceptance summary. Cite the section. List nice-to-haves separately as "Optional enhancements (deferred)". -->

| ID | Requirement | Acceptance summary (from source) | Source |
|---|---|---|---|
| R01 | <name> | <summary> | <assignment § / stakeholder> |

### Feature Evidence Matrix rows

<!-- GUIDE: The row names for the Feature Evidence Matrix in docs/03-build.md, in order: one per mandatory requirement. Use the seed's "Feature Evidence Matrix row names" if given, otherwise the R-ID names. /plan-phase app writes them into docs/03-build.md at the gate. -->

| Row | Requirement(s) |
|---|---|
| <name> | R01 |

## 3. Requirement Breakdown and Dependencies

<!-- GUIDE: Every R-ID appears in at least one feature, and every feature covers at least one R-ID. No dependency cycles. Each effort value gets a one-line reason. These rows seed specs/backlog.md. -->

| Feature ID | Feature | Covers requirements | Depends on | Est. effort (S/M/L) |
|---|---|---|---|---|
| F01 | <title> | R01, R09 | — | M |

```mermaid
flowchart LR
  F01 --> F02
```

## 4. Non-Functional Requirements (measurable)

<!-- GUIDE: Each target has a number, a data volume where relevant, and a method /test-phase can actually run. Replace the examples. -->

| ID | Category | Target | How it will be measured |
|---|---|---|---|
| NFR-01 | Performance | <e.g. search returns < 500 ms with 1,000 records; or a reply starts within 5 s> | <timed test over seeded data> |
| NFR-02 | Reliability/Persistence | <e.g. 100% of saved records present after restart; or no crash on any external-service failure> | <restart test; simulated-failure tests> |
| NFR-03 | Usability/Accessibility | <per the App Profile interface, e.g. all actions keyboard-operable; errors shown as text> | <keyboard walkthrough + label audit> |
| NFR-04 | Security | <e.g. 0 secrets in source; 0 accepted invalid inputs; probes of each applicable security module> | <security probe tests> |

## 5. Cross-Feature Edge Cases

<!-- GUIDE: From edge-case-discovery. The "Found by" tag is honest: `assignment` if the source names it. -->

| ID | Edge case | Features | Found by (assignment/AI/human) |
|---|---|---|---|
| EC01 | <case> | F01 | AI |

## 6. Risks, Assumptions and Questions

| ID | Type (Risk/Assumption/Question) | Description | Impact | Mitigation / Answer | Status |
|---|---|---|---|---|---|
| RK01 | Risk | <text> | <H/M/L> | <text> | open |

## 7. Clarifications Log

| Q-ID | Question | Answer (human) | Date | Affects |
|---|---|---|---|---|

## 8. Change Log

| Date | Change | Why | Source (phase/AMD) |
|---|---|---|---|

<!-- Completion checklist (validated in /plan-phase app Step 6, then remove this comment):
- [ ] The Feature Evidence Matrix rows are listed, and every mandatory R-ID is in a row.
- [ ] Every R-ID cites its source. Traceability R↔F is complete. No dependency cycles.
- [ ] Every NFR has a number and a measurement method. Performance, reliability, usability/accessibility, and security are covered, or marked not applicable with a reason.
- [ ] At least 6 edge cases app-wide (together with feature specs), each with a source tag.
- [ ] Every risk has an impact and a mitigation. Open questions ≤ 5.
- [ ] Only synthetic data and personas.
- [ ] No placeholders `<...>` or GUIDE comments remain.
-->
