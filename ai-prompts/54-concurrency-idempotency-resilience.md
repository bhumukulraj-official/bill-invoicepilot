# 54 — Concurrency, idempotency and resilience tests · InvoicePilot

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `35`, `51`.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (State, money and reconciliation checks), `docs/architecture/ARCHITECTURE.md` (State flow and invariants), `docs/architecture/INTEGRATION_CONTRACT_PAYMENT.md` (Idempotency, Failure, Retry), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S6, §S7, §S5), `_state/PROGRESS.md`
**Anchor:** `51` fixtures and fake provider.
**Gate:** IP-02, IP-04, IP-05 approved values (already needed by `21`–`32`).
**Human inputs needed:** none
**Produces:** deterministic race, replay and failure tests. Protected files: none.

## Role
A senior engineer proving that races and retries cannot duplicate numbers, receipts, links or PDFs.

## Context
- The docs name these rules: unique sequential number per sequence with version/transaction guards on numbering and receipt mutations; duplicate payment callbacks and receipts use the provider reference and cannot double-count; replay the same provider callback and submit the same receipt twice and expect one logical receipt; provider timeout after acceptance must not duplicate; failed PDF/link leaves the invoice `issued` and retryable (`docs/architecture/ARCHITECTURE.md`, `docs/engineering/TESTING_STRATEGY.md`).
- Cases: IP-X-04 (replay and double submit), IP-X-09 (concurrency), IP-F2-F (numbering conflict consumes nothing), IP-F4-F (duplicate reference), IP-F3-F (timeout after acceptance).
- Tools available by design: injected clock and ID source, idempotency keys, `Invoice.version`, unique `providerReference` and `providerEventId`, job claim with row locks.
- Money invariant: received + TDS + adjustments never exceeds the total after any interleaving.

## Task
Write tests that run real concurrent database transactions: N parallel issues for one sequence give N distinct numbers in the approved gap policy and none consumed by a failed attempt; parallel receipts against one invoice never exceed the outstanding amount and exactly one of two identical reference receipts persists; two workers and a manual retry never create two links or two PDFs for one request; the same callback delivered concurrently and sequentially persists one `ProviderEvent` and one `Receipt`; a provider that accepts the link request then times out leads to one link after retry (fake returns the existing reference on a repeated idempotency key); reconnect and restart: a worker killed mid-job lets the job be reclaimed once; clock jumps do not reorder backoff; a stale `Invoice.version` write returns 409 and leaves data unchanged. Make the schedules deterministic with barriers, not sleeps.

## Process
1. **Explore (read-only):** read the services, job claim logic and existing integration tests.
2. **Plan:** at most 6 bullets: races to stage, barriers, fixtures, risks.
3. **Tests first:** write each race test, confirm it would fail with the guard removed (temporarily disable the lock or constraint locally, then revert).
4. **Implement:** test helpers only. Report any real race as a finding; fix in a separate bug-fix stage via `90`.
5. **Verify:** format, lint, typecheck, run the suite 10 times.
6. **Self-review the diff:** remove sleeps and randomised timing.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: behaviour-named tests with case IDs, small barrier helpers.
- Standards: `02-STANDARDS.md §S6` (idempotency, version guard, transactions, constraints), §S7 (deterministic clock and IDs, no sleeps, order-independent), §S5 (bounded retries).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions to get green, no deleted tests or reduced assertion counts. A flaky test is a bug: fix it or quarantine with an issue ID and owner.
- Do not build features or change locking strategy here.
- No new dependency unless planned.
- Never edit, skip or weaken an existing test.
- Real PostgreSQL only; the fake touches only the provider HTTP boundary.
- Synthetic data only.

## Acceptance (done means)
- [ ] IP-X-09: concurrent issues and receipts behave as approved
- [ ] IP-X-04: replayed callbacks and double-submitted receipts yield one receipt and no double-counted paid amount
- [ ] IP-F2-F numbering conflict consumes no number; IP-F4-F duplicate reference rejected under concurrency
- [ ] IP-F3-F provider timeout after acceptance yields one link after retry
- [ ] Worker crash reclaim and stale version 409 verified
- [ ] 10 consecutive runs pass; format, lint, typecheck, audit pass
- [ ] Diff contains only tests and helpers
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: the barrier helpers and any finding about a real race. Propose `test: add concurrency and replay tests for numbering and receipts` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A race is found that needs a design change · the approved gap policy is unclear · a scenario cannot be made deterministic without sleeps.
