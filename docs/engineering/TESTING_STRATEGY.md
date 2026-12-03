# Testing and acceptance — InvoicePilot

Status: **cases defined; execution not yet recorded**. Use approved synthetic customers/invoices and a payment-provider test account. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| IP-F1-P / IP-F1-F | Customer/tax profile | **Pass:** valid business/customer/GSTIN/tax config saves with an approved config version and can be used on a draft. | **Fail:** invalid GSTIN/config or missing required fields is rejected with field errors; unapproved config cannot be issued; anonymous/customer/cross-business access is denied. |
| IP-F2-P / IP-F2-F | Numbered invoice | **Pass:** valid lines/approved tax config issue one unique number and an immutable snapshot with correct minor-unit totals/rounding. | **Fail:** invalid line/tax, numbering conflict or stale config leaves the invoice draft and consumes no number; worker/customer cannot issue; cross-business access is denied. |
| IP-F3-P / IP-F3-F | PDF/payment link | **Pass:** the PDF matches the issued snapshot and the provider link has the correct amount/currency/reference. | **Fail:** render/provider failure leaves a retryable artifact/link and no false status; customer cannot alter invoice; anonymous access is denied; no card data touches the app. |
| IP-F4-P / IP-F4-F | Receipt/TDS record | **Pass:** valid received amount and user-entered TDS reconcile under the approved rule and update partial/paid status with receipt/TDS evidence. | **Fail:** over-receipt, invalid/negative TDS, duplicate provider reference or failed save is rejected without changing the invoice; worker cannot enter TDS/void; customer cannot record receipts. |

## State, money and reconciliation checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including partial/full payment, void, failed PDF/link and duplicate callback.
- Test minor-unit rounding, tax-inclusive/exclusive calculations, zero/negative lines if allowed, TDS boundary and a 100x minor-unit integrity check through PDF/receipt.
- Replay the same provider callback and submit the same receipt twice; confirm one logical receipt and no double-counted paid amount.
- Verify issued snapshot immutability and that void/credit behavior preserves numbering and receipt/TDS evidence.

## Security and operational checks

- Anonymous/customer cannot read profiles, other invoices, receipts or tax config; worker cannot change tax config/issue/void/enter TDS.
- Provider callback signatures are verified; logs/exports exclude provider secrets and unapproved customer/tax fields.
- Staging smoke, backup restore and one representative profile/invoice/PDF/payment/receipt verification are recorded before M3. Provider test versus live evidence is labelled.

## Release gate / evidence register

No unresolved critical/high security, money-reconciliation or data-loss defect is accepted. The accountant/client owner approves F1–F4, tax/numbering/TDS/void policy and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Invoice evidence | Number, tax config version, line/total/rounding result and immutable snapshot |
| Payment evidence | Provider reference, amount/currency, receipt/TDS reconciliation and duplicate-callback result |
| Handover | Accepted limitations, retention owner and client signatory |
