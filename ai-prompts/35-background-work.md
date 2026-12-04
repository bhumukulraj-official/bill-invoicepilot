# 35 — Background work: worker, jobs, retries · InvoicePilot

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `22`, `30`, `32`, `33`. Job producers (PDF render, link create, callback processing, retention selection) exist as plain functions.
**Attach / @-reference:** `docs/architecture/ADR.md` (ADR-004), `docs/architecture/ARCHITECTURE.md` (modules, data flow), `docs/operations/DEPLOYMENT.md` (§Proposed commands, §Monitoring), `docs/architecture/INTEGRATION_CONTRACT_PAYMENT.md` (Retry), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S5, §S6, §S12), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the producer functions from `22`, `32`, `33`; the F1 golden example for tests.
**Gate:** IP-04 (retry and permanent-failure behaviour); G9 (job source). Both APPROVED or approved assumption in SPEC-LOCK.
**Human inputs needed:** approved retry numbers (attempts, base delay, cap) and the operator alert channel (`docs/operations/DEPLOYMENT.md` monitoring)
**Produces:** worker entry for `npm run worker`, a Postgres-backed job table (if approved), claim/retry/dead-letter logic, graceful shutdown, tests. Protected files: `package.json` script `worker` if not already present from `12`.

## Role
A senior engineer making PDF, payment-link and callback work retryable and visible without adding infrastructure.

## Context
- ADR-004: PDF rendering and link creation are retryable jobs/actions with explicit status; provider outages leave visible retryable artifacts and no false paid status; the operator reviews permanent failures.
- Invoice issue and receipt writes are synchronous and transactional; only PDF, link and callback processing run in the worker (`docs/architecture/ARCHITECTURE.md`).
- Contract retry: bounded backoff for transient failures; permanent failures stop for operator review.
- The worker is a process with a service context. It cannot change tax config, issue, void or enter TDS (`docs/product/PILOT_SPEC.md` Roles).
- Docs name no queue product. Simplest mechanism first (`02-STANDARDS.md §S12`): a job table polled by the worker, claimed with row locks, per assumption G9.
- Jobs: render PDF, create payment link, process `ProviderEvent`, select PDFs for retention (rule from `33`/`39`).
- Monitoring to support: PDF failures, link/callback errors, reconciliation mismatches (`docs/operations/DEPLOYMENT.md`). Alerts carry no invoice, customer or payment payloads.

## Task
Build the worker loop: claim one job at a time with `FOR UPDATE SKIP LOCKED` (or the approved equivalent), run the matching function, record success, transient failure (next attempt time via exponential backoff with jitter and a cap, from an injected clock and random source) or permanent failure (stops, appears in an operator view with a sanitised reason); a bounded attempts count; idempotent handlers so a retried job never duplicates a link, receipt or PDF; graceful shutdown on SIGTERM finishing the current job; startup validation of env; an operator-callable "retry" that re-queues a failed job. Cases: IP-F3-F (retryable, no false status), IP-X-04 (retry does not duplicate), IP-X-09 (two workers do not process one job twice), IP-X-11.

## Process
1. **Explore (read-only):** read attached docs, producers, schema and the `worker` script.
2. **Plan:** at most 6 bullets: job table, claim query, backoff numbers, permanent-failure rule, shutdown, risks. Stop if a gate is open.
3. **Tests first:** failing tests with a fake clock and fixed random: transient failure schedules the next attempt per the approved numbers and stops at the cap; permanent failure stops and is listed; two workers never run the same job; a crashed worker's job is reclaimed after a visibility timeout; retry of a link job after provider timeout does not create two links; shutdown finishes the in-flight job. Run red.
4. **Implement:** smallest passing change.
5. **Verify:** format, lint, typecheck, tests, audit; start and stop the real worker once.
6. **Self-review the diff:** remove any generic queue abstraction.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one worker module, handlers are existing plain functions, no job framework.
- Standards: `02-STANDARDS.md §S5` (timeouts, jittered back-off with cap, stateless process, graceful shutdown, no false success), §S6 (idempotency keys, transactions), §S12 (simplest mechanism), §S1 V16 (security events, no payloads in alerts).
- Do not build: Redis or any external queue, cron scheduling of business actions, a generic admin dashboard, reminder emails/SMS, automatic dunning, anything that issues or voids invoices.
- No new dependency unless planned (the plan must justify any queue library over a table).
- Never edit or weaken existing tests.
- Job payloads hold IDs only, never customer or provider data.

## Acceptance (done means)
- [ ] IP-F3-F: PDF or link failure becomes a visible retryable job state; the invoice stays `issued`; no false status
- [ ] IP-X-04: retries never duplicate a link, receipt or PDF
- [ ] IP-X-09: concurrent workers process each job once
- [ ] Permanent failure stops after the approved cap and shows a sanitised reason to the operator
- [ ] Worker starts, processes and shuts down gracefully
- [ ] IP-X-11: failures and manual retries audited
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: claim query, backoff, idempotency of handlers, shutdown. Propose `feat(worker): add retryable jobs for pdf, links and callbacks` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
IP-04 retry numbers are unapproved · G9 is unapproved · a handler would need credentials the worker should not hold · a requirement implies scheduled business actions or an external queue.
