# 51 — Integration tests · InvoicePilot

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `50-unit-test-gap-pass.md`.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/architecture/INTEGRATION_CONTRACT_PAYMENT.md`, `docs/architecture/ARCHITECTURE.md` (invariants), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7, §S6), `_state/PROGRESS.md`
**Anchor:** existing integration tests from `20`–`23`.
**Gate:** none new
**Human inputs needed:** a disposable PostgreSQL available locally and in CI (from `12`/`13`)
**Produces:** integration tests and shared fixture builders; fake provider server at the HTTP boundary. Protected files: none (existing tests add-only).

## Role
A senior engineer proving that services, route handlers and the real database work together for every F1–F4 rule.

## Context
- Real PostgreSQL in a disposable schema or container; real handlers and services; fake only the payment-provider HTTP boundary, the clock, ID/random sources and a failing PDF store where a test needs it.
- Contract tests use synthetic payloads modelled on the chosen provider's documented shapes (`docs/architecture/INTEGRATION_CONTRACT_PAYMENT.md`).
- Cases owned here (re-proof of lower layers): IP-X-03 (100x integrity PDF and receipt), IP-X-05 (snapshot immutable, void keeps evidence), IP-X-10 (callback mismatch), plus integration halves of IP-F1…F4.
- Database invariants to prove: unique invoice number, unique `providerReference`, unique `providerEventId`, cross-business foreign keys refused, immutable issued snapshot, rollback consumes no number.
- Rule from `docs/architecture/ARCHITECTURE.md`: a provider failure leaves visible retryable state and never a false paid status.

## Task
Add integration tests for: F1 profile and approval flows; F2 issue (number, snapshot, totals, stale config 409, rollback consumes nothing); F3 request PDF and link with fake provider success, timeout, 5xx and permanent 4xx; F4 receipt and TDS (over-receipt, bad TDS, duplicate reference, failed save leaves invoice unchanged); void with evidence kept; callback processing end to end from signed request to receipt; amount/currency mismatch; every constraint above hit directly in SQL. Use fixture builders with synthetic business, customers and one approved tax profile. Tests run in any order and in parallel-safe schemas.

## Process
1. **Explore (read-only):** read existing integration tests and the fixture helpers.
2. **Plan:** at most 6 bullets: scenarios added, fixture builders, fake provider design, risks.
3. **Tests first:** this stage is tests. For each new test confirm it fails when the guarded behaviour is removed.
4. **Implement:** fixtures and the fake provider server only.
5. **Verify:** format, lint, typecheck, run the integration suite twice, shuffled order.
6. **Self-review the diff:** remove overlap with unit tests and the later e2e journeys.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: behaviour-named tests with case IDs, small helpers, no snapshot-everything.
- Standards: `02-STANDARDS.md §S7` (real database, fakes only at boundaries, deterministic clock, no sleeps), §S6 (constraints proven in the database), §S1 V8 (cross-business).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, with readable failure messages.
- Do not build or change production code; report bugs separately.
- No new dependency unless planned.
- Never edit, skip or weaken an existing test.
- Synthetic data only; the fake provider never contains real keys or payer data.
- Do not duplicate E2E journeys; those are `52`.

## Acceptance (done means)
- [ ] IP-X-03, IP-X-05, IP-X-10 pass at integration level
- [ ] Integration halves of IP-F1-P/F, IP-F2-P/F, IP-F3-P/F, IP-F4-P/F pass and carry their IDs
- [ ] Every database invariant listed above is proven by a test that hits it
- [ ] Suite is order-independent and passes twice in shuffled order
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Diff contains only tests, fixtures and the fake provider
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: the fake provider, tests on immutability and reconciliation. Propose `test: add integration tests for invoice, receipt and callback flows` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A test reveals a doc contradiction · the real database cannot be isolated safely · a scenario needs real provider credentials.
