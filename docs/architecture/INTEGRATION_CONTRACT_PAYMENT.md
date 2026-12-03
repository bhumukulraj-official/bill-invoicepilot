# Integration contract — Payment link and callback (InvoicePilot)

Status: **proposed; payment-link provider, account, webhook and refund behavior not yet confirmed**. Owner: Client owner + Studio lead. Close IP-03/IP-04 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved payment-link provider; outbound creation/sharing of a provider-hosted payment link for an issued invoice and inbound payment callback for reconciliation. No card data, tax filing, IRN or TDS remittance. |
| Sandbox vs live | Provider test mode and synthetic invoices first; live only after provider/account and client approval. |
| Credentials / scopes | Server-side key/secret reference with minimum payment-link/read scopes; rotate at handover. |
| Webhook/callback | Verify callback signature, validate provider reference, invoice reference, amount/currency and persist before acknowledging. |
| Idempotency | Unique provider payment reference; duplicate callbacks cannot create duplicate receipts or double-count payment. |
| Failure / timeout | Provider unavailable, signature failure, amount/currency mismatch or timeout leaves the link/artifact `failed` or the invoice unpaid/retryable; no false payment status. |
| Retry | Bounded backoff for transient link/callback failures; permanent failures stop for operator review. Manual receipt entry remains explicitly labelled manual. |
| Reconciliation | Received amount + user-entered TDS + approved adjustments must reconcile under IP-05; TDS remains user-entered and unverified. |
| Data limits | No card/bank credentials touch the app. Logs and PDFs exclude provider secrets and unnecessary payer data. |
