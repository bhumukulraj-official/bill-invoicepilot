# 53 — Negative, security and privacy tests · InvoicePilot

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** **yes — mandatory**
**Run after:** `15`, `16`, `30`–`33` merged. Run before reading the implementation in detail.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (Roles, F1–F4 permission failures), `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/architecture/INTEGRATION_CONTRACT_PAYMENT.md`, `docs/engineering/TESTING_STRATEGY.md` (Security and operational checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S2 test integrity, §S3), `_state/PROGRESS.md`
**Anchor:** the denial matrix from `15`, only for file layout.
**Gate:** none new
**Human inputs needed:** a human reviews every test in this stage (security-critical)
**Produces:** security and privacy tests only, in their own directory so review is easy. Protected files: none.

## Role
An adversarial test engineer writing tests from the documents, not from the code, for an invoicing app with tax and payment data.

## Context
- Write from the docs first. Only afterwards read the code to learn route names and fixtures. Do not copy implementation behaviour into expectations.
- Roles: Operator, Worker/service, Customer/payer, Anonymous. Worker cannot change tax config, issue, void or enter TDS. Customer cannot record receipts or read tax config. Anonymous has no access. Cross-business access denied (`docs/product/PILOT_SPEC.md`).
- Security checks listed in `docs/engineering/TESTING_STRATEGY.md` become: anonymous/customer cannot read profiles, other invoices, receipts or tax config; callback signatures verified; logs/exports exclude provider secrets and unapproved customer/tax fields.
- Inbound webhook risks: forged signature, altered body, replay, wrong business, amount mismatch.
- No outbound user-supplied URL exists, so SSRF tests are N/A; assert that no endpoint accepts a URL to fetch.
- Cases owned here: IP-X-06, IP-X-07, IP-X-11, IP-X-12, plus the negative halves of IP-F1-F … IP-F4-F.

## Task
Write tests for: every role against every forbidden action (matrix of actions across F1–F4, void, PDF download, job retry, audit read); cross-business access by ID guessing and by share token swapping; share token revocation and expiry; IDOR on invoice, receipt, PDF and job IDs; session fixation, logout invalidation, CSRF missing/invalid, login rate limit; mass-assignment on invoice and receipt payloads (client cannot set `totalMinor`, `status`, `businessId`, `sequenceNumber`, `approvedBy`); malformed, oversized, float and negative money; SQL metacharacters in text fields stored and rendered inert; HTML in customer name encoded in UI and PDF; webhook forgery, body tampering, replay, wrong content type; log redaction (GSTIN, name, address, secrets, payloads) captured from real log output; PDF and CSV-like exports contain no provider secrets or unapproved fields; hidden fields absent from the customer view payload (tax config, other invoices, receipts, internal notes, TDS records, provider references); a denied attempt writes `AuditEntry`.

## Process
1. **Explore (read-only):** read the docs first. Then list routes, handlers and fixtures only.
2. **Plan:** at most 6 bullets: matrix dimensions, attack list, fixtures, risks.
3. **Tests first:** write every test from the docs. A test that passes immediately must be questioned: confirm it fails when the protection is disabled locally, then revert.
4. **Implement:** none in production code. Report failures as findings for a fix prompt (`90`).
5. **Verify:** format, lint, typecheck, run the suite twice.
6. **Self-review the diff:** remove tests that duplicate lower-level ones without adding an attack angle.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: matrix-driven tests, clear failure messages naming role and action.
- Standards: `02-STANDARDS.md §S1` (access control, injection, auth/session, webhook, errors, logging, abuse limits), §S2 (security-critical tests written from docs and human-reviewed), §S3 (no personal data in logs or views).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions to get green, no deleted tests or reduced assertion counts.
- Do not fix production code in this stage; do not weaken a protection to pass.
- No new dependency unless planned.
- Never edit, skip or weaken an existing test.
- Attack payloads are synthetic; never target a deployed system; never use real credentials or real customer data.
- Do not write exploit tooling beyond tests.

## Acceptance (done means)
- [ ] IP-X-06: complete role × action matrix passes with named cases
- [ ] IP-X-07: forged, tampered and replayed callbacks rejected; log, PDF and export redaction proven from captured output
- [ ] IP-X-11: denied attempts audited; IP-X-12: PDF unreachable without authorisation
- [ ] Negative halves of IP-F1-F … IP-F4-F pass
- [ ] Mass-assignment, IDOR, CSRF, session and injection tests pass
- [ ] Any failing test is listed as a finding, not hidden
- [ ] Format, lint, typecheck and audit pass; diff is tests only
- [ ] `_state/PROGRESS.md` updated; output flagged for human review

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions made, (6) open questions, (7) human review focus: every test in this stage, and every finding with severity. Propose `test(security): add role, webhook, redaction and privacy tests` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A protection from the docs is missing in the code (record as a finding and stop for a fix) · the matrix needs a role or action the docs do not define · you would need production or real data.
