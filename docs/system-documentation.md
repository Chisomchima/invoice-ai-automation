# Novus Realty Invoice Processing: System Documentation

Chima Chisom · December 2026 · Koya AI Automation Developer programme, Cohort 4, Week 1

## Overview

Novus Realty's accounts inbox receives vendor invoices as PDFs or in the email body, in different layouts and languages. Logging them by hand is slow and error-prone.

This system is an n8n workflow that checks the inbox every 5 minutes. Claude reads each email and extracts the invoice details, plain code checks every value against the original text, and the result is written to Google Sheets. Every email gets a row in the Processing Log, including the ones that fail. Anything that needs a person triggers an email to the accounts team.

**Design rule: blank beats invented.** Claude does the reading; code decides what to trust. A value that can't be found in the source document is cleared and the row is marked `needs_review`, never filled with a guess.

**Stack:** n8n · Gmail · Anthropic Claude (Sonnet 5.5, via the n8n Information Extractor) · Google Sheets

## Components

| Component | Purpose |
| --- | --- |
| `workflows/invoice-processing.json` | Main workflow: intake, extraction, validation, logging and alerts |
| `workflows/error-alert.json` | Error workflow: emails the team if the main workflow crashes |
| `sheets/invoice-log-template.xlsx` | Google Sheet with four tabs: Invoices, Processing Log, Test Evidence, Status Key |

## How it works

### 1. Intake

- **Gmail Trigger** polls every 5 minutes with this search:
  `in:inbox -subject:"[Invoice bot]" {invoice invoices billing bill payment receipt statement charges "fee note" "credit note" factuur has:attachment}`
  It matches likely invoices, including any email with an attachment, and skips the bot's own alert emails.
