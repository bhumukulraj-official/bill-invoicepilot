# Architecture — InvoicePilot

Status: proposed minimal design for the ₹27,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with one payment-link provider.** Modules: operator identity/customer/tax profile → invoice draft/numbering/issue → PDF renderer → provider payment link/callback → receipt/user-entered TDS reconciliation → audit/error handling. Every mutation passes server-side validation and business-scope authorization. No GST/IRN API or automatic TDS remittance exists.

Data flow: approved tax config + customer/lines → draft → issued immutable snapshot/number → PDF/payment link → provider callback/operator receipt → receipt/TDS records → paid/void status. PDF/link/provider work is retryable with explicit status; invoice issue and receipt writes are synchronous and transactional. A provider failure leaves visible retryable state and never false paid status.

## Conceptual data model and access

- `Customer(id,businessId,name,gstin,address,status)` — Operator read/write; Worker read.
- `TaxProfile(id,businessId,version,rates,config,approvedBy,approvedAt)` — Operator read/write/approve; Worker read.
- `Invoice(id,businessId,customerId,sequenceNumber,status,taxProfileVersion,issuedSnapshot,currency,totalMinor,createdAt)` — Operator read/write/issue/void; Worker read/render; Customer read shared issued only.
- `InvoiceLine(id,invoiceId,description,quantity,rateMinor,taxMinor,totalMinor)` — Operator read/write; Worker read.
- `PaymentLink(id,invoiceId,providerId,providerReference,amountMinor,currency,status)` — Operator read/create; Worker create/update; Customer use shared link.
- `Receipt(id,invoiceId,amountMinor,receivedAt,providerReference,createdBy)` — Operator read/create; Worker create from verified callback. Unique provider reference where applicable.
- `TDSRecord(id,invoiceId,amountMinor,rate,enteredBy,note,createdAt)` — Operator read/create; Worker read. User-entered and labelled unverified.
- `ProviderEvent(id,businessId,providerEventId,payloadHash,processedAt)` — Worker create; unique provider event/reference.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact customer/tax/provider fields.

All entities carry stable IDs, business scope and created/updated timestamps. Money is integer minor units with currency and approved rounding. Foreign keys prevent cross-business/customer/invoice relationships. Exact numbering constraints/indexes/retention are implemented after IP-01 to IP-05 close.

## State flow and invariants

`draft → issued → partially_paid → paid_or_void`

- Valid issue: `draft → issued` with unique number and immutable snapshot; edits require the approved credit/void path.
- Valid partial receipt: `issued → partially_paid`; full reconciliation moves to `paid_or_void` as paid.
- Void: authorized operator with reason and approved paid/unpaid treatment; receipt/TDS evidence is preserved.
- Failed PDF/payment-link generation leaves the invoice `issued` and the artifact retryable.
- Duplicate payment callbacks/receipts use the provider reference and cannot double-count.

Reject actions that do not apply to the current state and use version/transaction guards on numbering/receipt mutations. A failed provider action preserves retryable state and visible evidence. No preview or payment-link view marks an invoice paid.

## Security and privacy model

- Single-business scope. Every customer, tax profile, invoice, receipt and TDS query checks business ownership; public/customer routes expose only the shared issued invoice/payment link.
- Use one maintained operator auth mechanism with secure sessions. Worker cannot change tax config, issue/void or enter TDS. Customers cannot record receipts or view internal config.
- Verify payment callback signatures over the required payload and persist before acknowledging. Validate GSTIN/format, dates, quantities, rates, TDS and provider references; parameterize database access.
- Store money as integer minor units and use approved rounding. Record audit entries for issue, void, PDF/link, receipt/TDS and denied attempts; redact provider secrets and customer/tax fields.
- Use synthetic invoices and provider test mode until production approval. Agree retention/backup and provider terms before real billing.

## Product-specific safety / design decisions

- No certified GST compliance, automatic TDS correctness/remittance or government IRN claim is made.
- TDS is user-entered and labelled unverified; e-invoicing applicability requires accountant review.
- Issued invoices are immutable; receipts/TDS reconcile under the approved rule and duplicate references cannot double-count.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
