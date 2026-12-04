# 55 — Test evidence register · InvoicePilot

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `50`–`54` merged. Re-run it after `56` and `57` (which append their own sections) and again after `70` and `71`, to add staging smoke and restore results.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (Release gate / evidence register), `docs/handover/HANDOVER.md` (Acceptance evidence), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7, §S9), `_state/PROGRESS.md`
**Anchor:** none (documentation of results).
**Gate:** IP-08 (fixtures and acceptance signatory) before anything is labelled acceptance evidence.
**Human inputs needed:** reviewer name for each result; provider mode actually used
**Produces:** `docs/engineering/TEST_EVIDENCE.md` (created here, or completed if `56`/`57` already started it; `TESTING_STRATEGY.md` itself stays unchanged) and `_state/PROGRESS.md` case statuses. Protected files: none.

## Role
A senior engineer recording truthful test evidence for an invoicing pilot that will be signed off by an accountant.

## Context
- Required record (`docs/engineering/TESTING_STRATEGY.md`): test ID, fixture ID, environment, provider mode, result, timestamp, reviewer. Additional evidence rows: invoice evidence (number, tax config version, line/total/rounding, immutable snapshot), payment evidence (provider reference, amount/currency, receipt/TDS reconciliation, duplicate-callback result), handover (accepted limitations, retention owner, client signatory).
- Every result in the docs currently reads **NOT RUN**. Only a recorded run may change that.
- Provider mode must be labelled: `fake`, `test-mode`, or `live`. Live is never used by agents.
- 20 cases are tracked in `_state/PROGRESS.md`: IP-F1-P/F … IP-F4-P/F and IP-X-01…12.
- IP-X-08 (staging smoke and restore) can only be filled after `70` and `71`.
- Release gate: no unresolved critical/high security, money-reconciliation or data-loss defect; accountant/client owner approves F1–F4 and policies.

## Task
Run the complete suite (unit, integration, E2E, security, concurrency, accessibility, performance smoke), capture the real command output, and create `docs/engineering/TEST_EVIDENCE.md` with one row per case: ID, fixture ID, environment, provider mode, result (`PASS`/`FAIL`/`NOT RUN`), timestamp, reviewer (blank until the human fills it), and a pointer to the sanitised artifact (log excerpt, screenshot, report path). Add the invoice, payment and handover evidence tables with real values from a hand-checked synthetic invoice. Update `_state/PROGRESS.md` case statuses to match. Mark anything not run as `NOT RUN` with the reason.

## Process
1. **Explore (read-only):** read the docs, the suites and `_state/PROGRESS.md`.
2. **Plan:** at most 6 bullets: runs needed, artifacts to capture, cases that cannot run yet.
3. **Tests first:** not applicable; the run is the work. Do not edit tests.
4. **Implement:** produce the register file and update `_state/PROGRESS.md`.
5. **Verify:** each `PASS` row cites a run and a timestamp that exist in the captured output.
6. **Self-review the diff:** confirm no result is claimed without a recorded run and no artifact holds real data or secrets.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts only, short rows, no narrative.
- Standards: `02-STANDARDS.md §S7` (evidence format; unrun means `NOT RUN`), §S9 (definition of done needs a green run), §S1 V16 (artifacts exclude secrets and personal data).
- Do not build or change product code or tests.
- Never claim a pass without a recorded run; never claim acceptance, payment or GST compliance.
- No new dependency.
- Never edit, skip or weaken a test to improve the table.
- Artifacts are sanitised: no real GSTIN, customer, invoice, key or payload.
- Do not edit the existing `docs/engineering/TESTING_STRATEGY.md`. Propose any change to it in the report.

## Acceptance (done means)
- [ ] `docs/engineering/TEST_EVIDENCE.md` lists all 20 cases with the required fields
- [ ] Every `PASS` has a timestamped run and a sanitised artifact; every other case says `FAIL` or `NOT RUN` with a reason
- [ ] Provider mode labelled on every row
- [ ] Invoice and payment evidence tables hold real values from a hand-checked synthetic invoice
- [ ] `_state/PROGRESS.md` statuses match the register
- [ ] Diff contains only the register and `_state/PROGRESS.md`

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs with final status, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: every `PASS` row and every `NOT RUN`. Propose `docs: record test evidence register` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A test fails (report, do not hide) · fixtures are not approved (IP-08) and the register would be shown as acceptance evidence · an artifact contains real data.
