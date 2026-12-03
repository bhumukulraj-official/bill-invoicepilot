# Product requirements — InvoicePilot

Status: proposed for client confirmation. Budget envelope: ₹27,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business problem
Freelancers hire CA for ₹500/invoice. The original business claims are supplied assumptions, not independently validated market statistics.

## Users and intended result
- **Business owner/operator:** Freelancer / CA Firm; approves settings, outputs and exceptions.
- **End user/data subject:** the customer, member, applicant, signer or other affected person where the workflow requires one. Exact permissions and consent are confirmed at kickoff; no public signup by default.

## Pilot functional requirements
1. **F1:** Maintain freelancer customer and tax profile.
2. **F2:** Create numbered invoices with client-confirmed tax configuration.
3. **F3:** Render downloadable PDF and payment link.
4. **F4:** Record received amount and user-entered TDS deduction.

## Main user journey
The operator configures the approved inputs and provider sandbox → submits one eligible case → reviews the primary result → approves any external action → confirms the result/history. Human fallback remains available if an integration or model fails.

Domain lifecycle proposal: `draft → issued → partially_paid → paid_or_void`.

## Acceptance and success evidence
- Demonstrate F1–F4 using client-approved synthetic fixtures and retain sanitized evidence in the handover checklist.
- Validate one normal case, one invalid input, one permission failure and one provider failure before go-live. See TESTING_STRATEGY.md for feature-specific checks.
- No unsupported claims of accuracy, legal/tax compliance, saved costs, revenue uplift or production performance. Agree numeric targets using a real representative pilot dataset before acceptance.
- For asynchronous actions, show queued/failed/retry state rather than an incorrect success message. No silent data loss or duplicate external action on a retried input.

## Dependencies and launch constraints
- Do not claim certified GST compliance, automatic TDS correctness/remittance or government IRN. TDS is user-entered and labelled unverified.
- E-invoicing applicability requires accountant review. GST API access is not assumed.
- The request's “auto TDS” wording is explicitly re-scoped to user-entered TDS with validation and receipt/TDS records, subject to client sign-off.
- The client supplies tax rates/config and accountant approval, GSTIN checks, invoice numbering, PDF template, payment provider/link/webhook, TDS entry/rounding and void/receipt behavior (`PILOT_SPEC.md` §3).

## Non-functional baseline
Use HTTPS, server-side secrets, least-privileged operator access, integer minor-unit money, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable primary screens. Baseline workload is one business and the explicit limits above, not an unlimited multi-tenant SaaS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build
See `PILOT_SPEC.md` §3. IP-01 through IP-06 and IP-08 are unresolved build/acceptance blockers; IP-09 is a commercial gate. IP-07 records the proposed client re-scope from “auto TDS” to user-entered TDS at ₹27,000.
