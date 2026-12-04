# 70 — Deployment to staging · InvoicePilot

**Stage:** Ship
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `55`, `60`–`63`. All suites green; a human has approved the branch.
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` (all), `docs/architecture/INTEGRATION_CONTRACT_PAYMENT.md`, `docs/engineering/TESTING_STRATEGY.md` (Security and operational checks), `docs/handover/HANDOVER.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S5, §S10, §S2), `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`
**Anchor:** none
**Gate:** IP-01 … IP-06 closed ("close IP-01 to IP-06 before activation", `docs/operations/DEPLOYMENT.md`); IP-08 for fixtures and the staging evidence label. Staging only, provider **test mode** only.
**Human inputs needed (human-only):** staging host, HTTPS URL, staging PostgreSQL, private PDF storage, provider test-mode account and webhook configuration, staging secrets entered by the human, approval to deploy
**Produces:** a staging deployment, a staging smoke record in `docs/engineering/TEST_EVIDENCE.md`, a rollback note, and deployment steps recorded in `docs/operations/` as a new file `docs/operations/STAGING_RUNBOOK.md`. Protected files: none changed without the human's explicit mention.

## Role
A senior engineer deploying InvoicePilot to a staging environment exactly as `DEPLOYMENT.md` describes and proving it works.

## Context
- Sequence from `docs/operations/DEPLOYMENT.md`: pin Node.js, PDF library and dependencies; `npm ci`, `npm test`, `npm run build`; provision PostgreSQL and private PDF storage; back up before migration; `npx prisma migrate deploy`; deploy with `npm run start` behind HTTPS and start `npm run worker`; configure the provider test webhook with raw-body signature verification; run F1–F4 smoke and failure cases; verify hand-checked totals, numbering, immutable snapshot, PDF match, link amount/currency, callback reconciliation, user-entered TDS and void.
- Failure cases to run: invalid GSTIN/tax config, numbering conflict, PDF/provider failure, duplicate callback, over-receipt, invalid TDS.
- Separate synthetic development, staging and production operators, databases, invoice sequences and payment modes.
- A provider failure must leave the invoice issued/unpaid or the link retryable, never a false paid status.
- Production deploy is **not** part of this prompt: only after client approval, recorded version, migration, tax/invoice/template versions and smoke result (`DEPLOYMENT.md`).
- Rollback: keep the previous release; schema rollback may need a forward fix or restore.

## Task
Prepare and run the staging deploy with the human: confirm env values against `.env.example` and the schema (the agent never reads secret values; the human sets them); take a pre-migration backup (staging) and apply the migration; deploy web and worker; verify liveness and readiness; run the smoke set from `DEPLOYMENT.md` with synthetic data using the provider in test mode; replay a callback and confirm no double-count; record versions (app, migration, tax config, invoice template). Write `docs/operations/STAGING_RUNBOOK.md` with the real commands, health paths and rollback steps. Record results and the provider mode `test-mode` in `docs/engineering/TEST_EVIDENCE.md`. Case: IP-X-08 (staging smoke part).

## Process
1. **Explore (read-only):** read `DEPLOYMENT.md`, env schema, scripts and CI.
2. **Plan:** at most 6 bullets: steps, what the human supplies, rollback, risks. Wait for approval.
3. **Tests first:** write the smoke checklist as scripts or steps with expected results before running anything.
4. **Implement:** deploy; fix only configuration problems; code defects go to `90`.
5. **Verify:** run the checklist; record real output with timestamps.
6. **Self-review:** confirm no secret, customer name, real GSTIN or provider payload entered any file or log excerpt.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: runbook of real commands only, facts not intentions.
- Standards: `02-STANDARDS.md §S5` (env schema, stateless processes, migrations as a separate backward-compatible step with rollback note, health endpoints), §S10 (test mode only, signature verified, no false paid), §S2 (agent runtime: no production credentials).
- Do not build: new features, production deploys, DNS or certificate changes, live-mode provider setup.
- No new dependency.
- Never edit, skip or weaken a test; never touch production data or credentials.
- Human-only: accounts, secrets, DNS, provider activation, KYC, deploy approval.
- Never mark live payments or acceptance.

## Acceptance (done means)
- [ ] Staging web and worker running behind HTTPS; liveness and readiness pass
- [ ] Smoke passes: F1–F4 normal cases and the six failure cases, with a hand-checked invoice
- [ ] Callback replay confirmed: one receipt, no double-count; provider mode recorded `test-mode`
- [ ] Versions recorded: app, migration, tax config, template
- [ ] `docs/operations/STAGING_RUNBOOK.md` has real commands and a tested rollback or forward-fix note
- [ ] No secret or real data in logs, files or evidence
- [ ] `_state/PROGRESS.md` updated; IP-X-08 smoke part recorded

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered (IP-X-08 part), (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: env handling, migration step, smoke results, rollback note. Propose `docs: add staging runbook and smoke evidence` and a PR description (summary, test plan, security impact, AI-assistance record).

## Stop and ask if
Any of IP-01…IP-06 is open · the target is not staging · a command would touch production or live mode · a secret would be needed in the session · migration is not backward-compatible · smoke fails with a possible money or data-loss defect.
