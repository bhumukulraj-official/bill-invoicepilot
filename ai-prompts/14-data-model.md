# 14 — Data model and migrations · InvoicePilot

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `12-scaffold.md`, `13-ci-guardrails.md`. Prisma and a disposable PostgreSQL work from `npm run` scripts.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (§Conceptual data model, §State flow), `docs/architecture/ADR.md` (ADR-002), `docs/product/PILOT_SPEC.md` §2 state rules, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1 data, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** IP-01 (tax profile shape and approval), IP-02 (numbering, void, immutability), IP-05 (receipt/TDS rules); gaps G1, G3. Each needs APPROVED or an approved assumption in `_state/SPEC-LOCK.md`.
**Human inputs needed:** approved numbering rule and void representation
**Produces:** Prisma schema, migrations with rollback notes, synthetic seed script, DB-level constraint tests. Protected files: new migrations only (never edit an applied one).

## Role
A senior engineer modelling money-safe, immutable-after-issue invoice data in PostgreSQL with Prisma.

## Context
- Entities (`docs/architecture/ARCHITECTURE.md`): `Customer`, `TaxProfile(version, rates, config, approvedBy, approvedAt)`, `Invoice(sequenceNumber, status, taxProfileVersion, issuedSnapshot, currency, totalMinor)`, `InvoiceLine`, `PaymentLink(providerReference, amountMinor, currency, status)`, `Receipt(providerReference, createdBy)`, `TDSRecord(enteredBy, note)`, `ProviderEvent(providerEventId, payloadHash, processedAt)`, `AuditEntry`.
- Not in the docs (G1): `Business`, operator/session, invoice-sequence, PDF artifact, job. Add only the ones SPEC-LOCK approved, as minimal tables.
- Status text from the docs: `draft → issued → partially_paid → paid_or_void`. How void is stored is G3: follow the approved assumption.
- Money: integer minor units plus currency, approved rounding. No floats, no decimal-as-float.
- Invariants: unique invoice number per sequence; unique `providerReference` per `Receipt` where present; unique `providerEventId` per `ProviderEvent`; issued snapshot immutable; foreign keys stop cross-business, customer or invoice links; every entity has stable ID, `businessId`, created/updated timestamps.
- `ARCHITECTURE.md` says exact indexes and constraints are set after IP-01…IP-05 close.

## Task
Create the schema and first migration(s) so the database itself refuses: duplicate invoice numbers, duplicate provider references or events, negative minor units, negative TDS, receipts exceeding the approved limit where expressible as a check, cross-business links (composite foreign keys), and edits to `issuedSnapshot` or issued lines after issue (trigger or equivalent). Allocate invoice numbers by locking a sequence row inside the issue transaction, not a native database sequence, so a rolled-back issue consumes nothing (IP-F2-F). Add a `version` column on `Invoice` for stale-write guards. Timestamps are `timestamptz`; invoice date is a date. Public IDs are opaque. Index every foreign key and the lookups: invoice by business and status, receipt by `providerReference`, event by `providerEventId`. Add a synthetic seed (fake business, customers, one approved `TaxProfile`, invoices in each status). Each migration gets a reviewed rollback SQL note or states "forward-fix only" with the reason (`docs/operations/DEPLOYMENT.md`: schema rollback may need a forward fix or restore).

## Process
1. **Explore (read-only):** read the docs, SPEC-LOCK and the Prisma setup from `12`.
2. **Plan:** at most 6 bullets: tables, constraints, trigger approach, numbering lock, risks. Stop if a gate is open.
3. **Tests first:** write DB-level tests (real PostgreSQL) for each constraint above: each must fail before the migration, with the right reason. Cases: IP-X-05, IP-F2-F (rollback consumes no number), IP-X-09 groundwork.
4. **Implement:** schema and migration; seed.
5. **Verify:** format, lint, typecheck, run migrations up on an empty DB and tests; run seed twice.
6. **Self-review the diff:** remove columns and tables no feature needs. List files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names, no generic `data` columns, no unused tables, comments only for the why with a case ID.
- Standards: `02-STANDARDS.md §S6` (constraints, `timestamptz`, paise, opaque IDs), §S1 data (parameterised access, no PII in seeds), §S3 (store only fields the features need).
- Do not build: GST rate tables, HSN/SAC catalogues, e-invoice/IRN fields, automatic TDS tables, multi-user or branch tables, credit notes (unless APPROVED), refunds, card or bank fields, any second-provider column.
- Do not hard-code GST rates, rounding or numbering format in migrations; they come from the approved `TaxProfile` and config.
- No new dependency unless planned.
- Never edit an applied migration or an existing test.
- Seed data is synthetic; GSTIN-like strings must be obviously fake and fail real-world checksums only if the approved rule allows. Ask if unsure.

## Acceptance (done means)
- [ ] Every constraint above is enforced by the database and proven by a named test (IP-X-05, IP-F2-F, IP-X-09 prerequisites)
- [ ] Migration applies to an empty DB and reverses or documents forward-fix
- [ ] Rolled-back issue leaves the sequence unchanged
- [ ] Seed runs twice without error and contains no real data
- [ ] Format, lint, typecheck, tests, `npm audit` pass
- [ ] Standards checks: S6 constraints and indexes verified with `EXPLAIN` for the three named lookups
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: the immutability trigger, numbering lock, composite foreign keys, migration rollback note. Propose `feat(db): add invoice schema with immutable issue constraints` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
IP-01, IP-02 or IP-05 is not closed or has no approved assumption · G1/G3 assumptions are unapproved · a constraint cannot be expressed without changing the approved void rule · a migration would touch a non-disposable database.
