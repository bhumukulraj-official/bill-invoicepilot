# Pilot specification — InvoicePilot

Status: **Proposed for client confirmation**. Price: **₹27,000**. Buyer: Freelancer / CA Firm. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Freelancers pay a CA for routine invoices. The buyer is a freelancer or small CA firm. The buyer pays the studio **₹27,000**; tax treatment is unconfirmed. The client pays payment-provider, hosting and other fees directly.

### Current workflow and cost baseline

Today the freelancer prepares invoices in Word/Excel, checks tax treatment with a CA, creates payment links separately and tracks receipts/TDS manually. Cost sits in CA/routine preparation fees, repetitive data entry and correction risk. Before M1, confirm invoices per month, current CA/tool spend, preparation minutes and payment-provider fees; no saving or compliance claim is made.

### Jobs to be done

1. Maintain the freelancer's customer and tax profile.
2. Create numbered invoices with client-confirmed tax configuration.
3. Render a downloadable PDF and a provider payment link.
4. Record received amounts and user-entered TDS deductions, with receipt/void behavior.

### Client-showable outcome

The client can issue a numbered invoice from an approved tax configuration, download a matching PDF, share a provider payment link and record receipts/TDS without double-counting. The app does not claim certified GST compliance, automatic TDS calculation/remittance or government IRN.

### Constraints and assumptions

- One freelancer/CA operator, one tax profile, one invoice sequence, one PDF template, one payment-link provider and one production environment. No tax filing, government IRN, certified tax advice or automatic TDS remittance.
- The request's “auto TDS” wording is explicitly re-scoped to **user-entered TDS with validation and receipt/TDS records**, subject to client sign-off (IP-07). Automatic TDS calculation/remittance is a later priced phase.
- The client supplies tax rates/configuration and accountant approval, GSTIN checks, invoice numbering, PDF template, payment provider/link/webhook, TDS entry/rounding and void/receipt behavior.
- Success means F1–F4 pass, numbering and totals are correct, payment/receipt states reconcile and the client signs off the evidence.

## 2. FRD-level behavior

### Roles and permissions

- **Freelancer/CA operator:** the only human role. Maintains profile/customers/tax config, creates/issues/voids invoices, records receipts/TDS and exports/downloads PDF/payment links.
- **Worker/service:** renders PDFs and processes approved payment-provider callbacks; cannot change tax config, issue/void invoices or mark payment without provider evidence.
- **Customer/payer:** may open the payment link and view the invoice shared with them; cannot edit invoice/tax/receipt records.
- **Anonymous/public:** no access to profiles, invoices, receipts or configuration.

### F1 — Maintain customer and tax profile

- **Actor:** Operator.
- **Input:** business/freelancer name, address, GSTIN/tax IDs, customer name/GSTIN/address and approved tax configuration.
- **Output:** saved profile/customer with validation status.
- **Validation:** required fields and lengths; GSTIN format where applicable; tax rates/config are explicitly approved by the client/accountant; no government GST API is assumed.
- **Empty state:** no profile/customer shows a create action and blocks invoice issue.
- **Error state:** invalid GSTIN/config preserves entered values and shows field errors; unapproved tax config cannot be used on an issued invoice.
- **Permission failure:** anonymous/customer cannot read/edit the profile; cross-business access is denied.

### F2 — Create numbered invoice with confirmed tax config

- **Actor:** Operator.
- **Input:** customer, invoice date, line items, quantities/rates, approved tax config and optional notes.
- **Output:** `Invoice` in `draft`, then `issued` with a unique sequential number and immutable issued snapshot.
- **Validation:** line items/amounts/tax calculations use integer minor units and approved rounding; numbering is gap-aware and unique per sequence; tax config version is recorded.
- **Empty state:** no invoice shows a create action and no number is consumed until the approved issue point.
- **Error state:** invalid item/tax/config or numbering conflict leaves the invoice draft and shows a retryable error.
- **Permission failure:** worker/customer cannot create/issue/edit; cross-business invoice access is denied.

### F3 — Render PDF and payment link

- **Actor:** Operator requests; worker renders/creates the link through the approved provider.
- **Input:** issued invoice snapshot, approved PDF template and payment-provider configuration.
- **Output:** downloadable PDF and `PaymentLink` with provider reference/status.
- **Validation:** PDF totals/number/tax match the issued snapshot; provider amount/currency matches; no card data touches the app.
- **Empty state:** no issued invoice means no PDF/payment link.
- **Error state:** render/provider failure leaves the invoice issued but the artifact/link `failed` and retryable; no false link/payment status.
- **Permission failure:** customer can only view/pay the shared invoice/link; worker cannot alter invoice/tax config; anonymous access is denied.

### F4 — Record received amount and user-entered TDS

- **Actor:** Operator records; worker may reconcile an approved provider callback.
- **Input:** invoice ID, received amount, receipt date, user-entered TDS amount/rate and optional provider reference.
- **Output:** `Receipt` and `TDSRecord`, updated invoice status `partially_paid`/`paid_or_void`, and a receipt/TDS summary.
- **Validation:** received + TDS + approved adjustments reconcile to the invoice under the approved rounding rule; TDS is user-entered and labelled unverified; duplicate provider references are rejected.
- **Empty state:** no receipts shows outstanding amount and no paid status.
- **Error state:** over-receipt, negative/invalid TDS or duplicate reference is rejected with a clear error; failed save leaves the invoice unchanged.
- **Permission failure:** worker cannot enter TDS or void; customer cannot record receipts; cross-business access is denied.

### State and action rules

`draft → issued → partially_paid → paid_or_void`

- Valid issue: `draft → issued` with unique number and immutable snapshot; edits after issue require a credit/void path, not silent overwrite.
- Valid partial receipt: `issued → partially_paid`; full reconciliation moves to `paid_or_void` as paid.
- Void: only an authorized operator with reason before/after payment per policy; paid invoices require the approved refund/void treatment and preserve receipt/TDS evidence.
- Failed PDF/payment-link generation leaves the invoice `issued` and the artifact retryable.
- Duplicate payment callbacks/receipts use the provider reference and cannot double-count.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| IP-01 | Tax rates/configuration, GSTIN checks and accountant approver | Client accountant | **Open — blocker** | Blocks F1/F2 and M1 |
| IP-02 | Invoice numbering sequence, gap/void behavior and issued immutability | Client accountant | **Open — blocker** | Blocks F2/F4 |
| IP-03 | PDF template, tax labels and payment-link provider/amount/currency | Client owner + provider | **Open — blocker** | Blocks F3 |
| IP-04 | Payment webhook/callback, receipt reconciliation and duplicate reference handling | Client owner + Studio lead | **Open — blocker** | Blocks F3/F4 |
| IP-05 | TDS entry/rate/rounding, receipt adjustments and paid/void rules | Client accountant | **Open — blocker** | Blocks F4 |
| IP-06 | E-invoicing applicability and accountant review wording | Client accountant | **Open — blocker** | Blocks compliance wording |
| IP-07 | Request wording re-scoped from “auto TDS” to user-entered TDS at ₹27,000 | Studio lead + Client owner | **Resolved for this pilot, client sign-off required** | Written in PRD/SCOPE/request; automatic calculation/remittance later |
| IP-08 | Named acceptance signatory and representative invoice/payment fixtures | Client owner | **Open — blocker** | Blocks M2/M3 |
| IP-09 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved tax, numbering, PDF, provider, TDS and acceptance-owner items must be closed before a development prompt is treated as build-ready.
