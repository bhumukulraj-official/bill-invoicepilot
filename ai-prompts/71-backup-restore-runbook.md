# 71 — Backup, restore drill and incident runbook · InvoicePilot

**Stage:** Ship
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `70-deployment-staging.md`.
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` (§Backups, retention and recovery ownership, §Monitoring, §Minimal incident runbook), `docs/handover/HANDOVER.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3 breach readiness, §S5), `_state/SPEC-LOCK.md`
**Anchor:** `docs/operations/STAGING_RUNBOOK.md` from `70`.
**Gate:** retention and backup baseline (the docs tie it to IP-08 although IP-08 is about the signatory: confirm with the owner, G8); IP-09 for support wording.
**Human inputs needed (human-only):** backup destination, encryption key custody, client-named backup owner, support contact, alert channel, approval to run the drill on a staging copy
**Produces:** `docs/operations/BACKUP_RESTORE_RUNBOOK.md` and `docs/operations/INCIDENT_RUNBOOK.md` (new files), a recorded restore drill in `docs/engineering/TEST_EVIDENCE.md`. Protected files: none.

## Role
A senior engineer writing and proving the recovery steps an accountant-run business can follow.

## Context
- Owner of backups, payment account recovery and invoice retention is the client accountant/technical contact. Proposed baseline until retention is agreed: daily encrypted PostgreSQL and private-PDF backups, seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. No recovery point/time SLA is sold (`docs/operations/DEPLOYMENT.md`).
- Minimal incident runbook in the docs: payment outage or expired credential; incorrect tax/invoice/TDS; invoice or customer data exposure; bad deploy or migration. Support contact, production URL, commands, health path, observability destination and recovery test results are required at handover and not yet supplied.
- Alerts carry no invoice, customer or payment payloads or secrets.
- Breach readiness (`02-STANDARDS.md §S3`): the runbook must let the client identify what, when, how many records and which data, using `AuditEntry` and access logs, and inform affected persons and the Data Protection Board without delay with the detailed report within 72 hours. Counsel confirms the legal steps.
- Invoice/receipt/TDS/payment retention and deletion require written agreement.

## Task
Write the backup and restore runbook with real commands from the repo and host (database dump or snapshot, private PDF store copy, encryption, retention of seven daily copies, where keys live). Run a restore drill into an isolated staging copy: restore the database and PDF store, run the migration check, verify one representative profile, invoice, PDF, payment link and receipt/TDS record (hash-compare the PDF against the snapshot totals), record elapsed time and result. Write the incident runbook covering the four docs scenarios plus a data-exposure section with the audit queries for what/when/how many/which data, the revocation steps (sessions, share tokens, PDF access, provider keys), and placeholders for contacts the human fills. Case: IP-X-08 (restore part).

## Process
1. **Explore (read-only):** read the docs, `70` runbook, schema and audit queries from `39`.
2. **Plan:** at most 6 bullets: backup method, drill steps, incident sections, risks. Wait for approval before running the drill.
3. **Tests first:** write the drill checklist with expected checks (row counts, snapshot totals match PDF, unique-number and constraint checks pass) before running.
4. **Implement:** write the runbooks; run the drill on a staging copy only.
5. **Verify:** record real commands, output excerpts, timestamps and duration.
6. **Self-review:** confirm no secret, key or real data appears in any file.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: numbered runnable steps, facts only, no marketing language.
- Standards: `02-STANDARDS.md §S5` (backups drilled and recorded, rollback), §S3 (breach readiness, retention in writing), §S1 V16 (alerts without payloads).
- Do not build: new monitoring products, automatic failover, disaster-recovery SLAs.
- No new dependency.
- Never edit, skip or weaken a test; never run a destructive step on any non-disposable database; never touch production.
- Human-only: key custody, backup destination, contacts, any live recovery.
- Do not give legal conclusions; mark legal notification steps "for counsel to confirm".

## Acceptance (done means)
- [ ] Backup runbook states schedule, encryption, seven-copy retention, storage separate from production credentials and owner
- [ ] Restore drill recorded on an isolated copy with a representative invoice verified and PDF totals matching the snapshot
- [ ] Incident runbook covers payment outage, incorrect tax/invoice/TDS, data exposure and bad deploy, with the audit queries and revocation steps
- [ ] Unfilled contacts clearly marked for the human
- [ ] No secret or real data in the files
- [ ] `docs/engineering/TEST_EVIDENCE.md` IP-X-08 restore row filled with real timestamps
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results with drill duration, (3) case IDs covered (IP-X-08 restore part), (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: backup encryption and key custody, drill results, incident revocation steps. Propose `docs: add backup restore and incident runbooks with drill record` and a PR description (summary, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
The retention rule is unwritten · the drill target is not an isolated copy · key custody is undecided · a step would need production credentials.
