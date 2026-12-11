# Novus Realty Invoice Processing: System Documentation

Chima Chisom · December 2026

The system reads invoice emails from Gmail, extracts the details with Claude, checks every value against the original document, and logs the result in Google Sheets. Every email gets a record, including failures. Built with n8n, Gmail, Claude (Information Extractor) and Google Sheets.

## How it works

1. **Intake.** Every 5 minutes, a Gmail search returns likely invoices. A loop handles them one at a time.
2. **Get text.** PDF text if a PDF is attached, otherwise the email body. Under 30 readable characters (a scan or empty email) stops here.
3. **Read and verify.** Claude classifies the email and extracts the fields. Code clears any invoice number, currency or total not found in the source text and sets `needs_review`.
4. **Save and log.** New invoices go to the Invoices tab. A resend (same invoice number and vendor) is skipped, or flagged if the total changed. Every email gets a Processing Log row, and anything needing a person emails the accounts team.

## Statuses

`logged`, `needs_review`, `duplicate_skipped`, `possible_revision`, `not_invoice`, `failed_pdf_unreadable`, `failed_no_text_layer`, `failed_unsupported_attachment`, `failed_ai_error`. A separate error workflow emails the team if a run crashes.

## How to use it

Import the sheet template and both workflows. Connect Gmail, Google Sheets and Anthropic, fill in the Settings node (sheet ID, alert email), select the error workflow, and publish. Check results in the Processing Log; its file\_reference column links to each email.

## Limits

Scanned PDFs and extra PDFs in one email are logged for manual entry. Emails that arrive while the workflow is off are not fetched.
