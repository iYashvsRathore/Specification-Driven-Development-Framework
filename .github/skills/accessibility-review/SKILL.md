---
name: accessibility-review
description: 'Accessibility and UX review matched to the App Profile interface: browser UI (keyboard operability, visible focus, labelled controls, text errors and status messages, semantic HTML, contrast), terminal UI (clear prompts, text errors, no color-only meaning, progress feedback, clean exit on Ctrl+C/EOF), or API (consistent readable errors); plus empty/loading/error states and confirmation for destructive actions. Use in /review-phase and when designing UI in /design-feature.'
user-invocable: false
---

# Accessibility and UX Review

## Inputs

| Input | Used for |
|---|---|
| `specs/constitution.md` §0 App Profile (*User interface*) and U1–U4 | Which checklist applies, and the bar each item is judged against |
| `lld.md` §6 UI Changes and States, §7 Validation Rules | Expected states, messages, and focus or prompt behavior |
| The running app (rendered HTML, a terminal session, or API responses) | Checking labels, prompts, semantics, and messages |
| Human walkthrough notes | Keyboard and interaction results |

## Pick the checklist

| User interface (App Profile) | Checklists |
|---|---|
| Browser UI | A + C |
| Terminal | B + C |
| API only | C, plus a consistent error shape, readable messages, and correct status codes |
| None (for example a library) | Record "Not applicable: no user interface (constitution §0)" and stop |

Record each item as Pass / Fail / Not checked, with evidence.

## A. Browser UI

**Keyboard**

- [ ] Every action in the UI flow is reachable with Tab/Shift+Tab and operable with Enter/Space.
- [ ] Focus is visible. Focus order follows the visual order. No keyboard traps (including dialogs).
- [ ] After a create, edit, or delete, focus moves somewhere sensible (for example a status message or the list).

**Forms**

- [ ] Every input has a programmatic label (`<label for>` or `aria-label`). Placeholders don't count as labels.
- [ ] Required fields are indicated in text.
- [ ] Errors are shown as text next to the field and linked with `aria-describedby`. Status messages use `role="status"` or `aria-live="polite"`.
- [ ] Color is not the only indicator.

**Semantics**

- [ ] Uses landmarks (`header`, `main`, `nav`), a heading hierarchy, and lists for repeated items.
- [ ] Buttons are `<button>` and links are `<a href>`. External links use `rel="noopener noreferrer"`.
- [ ] Toggle and filter controls expose their state (`aria-pressed` or a selected `<option>`).

**Visual**

- [ ] Text contrast is at least 4.5:1 where it can be checked. Layout is usable at 200% zoom.

## B. Terminal UI

- [ ] Every prompt says what input is expected, and how to quit or start over where relevant.
- [ ] Commands are discoverable (a help command or a usage line).
- [ ] Errors are printed as plain text that says what went wrong and what to do next, never as a bare stack trace.
- [ ] Meaning is never carried by color alone, and output stays readable with color disabled (`NO_COLOR`).
- [ ] Long-running work shows that it's working (for example "Thinking…").
- [ ] Ctrl+C and EOF exit cleanly with a message and no traceback.

## C. States and safeguards (every interface)

- [ ] The empty state, the no-results state, and every error state named in the spec have friendly text and a next action.
- [ ] Destructive actions (delete, reset, or starting over in a way that discards data) need confirmation or offer undo (U4), or the spec records why not.

## How to verify

Prefer running checks: a walkthrough by the human (ask them to report observations), an inspection of the rendered HTML or a captured terminal session, or an automated tool if one is already in `technology.md`. Record what was **actually** checked. Anything not checked is written as `Not checked`.

## Validation checklist

- [ ] The checklist used matches the App Profile's user interface.
- [ ] Every item has Pass, Fail, or Not checked, with evidence (an observation, a file and line, or a tool output).
- [ ] Every Fail became a finding with severity and a proposed fix.
- [ ] Interaction results come from a real walkthrough (the human's or an automated one), not from reading code.

## Common errors

| Error | Correct approach |
|---|---|
| Treating a placeholder as a label | Add `<label for>` or `aria-label` |
| `<div onclick>` used as a button | Use `<button>` |
| An error shown only in red | Add text and link it with `aria-describedby` (web), or print a text message (terminal) |
| A terminal app that crashes with a traceback on Ctrl+C | Catch the interrupt and exit with a message |
| Marking interaction checks "Pass" after reading code only | Mark them `Not checked` until someone walks through |
| Applying the web checklist to a CLI or library | Pick the checklist from the App Profile |
