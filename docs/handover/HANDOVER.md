# Handover — InvoicePilot

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹27,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for profile/tax, invoice, PDF/payment link and receipt/TDS |
| Live/staging application and worker | Not deployed | HTTPS URL, operator access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private invoice-PDF storage | Not configured | Access policy, retention and operator/customer-scoped download evidence |
| Payment-link provider and credentials | Not configured | Client-owned account, test/live webhook evidence and rotated secrets |
| Operational transfer | Not performed | Commands, worker/queue, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named accountant/owner signatory and approval date |

## Product-specific artifacts to verify

- Customer/tax profile with approved GSTIN checks and accountant-approved tax configuration.
- Unique numbered invoice with immutable issued snapshot and hand-checked tax/rounding/totals.
- Downloadable PDF matching the issued snapshot and provider payment link with matching amount/currency.
- Signed payment callback/receipt reconciliation with duplicate-reference handling; user-entered TDS and paid/void behavior are labelled correctly.
- Permission evidence: customer/worker/anonymous cannot alter invoice, tax, receipt or TDS records; no GST/IRN or auto-TDS claim.

## Open integration/compliance gates

- IP-01: tax rates/configuration, GSTIN checks and accountant approver — Client accountant — **Open — blocker**.
- IP-02: invoice numbering sequence, gap/void behavior and issued immutability — Client accountant — **Open — blocker**.
- IP-03: PDF template, tax labels and payment-link provider/amount/currency — Client owner + provider — **Open — blocker**.
- IP-04: payment webhook/callback, receipt reconciliation and duplicate reference handling — Client owner + Studio lead — **Open — blocker**.
- IP-05: TDS entry/rate/rounding, receipt adjustments and paid/void rules — Client accountant — **Open — blocker**.
- IP-06: e-invoicing applicability and accountant review wording — Client accountant — **Open — blocker**.
- IP-07: auto TDS re-scoped to user-entered TDS — Studio lead + Client owner — **Resolved for this pilot, client sign-off required**.
- IP-08: named acceptance signatory and representative invoice/payment fixtures — Client owner — **Open — blocker**.
- IP-09: tax, revisions, warranty/support and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, worker configuration, redacted `.env.example`, migrations, tax/invoice/template versions, synthetic fixtures, PDF/payment/receipt samples and known limitations. Invite the client to its own hosting, storage and payment provider rather than emailing passwords. Rotate temporary payment/session secrets and remove developer access only after the client verifies invoice, PDF, payment/receipt and restore. Confirm invoice/receipt/TDS/payment export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, provider test/live mode, invoice/payment/receipt IDs, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed InvoicePilot pilot for one freelancer/CA operator**. Do not call it built, GST-certified or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed invoice/customer/payment data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm tax/GSTIN/numbering/PDF/payment/TDS/void rules, e-invoicing wording, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
