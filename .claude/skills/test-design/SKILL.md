---
name: test-design
description: 'Design and run tests: map acceptance criteria and edge cases to test cases, build the Test Matrix (expected vs actual), run at least one check per NFR in the product spec (performance at the NFR volume, reliability/persistence, usability/accessibility for the App Profile interface, security probes from the applicable modules), and record Fail -> Fix -> Retest. Use in /test-phase.'
user-invocable: false
---

# Test Design and Execution

## Procedure

1. **Inputs:** the feature's `spec.md` (AC and edge cases), `lld.md` (test hooks), `specs/product-spec.md` (NFRs), `specs/constitution.md` §0 App Profile (interface, persistence, external services, security modules), and `component-map.json` (the `test` and `coverage` commands).
2. **Derive test cases** `Fnn-TCxx`:
   - ≥1 per AC (happy path).
   - Validation: empty, whitespace-only, malformed, out-of-range, overlong input.
   - Duplicates and equivalents, where the spec defines a duplicate policy.
   - Empty states and error states, including every external-service failure the spec names (stubbed).
   - Security probes from the `secure-input-handling` modules that the App Profile lists.
   - Mark each case `AI helped: Yes/No` honestly.
3. **Choose a level:** unit (validators, parsers, formatters, guards, pure logic), integration (the component with a temp store and stubbed external services; HTTP-level for web and API apps), and interface checks (a browser keyboard walkthrough, or a scripted terminal session). Automate where cheap, and document manual checks with precise steps.
4. **Isolation:** use a temp or in-memory store per test, stub every external service (network, model APIs, clocks where needed), and don't depend on test order. Automated tests never call a paid or shared external API.
5. **Run** `commands.test` (and `commands.coverage` if defined). Copy the **observed** counts and failure messages.
6. **Fill in the Test Matrix** with ID, requirement, scenario, expected result, actual result, Pass/Fail, and AI helped. A case that hasn't run is `Not run`.
7. **On failure:** record the failure (test ID, observed output) → hand the code fix to the builder (or fix a test *defect* only with human approval) → re-run → record the retest result. That forms one **Fail -> Fix -> Retest** entry. Never invent failures, and if fewer than 2 occurred, say so.

## NFR checks (at least one per NFR in the product spec)

Pick the checks that match the App Profile.

| NFR category | Suggested checks |
|---|---|
| Performance | Seed the NFR's data volume with synthetic records and time the operation (report median and max vs. the target). For external-service calls, time against a stub to measure your own overhead, and record any live timing separately, with its date. |
| Reliability / persistence | Persistent apps: create data → stop the process → start → assert the data is present, with no partial writes. In-memory apps: assert the documented lifetime (for example, a new session starts empty). Failure handling: simulate each failure type (timeout, rate limit, auth, malformed response) and assert the app recovers without crashing and shows the failure. |
| Usability / accessibility | Browser UI: keyboard-only walkthrough, labelled inputs, visible focus. Terminal: every prompt explains the input, errors are shown as text, Ctrl+C and EOF exit cleanly. API: errors have a consistent shape and a readable message. Record the observations. |
| Security | Run the probes of every applicable module (`secure-input-handling` → *Test probes*) and record the observed result per probe. |

## Outputs

`docs/04-testing.md` sections (via rollup), plus `specs/features/<f>/status.md` updated with the Testing phase result.

## Validation checklist

- [ ] Every AC has ≥1 test case, or appears under Known Limitations.
- [ ] Every edge case in the spec has a test case, or a stated reason why not.
- [ ] Every "actual" value was observed. Unrun cases are `Not run`.
- [ ] Tests are isolated: temp store, stubbed external services, no order dependence.
- [ ] No automated test calls a paid or shared external API.
- [ ] Every NFR has at least one check with an observed result.
- [ ] Each Fail -> Fix -> Retest entry has the real failure output and the retest result.
- [ ] `AI helped` is marked honestly for every case.

## Common errors

| Error | Correct approach |
|---|---|
| Copying "expected" into "actual" | Record what the run showed |
| Real network or model-API calls in automated tests | Stub the external service, and test the guard or the error handling separately |
| Testing a rate-limit path by flooding the real API | Raise the SDK's own rate-limit error from a stub |
| A shared DB file across tests | Use a fresh temp or in-memory store per test |
| Manufacturing a failure to fill the section | Report the real number of failures |
| Changing an assertion to make a test pass | Fix the code, or get approval for a test-defect fix and record it |
