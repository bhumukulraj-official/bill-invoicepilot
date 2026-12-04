# 16 — Cross-cutting foundations · InvoicePilot

**Stage:** Start (runs before any `20+` prompt)
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `12`, `13`, `14`, `15`.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (§Security and privacy model), `docs/operations/DEPLOYMENT.md` (§Environment separation, §Monitoring), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1 logging, errors, headers; §S5; §S6), `_state/PLAN.md`
**Anchor:** none yet
**Gate:** none. (Rounding behaviour waits for IP-01/IP-05 and is built in `21`, not here.)
**Human inputs needed:** none
**Produces:** shared modules used by every feature: env access, logger with redaction, request ID, error envelope, health endpoints, security headers, validation helpers, idempotency and version-guard helpers, audit append helper, money primitives, injectable clock and ID source. Protected files: none.

## Role
A senior engineer building the shared plumbing once so F1–F4 do not each invent their own.

## Context
- Redact in logs and errors: customer name, address and GSTIN, tax config, provider keys and webhook secret, provider payloads (`docs/architecture/ARCHITECTURE.md` security model, `docs/architecture/INTEGRATION_CONTRACT_PAYMENT.md` data limits).
- `AuditEntry(actor, action, resource, timestamp, outcome)` is written for issue, void, PDF/link, receipt/TDS and denied attempts. Operator can read it; service appends.
- Error envelope `code`, `message`, optional `details`; 400/422, 401, 403, 404, 409 (stale version or numbering conflict), 429 (`02-STANDARDS.md §S6`).
- Money: integer minor units plus currency code, no floats. This prompt provides add/subtract/compare/format only; tax rounding is `21`.
- Display time is `Asia/Kolkata`; storage is UTC. Invoice date is a calendar date.
- Health endpoints: the docs say the health path is not yet supplied; choose liveness and readiness and record them in `AGENTS.md`.
- Idempotency keys apply to issue-invoice, create-receipt and create-payment-link; `Invoice.version` guards stale writes.

## Task
Build, with unit tests where logic exists: validated env access (names from `12`); structured JSON logger with a redaction list and request ID propagation; error type and one envelope mapper; liveness (process up) and readiness (database reachable) endpoints; security headers (HSTS, CSP, `X-Content-Type-Options`, `Referrer-Policy`, frame restrictions); request-size and rate-limit helpers; allow-list validation helper wrapping the planned schema library, with a rule that rejects non-integer money; idempotency-key helper backed by a table or the existing schema; version-guard helper that returns 409; audit append helper that redacts fields, wired to the `onDenied` hook from `15` so every denial writes an `AuditEntry`; money primitives; clock and ID-source interfaces used by every later module.

## Process
1. **Explore (read-only):** read attached docs and existing code from `12`, `14`, `15`.
2. **Plan:** at most 6 bullets: modules, redaction approach, idempotency storage, risks.
3. **Tests first:** failing tests for redaction (a log line containing a GSTIN, a `PAYMENT_KEY_SECRET` or a customer address emits `[redacted]`), error envelope shape, money add/overflow/never-float, idempotency replay returns the first result, stale version returns 409, health readiness fails when the DB is down. Cases: IP-X-07 (log redaction), IP-X-11 (audit helper).
4. **Implement:** smallest passing change; no feature logic.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** delete anything no prompt up to `23` uses.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions and plain data, no DI framework, no single-implementation interfaces except clock/ID which tests need.
- Standards: `02-STANDARDS.md §S1` logging V16 at L2 (redaction, no PII in logs, security events), errors (fail closed, generic user message), headers; §S5 (stdout JSON, health, graceful shutdown); §S6 (envelope, idempotency, version guard, money).
- Do not build: metrics platforms, tracing vendors, feature flags, a generic event bus, tax rounding, numbering, any domain rule from F1–F4.
- No new dependency unless planned.
- Never edit or weaken existing tests.
- Never emit a stack trace, SQL or provider payload to a client.
- Audit helper must accept only whitelisted resource types so callers cannot pass a payload by accident.

## Acceptance (done means)
- [ ] Redaction tests prove GSTIN, customer name/address, provider secrets and payloads never reach log output (IP-X-07)
- [ ] Audit helper writes `actor, action, resource, timestamp, outcome` and redacts customer/tax/provider fields (IP-X-11)
- [ ] A denial raised by a guard from `15` produces an `AuditEntry` (IP-X-11)
- [ ] Every error maps to the envelope with the right status; 409 on stale version
- [ ] Idempotent replay returns the original result and writes once
- [ ] Liveness and readiness endpoints documented in `AGENTS.md` and tested
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S1 headers present in a response test; S5 graceful shutdown for web and worker
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: redaction list, audit helper, error mapper, headers. Propose `feat: add shared logging, errors, audit and money primitives` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A module would need a dependency not in the plan · the redaction list is unclear for a field not listed here · a helper would encode an IP-01/IP-02/IP-05 rule.
