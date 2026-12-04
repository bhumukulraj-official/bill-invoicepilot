# 32 — Payments: reconciliation from verified callbacks · InvoicePilot

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `30-integration-payment-link.md` and `23-feature-F4.md`. `ProviderEvent` rows are persisted and the `reconcile` and receipt services exist.
**Attach / @-reference:** `docs/architecture/INTEGRATION_CONTRACT_PAYMENT.md`, `docs/architecture/ADR.md` (ADR-004), `docs/product/PILOT_SPEC.md` §2 (F3, F4), `docs/engineering/TESTING_STRATEGY.md` (replay, IP-F4), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S6, §S10), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** `23` receipt service and tests; `30` webhook intake.
**Gate:** IP-03 (amount/currency, G12), IP-04 (reconciliation, duplicate reference), IP-05 (adjustments, paid/void rules).
**Human inputs needed:** approved reconciliation rule for a callback (full vs partial amounts) and what happens to an amount that does not match
**Produces:** callback processor that turns a verified `ProviderEvent` into a `Receipt` and status change, mismatch handling, tests. Protected files: none.

## Role
A senior engineer making payment callbacks update invoice state exactly once and never falsely.

## Context
- Reconcile receipts only against the issued invoice amount and currency and the approved TDS/adjustment rule (ADR-004).
- The worker may create a `Receipt` from a verified callback; it cannot enter TDS, void or change tax config (`docs/product/PILOT_SPEC.md` Roles).
- Duplicate callbacks, replays and retried deliveries use the provider reference and cannot create a second `Receipt` or double-count (`docs/engineering/TESTING_STRATEGY.md`).
- Failure: amount/currency mismatch, unknown invoice reference or timeout leaves the invoice unpaid and retryable, with a visible reason for the operator. No false paid status.
- Manual receipt entry remains labelled manual and must never look like provider evidence.
- Amount and currency come from the issued snapshot, never from the callback alone.
- Callback payloads can include payer data; keep only the provider reference, amount, currency, status and event ID in `Receipt`.
- Payment events processed after a void: record, do not change the voided invoice, flag for the operator (approved treatment from IP-05).

## Task
Implement the processor invoked by the worker for each unprocessed `ProviderEvent`: load the invoice by the invoice reference, check business scope, compare amount and currency with the snapshot and outstanding, create `Receipt` through the `23` service with the provider reference, update status via the shared transition table, mark the event `processedAt`, append `AuditEntry`. On mismatch or unknown reference: no receipt, event marked as needing review, operator-visible reason. Make the whole step idempotent. Cases: IP-X-04 (replay), IP-X-10 (mismatch), IP-F4-F (duplicate reference), IP-F4-P (provider-reported partial and full payment), IP-X-11.

## Process
1. **Explore (read-only):** read attached docs, the `23` services, `30` intake and the job approach.
2. **Plan:** at most 6 bullets: processor flow, transaction scope, mismatch states, tests, risks. Stop if a gate is open.
3. **Tests first:** failing tests: a verified full-payment event creates one receipt and moves the invoice to paid; a partial event moves it to `partially_paid`; replaying the same event or reference twice leaves one receipt and an unchanged total; amount or currency mismatch creates no receipt and marks review; unknown invoice reference creates nothing; a callback for another business's invoice is ignored; worker cannot enter TDS; a failure mid-processing is retried safely. Run red.
4. **Implement:** smallest passing change.
5. **Verify:** format, lint, typecheck, unit, integration, audit.
6. **Self-review the diff:** remove unneeded abstractions.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one processor function, reuse the `23` services, no new framework.
- Standards: `02-STANDARDS.md §S10` (server-side amount, verify amount/currency/reference, idempotent processing, no refunds), §S6 (transaction, unique constraints, version guard), §S1 V2 L2 business logic and V16 (reconciliation mismatch is a security event).
- Do not build: refunds, partial refund reversal, payouts, automatic TDS, auto-matching by amount alone without a reference, bank statement import, notifications.
- No new dependency unless planned.
- Never edit or weaken existing tests.
- Never mark paid without verified provider evidence; manual entry stays manual.
- No raw payer data stored or logged.

## Acceptance (done means)
- [ ] IP-X-04: the same callback replayed (and the same reference submitted twice) yields one receipt and no double-counted paid amount
- [ ] IP-X-10: amount/currency mismatch leaves the invoice unpaid, no receipt, reason visible to the operator
- [ ] IP-F4-F: duplicate provider reference rejected without changing the invoice
- [ ] IP-F4-P: provider-reported partial then full payment reaches `partially_paid` then paid with receipt evidence
- [ ] IP-X-11: processing and mismatches audited
- [ ] Format, lint, typecheck, tests and audit pass; standards S10 checks pass
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: mismatch handling, transaction scope, idempotency. Propose `feat(payments): reconcile verified callbacks into receipts` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
IP-03, IP-04 or IP-05 is open · the rule for amounts not matching the outstanding balance is unapproved · a requirement implies refunds or auto-matching without a reference · processing would need live credentials.
