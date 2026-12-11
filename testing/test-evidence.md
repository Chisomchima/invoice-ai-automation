# Testing evidence

All ten emails from the Cohort 4 Week 1 test pack, sent to the monitored inbox with the workflow published. TP-05 was sent after TP-01 had been logged.

> **To fill in:** replace each `[ ]` with the status and note from the Processing Log, and mark Passed. Remove this line when done.

| Test case | Email | Expected result | Actual result | Passed? | Notes or fix made |
| --- | --- | --- | --- | --- | --- |
| Normal invoice | TP-01 | One Invoices row: Meridian Plumbing & HVAC, INV-4471, dates, total, currency, `pdf_attachment`, `logged` | [ ] | [ ] | Alert sent for the `overdue` flag, as expected: the invoice is dated August 2026. |
| Different invoice layout | TP-02 | One Invoices row with the same fields; the statement's payment reference used as the invoice number | [ ] | [ ] | The subject has no "invoice" keyword, so `has:attachment` was added to the Gmail search. Prompt rule: use a "Reference" as the invoice number only when the vendor asks for it to be quoted on payment. |
| Invoice in email body | TP-03 | Brightline Solutions, INV-2038, 2026-08-12, 2026-08-26, 1750 USD, `email_body`; PDF path not used | [ ] | [ ] | Claude also noted the email came from a Gmail address rather than a Brightline domain: a useful fraud signal. |
| Missing required field | TP-04 | Row saved with available fields; missing field blank; `needs_review`; error note names the field | [ ] | [ ] | Validation clears any value not found in the source text, so a missing field stays blank. |
| Duplicate invoice | TP-05 | No new Invoices row; `duplicate_skipped` with the original row number | [ ] | [ ] | Duplicate key changed from sender email to invoice number + vendor name, since forwarded copies have a different sender. A changed total becomes `possible_revision`. Fix: first attempts fetched nothing because the workflow wasn't published when the emails were sent; now publish first, then send. |
| Non-invoice email | TP-06a | No Invoices row; `not_invoice` with Claude's reason | [ ] | [ ] | Subject says "Payment reminder", so the prompt lists payment-method reminders and "no payment due" notices as `not_invoice`. |
| Non-invoice email | TP-06b | No Invoices row; `not_invoice` | [ ] | [ ] | Claude classifies first, so mentioning "invoices" doesn't make an email an invoice. |
| Unsupported or corrupt attachment | TP-07a | Fails cleanly: `failed_pdf_unreadable` with the extractor error; alert sent | [ ] | [ ] | Extract From File has an error output to "Mark: PDF Unreadable". Fix: "Mark: AI Failed" was not connected, so a Claude failure would have stopped the loop; it now goes to the log. |
| Unsupported or corrupt attachment | TP-07b | `failed_no_text_layer`; Claude never called; alert sent | [ ] | [ ] | "Readable Text?" stops anything under 30 readable characters. Fix: a short email with a Word attachment was logged as an empty body; the count now includes the subject and a `failed_unsupported_attachment` status was added. |
| Unusual formatting | TP-08 | Vendoria Interiors B.V., 2026-08/VN-113, EUR, total converted from EU format, day-first dates; due date blank unless printed | [ ] | [ ] | Validation reads every number in US and EU formats to confirm the total. The prompt reads European dates day-first and keeps "within 30 days" as payment terms. |

## Extra checks

| Check | Result |
| --- | --- |
| Three emails arriving in one poll (TP-06a + TP-03 twice) | One run, three Processing Log rows (`not_invoice`, `logged`, `duplicate_skipped`), one Invoices row |
| Error workflow (sheet tab renamed on purpose) | [ ] |
