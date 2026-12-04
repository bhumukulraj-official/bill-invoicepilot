# 22 — F3 PDF render and payment link (domain and orchestration) · InvoicePilot

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `21-feature-F2.md`; issued invoices with snapshots exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (F3), `docs/architecture/INTEGRATION_CONTRACT_PAYMENT.md`, `docs/architecture/ADR.md` (ADR-004), `docs/engineering/TESTING_STRATEGY.md` (IP-F3), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1 file handling, §S5, §S10, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1/F2 files in `_state/PROGRESS.md`. Imitate module layout, validators, tests.
**Gate:** IP-03 (PDF template, tax labels, provider, amount, currency; G7, G12), IP-04 (callback, retries), IP-06 (wording on the PDF).
**Human inputs needed:** approved PDF template and tax labels; approved link amount rule; PDF library choice from the plan
**Produces:** PDF document model and renderer, artifact status model, payment-link orchestration against a provider **port with a fake**, services and handlers to request/retry, tests. Real provider adapter is `30`; private storage and download route is `33`; worker execution is `35`. Protected files: none.

## Role
A senior engineer building the PDF and payment-link domain for issued invoices, with retryable failure states.

## Context
- Actor: Operator requests; the worker renders and creates the link through the approved provider. Output: downloadable PDF and `PaymentLink` with provider reference and status (`docs/product/PILOT_SPEC.md` F3).
- Validation: PDF totals, number and tax must match the **issued snapshot**; provider amount and currency match the snapshot; no card data touches the app.
- Empty state: no issued invoice means no PDF and no link.
- Error state: render or provider failure leaves the invoice `issued` and the artifact/link `failed` and retryable; no false link or payment status.
- Permission failure: customer may only view/pay the shared invoice and link; worker cannot alter invoice or tax config; anonymous denied.
- Link and artifact states are not defined by the docs beyond `failed`/retryable. Use the assumption approved in SPEC-LOCK; example: queued, created or ready, failed.
- Contract: unavailable provider, signature failure, amount/currency mismatch or timeout leaves the link `failed` or the invoice unpaid (`docs/architecture/INTEGRATION_CONTRACT_PAYMENT.md`).
- No preview and no payment-link view marks an invoice paid (`docs/architecture/ARCHITECTURE.md`).

## Task
Implement: a pure function turning an issued snapshot into a document model (the renderer draws only that model, so the PDF cannot disagree with the snapshot); the PDF renderer using the planned library; artifact and `PaymentLink` status modules; request/retry services that enqueue work and record the status, idempotent by key and invoice; a `PaymentLinkProvider` port with an in-memory fake used by tests, and a `PdfStore` port with an in-memory fake; amount and currency read from the snapshot on the server only; `AuditEntry` for PDF/link requests and failures. The PDF shows approved tax labels and wording (IP-03, IP-06) and the TDS-unverified label only where TDS appears. Cases: IP-F3-P, IP-F3-F, IP-X-03 (100x integrity PDF side), IP-X-11. The slice is complete only after `30` and `33`.

## Process
1. **Explore (read-only):** read attached docs, golden example, invoice modules and job approach in the plan.
2. **Plan:** at most 6 bullets: document model, ports, status model, tests, risks. Stop if a gate is open.
3. **Tests first:** failing tests: document model equals snapshot field-by-field (number, tax, totals in minor units, no float); a 100x minor-unit mismatch is caught; request for a draft invoice rejected; render failure and provider failure leave invoice `issued` and artifact/link `failed` and retryable; retry works; duplicate request with the same key creates one link; customer and anonymous denied; amount supplied by a client is ignored. Unit for the model; integration with real PostgreSQL and fakes. Show them red.
4. **Implement:** smallest passing change.
5. **Verify:** format, lint, typecheck, tests, audit; open one generated PDF in text extraction and compare totals to the snapshot.
6. **Self-review the diff:** remove helpers used once; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure document model, thin handlers, two ports only (provider, store), domain names.
- Standards: `02-STANDARDS.md §S1` V5 (generated file, never uploaded; no secrets or unnecessary payer data in the PDF), V2 L2 (amount from server), V8; §S5 (timeout and bounded retry modelled; no false success); §S10 (amount/currency server-side, no card data); §S7.
- Do not build: a second provider, card forms, a hosted checkout in the app, emailing or WhatsApp sharing (operator copies the link), refunds, payment pages in the app, multiple PDF templates, e-invoice QR/IRN.
- No new dependency except the planned PDF library, verified per `02-STANDARDS.md §S2`.
- Never edit or weaken existing tests.
- Provider test mode only; no real keys. Fakes mirror the provider's documented shapes only after IP-03 names the provider.
- Never mark an invoice paid from a link or preview.

## Acceptance (done means)
- [ ] IP-F3-P (unit and integration): PDF document model and rendered totals match the issued snapshot; link request carries snapshot amount/currency/reference (fake)
- [ ] IP-F3-F: render and provider failure leave retryable `failed` state and the invoice `issued`; no false status; customer cannot alter the invoice; anonymous denied
- [ ] IP-X-03: a 100x minor-unit error is detected through the PDF model
- [ ] IP-X-11: PDF/link request and failures audited
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated: F3 "partial — needs 30 and 33"

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (PDF library with registry, age, licence), (5) assumptions made, (6) open questions, (7) human review focus: document model, status model, amount source, PDF library choice. Propose `feat(pdf): render invoice pdf and request payment link` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
IP-03, IP-04 or IP-06 is open · the link amount rule for partly paid invoices (G12) is unapproved · the PDF library is not in the plan or fails verification · the template or tax labels are unapproved.
