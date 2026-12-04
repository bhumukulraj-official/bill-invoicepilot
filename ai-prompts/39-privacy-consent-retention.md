# 39 — Privacy, consent and retention hooks · InvoicePilot

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `20`–`23`, `33`, `35`. Customer, invoice and PDF data and the worker exist.
**Attach / @-reference:** `docs/product/PRD.md` (Users; consent "confirmed at kickoff"), `docs/operations/DEPLOYMENT.md` (§Backups, retention, §Incident runbook), `docs/handover/HANDOVER.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S1 V14), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 customer service and tests.
**Gate:** retention and erasure rule (G8, C1: owner and counsel); consent/notice need (C3: owner decision in SPEC-LOCK Q6/Q7); IP-08 only for fixtures. Nothing here may be built from a default.
**Human inputs needed:** written retention schedule for invoices, receipts, TDS, PDFs, audit entries and backups; written answer on whether a notice or consent record is required for customer data; grievance contact if required
**Produces:** data inventory data-source, retention configuration and selection logic, customer view/correct function, a documented erasure-conflict handler, optional consent/notice records only if approved, tests. Protected files: none.

## Role
A senior engineer adding the technical hooks for privacy on a pilot that stores customer and tax data, without making legal claims.

## Context
- Personal and financial data held: business profile, `Customer` (name, GSTIN, address), invoice lines and totals, `Receipt`, `TDSRecord`, provider references, operator login, `AuditEntry`. No card or bank data.
- Processors to list: hosting, PostgreSQL, private PDF storage, the payment-link provider.
- DPDP core obligations are stated to commence on 13 May 2027 (`02-STANDARDS.md §S3`); counsel confirms applicability and the operator's role.
- Docs: "Exact permissions and consent are confirmed at kickoff"; no consent screen exists. Retention, deletion and access need written agreement (`docs/operations/DEPLOYMENT.md`). Backup retention baseline is seven daily copies.
- Conflict C1: erasure requests versus immutable issued snapshots and invoice/receipt retention. Immutability stays. The owner and counsel decide what may be erased or anonymised.
- Minors are not in scope. If minors' data appears, stop.
- Breach readiness needs audit and access logs that answer what, when, how many records, which data (`02-STANDARDS.md §S3`).

## Task
Implement only what the written answers allow: (1) a machine-readable data inventory (fields, purpose, location, who sees it) that `72` renders; (2) retention config and a selector that lists records past their approved retention, never deleting issued invoices, receipts or TDS unless the approved rule says so; (3) operator functions to view and correct a `Customer` (corrections do not alter existing issued snapshots); (4) an erasure-request handler that records the request and applies only the approved outcome (for example refuse with reason for customers who have issued invoices, anonymise customer fields not frozen in snapshots); (5) if and only if approved: notice version and consent records (who, purpose, notice version, timestamp, channel) with withdrawal as easy as giving consent and no pre-ticked boxes; (6) an audit query that can report what, when and how many for a given time window. Cases: IP-X-12 (retention honoured), IP-X-11, IP-F1-F (no data outside owner).

## Process
1. **Explore (read-only):** read attached docs, SPEC-LOCK answers, customer and invoice schema, `33` retention selection.
2. **Plan:** at most 6 bullets: what the written answers permit, what is deferred, schema changes (migration needed), risks. Stop if a gate is open.
3. **Tests first:** failing tests: records inside retention are never selected; issued invoices are never deleted by the retention job; correcting a customer leaves existing snapshots unchanged; an erasure request for a customer with issued invoices follows the approved outcome and writes an audit entry; consent withdrawal (if approved) stops the covered processing; the audit report counts events in a window without exposing personal data. Run red.
4. **Implement:** smallest passing change.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** remove anything the written answers did not require.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: small modules, domain names, no generic "privacy manager".
- Standards: `02-STANDARDS.md §S3` (inventory, notice and consent specifics if approved, rights, retention, safeguards, breach readiness), §S1 V14 (no personal data in logs, minimal exposure).
- Do not build: a consent screen or cookie banner not approved, erasure that deletes issued invoices or receipts, analytics or tracking, marketing messages, child-data flows, a DPO workflow, any claim that the product "is DPDP compliant".
- No new dependency unless planned.
- Never edit or weaken existing tests; adding a migration is allowed, editing an applied one is not.
- Statements about law are counsel's. Wording shown to users comes from the owner.
- No real personal data in fixtures.

## Acceptance (done means)
- [ ] Data inventory data-source exists and lists every personal and financial field with purpose and location
- [ ] IP-X-12: retention selector honours the configured days and never deletes issued invoices, receipts or TDS unless the approved rule says so
- [ ] Customer correction leaves issued snapshots unchanged; erasure request follows the approved outcome and is audited
- [ ] Consent and notice records exist only if approved, with easy withdrawal
- [ ] Audit report answers what, when and how many for a window
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S3 hooks above; S1 V14 no personal data in logs
- [ ] `_state/PROGRESS.md` updated with the list for the client's counsel

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: retention selector, erasure handler, anything that deletes or anonymises data. Add a "for counsel" list. Propose `feat(privacy): add data inventory, retention selection and customer correction` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
The retention schedule or the erasure outcome is not in writing · consent need is unanswered · a record would be deleted that an invoice or receipt references · minors' data appears · a requirement asks you to state legal compliance.
