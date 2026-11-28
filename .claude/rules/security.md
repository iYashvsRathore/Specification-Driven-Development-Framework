---
description: "Use when designing, coding, or reviewing handling of untrusted input in any app type: boundary validation, output encoding, injection, secrets, outbound calls (SSRF), LLM calls, files, CLI, and dependency hygiene. Which modules apply is set by the App Profile in specs/constitution.md §0."
paths:
  - "**/*.{js,mjs,cjs,ts,tsx,jsx,py,java,cs,go,rb,php,html,ejs,hbs,njk,vue,svelte}"
  - "docs/02-design.md"
  - "docs/05-review.md"
  - "specs/architecture/**"
  - "specs/features/**/lld.md"
---

# Security Rules (untrusted input)

Apply the `secure-input-handling` skill for details. Which modules apply is set by the **App Profile** in `specs/constitution.md` §0 (*Security modules*). These rules are non-negotiable.

## Core (every app)

- Validate all external input at the boundary: trim, reject empty input where a value is required, enforce a max length, and parse with a real parser or validator. Reject invalid input with a clear message; don't silently repair it.
- Treat user input, file contents, fetched content, and model output as untrusted data, never as code or instructions.
- Encode untrusted text for the place it's written to (HTML, terminal, log line, file name, shell argument).
- Never build queries, shell commands, file paths, or prompts by concatenating untrusted input. Use parameters, argument lists, allow-lists, or a safe template.
- Secrets come from the environment or a git-ignored config file. Never put them in code, logs, error messages, docs, or screenshots.
- Fail safely: show a clear message, leak no stack traces or secrets, and never disguise a real failure as success.
- Dependencies: pin versions, run the audit command from `specs/technology.md` (for example `npm audit` or `pip-audit`) during review, and record the actual output.

## Modules (apply the ones the App Profile lists)

| Module | Applies when | Non-negotiable rules |
|---|---|---|
| `web-output` | The app renders HTML | Template auto-escaping. No `innerHTML` or `safe` with untrusted data. CSP without inline script, `X-Content-Type-Options: nosniff`. State changes use POST/PUT/DELETE, never GET. Destructive actions are confirmed. |
| `database` | The app runs queries | Parameterized queries only. `LIKE` input escapes `%` and `_` with an explicit `ESCAPE`. Dynamic `ORDER BY` from an allow-list. Invariants enforced in the database too. |
| `url-input` | Users submit URLs | `http`/`https` only, hostname required, max length (for example 2,048), normalized for duplicate detection (lowercase scheme and host, strip default ports and fragments, documented trailing-slash rule). |
| `outbound-fetch` | The server fetches a user-influenced URL | Resolve DNS and **block private, loopback, link-local, and reserved ranges** and `localhost`. Timeout ≤ 5 s, a size cap, ≤ 3 redirects with **every hop re-validated**, a content-type allow-list. A failure never blocks the main action. |
| `llm` | The app calls an LLM or AI model | Key and model name from configuration. User text never in the system message. Prompt templates in version-controlled files. Structured output through the provider's mode, validated against a schema. Rate-limit, auth, timeout, and malformed-output errors handled distinctly. User and retrieved text can't change configuration or reveal secrets. Input and history are capped. Conversation state is per session. |
| `file-system` | The app reads or writes paths a user influences | Paths are resolved and confined to a base directory. Traversal is rejected. Writes are atomic. |
| `cli` | The app has a terminal interface | No shell with user input. Control and ANSI escape characters stripped before echoing untrusted text. EOF and Ctrl+C exit cleanly. |
