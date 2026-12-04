# 00 — Playbook · InvoicePilot (for the human operator)

## 1. Product, stack, gates
- **Product:** InvoicePilot, a ₹27,000 bounded pilot for one freelancer/CA operator. F1 customer and tax profile, F2 numbered invoice from approved tax config, F3 PDF and provider payment link, F4 received amount and user-entered TDS. Lifecycle `draft → issued → partially_paid → paid_or_void`.
- **Stack:** Next.js full-stack, PostgreSQL (Prisma proposed), one payment-link provider (not yet chosen), PDF library, worker process.
- **Gates (`docs/product/SCOPE.md`):** M1 scope feasibility (F1 inputs, sample data, provider sandbox success) · M2 reviewable pilot (F1–F4 and failures on staging) · M3 handover (acceptance tests, repo, deployment instructions, restore evidence, named signatory).

Paths starting `_state/` mean `ai-prompts/_state/`. Every prompt assumes the agent has only this repo.

## 2. Run order
Run numerically. **Exception:** `16` runs before any `20+` prompt. Commit after each green stage. Long stages: one chat per stage.

| Prompt | Mode · fresh chat | Attach | Artifact | Checkpoint question for you |
|---|---|---|---|---|
| `10-discovery-spec-lock` | Plan (read-only) · yes | all `docs/`, `01`, `02` | `_state/SPEC-LOCK.md` | Has the owner answered the 7 questions and approved or rejected each assumption? **Run first.** |
| `11-plan` | Plan · yes | SPEC-LOCK | `_state/PLAN.md` | Approve the slices and the named dependencies? |
| `12-scaffold` | Agent · no | PLAN | app skeleton, first commit | Do real commands run? Are versions pinned? Copy `01` to `AGENTS.md`. |
| `13-ci-guardrails` | Agent · no | PLAN | CI, CODEOWNERS, PR template | Set branch protection yourself (human-only). |
| `14-data-model` | Agent · no | SPEC-LOCK (IP-01, 02, 05) | schema, migrations, seed | Do constraints match the approved numbering and void rules? |
| `15-auth-permissions` | Agent · no | PLAN | auth, role checks, denial tests | Is there truly no signup route? |
| `16-cross-cutting-foundations` | Agent · no | PLAN | env, logger, errors, health, audit, money primitives | Any secret or PII visible in logs? |
| `20-feature-F1` | Plan then Agent · no | F1 docs | F1 + **golden example** | Review closely: every later prompt copies it. |
| `21-feature-F2` | Plan then Agent · no | F2 docs | draft, totals, issue, numbering | Hand-check one invoice's totals. |
| `22-feature-F3` | Plan then Agent · no | F3 docs | PDF render, link state, ports + fakes | Does the PDF equal the snapshot? |
| `23-feature-F4` | Plan then Agent · no | F4 docs | receipts, TDS, void, transitions | Is TDS labelled unverified everywhere? |
| `30-integration-payment-link` | Agent · no | contract | provider adapter, webhook intake | Provider test mode only? |
| `32-payments` | Agent · no | contract | server-side amount, callback reconciliation | Duplicate callback adds nothing? |
| `33-files-and-storage` | Agent · no | F3 | private PDF storage, download, retention | Is storage private? |
| `35-background-work` | Agent · no | ADR-004 | worker, jobs, retries | Failed jobs visible to the operator? |
| `38-ui-states-and-a11y` | Agent · no | UI docs | all screens and states | Check on a phone width. |
| `39-privacy-consent-retention` | Agent · no | SPEC-LOCK | inventory, retention, rights hooks | Counsel review items listed? |
| `50` → `57` | Agent · `53` yes | docs | tests, evidence | `53` in a fresh chat from docs only. |
| `60` → `63` | Plan/read-only · `62` yes | diff | findings | You read every changed file. |
| `70` → `73` | Agent (staging, docs only) · no | docs, evidence | staging, runbooks, handover, gate audit | Human-only items in §5 done? |
| `90` → `93` | utilities | as needed | — | — |

