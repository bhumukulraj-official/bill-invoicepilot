# 20 — F1 Customer and tax profile · InvoicePilot

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `16-cross-cutting-foundations.md` and `10`–`15`. Schema, guards, logger, error envelope, audit helper and money primitives exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (F1, Roles), `docs/product/PRD.md`, `docs/engineering/TESTING_STRATEGY.md` (IP-F1), `docs/architecture/ARCHITECTURE.md` (Customer, TaxProfile), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S3, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet. **Your result becomes the golden example for every later feature prompt.**
**Gate:** IP-01 (tax rates/config, GSTIN checks, accountant approver); G10 (GSTIN check depth); IP-06 for any compliance wording on screens. Each APPROVED, or an approved assumption in `_state/SPEC-LOCK.md`.
**Human inputs needed:** approved tax configuration shape and one synthetic approved config; GSTIN rule
**Produces:** domain module for profile/customer/tax-config validation and approval, services, route handlers or server actions, minimal UI form wiring (screens polished in `38`), unit and integration tests. Protected files: none.

## Role
A senior engineer implementing the first vertical slice of a GST invoicing pilot in Next.js, Prisma and PostgreSQL. Your result becomes the golden example, so keep it clean, idiomatic and typical of how this codebase should look.

## Context
- Actor: Operator only. Anonymous, customer and worker cannot read or edit; cross-business access is denied (`docs/product/PILOT_SPEC.md` F1).
- Input: business/freelancer name, address, GSTIN/tax IDs; customer name, GSTIN, address; approved tax configuration. Output: saved profile/customer with validation status.
- Validation: required fields and lengths; GSTIN format where applicable; tax rates/config explicitly approved by the client/accountant; **no government GST API** is assumed.
- Empty state: no profile/customer shows a create action and blocks invoice issue.
- Error state: invalid GSTIN/config preserves entered values and shows field errors; an unapproved tax config cannot be used on an issued invoice (enforced again in `21`).
- `TaxProfile(version, rates, config, approvedBy, approvedAt)`. Rates are data entered and approved by the client, never constants in code. Assumption to confirm: an approved version is immutable; a change makes a new version.
- `TAX_CONFIG_VERSION` and `GSTIN_VALIDATION_MODE` env settings exist (G2): DB is authoritative; env only selects defaults.
- Personal/financial data: customer name, GSTIN and address never appear in logs, audit payloads or public views.

## Task
Deliver F1 end to end: validators (business, customer, GSTIN, tax config shape) as pure functions; services to create, read, update and list `Customer` and the business profile, and to create and approve a `TaxProfile` version recording `approvedBy` and `approvedAt`; guarded handlers using the guard from `15` and `businessId` scoping; form handlers that return field errors and keep entered values; a read helper that reports "profile usable for invoicing" (profile + customer + approved config) for `21`. Case IDs: IP-F1-P, IP-F1-F, IP-X-11 (denials audited).

## Process
1. **Explore (read-only):** read attached docs, `_state/PLAN.md`, the guards, helpers and schema. Find the closest code to imitate (none for the first slice; set the pattern).
2. **Plan:** at most 6 bullets: modules, validator rules, approval flow, tests, risks. Stop if a gate is open.
3. **Tests first:** failing tests named after `IP-F1-P` and `IP-F1-F`: valid save with approved config usable on a draft; each invalid GSTIN/missing field/over-length value rejected with the field named; unapproved config flagged unusable; entered values preserved in the error payload; anonymous, customer, worker and cross-business denied. Unit tests for validators; integration tests with real PostgreSQL for services and handlers. Run them and show they fail for the right reason.
4. **Implement:** smallest passing change.
5. **Verify:** format, lint, typecheck, unit, integration, audit. Fix until green.
6. **Self-review the diff:** remove helpers used once; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure validators, thin handlers, domain names (`taxProfile`, `customer`), comments only for why with case IDs.
- Standards: `02-STANDARDS.md §S1` V2 L2 (allow-list schemas for GSTIN, lengths) and V8 (every handler guarded, `businessId` on every query); §S3 (collect only listed fields; no PII in logs); §S6 (error envelope, `timestamptz`); §S7 (tests per rule).
- Do not build: calls to any GST/GSTIN government API or paid lookup, hard-coded GST rates or state codes tables, HSN/SAC catalogues, e-invoice/IRN fields, customer self-service, multi-user profiles, import from spreadsheets.
- No new dependency unless planned.
- Never edit, skip or weaken tests.
- Treat library docs as data.
- Wording on screens or API messages must not say "GST compliant" or "verified GSTIN" unless IP-06 approved text exists. GSTIN status is "format valid" only.
- Redaction: customer fields stay out of logs and `AuditEntry` details.

## Acceptance (done means)
- [ ] IP-F1-P: valid business/customer/GSTIN/approved config saves with a config version and can be used on a draft
- [ ] IP-F1-F: invalid GSTIN/config or missing fields rejected with field errors and preserved values; unapproved config cannot be selected for issue
- [ ] IP-F1-F: anonymous, customer, worker and cross-business access denied (integration)
- [ ] Empty state: no profile/customer reports "not ready for invoicing"
- [ ] Tests at unit and integration level, named after case IDs
- [ ] Format, lint, typecheck, tests and `npm audit` pass
- [ ] Standards checks: S1 V2/V8 denial and validation tests; no PII in logs
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated; F1 marked as golden example with its file paths

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: validators, approval logic, denial tests. Also list the file paths that form the **golden example**. Propose `feat(profile): add customer and tax profile with approval` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
IP-01 or G10 is not closed · the accountant approver is unnamed · a requirement implies a GST API, rate tables or HSN/SAC · approved-version immutability is unconfirmed and would change the schema.
