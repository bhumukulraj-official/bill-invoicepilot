# 52 — E2E acceptance journeys · InvoicePilot

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `38`, `51`. The UI, worker and a fake provider run together locally.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md` §2, `docs/product/PRD.md` (Acceptance and success evidence), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7), `_state/PROGRESS.md`
**Anchor:** `51` fixtures and fake provider.
**Gate:** IP-08 (approved synthetic invoice/payment fixtures and acceptance signatory) before the run is recorded as acceptance evidence. The tests may be written earlier with approved-style synthetic fixtures.
**Human inputs needed:** IP-08 fixtures; approval that the fixtures are synthetic
**Produces:** a small E2E suite (browser-driven) and its fixtures. Protected files: CI workflow only if the plan says E2E runs in CI.

## Role
A senior engineer writing the smallest set of end-to-end tests that prove the three critical InvoicePilot journeys.

## Context
- Pyramid rule (`02-STANDARDS.md §S7`): E2E only for critical journeys; cases proven lower stay lower.
- **J1 happy path:** operator saves profile, customer and an approved tax config (IP-F1-P) → issues a numbered invoice (IP-F2-P) → requests PDF and payment link (IP-F3-P) → a signed fake-provider callback arrives → receipt and user-entered TDS reconcile and status becomes paid (IP-F4-P). Hand-check the totals against an approved example.
- **J2 provider failure:** link creation fails (fake timeout), screen shows `failed` and retry, the invoice stays `issued`, retry succeeds, no false paid status (IP-F3-F).
- **J3 permission:** anonymous and customer cannot open operator pages or another invoice; the customer with a share token sees only the issued invoice and link (IP-F1-F, IP-F3-F, IP-F4-F subset).
- PRD acceptance wants one normal, one invalid input, one permission failure and one provider failure before go-live; J1, an invalid GSTIN step inside J1's setup, J3 and J2 give those.
- Test data is synthetic. Provider mode is the fake; record it as `fake`, not `test-mode`.

## Task
Write three browser-driven tests, `J1`, `J2`, `J3`, with names that embed the case IDs. Run the real app, worker and database with the fake provider. Add an invalid-GSTIN step to J1 setup for the error state. Each test asserts visible outcomes (number, totals, PDF link present, status text, retry control, denial) not implementation details. Keep the suite small and deterministic: no sleeps, wait on observable state, injected clock where time matters.

## Process
1. **Explore (read-only):** read UI, fixtures and the fake provider from `51`.
2. **Plan:** at most 6 bullets: journeys, fixtures, how callbacks are triggered, risks.
3. **Tests first:** write the three tests against the running app; confirm each fails when its guarded behaviour is removed.
4. **Implement:** only test support code.
5. **Verify:** format, lint, typecheck, run the E2E suite three times; fix flakiness by waiting on state, not time.
6. **Self-review the diff:** remove anything a unit or integration test already proves.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: behaviour-named tests with IDs, shared page helpers, no deep selectors tied to CSS.
- Standards: `02-STANDARDS.md §S7` (small E2E set, deterministic), §S4 (use accessible roles and labels as selectors, which doubles as a check).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions to get green, no deleted tests or reduced assertion counts.
- Do not build: extra journeys, load tests, visual regression suites.
- No new dependency unless planned (the E2E tool is named in `_state/PLAN.md`).
- Never edit, skip or weaken an existing test.
- No real provider, keys, GSTINs or customer data.
- Do not record a fake-provider run as provider test-mode evidence.

## Acceptance (done means)
- [ ] J1 passes: IP-F1-P, IP-F2-P, IP-F3-P, IP-F4-P across the UI, with the invalid-GSTIN error step
- [ ] J2 passes: IP-F3-F, failed link retryable, invoice stays `issued`, no false paid
- [ ] J3 passes: anonymous and customer denied; token view limited to the issued invoice
- [ ] Three consecutive runs pass without retries
- [ ] Format, lint, typecheck and audit pass
- [ ] Diff contains only E2E tests and support
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions made, (6) open questions, (7) human review focus: the callback trigger in tests and the permission journey. Propose `test(e2e): add invoice issue, failure and permission journeys` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
IP-08 fixtures are missing and the run would be used as acceptance evidence · a journey would need real provider access · the E2E tool is not in the plan.