Plan Mode for `10`, `11`, `91` and review prompts. Run `53` and `62` in fresh chats. If the agent drifts, revert and refine the prompt instead of patching with follow-ups.

## 3. Traceability (case → prompt → level)

Cases `IP-F1…F4` come from `docs/engineering/TESTING_STRATEGY.md`. Cases `IP-X-nn` are derived from its "State, money and reconciliation" and "Security and operational" sections and the docs' invariants.

| Case | Proves | Feature prompt(s) | Level | Re-proved in |
|---|---|---|---|---|
| IP-F1-P | Valid profile/customer/GSTIN/approved config saves and is usable on a draft | 20 | unit + integration | 52 (J1) |
| IP-F1-F | Invalid GSTIN/config or missing fields rejected; denials | 20, 15 | unit + integration | 53, 52 (J3) |
| IP-F2-P | One unique number, immutable snapshot, correct minor-unit totals | 21 | unit + integration | 52 (J1) |
| IP-F2-F | Invalid line/tax, numbering conflict or stale config leaves draft, consumes no number | 21 | unit + integration | 54, 53 |
| IP-F3-P | PDF equals snapshot; link amount/currency/reference correct | 22, 30, 33 | unit + integration + contract | 52 (J1) |
| IP-F3-F | Render/provider failure retryable, no false status, no card data | 22, 35 | integration | 52 (J2), 53 |
| IP-F4-P | Receipt and TDS reconcile, status updates | 23 | unit + integration | 52 (J1) |
| IP-F4-F | Over-receipt, bad TDS, duplicate reference rejected; role denials | 23, 32 | unit + integration | 53, 54 |
| IP-X-01 | Every legal and illegal transition incl. void, failed PDF/link | 21, 23 | unit | 50 |
| IP-X-02 | Rounding, tax-inclusive/exclusive, zero/negative lines if allowed, TDS boundary | 21, 23 | unit | 50 |
| IP-X-03 | 100x minor-unit integrity through PDF and receipt | 22, 23 | integration | 51 |
| IP-X-04 | Replayed callback and double-submitted receipt give one receipt | 32, 23 | integration | 54 |
| IP-X-05 | Issued snapshot immutable; void keeps numbering and evidence | 14, 21, 23 | integration | 51 |
| IP-X-06 | Anonymous/customer/worker/cross-business denials across all resources | 15 | integration | 53 |
| IP-X-07 | Callback signature verified; logs/exports free of secrets and unapproved fields | 30, 16 | unit + integration | 53 |
| IP-X-08 | Staging smoke, restore drill, representative flow recorded, provider mode labelled | 70, 71 | operational | 55 |
| IP-X-09 | Concurrent issue gives distinct numbers; concurrent receipts guarded | 21, 23 | integration | 54 |
| IP-X-10 | Callback amount/currency mismatch leaves invoice unpaid, no receipt | 32 | unit + integration | 51 |
| IP-X-11 | Audit entry for issue, void, PDF/link, receipt/TDS, denied attempts | 16, 20–23 | integration | 53 |
| IP-X-12 | PDF not reachable without authorisation; retention setting honoured | 33, 39 | integration | 53 |

E2E journeys (`52`): **J1** operator sets profile, customer, approved tax config → issues → downloads PDF → link → callback → paid; **J2** provider failure shows failed link, invoice stays issued, retry works; **J3** anonymous and customer denied on operator pages.

## 4. Open-decision register (docs `PILOT_SPEC.md` §3)

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| IP-01 | Tax rates/config, GSTIN checks, accountant approver | Client accountant | 20, 21, 14, M1 |
| IP-02 | Numbering sequence, gap/void, issued immutability | Client accountant | 14, 21, 23 |
| IP-03 | PDF template, tax labels, provider, amount, currency | Client owner + provider | 22, 30, 32, 33, 38 |
| IP-04 | Webhook/callback, reconciliation, duplicate reference | Client owner + Studio lead | 22, 23, 30, 32, 35 |
| IP-05 | TDS entry/rate/rounding, adjustments, paid/void rules | Client accountant | 14, 23, 32 |
| IP-06 | E-invoicing applicability and accountant wording | Client accountant | 20, 22, 38, 72 |
| IP-07 | "Auto TDS" re-scoped to user-entered TDS | Studio lead + Client owner | Resolved; client sign-off still needed (record in `10`) |
| IP-08 | Acceptance signatory and invoice/payment fixtures | Client owner | 52, 55, 73 |
| IP-09 | Tax treatment, revisions, warranty/support, IP | Studio lead + Client owner | 72, 91 (commercial) |

