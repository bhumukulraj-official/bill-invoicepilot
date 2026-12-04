# 72 — Handover documentation · InvoicePilot

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `63`, `70`, `71`.
**Attach / @-reference:** `docs/handover/HANDOVER.md` (deliverable register, product-specific artifacts, source and access transfer), `docs/operations/DEPLOYMENT.md`, `docs/engineering/TEST_EVIDENCE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S13, §S8), the final code, `_state/PROGRESS.md`, dependency audit from `63`
**Anchor:** none
**Gate:** IP-06 (approved wording, so no unapproved claim is written), IP-09 (licence, IP, warranty and support terms: do not state terms that are not agreed).
**Human inputs needed:** agreed commercial terms, support contact, acceptance signatory (IP-08)
**Produces:** `docs/handover/AS_BUILT.md`, `docs/handover/DATA_INVENTORY.md`, `docs/handover/SECRETS_AND_ROTATION.md`, `docs/handover/DEPENDENCIES_AND_LICENSES.md`, `docs/handover/LIMITATIONS.md` and `CHANGELOG.md` (Keep a Changelog 1.1.0), all new files. The original `docs/handover/HANDOVER.md` is not edited; propose changes in the report. Protected files: none.

## Role
A senior engineer documenting what was actually built, for a client's accountant and technical contact.

## Context
- The handover checklist lists: approved request/quote, repository and licence/IP terms, F1–F4 workflow evidence, staging application and worker, schema and migrations with a tested restore, private PDF storage with access policy and retention, provider account and rotated secrets, operational transfer (commands, worker, monitoring, backup owner, runbook), final acceptance (`docs/handover/HANDOVER.md`).
- Product artifacts to verify: approved GSTIN checks and tax config; unique numbered invoice with immutable snapshot and hand-checked totals; PDF matching the snapshot and a link with matching amount/currency; signed callback reconciliation with duplicate handling; user-entered TDS and paid/void labelled correctly; permission evidence.
- Transfer: invite the client to its own hosting, storage and payment account; rotate temporary payment and session secrets; remove developer access only after the client verifies invoice, PDF, payment/receipt and restore.
- Truthful description: "proposed InvoicePilot pilot for one freelancer/CA operator" until evidence and acceptance exist. Never call it GST-certified, delivered or compliant.
- The pilot excludes tax filing, IRN, certified tax advice, automatic TDS, multi-tenancy, mobile apps, migration, 24/7 support and compliance certification.
- Env variable names from `docs/operations/DEPLOYMENT.md` and the schema in the code.

## Task
From the final code and evidence only, write: as-built architecture (modules, data model, state machine, worker jobs, routes, environments, health paths, commands that exist); the data inventory rendered from the data-source in `39` with processors (hosting, PostgreSQL, PDF storage, payment provider), retention settings and how to view/correct/erase per the approved rule; the secrets list (names only, owner, where stored, rotation steps for `SESSION_SECRET`, `PAYMENT_KEY_SECRET`, `PAYMENT_WEBHOOK_SECRET`, database credentials, including the old-secret retry note); the dependency and licence list from `63`; known limitations and open items (every open IP decision, G-items still open, what is manual, what is fake-provider only); a `CHANGELOG.md`. State each limitation plainly, including "TDS is user-entered and unverified" and "e-invoicing applicability needs accountant review".

## Process
1. **Explore (read-only):** read the code, scripts, env schema and evidence. Do not rely on the plan.
2. **Plan:** at most 6 bullets: files, sources for each fact, gaps.
3. **Tests first:** not applicable. Check each documented command actually runs.
4. **Implement:** write docs only.
5. **Verify:** run every command you document; confirm each env name exists in the schema; confirm each route and table named exists.
6. **Self-review:** remove anything intended but not built.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts only, short sentences, no promises.
- Standards: `02-STANDARDS.md §S13` (as-built docs, ADR for deviations), §S3 (inventory, processors, retention, no legal conclusions), §S8 (Keep a Changelog 1.1.0, SemVer: `0.x` until M3).
- Do not build or change code or tests.
- No new dependency.
- Do not edit `docs/handover/HANDOVER.md` or any other existing doc; do not record acceptance, payment or delivery as done.
- Never include a secret value, real GSTIN, customer or invoice data.
- Do not state compliance, certification, SLA or warranty terms.

## Acceptance (done means)
- [ ] Every documented command, env name, route, table and job exists in the code and was checked
- [ ] Data inventory, processors and retention settings match the code
- [ ] Secrets list contains names, owners and rotation steps and no values
- [ ] Limitations list includes every open IP decision and every manual or fake-only part
- [ ] Licence list matches `63`; `CHANGELOG.md` follows Keep a Changelog
- [ ] No unapproved compliance, IRN, auto-TDS, certification or acceptance claim
- [ ] Diff contains only new documentation files
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs referenced, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: limitations, data inventory, secrets list. Add a list of proposed edits to `docs/handover/HANDOVER.md` for the human. Propose `docs: add as-built handover pack` and a PR description (summary, test plan, privacy impact, AI-assistance record).

## Stop and ask if
The code and the docs disagree (document the code, report the difference) · IP-06 wording is unapproved and a statement needs it · commercial terms (IP-09) would have to be invented.
