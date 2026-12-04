# 57 — Performance smoke · InvoicePilot

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `51`, `56`. A staging-like environment (local or `70`) with synthetic data.
**Attach / @-reference:** `docs/product/PRD.md` (Non-functional baseline: one business, no SLA sold), `docs/operations/DEPLOYMENT.md` (§Monitoring), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S12, §S6), `_state/PLAN.md`
**Anchor:** none
**Gate:** none
**Human inputs needed:** none
**Produces:** a "Performance smoke" section in `docs/engineering/TEST_EVIDENCE.md` (create the file with only that section if `55` has not run yet), small query or index fixes if a plan shows a scan, a small load smoke script. Protected files: new migration only if an index is missing (never edit an applied one).

## Role
A senior engineer checking that a one-operator invoicing app is fast enough on a phone, without building for scale the docs exclude.

## Context
- The product sells no availability, response-time or recovery SLA (`docs/product/PRD.md`). Baseline workload is one business, one operator, a few hundred invoices.
- Defaults to measure only as smoke targets (`02-STANDARDS.md §S12`): mobile LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1; API p95 under 500 ms on staging.
- Hot queries: invoice list by business and status; sequence row lock during issue; receipt lookup by `providerReference`; `ProviderEvent` lookup by `providerEventId`; job claim query; audit read.
- Heavy work: PDF rendering in the worker, not in a request.
- Provider calls are faked in smoke; never hit the provider with load.
- Monitoring concerns from the docs: numbering conflicts, PDF failures, storage growth, backup age.

## Task
Seed synthetic data for one business (for example a few hundred invoices with lines, receipts and events). Run `EXPLAIN (ANALYZE)` on every hot query and record plan and timing; add a missing index through a new migration only where a sequential scan is on a hot path. Check for N+1 in the invoice list and detail handlers by counting queries per request. Run a small load smoke (a few concurrent operator-like sessions for a short time, plus a burst of callbacks to the fake webhook) and record p50/p95. Measure web vitals for the invoice list, invoice detail and customer view on a throttled mid-range mobile profile. Record commands and numbers.

## Process
1. **Explore (read-only):** read the hot-path code and the schema indexes.
2. **Plan:** at most 6 bullets: queries to plan, load shape, vitals method, risks.
3. **Tests first:** add a test that fails if the invoice list handler issues more than a fixed number of queries for N rows (guards N+1).
4. **Implement:** minimal fixes only (index migration, query batching).
5. **Verify:** format, lint, typecheck, tests, audit; re-run the measurements after each fix.
6. **Self-review the diff:** remove optimisations that were not backed by a measured problem.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: measure before changing, smallest fix, no caching layers.
- Standards: `02-STANDARDS.md §S12` (targets are smoke goals, simplest mechanism first), §S6 (index every foreign key and hot lookup, paginate with a hard limit).
- Do not build: caching systems, queues, CDNs, read replicas, scale-out designs, a metrics platform.
- No new dependency unless planned (a load tool only if named).
- Never edit, skip or weaken existing tests; never edit an applied migration.
- Synthetic data only; never point load at the provider or a shared environment.
- Do not present smoke numbers as an SLA or as production performance.

## Acceptance (done means)
- [ ] `EXPLAIN` recorded for all hot queries; no hot-path sequential scan left unexplained
- [ ] No N+1 on list and detail handlers (test in place)
- [ ] Load smoke and web-vitals numbers recorded with commands, data size and environment
- [ ] Any miss against the smoke targets listed with cause and owner, not hidden
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Diff contains only measured fixes and evidence
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results with numbers, (3) case IDs supported (none own), (4) new dependencies, (5) assumptions made, (6) open questions, (7) human review focus: any new migration and any target miss. Propose `perf: add indexes and n+1 guard from measured plans` (or `test:` if no code changed) and a PR description (summary, measurements, security/privacy impact, AI-assistance record).

## Stop and ask if
A fix needs an architecture change · a target is missed by a large factor · the load run would hit a shared or live environment.
