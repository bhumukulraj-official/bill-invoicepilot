# Request — InvoicePilot

Planning record for the studio seed. This is the job a client would submit. No Nestlancer client account is attached yet.

- Repo name: `bill-invoicepilot`
- Source pack: `nestlancer-documentation/projects/19-invoicepilot`
- Request category: `webDevelopment`
- Intended buyer: Freelancer / CA Firm

## Title
InvoicePilot - GST Invoicing for Freelancers

## What was asked
Freelancers hire CA for ₹500/invoice. The original business claims are supplied assumptions, not independently validated market statistics.

## Build concept
GST-compliant invoices + auto TDS + payment links.

**Delivery review (proposed, not client-approved):** the ₹27,000 pilot uses GST-configured invoices and user-entered TDS with payment links. Automatic TDS calculation/remittance is not included; it requires written client re-scope and an accountant-reviewed later phase.

## Requirements
- **F1:** Maintain freelancer customer and tax profile.
- **F2:** Create numbered invoices with client-confirmed tax configuration.
- **F3:** Render downloadable PDF and payment link.
- **F4:** Record received amount and user-entered TDS deduction.

## Budget the request would carry
- Proposed: ₹27,000
- Same amount in paise for `POST /requests`: 2700000
- Currency: INR
- Flexible: no, until a client negotiates
- Deadline: not set

## Still open before seed
- Nestlancer client account (name, email, company)
- Preferred start date and deadline
- Whether budget min/max should differ from the proposed total
