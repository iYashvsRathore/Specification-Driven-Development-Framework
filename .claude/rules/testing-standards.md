---
description: "Use when writing, running, or reporting tests (unit, integration, API, UI, NFR checks). Tests must be executed and actual outcomes recorded; never assume a pass."
paths:
  - "**/{test,tests,__tests__,spec,e2e}/**"
  - "**/*.{test,spec}.*"
---

# Testing Standards

- **Run every test you write.** Record the exact command, the counts (passed/failed/skipped), and the relevant failure output. A test that hasn't run is `Not run`, never `Pass`.
- Every acceptance criterion (`Fnn-ACx`) maps to at least one test case (`Fnn-TCxx`). Name tests after the AC or scenario they verify.
- Cover the happy path, validation (empty, malformed, overlong input), duplicates (where the spec defines a policy), empty states, and error states (for example every external-service failure the spec names).
- Tests must be deterministic and isolated: no real network or model-API calls (stub every external service), temp or in-memory storage per test, and no ordering dependence. Simulate failures such as rate limits by raising the client library's own errors, never by flooding a real service.
- Use synthetic data only (for example `https://example.com/...`, `dev-1`, "Explain microservices.").
- Include at least one check per NFR target in `specs/product-spec.md`, chosen to fit the App Profile (`test-design` → *NFR checks*). Examples: timing at the NFR data volume, restart persistence (or the documented in-memory lifetime), keyboard or terminal walkthroughs, and the probes of every applicable security module.
- When a test fails: record the failure, locate the cause, fix it (through the builder when the fix is code), re-run, and record the retest result. Never delete or weaken a test just to make it pass. If a test is wrong, say why and get human approval to change it.
- Don't mark coverage numbers unless the coverage tool actually produced them.
