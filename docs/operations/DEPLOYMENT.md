# Deployment, integrations and operations — InvoicePilot

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, payment-link provider, database, PDF storage or production URL exists yet. Runtime: one Next.js full-stack application with one payment-link provider, a PDF-rendering library/worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS and raw-body webhook support, one PostgreSQL database and private invoice-PDF storage.
- One approved payment-link provider/account with amount/currency support and webhook (IP-03/IP-04). Client accountant supplies tax rates/configuration/GSTIN checks (IP-01), invoice numbering/gap/void/immutability (IP-02), PDF template/tax labels (IP-03), TDS entry/rate/rounding/receipt/paid/void rules (IP-05), e-invoicing applicability/review wording (IP-06), representative invoices/payments and acceptance signatory.
- The client pays payment-provider, hosting, storage and transaction fees directly. No GST/IRN government API or automatic TDS remittance account is required.

## Provider-specific readiness

Close IP-01 to IP-06 before activation. Verify `../architecture/INTEGRATION_CONTRACT_PAYMENT.md` in provider test mode: payment-link amount/currency, signed callback, receipt reconciliation and duplicate reference. Hand-check invoice numbering, tax totals, PDF snapshot and user-entered TDS. A provider failure must leave the invoice issued/unpaid or the link retryable, never a false paid status.

## Environment separation

Use separate synthetic development, staging and production operators, databases, invoice sequences and payment modes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and operator session.
- `TAX_CONFIG_VERSION`, `GSTIN_VALIDATION_MODE`, `INVOICE_NUMBER_PREFIX`, `INVOICE_SEQUENCE_RULE`, `INVOICE_ROUNDING_MODE` — approved tax/numbering behavior.
- `PDF_TEMPLATE_VERSION`, `PDF_STORAGE_DIR` or `PDF_BUCKET`, `PDF_RETENTION_DAYS` — private invoice PDF and retention.
- `PAYMENT_PROVIDER`, `PAYMENT_API_BASE_URL`, `PAYMENT_KEY_ID`, `PAYMENT_KEY_SECRET`, `PAYMENT_WEBHOOK_SECRET`, `PAYMENT_CURRENCY` — approved payment-link path.
- `TDS_ENTRY_MODE=user_entered`, `RECEIPT_RECONCILIATION_RULE`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — user-entered TDS, reconciliation and sanitized logging.

Never commit real customer/invoice financial data, GST identifiers, PDFs, provider keys or session secrets. Use synthetic invoices until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js, the PDF library and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private PDF storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed PDF/payment worker with `npm run worker`. Configure the payment test webhook with raw-body signature verification. Run F1–F4 smoke and failure cases: invalid GSTIN/tax config, numbering conflict, PDF/provider failure, duplicate callback and over-receipt/invalid TDS.
4. Verify hand-checked invoice totals/tax/rounding, unique numbering and immutable issued snapshot, PDF match, payment-link amount/currency, callback reconciliation and user-entered TDS/receipt/void behavior. Replay callbacks and confirm no double-count.
5. Deploy production only after client approval. Record version, migration, tax/invoice/template versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client accountant/technical contact owns database/PDF backups, payment account recovery and invoice retention. Proposed baseline until IP-08 closes: daily encrypted PostgreSQL and private-PDF backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Invoice/receipt/TDS/payment retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe invoice numbering conflicts, PDF failures, payment-link/callback errors, reconciliation mismatches, storage growth, database health and backup age. Alert through one client-approved channel without invoice/customer/payment payloads or secrets. Track payment/hosting/storage usage against the approved cap; no government filing or TDS remittance is implied.

## Minimal incident runbook

- **Payment outage/expired credential:** pause link creation/reconciliation, preserve pending invoices/callbacks, rotate/re-authorize and reconcile idempotently; verify no duplicate receipts.
- **Incorrect tax/invoice/TDS:** stop issue/payment-link/receipt actions, preserve tax/invoice versions, obtain accountant correction and identify affected invoices; never silently overwrite issued records.
- **Invoice/customer data exposure:** revoke affected sessions/PDF access/provider keys, stop public sharing, preserve sanitized evidence and notify the client owner under the approved response process.
- **Bad deploy/migration:** stop worker/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
