# Cost — InvoicePilot

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹27,000
- Total in paise for payment APIs: 2700000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,400 | 540000 |
| Implement the approved pilot workflow | ₹14,850 | 1485000 |
| Acceptance tests and defect corrections | ₹4,050 | 405000 |
| Deployment instructions and handover | ₹2,700 | 270000 |
| **Total** | **₹27,000** | **2700000** |

## Payment schedule
- Advance, on accepted quote: ₹13,500 (1350000 paise)
- Final, on the agreed review gate: ₹13,500 (1350000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Tax filing, government IRN integration, certified tax advice, automatic TDS remittance. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| IP-01 tax rates/config/GSTIN checks/accountant approver | Client accountant | Open — blocker | M1; blocks profile/invoice |
| IP-02 invoice numbering/gap/void/issued immutability | Client accountant | Open — blocker | M1; blocks invoice/receipt |
| IP-03 PDF template/tax labels/payment-link provider/currency | Client owner + provider | Open — blocker | M1; blocks PDF/payment link |
| IP-04 payment webhook/receipt reconciliation/duplicate reference | Client owner + Studio lead | Open — blocker | M1; blocks payment/receipt |
| IP-05 TDS entry/rate/rounding/receipt/paid-void rules | Client accountant | Open — blocker | M1; blocks receipt/TDS |
| IP-06 e-invoicing applicability and accountant wording | Client accountant | Open — blocker | M1; blocks compliance wording |
| IP-08 acceptance signatory and invoice/payment fixtures | Client owner | Open — blocker | M2/M3; blocks acceptance |
| IP-07 request wording re-scoped from “auto TDS” to user-entered TDS at ₹27,000 | Studio lead + Client owner | Resolved for this pilot, client sign-off required | Written in PRD/SCOPE/request; automatic calculation/remittance later |
| IP-09 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
