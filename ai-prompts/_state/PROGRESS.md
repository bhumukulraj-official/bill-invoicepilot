# PROGRESS · InvoicePilot

Build agents update this file at the end of every stage. Status values: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`. Case status values: `NOT RUN`, `PASS`, `FAIL`. Never mark `PASS` without a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

## Prompts

| Prompt | Stage | Status | Commit / PR | Notes |
|---|---|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED | | |
| 11-plan | Start | NOT STARTED | | |
| 12-scaffold | Start | NOT STARTED | | |
| 13-ci-guardrails | Start | NOT STARTED | | |
| 14-data-model | Start | NOT STARTED | | |
| 15-auth-permissions | Start | NOT STARTED | | |
| 16-cross-cutting-foundations | Start | NOT STARTED | | |
| 20-feature-F1 | Build | NOT STARTED | | |
| 21-feature-F2 | Build | NOT STARTED | | |
| 22-feature-F3 | Build | NOT STARTED | | |
| 23-feature-F4 | Build | NOT STARTED | | |
| 30-integration-payment-link | Build | NOT STARTED | | |
| 32-payments | Build | NOT STARTED | | |
| 33-files-and-storage | Build | NOT STARTED | | |
| 35-background-work | Build | NOT STARTED | | |
| 38-ui-states-and-a11y | Build | NOT STARTED | | |
| 39-privacy-consent-retention | Build | NOT STARTED | | |
| 50-unit-test-gap-pass | Test | NOT STARTED | | |
| 51-integration-tests | Test | NOT STARTED | | |
| 52-e2e-acceptance | Test | NOT STARTED | | |
| 53-negative-security-privacy-tests | Test | NOT STARTED | | |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED | | |
| 55-test-evidence-register | Test | NOT STARTED | | |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED | | |
| 57-performance-smoke | Test | NOT STARTED | | |
| 60-self-review-and-human-pass | Review | NOT STARTED | | |
| 61-security-review | Review | NOT STARTED | | |
| 62-independent-review | Review | NOT STARTED | | |
| 63-supply-chain-and-license-audit | Review | NOT STARTED | | |
| 70-deployment-staging | Ship | NOT STARTED | | |
| 71-backup-restore-runbook | Ship | NOT STARTED | | |
| 72-handover-docs | Ship | NOT STARTED | | |
| 73-release-gate-audit | Ship | NOT STARTED | | |

Skipped: `34-llm-features` (LLM = NO), `36-realtime-or-live-updates` (REALTIME = NO). Utilities `90`–`93` are run on demand and not tracked here.

## Acceptance cases

| Case | Owning prompt(s) | Level | Status |
|---|---|---|---|
| IP-F1-P | 20 | unit + integration; e2e J1 in 52 | NOT RUN |
| IP-F1-F | 20, 15 | unit + integration; 53, e2e J3 in 52 | NOT RUN |
| IP-F2-P | 21 | unit + integration; e2e J1 in 52 | NOT RUN |
| IP-F2-F | 21 | unit + integration; 54, 53 | NOT RUN |
| IP-F3-P | 22, 30, 33 | unit + integration + contract; e2e J1 in 52 | NOT RUN |
| IP-F3-F | 22, 35 | integration; e2e J2 in 52, 53 | NOT RUN |
| IP-F4-P | 23 | unit + integration; e2e J1 in 52 | NOT RUN |
| IP-F4-F | 23, 32 | unit + integration; 53, 54 | NOT RUN |
| IP-X-01 | 21, 23 | unit; 50 | NOT RUN |
| IP-X-02 | 21, 23 | unit; 50 | NOT RUN |
| IP-X-03 | 22, 23 | integration; 51 | NOT RUN |
| IP-X-04 | 32, 23 | integration; 54 | NOT RUN |
| IP-X-05 | 14, 21, 23 | integration; 51 | NOT RUN |
| IP-X-06 | 15 | integration; 53 | NOT RUN |
| IP-X-07 | 30, 16 | unit + integration; 53 | NOT RUN |
| IP-X-08 | 70, 71 | operational; 55 | NOT RUN |
| IP-X-09 | 21, 23 | integration; 54 | NOT RUN |
| IP-X-10 | 32 | unit + integration; 51 | NOT RUN |
| IP-X-11 | 16, 20–23 | integration; 53 | NOT RUN |
| IP-X-12 | 33, 39 | integration; 53 | NOT RUN |

`IP-F*` IDs are from `docs/engineering/TESTING_STRATEGY.md`. `IP-X-*` IDs are derived from that file's state/money/security sections and the architecture invariants:
- IP-X-01 state transitions · IP-X-02 rounding and TDS boundary · IP-X-03 100x integrity · IP-X-04 replay and double receipt · IP-X-05 snapshot immutability and void evidence · IP-X-06 role and cross-business denials · IP-X-07 signature and log/export redaction · IP-X-08 staging smoke and restore · IP-X-09 concurrency guards · IP-X-10 callback amount/currency mismatch · IP-X-11 audit entries · IP-X-12 private PDF access and retention.

## Open decisions (copy status from `_state/SPEC-LOCK.md`)

| ID | Status | Approved assumption (if any) |
|---|---|---|
| IP-01 … IP-06, IP-08, IP-09 | OPEN | none |
| IP-07 | Resolved, client sign-off required | user-entered TDS only |

## Decisions and deviations

- **C1** S3 erasure vs immutable issued snapshots and invoice/receipt retention: immutability kept; owner and counsel decide. Raised in `10`.
- **C2** `02-STANDARDS.md §S10` names another provider's headers as an example; the contract and the chosen provider's documentation govern.
- **C3** No consent screen in the docs; none built until the owner decides in `10`.
- (agents append approved deviations here with ADR links)
