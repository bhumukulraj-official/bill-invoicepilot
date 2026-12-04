# 50 — Unit test gap pass · InvoicePilot

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `20`–`23` and `30`–`35` merged and green.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md` §2 (State and action rules), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7, §S2 test integrity), `_state/PROGRESS.md`, coverage report output
**Anchor:** the F1 test files in `_state/PROGRESS.md`.
**Gate:** none new. Tests use only values already approved in `_state/SPEC-LOCK.md` (IP-01, IP-02, IP-05).
**Human inputs needed:** the accountant's hand-computed examples for totals, rounding and TDS (if not yet supplied in `21`/`23`)
**Produces:** additional unit tests only. No production code unless a failing test exposes a real bug, which you report and fix in a separate commit. Protected files: none (existing tests are add-only).

## Role
A senior test engineer finding untested domain logic in a money-handling invoicing app.

## Context
- Pure domain modules to cover branch by branch: totals and rounding, tax inclusive/exclusive, number format, transition table, reconcile, TDS bounds, GSTIN validator, snapshot builder, PDF document model, retry/backoff calculation, signature verification, redaction.
- Transition table from `docs/product/PILOT_SPEC.md`: `draft → issued → partially_paid → paid_or_void`; void; failed PDF/link leaves `issued`; duplicate callbacks cannot double-count.
- `docs/engineering/TESTING_STRATEGY.md` asks for minor-unit rounding, tax-inclusive/exclusive, zero/negative lines if allowed, TDS boundary and a 100x minor-unit integrity check.
- Cases: IP-X-01 (every legal and illegal transition), IP-X-02 (rounding and TDS boundary), plus unit halves of IP-F1…F4.
- Coverage is a map of gaps, not a target.

## Task
Run the coverage report, list untested branches in the pure modules above, and add unit tests for them from the docs. Build a full transition matrix (every state × every action: allowed or rejected with the right error). Add property-based tests if the stack supports them: for any accepted sequence of receipts and TDS entries the paid amount never exceeds the total; totals equal the sum of lines under the approved rounding; rounding is stable under line reordering. Report any production bug found with its failing test.

## Process
1. **Explore (read-only):** read the modules, existing tests and the coverage output.
2. **Plan:** at most 6 bullets: gaps found, tests to add, risks.
3. **Tests first:** this stage is tests. Each new test must fail when its target logic is broken (check by temporarily inverting the condition locally, then revert).
4. **Implement:** none, except a separate fix commit for a genuine bug.
5. **Verify:** format, lint, typecheck, full unit suite, coverage re-run.
6. **Self-review the diff:** remove duplicate tests and any assertion that restates the implementation.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: names state behaviour and embed case IDs, arrange–act–assert, small fixture builders.
- Standards: `02-STANDARDS.md §S7` (every transition, property-based where possible, deterministic clock and IDs), §S2 test integrity.
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions to get green, no deleted tests or reduced assertion counts. Tests assert behaviour, not implementation details, with readable failure messages.
- Do not build features, refactor production code or loosen validation.
- No new dependency unless planned (the property-testing library only if named).
- Never edit, skip or weaken an existing test.
- Expected money values come from the accountant's examples or independent arithmetic written in the test.
- Tests use synthetic data only.

## Acceptance (done means)
- [ ] Every branch of totals, rounding, transitions, reconcile, TDS bounds, GSTIN validator and backoff calculation is exercised
- [ ] IP-X-01 full transition matrix passes; IP-X-02 rounding and TDS boundary cases pass
- [ ] Property-based tests (if supported) pass over generated sequences
- [ ] Format, lint, typecheck, tests and audit pass; coverage gaps listed with reasons
- [ ] Diff adds tests only (plus a separate bug-fix commit if any)
- [ ] `_state/PROGRESS.md` updated (IP-X-01, IP-X-02 status `PASS` only after the evidence run in `55`)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions made, (6) open questions, (7) human review focus: new tests on money and transitions, any bug found. Propose `test: add unit coverage for money, transitions and reconcile` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A test needs an approved value that is not in `_state/SPEC-LOCK.md` · a failing test shows a spec ambiguity rather than a bug · fixing a bug would change behaviour the docs define.
