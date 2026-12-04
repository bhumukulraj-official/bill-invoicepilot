# 21 — F2 Numbered invoice with approved tax config · InvoicePilot

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `20-feature-F1.md`; a usable profile, customer and approved `TaxProfile` exist and the F1 golden example is merged.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (F2, State and action rules), `docs/engineering/TESTING_STRATEGY.md` (IP-F2, state/money checks), `docs/architecture/ARCHITECTURE.md` (State flow and invariants), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 files listed in `_state/PROGRESS.md` (golden example). Imitate their structure, naming and test style.
**Gate:** IP-01 (rates, rounding basis, inclusive/exclusive G11), IP-02 (numbering, gap/void, immutability), IP-05 (rounding rule shared with reconciliation); G3 (void representation).
**Human inputs needed:** approved rounding mode and number format, one hand-checked example invoice
**Produces:** invoice domain modules (totals, rounding, numbering, transitions), services for draft create/edit/issue, handlers, snapshot builder, tests. Protected files: none.

## Role
A senior engineer implementing money-exact invoice drafting and issuing, following the F1 golden example.

## Context
- States `draft → issued → partially_paid → paid_or_void`. This prompt owns `draft → issued`; the full transition table is defined here and extended in `23`.
- Input: customer, invoice date, line items, quantities/rates, approved tax config and optional notes. Output: `Invoice` in `draft`, then `issued` with a unique sequential number and an immutable issued snapshot.
- Validation: integer minor units and the approved rounding; numbering gap-aware and unique per sequence; tax config version recorded on the invoice.
- Empty state: no invoice shows a create action; **no number is consumed until the approved issue point**.
- Error state: invalid line/tax/config or a numbering conflict leaves the invoice `draft`, consumes no number and shows a retryable error (`IP-F2-F`).
- Worker and customer cannot create, edit or issue; cross-business access denied.
- Reject actions not valid in the current state; use version and transaction guards on numbering (`docs/architecture/ARCHITECTURE.md`).
- Snapshot content: business, customer, lines, tax config version, totals, number. Edits after issue need the approved void path, not overwrite.
- Issue accepts an idempotency key: a double submit issues one invoice.

## Task
Implement: pure totals and rounding functions parameterised by the approved config (line tax, invoice total, inclusive/exclusive as approved); a pure transition table with `canTransition`; draft create/update/delete rules (draft only); an issue service that, in one transaction, re-validates the draft, checks the `TaxProfile` is approved and current, locks the sequence row, assigns the number, writes the immutable snapshot, sets `issued`, bumps `version` and appends an `AuditEntry`; a stale-config or stale-version check that returns 409 and leaves the draft untouched. Cases: IP-F2-P, IP-F2-F, IP-X-01 (draft→issued and illegal moves), IP-X-02, IP-X-05 (snapshot), IP-X-09 (concurrent issue), IP-X-11.

## Process
1. **Explore (read-only):** read attached docs, F1 golden example, guards, money primitives and schema.
2. **Plan:** at most 6 bullets: modules, rounding rule application, numbering lock, tests, risks. Stop if a gate is open.
3. **Tests first:** write failing tests from the docs: unit tests for totals and rounding on hand-computed examples (supplied by the accountant, never derived from the implementation), inclusive/exclusive cases, zero/negative line handling only if approved, every legal and illegal transition from `draft`; integration tests for issue (unique number, immutable snapshot, correct totals), invalid issue leaves draft with no number consumed, stale config 409, double submit with the same idempotency key, two concurrent issues get distinct numbers, worker/customer/cross-business denied. Show them failing for the right reason.
4. **Implement:** smallest passing change.
5. **Verify:** format, lint, typecheck, unit, integration, audit.
6. **Self-review the diff:** remove helpers used once; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure money functions in their own module, thin handlers, domain names (`issuedSnapshot`, `sequenceNumber`), comments only for the why with case IDs.
- Standards: `02-STANDARDS.md §S6` (paise integers, version guard, idempotency key, transaction around issue, 409 on conflict); §S1 V2 L2 business logic (every state rule on the server) and V8; §S7 (every transition tested).
- Do not build: hard-coded GST rates or rounding, e-invoice/IRN fields, credit notes (unless approved in IP-02), invoice editing after issue, recurring invoices, discounts or other features not in F2, emailing invoices, a public invoice list.
- Do not choose the rounding mode, number format or gap policy yourself.
- No new dependency unless planned. Never edit or weaken existing tests, including F1's.
- Money never passes through floats. Expected values in tests come from approved examples.
- No customer or tax fields in logs or audit details.

## Acceptance (done means)
- [ ] IP-F2-P: valid lines and approved config issue one unique number and an immutable snapshot with correct minor-unit totals
- [ ] IP-F2-F: invalid line/tax, numbering conflict or stale config leaves the invoice `draft` and consumes no number; worker, customer and cross-business denied
- [ ] IP-X-01 for `draft → issued` and illegal transitions from every state; IP-X-02 rounding examples pass; IP-X-05 snapshot cannot be altered
- [ ] IP-X-09: concurrent issues produce distinct numbers; duplicate idempotency key issues once
- [ ] IP-X-11: issue and denied attempts audited
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: rounding code, numbering lock, snapshot builder, transition table. Propose `feat(invoice): issue numbered invoices with immutable snapshot` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
IP-01, IP-02 or IP-05 is open · the rounding mode is not approved · void representation (G3) is unapproved · the accountant's hand-checked examples are missing · a requirement implies credit notes or editing issued invoices.
