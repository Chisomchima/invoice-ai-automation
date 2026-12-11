# Novus Realty – Intelligent Invoice Processing

An n8n automation that watches a Gmail inbox, extracts invoice details with Claude, checks every value against the original document, and logs the result in Google Sheets. Every email gets a record, including the ones that fail.

Koya AI Automation Developer programme, Cohort 4, Week 1.

- **Video walkthrough:** [Loom link]
- **Slide deck:** [docs/Novus Realty invoice automation.pdf](docs/Novus%20Realty%20invoice%20automation.pdf)
- **One-page guide:** [docs/how-it-works.md](docs/how-it-works.md)
- **System documentation:** [docs/system-documentation.md](docs/system-documentation.md)
- **Testing evidence:** [testing/test-evidence.md](testing/test-evidence.md)

## How it works

| Stage | What happens |
| --- | --- |
| 1. Intake | Every 5 minutes, a Gmail search returns likely invoices (invoice-related words or an attachment). A loop handles one email at a time so data never mixes. |
| 2. Get text | PDF text if a PDF is attached, otherwise the email body. Fewer than 30 readable characters (a scanned image or empty email) stops here, so Claude never gets a blank page. |
| 3. Read and verify | Claude (n8n Information Extractor) classifies the email and extracts the fields into a fixed schema. A Code node checks every value against the source text and clears anything it can't find. |
| 4. Log and alert | New invoices go to the Invoices tab; resends (same invoice number + vendor) are skipped, or flagged if the total changed. Every email gets a Processing Log row. Anything needing a person emails the accounts team. |

A separate error workflow emails the team if a run crashes (for example, a Google Sheets error).

### The two key nodes

- **Readable Text?** (before Claude) stops scans, empty emails and unreadable attachments, so nothing is guessed from a blank page.
- **Validate Extraction** (after Claude) checks that the invoice number is printed, the total appears in the text (US or EU format), the currency has a real symbol or code, and dates are real. Anything unproven is cleared and saved as `needs_review`. Blank beats invented.

## Repository contents

```
workflows/
  invoice-processing.json   Main n8n workflow
  error-alert.json          Error Trigger → Gmail alert workflow
sheets/
  invoice-log-template.xlsx Google Sheet template: Invoices, Processing Log, Test Evidence, Status Key
docs/
  Novus Realty invoice automation.pdf  Slide deck
  system-documentation.md              System documentation
  how-it-works.md                      One-page guide: how it works and how to use it
  images/how-it-works.png              Pipeline diagram
testing/
  test-evidence.md          Results for the 10 test-pack emails
```

## Setup

1. Import `sheets/invoice-log-template.xlsx` into Google Sheets. Keep the column headers as they are.
2. In n8n, import both files from `workflows/`.
3. Connect credentials: Gmail (OAuth2), Google Sheets (OAuth2, one credential for all three Sheets nodes) and Anthropic.
4. In the **Settings** node, set `sheet_id` (from the sheet's URL) and `alert_email`.
5. In the main workflow's **Settings → Error workflow**, select the error-alert workflow.
6. Publish the main workflow. Only emails that arrive after publishing are picked up.

The workflow files contain no API keys: n8n exports credential references only.

## Statuses

| Status | Meaning |
| --- | --- |
| `logged` | Invoice saved; every check passed |
| `needs_review` | Saved, but a field is missing or failed a check (see error note) |
| `paid_receipt` | Receipt for a payment already made |
| `duplicate_skipped` | Same invoice number + vendor already logged with the same total |
| `possible_revision` | Same invoice, different total: confirm which to pay |
| `not_invoice` | Not a payable document |
| `failed_pdf_unreadable` | PDF could not be opened |
| `failed_no_text_layer` | Scanned PDF with no text (OCR out of scope) |
| `failed_unsupported_attachment` | Attachment is not a PDF and the body is not an invoice |
| `failed_empty_body` | No PDF and an empty email |
| `failed_ai_error` | Claude failed after 3 attempts |

## Known limits and next steps

- **Scanned PDFs** are logged for manual entry. Next: send the file to Claude, always marked `needs_review`.
- **One PDF per email** is processed; extras are noted.
- **A polling trigger only sees new mail.** Production fix: treat the inbox as a queue (fetch unlabelled emails oldest first, label each after it's logged), so nothing sent during downtime is missed.
