---
name: design-alternatives
description: 'Force at least 2 design alternatives with explicit trade-offs before committing to any architecture, data model, LLD, validation or error-handling decision. Never accept the first design. Use in /architecture, /design-feature, /amend-architecture.'
user-invocable: false
---

# Design Alternatives and Trade-offs

## Inputs

| Input | Used for |
|---|---|
| Requirement, AC, and NFR IDs involved in the decision | The fit column and the recommendation |
| `specs/constitution.md` | The constitution-fit column (P4, A1, S-clauses) |
| `specs/technology.md` | What the chosen stack makes cheap or expensive |
| `hld.md`, `data-model.md` (feature level) | Constraints the option must respect |

## Procedure (per significant decision)

1. **Name the decision** (`AD-nn` at architecture level, `LD-nn` at feature level). For example: "How are tags stored?"
2. **Generate ≥2 genuinely different options.** Straw men don't count. Include the simplest viable option.
3. **Compare** in a table covering: complexity, fit with requirements and NFRs (cite IDs), security impact, testability, change cost, and constitution fit.
4. **Recommend one option**, with a single sentence tying the recommendation to a requirement, NFR, or constitution clause.
5. **Ask the human to choose.** Record the decision as *human-approved* only after they reply.
6. **Record the trade-off accepted.** State what you give up.
7. **Challenge the first design.** Ask: "What breaks this at the NFR data volume? When an external call fails? On restart or a new session? With keyboard-only use?" If the challenge changes the recommendation, say so. That change is useful evidence.

## Typical decisions (examples; pick what the App Profile needs)

- Persistence: embedded SQL vs. JSON file vs. in-memory only (when the App Profile allows it).
- Relationship storage: normalized join table vs. a delimited column vs. a JSON array.
- External calls: synchronous with a short timeout vs. background with a placeholder; retry vs. fail fast.
- Duplicate policy: reject vs. warn-and-offer-to-edit vs. merge.
- Delete safeguard: confirm dialog vs. undo vs. soft delete.
- Search: `LIKE` with an index vs. a full-text index. Apply pagination limits.
- LLM apps: direct SDK vs. a framework wrapper; where conversation state lives; history limit by message count vs. token budget; structured-output mode vs. free text plus post-processing.
- CLI apps: a plain input loop vs. a CLI library vs. a TUI.

## Output

Decision blocks in `hld.md` §10 or `lld.md` §2. They roll up to `docs/02-design.md` → *Alternatives & Trade-offs*, which needs ≥2 decisions app-wide.

## Validation checklist

- [ ] ≥2 genuinely different options, including the simplest viable one.
- [ ] The comparison covers complexity, fit (with IDs), security, testability, change cost, and constitution fit.
- [ ] The challenge questions were asked, and any change they caused is recorded.
- [ ] The decision is the human's, with a date. The accepted trade-off is stated.

## Common errors

| Error | Correct approach |
|---|---|
| A straw-man second option | An option a reasonable engineer could pick |
| Pros and cons without IDs | Tie each one to a requirement, NFR, or clause |
| Recording the recommendation as the decision | Wait for the human's explicit choice |
| No trade-off stated | Say what the choice gives up |
