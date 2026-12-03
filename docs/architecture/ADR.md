# Architecture Decision Records — InvoicePilot

These records cover the ₹27,000 bounded pilot for one freelancer/CA operator, one invoice sequence and one payment-link provider.

## ADR-001 — Next.js full-stack application with one payment-link provider

- **Status:** Accepted
- **Context:** The request mentioned automatic TDS, but the approved workflow uses user-entered TDS and a payment link. Automatic tax calculation/remittance and government IRN are separate regulated/integration work.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and one payment-link provider. Keep tax configuration client-confirmed and TDS user-entered with validation. Do not add GST API, IRN or automatic TDS remittance.
- **Consequences:** The pilot has one provider contract and no government dependency. The client must sign off the TDS re-scope (IP-07). Automatic TDS/IRN requires a new ADR, professional review and scope/price decision.

## ADR-002 — PostgreSQL with immutable issued invoices and integer money

- **Status:** Accepted
- **Context:** Invoice numbering, tax totals, receipts and TDS must reconcile and must not be silently rewritten after issue.
- **Decision:** Use PostgreSQL for `Customer`, `TaxProfile`, `Invoice`, `InvoiceLine`, `PaymentLink`, `Receipt`, `TDSRecord`, `ProviderEvent` and `AuditEntry`. Store money as integer minor units with currency and approved rounding. Issue creates an immutable snapshot and unique sequence number; receipts/TDS reference the invoice and provider reference with uniqueness where applicable.
- **Consequences:** Totals and payment states are reproducible. The client must approve numbering, tax and void/receipt rules. Exact indexes/constraints are set after IP-01 to IP-05 close.

## ADR-003 — Single-operator authorization and customer payment view

- **Status:** Accepted
- **Context:** The pilot has one freelancer/CA operator. Customers may pay through a link but must not access internal tax/receipt configuration.
- **Decision:** Use one maintained operator authentication mechanism with secure sessions and business-scoped authorization. Worker may render PDFs/process approved provider callbacks but cannot change tax config, issue/void or enter TDS. Customer payment access is limited to the shared invoice/link and provider-hosted payment; no public invoice list exists.
- **Consequences:** No multi-user RBAC or customer portal is built. The client must own operator offboarding and provider secrets. A multi-client CA portal needs a new ADR and price.

## ADR-004 — Provider-hosted payment link and idempotent reconciliation

- **Status:** Accepted
- **Context:** Payment callbacks can repeat and provider timeouts can occur after acceptance. Receipts and TDS must not be double-counted.
- **Decision:** Use the approved provider-hosted payment link and verify any callback signature over the required payload. Persist provider events with unique provider reference before acknowledging. Reconcile receipts only against the issued invoice amount/currency and the approved TDS/adjustment rule. PDF rendering and link creation are retryable jobs/actions with explicit status; no card data touches the app.
- **Consequences:** Provider outages leave visible retryable artifacts/links and no false paid status. The operator reviews permanent failures and TDS entries. Automatic TDS/IRN or additional payment providers require new scope and professional review.