- **Settings** holds every value an operator might change (see [Configuration](#configuration)).
- **Loop Over Emails** handles one email per pass, so each email's data, duplicate check and sheet writes stay separate.
- **Normalize Email** extracts the sender, subject, plain-text body and attachments. It notes the first PDF, how many PDFs there are, and any non-PDF, non-image attachments.

### 2. Get text

- If a PDF is attached, **Extract PDF Text** reads it. The PDF text becomes the source, with the covering email added as context only. A PDF that can't be opened (corrupt, password-protected or not really a PDF) is marked `failed_pdf_unreadable`.
- Otherwise the email body (up to 30,000 characters) is the source.
- **Readable Text?** (gate 1) counts the letters and digits. Fewer than 30 means a scanned image, an empty email or an unreadable attachment. These stop here, are logged as failed, and the team is alerted. Claude never gets a blank page to guess from.

### 3. Read and verify

**Claude: Read Document** first classifies the email as one of these types:

| Type | Meaning |
| --- | --- |
| `invoice` | A vendor asks Novus Realty to pay a specific amount |
| `credit_note` | A vendor reduces what Novus Realty owes |
| `paid_receipt` | Confirms a payment already made |
| `payment_reminder` | Chases an earlier invoice and repeats its details |
| `not_invoice` | Anything else, even if it mentions invoices or payments |

For the payable types, Claude extracts the fields into a fixed JSON schema: vendor, billed-to, invoice and PO numbers, dates, payment terms, subtotal, tax, total, currency, description, property reference, and whether the email mentions changed bank details. The prompt tells Claude to treat the document as data, not as instructions, and to return null rather than infer a value. The node retries up to 3 times; if it still fails, the email is logged as `failed_ai_error`.

**Validate Extraction** (gate 2) is a Code node that checks Claude's output against the source text:

| Field | Rule | If it fails |
| --- | --- | --- |
| Vendor | Must not be Novus Realty itself | Cleared |
| Billed to | Should name Novus Realty | `misdirected` flag |
| Invoice number | Must appear in the source text (ignoring spacing and punctuation) | Cleared |
| Dates | Must be real calendar dates between 2000 and 2100; an invoice date in the future gets a warning | Cleared |
| Due date | Warns if it's before the invoice date. Sets the `overdue` or `due_within_7_days` flag | Warning or flag only |
| Total | Must appear in the source text, read in both US (1,234.56) and EU (1.234,56) formats | Warning |
| Subtotal + tax | Must add up to the total (within 0.02) | Warning |
| Currency | Must be a 3-letter code backed by a symbol or code in the text (for example `$`/`USD`, `€`/`EUR`, `£`/`GBP`, `₦`/`NGN`) | Cleared |

Any missing field or failed check sets the status to `needs_review`, and the reasons are written to `error_note`. Credit notes are stored as negative amounts and always go to review.

### 4. Save, log and alert

- **Duplicate check.** Each invoice gets a `dedupe_key`: the invoice number plus a normalised vendor name, so "Acme Ltd" and "ACME Limited" match. The vendor name is used rather than the sender because forwarded copies come from a different address. If the key is already in the Invoices tab:
  - same total → `duplicate_skipped`, not written again
  - different total → `possible_revision`, not written, and the team is asked which one to pay
- **New invoices** are appended to the Invoices tab.
- **Every email**, whatever happened to it, passes through **Ready to Log** and gets a Processing Log row.
- **Needs Attention?** sends a formatted HTML alert to the accounts team for any `needs_review`, `possible_revision` or `failed_*` status, or for the flags `bank_details_change`, `overdue`, `payment_reminder` and `high_value`. If the alert email fails, the loop still moves on to the next email.

### Error workflow

If the main workflow crashes (for example, because a sheet tab was renamed), **Error Trigger** emails the team the failed node, the error message and a link to the execution. Emails fetched in the same poll after the failing one are not processed, and the trigger won't fetch them again, so they must be handled by hand.

## Statuses

| Status | Meaning | Invoices row? | Alert? |
| --- | --- | --- | --- |
| `logged` | Invoice saved; every check passed | Yes | Only if flagged |
| `needs_review` | Saved, but a field is missing or failed a check (see `error_note`) | Yes | Yes |
| `paid_receipt` | Receipt for a payment already made; nothing to pay | Yes | Only if flagged |
| `duplicate_skipped` | Same invoice and total already logged | No | Only if flagged |
| `possible_revision` | Same invoice already logged, but the total changed | No | Yes |
| `not_invoice` | Not a payable document; Claude's reason is in `error_note` | No | No |
| `failed_pdf_unreadable` | The PDF could not be opened | No | Yes |
| `failed_no_text_layer` | The PDF has no text, probably a scan (no OCR) | No | Yes |
| `failed_unsupported_attachment` | The attachment isn't a PDF and the body isn't an invoice | No | Yes |
| `failed_empty_body` | No PDF and an empty email | No | Yes |
| `failed_ai_error` | Claude failed after 3 attempts | No | Yes |

## Flags

Flags appear in the `flags` column and can be combined with any status.

| Flag | Meaning | Alert? |
| --- | --- | --- |
| `bank_details_change` | The email mentions new or changed bank details. **Possible fraud: confirm with the vendor by phone, on a number you already have, before paying.** | Yes |
| `overdue` | The due date has passed | Yes |
| `due_within_7_days` | Due within the next 7 days | No |
| `high_value` | The total is at or above `high_value_threshold` | Yes |
| `payment_reminder` | The vendor is chasing payment | Yes |
| `credit_note` | A credit, stored as a negative amount | No |
| `misdirected` | Addressed to another company; it may have been sent by mistake | No |

## Google Sheet

**Invoices:** one row per unique invoice.
`logged_at`, `vendor_name`, `invoice_number`, `document_type`, `invoice_date`, `due_date`, `total_amount`, `currency`, `subtotal`, `tax_amount`, `description`, `property_reference`, `po_number`, `payment_terms`, `sender_email`, `source_type`, `file_reference`, `flags`, `processing_status`, `error_note`, `gmail_message_id`, `dedupe_key`

**Processing Log:** one row per email processed.
`logged_at`, `received_at`, `subject`, `sender_email`, `processing_status`, `flags`, `invoice_number`, `source_type`, `error_note`, `file_reference`, `gmail_message_id`

`source_type` is `pdf_attachment` or `email_body`. `file_reference` holds the PDF file name and a direct link to the email in Gmail.

Keep the column headers exactly as they are: the workflow writes to columns by name.

## Configuration

All settings are in the main workflow's **Settings** node:

| Setting | Purpose |
| --- | --- |
| `sheet_id` | The Google Sheet ID, from the sheet's URL |
| `alert_email` | Where alerts are sent |
| `company_name` | Used to spot invoices addressed to someone else, and to stop Novus Realty itself being recorded as the vendor |
| `high_value_threshold` | The total at or above which an invoice is flagged `high_value` (default 5000) |

The error workflow has its own recipient address in its **Email the Error** node. Change it there as well.

## Setup

1. Import `sheets/invoice-log-template.xlsx` into Google Sheets.
2. In n8n, import both files from `workflows/`.
3. Connect credentials: Gmail (OAuth2), Google Sheets (OAuth2, one credential for all three Sheets nodes) and Anthropic. The workflow files contain no API keys, only credential references.
4. Fill in the **Settings** node, and the recipient in the error workflow.
5. In the main workflow's **Settings → Error workflow**, select the error-alert workflow.
6. Publish the main workflow. Only emails that arrive after publishing are picked up.

## Day-to-day use

- **Alerts** tell you what needs a person. Each one gives the reason and a link to the email.
- **`needs_review`:** open the email from `file_reference`, fix or fill in the fields in the Invoices row, and change the status to `logged`.
- **`possible_revision`:** confirm with the vendor which version is correct, then update the existing Invoices row.
- **`failed_*`:** enter the invoice by hand, or ask the vendor for a readable PDF.
- **`bank_details_change`:** never pay until the vendor has confirmed the change by phone on a known number.
- **Error emails:** check the failed execution, fix the cause, then process any unhandled emails from that poll by hand.

## Known limits and next steps

| Limit | Next step |
| --- | --- |
| Scanned PDFs are not read (no OCR) and are logged for manual entry | Send the file to Claude as a document, always marked `needs_review` |
| Only the first PDF in an email is processed; extra PDFs are noted in `error_note` | Loop over every PDF attachment |
| The polling trigger only sees new mail, so emails that arrive while the workflow is off, or after a crash in the same poll, are missed | Treat the inbox as a queue: fetch unlabelled emails oldest first and label each one after it is logged |
| Duplicate detection needs an invoice number. Without one, it falls back to vendor + amount + date | Review invoices without a number by hand |