`10` must run first. The owner answers before any gated prompt runs. Gaps G1–G12 in §8 are handled the same way.

## 5. Human-only tasks
Payment-provider account, KYC and live activation · provider test credentials · hosting, PostgreSQL and private storage accounts · DNS and HTTPS certificates · GST/TDS rules and approval by the client accountant · accountant approval of tax config · legal and counsel review (§10) · client sign-off and the named M3 signatory · production deploy and production secrets · branch protection and reviewer assignment · retention agreement · confirming a payment was received (never from a screenshot alone).

## 6. Operating the agent safely
Use a sandbox or dev container. No auto-accept for destructive commands. No production credentials or real invoices, GSTINs or customer data in any session. Keep `.env*` out of agent context with `.cursorignore`. Read every file in each diff before committing. Record tool and model in the PR description.

## 7. Working rules
One stage per chat for long stages. Commit after each green stage. Update `_state/PROGRESS.md` every stage. After a context reset use `92-resume-context.md`.

## 8. Doc gaps and contradictions (the prompts gate these)
- **G1** Conceptual model (`ARCHITECTURE.md`) has no `Business`, operator/session, invoice-sequence or PDF-artifact/job entity, yet `businessId` is everywhere and F1 stores business details. `14` proposes them as an assumption.
- **G2** Tax config appears both as `TaxProfile` rows and as env vars `TAX_CONFIG_VERSION`, `INVOICE_*` (`DEPLOYMENT.md`). Assumption: DB is authoritative, env only selects defaults.
- **G3** `paid_or_void` merges two outcomes. Void of a draft, void after partial payment and how void is stored are undefined (IP-02/IP-05).
- **G4** How a customer "views the shared invoice" is undefined. Assumption: revocable opaque share token per issued invoice, no listing.
- **G5** Operator provisioning and auth library undefined; docs say "no public signup".
- **G6** `PRD.md` has template residue (a model fallback, "submits one eligible case", "member, applicant, signer"). Ignored; there is no LLM.
- **G7** Invoice currency is not stated; `PAYMENT_CURRENCY` is env. Assumption INR only (IP-03).
- **G8** `DEPLOYMENT.md` ties retention to "IP-08", but IP-08 is acceptance signatory and fixtures. Retention has no owning decision. Raised in `10`.
- **G9** Worker job source undefined. Assumption: Postgres job table polled by `npm run worker`, no external queue.
- **G10** GSTIN check depth undefined (format vs checksum). Assumption: offline format and checksum only, no GST API.
- **G11** Tax-inclusive/exclusive appears in `TESTING_STRATEGY.md` (invoice maths) and in IP-09 (quote tax). Assigned to IP-01 for invoice maths.
- **G12** Link amount for partially paid invoices undefined (IP-03).

Standards conflicts: **C1** S3 erasure vs immutable snapshots and retention: immutability kept, owner and counsel decide. **C2** S10 examples name another provider's headers: the contract and chosen provider's docs govern. **C3** S3 consent: no consent screen in docs; not invented.

## 9. Skipped prompts
- `34-llm-features.md` — Skipped, `LLM = NO`; no model call in the docs.
- `36-realtime-or-live-updates.md` — Skipped, `REALTIME = NO`; status is read on page load and refresh.

## 10. For the client's counsel and accountant
GST rates, invoice content and numbering rules · e-invoicing applicability and wording (IP-06) · TDS treatment wording · DPDP role of the operator, notice and consent need, retention versus erasure (C1), processor contracts (hosting, storage, provider) · payment-provider terms · IP and licence terms (IP-09) · any statement shown to customers on the PDF or shared page.
