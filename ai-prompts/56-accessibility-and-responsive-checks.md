# 56 — Accessibility and responsive checks · InvoicePilot

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `38`, `52`.
**Attach / @-reference:** `docs/product/PRD.md` (Non-functional baseline), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S4), `_state/PROGRESS.md`
**Anchor:** the UI tests from `38` and E2E helpers from `52`.
**Gate:** none
**Human inputs needed:** a human performs the manual keyboard and zoom pass or confirms the recorded steps
**Produces:** automated accessibility test runs, a recorded manual-pass checklist in `docs/engineering/TEST_EVIDENCE.md` (an "Accessibility" section; create the file with only that section if `55` has not run yet, and `55` completes it), and minimal UI fixes for violations. Protected files: none.

## Role
A senior frontend engineer proving the operator screens and the customer's invoice view meet WCAG 2.2 AA on a small phone.

## Context
- Key screens: login, business profile and customers, tax config approval, invoice list, invoice draft editor, issue confirmation, invoice detail (PDF, link, receipts, TDS, void), failed artifact retry, operator job-failure view, customer shared invoice.
- PRD baseline: keyboard-accessible controls, mobile-readable primary screens, empty/loading/error states.
- Status values must be readable without colour: draft, issued, partially paid, paid, void, failed.
- Wide line-item tables must scroll inside their own container at 320 px, per `02-STANDARDS.md §S4`.
- Buyers use mid-range Android phones on slow networks.

## Task
Run the automated accessibility engine (axe-core or the plan's tool) against every key screen in each important state (empty, error, populated, failed). Fix violations with the smallest change. Perform and record a keyboard-only pass of J1 from `52` (focus order, visible focus, no trap, dialogs return focus, errors announced) and a check at 320 px width and 200% zoom (no two-dimensional scrolling outside the table container). Check contrast of status badges and error text numerically, record the numbers. Record command, tool version, date, screen, result.

## Process
1. **Explore (read-only):** read the screens, UI tests and any existing a11y tests.
2. **Plan:** at most 6 bullets: screens and states, tool, manual pass steps, risks.
3. **Tests first:** add an automated accessibility test per key screen/state; run and keep failures as the fix list. Show failures first.
4. **Implement:** minimal UI fixes only.
5. **Verify:** format, lint, typecheck, accessibility tests and UI tests; repeat the manual steps.
6. **Self-review the diff:** remove styling changes unrelated to a violation.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: semantic HTML first, ARIA only where HTML cannot do it, no new component libraries.
- Standards: `02-STANDARDS.md §S4` (keyboard, focus, contrast 4.5:1 and 3:1, labels, error text, live regions, 24×24 targets, reflow 320 px and 200%, reduced motion).
- Anti-cheating: do not disable rules, add axe exclusions without a recorded reason, skip screens, or weaken tests to pass.
- Do not build: new features, redesigns, theme systems.
- No new dependency unless planned (the accessibility tool is named in the plan).
- Never edit, skip or weaken existing tests.
- Evidence contains no real customer, GSTIN or invoice data.

## Acceptance (done means)
- [ ] Zero serious or critical automated violations on every key screen and state; any exclusion has a written reason
- [ ] Keyboard-only pass recorded for J1 with results
- [ ] 320 px and 200% zoom pass recorded; table scrolls only inside its container
- [ ] Contrast numbers recorded for status badges, errors and primary buttons
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Evidence added to `docs/engineering/TEST_EVIDENCE.md` Accessibility section with commands and dates
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs supported (none own; supports IP-F1-F … IP-F4-F error states), (4) new dependencies, (5) assumptions made, (6) open questions, (7) human review focus: the manual pass notes and any rule exclusion. Propose `test(a11y): add axe runs and fix key screen violations` and a PR description (summary, test plan, accessibility evidence, AI-assistance record).

## Stop and ask if
A fix would change the approved wording or layout contract · a violation needs a design decision · the manual pass cannot be completed.
