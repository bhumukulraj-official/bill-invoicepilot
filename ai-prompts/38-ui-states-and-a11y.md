# 38 — UI states, forms and accessibility · InvoicePilot

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `20`–`23`, `30`–`35`. Services and handlers for F1–F4 exist and pass their tests.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (empty, error, permission states for F1–F4), `docs/product/PRD.md` (Non-functional baseline), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S4, §S1 V3 frontend), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 form handling and tests; existing UI files once present.
**Gate:** IP-06 (approved wording for e-invoicing and tax statements), IP-03 (tax labels and PDF-visible wording). Both approved, or the screens show no compliance wording at all.
**Human inputs needed:** approved labels and disclaimers; a real phone or emulator width for the manual check
**Produces:** operator screens, the customer's shared invoice view, shared state components, form error handling, UI tests. Protected files: none.

## Role
A senior frontend engineer making a Next.js operator app and a one-page customer view usable on a low-end phone and with a keyboard.

## Context
- Screens implied by F1–F4: business profile and customers with tax config and approval; invoice list and draft editor with lines and totals; issue action; invoice detail with PDF, payment link, receipts and TDS, outstanding amount and status; failed artifact/link with retry; void with reason; operator job-failure view (`35`); customer shared invoice view with payment link.
- Required states from the docs: empty (create action; no invoice shows create; no receipts shows outstanding and no paid status), loading, error with preserved values and field errors, permission failure, asynchronous queued/failed/retry, never an incorrect success message (`docs/product/PRD.md`).
- Status is never colour-only: draft, issued, partially paid, paid, void, failed.
- TDS values are shown with the label "user-entered, unverified" every time.
- No claim of certified GST compliance, automatic TDS correctness or government IRN anywhere; e-invoicing wording only as approved in IP-06.
- Amounts display from minor units in INR formatting with `en-IN` grouping; times in `Asia/Kolkata`; invoice date as a calendar date.
- Buyer devices are mid-range Indian phones on slow networks (`02-STANDARDS.md §S4`).

## Task
Build the screens and states above using the existing handlers. Every form preserves entered values on error and shows field-level text errors linked to the field; issue, void and receipt actions confirm and show a status announcement in a live region; async artifacts show queued/failed/retry; wide line-item tables scroll inside their own container; the customer view shows only the issued snapshot summary, PDF download and the payment link. Components for loading, empty, error and denied states are shared. Include `prefers-reduced-motion` handling. Cases supported: IP-F1-F, IP-F2-F, IP-F3-F, IP-F4-F (visible error states). Accessibility evidence is produced in `56`.

## Process
1. **Explore (read-only):** read attached docs, handlers and UI conventions from F1.
2. **Plan:** at most 6 bullets: screen list, shared state components, form pattern, risks. Stop if wording gates are open.
3. **Tests first:** component or UI tests for each state: empty profile shows the create action and issue is disabled with the reason; invalid GSTIN keeps values and shows the field error; failed link shows retry and no paid label; TDS label present; denied user sees a permission state; status text accompanies every colour. Run red.
4. **Implement:** smallest passing change.
5. **Verify:** format, lint, typecheck, tests, build, audit; run the app and walk each screen at 320 px width and by keyboard.
6. **Self-review the diff:** remove unused components and styles.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: semantic HTML, small components, domain wording, no decoration libraries.
- Standards: `02-STANDARDS.md §S4` (keyboard, focus visible, 4.5:1 and 3:1 contrast, labels, errors in text, live regions, 24×24 targets, reflow at 320 px and 200% zoom, reduced motion, paste allowed in login), §S1 V3 (output encoding, no secrets in the bundle, CSP-compatible).
- Do not build: a marketing site, a dashboard of analytics, dark-mode themes, multi-language, customer accounts, an invoice list for customers, charts, drag-only interactions.
- No new dependency unless planned (a UI kit or form library only if the plan names it).
- Never edit or weaken existing tests.
- Client-exposed env prefixes hold non-secrets only.
- Do not show provider references, GSTIN or customer address in the browser except where the screen is the operator's or the customer's own invoice.

## Acceptance (done means)
- [ ] Every F1–F4 empty, loading, error, permission and async state renders as the docs describe
- [ ] Errors keep entered values; failed link or PDF never shows a paid or success state
- [ ] TDS label and "no compliance claim" wording checked in every screen that shows them
- [ ] Keyboard-only walk-through and 320 px check done; results noted for `56`
- [ ] Format, lint, typecheck, tests, build and audit pass
- [ ] Standards checks: S4 items above; S1 V3 no secret in the client bundle
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs supported, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: all customer-visible wording, the shared invoice view, TDS labelling. Propose `feat(ui): add operator and customer screens with states` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
IP-06 or IP-03 wording is not approved and a screen needs it · a design choice would add a feature outside F1–F4 · a screen would expose customer or tax data to a non-owner.
