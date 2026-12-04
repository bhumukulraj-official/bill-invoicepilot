# 23 — F4 Receipt, user-entered TDS and void · InvoicePilot

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `21-feature-F2.md` (and `22` for the status model). Issued invoices exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (F4, State and action rules), `docs/architecture/ARCHITECTURE.md` (Receipt, TDSRecord, invariants), `docs/engineering/TESTING_STRATEGY.md` (IP-F4, State, money and reconciliation), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** F1/F2 files in `_state/PROGRESS.md`. Imitate pure-module-plus-thin-handler layout and test style.
**Gate:** IP-02 (void behaviour), IP-04 (duplicate reference), IP-05 (TDS entry/rate/rounding, adjustments, paid/void rules); G3.
**Human inputs needed:** approved reconciliation rule with hand-checked examples; approved void treatment before and after payment
**Produces:** reconciliation module, receipt/TDS/void services, transition table extension, handlers, tests. Protected files: none.

## Role
A senior engineer implementing money-exact receipt, TDS and void handling that can never double-count.

## Context
- Actor: Operator records receipts and TDS; the worker may create a receipt from a **verified** callback (wired in `32`); the worker cannot enter TDS or void; customer cannot record receipts.
- Input: invoice ID, received amount, receipt date, user-entered TDS amount/rate, optional provider reference. Output: `Receipt` and `TDSRecord`, status `partially_paid`/`paid_or_void`, receipt/TDS summary (`docs/product/PILOT_SPEC.md` F4).
- Validation: received + TDS + approved adjustments reconcile to the invoice under the approved rounding; TDS is user-entered and **labelled unverified**; duplicate provider references rejected.
- Empty state: no receipts shows the outstanding amount and no paid status.
- Error state: over-receipt, negative or invalid TDS or duplicate reference rejected with a clear error; a failed save leaves the invoice unchanged.
- Transitions: `issued → partially_paid`; full reconciliation moves to `paid_or_void` as paid. Void: authorised operator with a reason; paid invoices follow the approved treatment; receipt and TDS evidence preserved; numbering preserved.
- TDS is typed by the operator; the app only validates bounds and never calculates or remits it (`docs/product/SCOPE.md`).
- Duplicate callbacks and receipts use the provider reference and cannot double-count; `Receipt.providerReference` is unique where present. Manual receipts are labelled manual.

## Task
Implement: a pure `reconcile` function (invoice total, receipts, TDS, approved adjustments, rounding rule → outstanding, status); services to record a receipt and TDS in one transaction with a version guard and idempotency key, rejecting over-receipt, negative TDS, TDS beyond the approved bounds and duplicate provider reference; status transitions through the shared table (extend with `partially_paid`, paid, void; unknown moves rejected); a void service (Operator only, reason required, evidence kept); summary read model showing outstanding, received, TDS (flagged unverified); audit entries for receipt, TDS and void. Cases: IP-F4-P, IP-F4-F, IP-X-01 (all remaining transitions), IP-X-02 (TDS boundary), IP-X-03 (receipt side), IP-X-04 (double submit), IP-X-05 (void keeps evidence), IP-X-09 (concurrent receipts), IP-X-11.

## Process
1. **Explore (read-only):** read attached docs, the F2 transition table, money primitives and schema.
2. **Plan:** at most 6 bullets: reconcile inputs, transaction boundaries, void rules, tests, risks. Stop if a gate is open.
3. **Tests first:** write failing tests from the approved examples: reconcile unit tests (exact, partial, over-receipt, TDS boundary, adjustments, rounding), property-based test that received + TDS + adjustments never exceed the total after any accepted sequence (if the stack supports it), every legal and illegal transition from every state, integration tests for partial then full payment, duplicate provider reference, same receipt submitted twice with one key, concurrent receipts, failed save leaves invoice unchanged, void keeps number and evidence, worker cannot enter TDS or void, customer cannot record receipts, cross-business denied. Show red.
4. **Implement:** smallest passing change.
5. **Verify:** format, lint, typecheck, unit, integration, audit.
6. **Self-review the diff:** remove helpers used once; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: reconcile and transitions as pure modules, thin handlers, domain names (`receipt`, `tdsRecord`, `outstandingMinor`).
- Standards: `02-STANDARDS.md §S6` (transactions, unique reference, version guard, paise), §S1 V2 L2 business logic and V8 (server-side only), §S7 (property-based where possible; every transition).
- Do not build: automatic TDS rate lookup, calculation or remittance, TDS certificates or Form 26AS matching, refund processing, credit notes (unless approved), bulk import of receipts, bank feeds, email receipts.
- Do not decide the reconciliation rule, void treatment or TDS bounds yourself.
- No new dependency unless planned (a property-testing library only if named).
- Never edit or weaken existing tests.
- Label every TDS display and API field as user-entered and unverified.
- No customer or provider fields in logs or audit details.

## Acceptance (done means)
- [ ] IP-F4-P: valid received amount and user-entered TDS reconcile under the approved rule; partial/paid status updates with receipt and TDS evidence
- [ ] IP-F4-F: over-receipt, invalid/negative TDS, duplicate provider reference and failed save are rejected without changing the invoice; worker cannot enter TDS or void; customer cannot record receipts
- [ ] IP-X-01 every transition covered; IP-X-02 TDS boundary and rounding; IP-X-04 double submit gives one receipt; IP-X-05 void keeps number and evidence; IP-X-09 concurrent receipts guarded
- [ ] IP-X-03: a 100x minor-unit error cannot pass reconcile
- [ ] IP-X-11: receipt, TDS and void audited
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: reconcile function, transaction and version guard, void rules, TDS labelling. Propose `feat(receipt): record receipts and user-entered tds with void` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
IP-02, IP-04 or IP-05 is open · "approved adjustments" is undefined · void-after-payment treatment is unapproved · a requirement implies automatic TDS, refunds or credit notes.
