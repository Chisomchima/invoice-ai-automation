# Invoice automation: how it works and how to use it

## What the system does

An n8n workflow checks the Novus Realty accounts inbox every 5 minutes, has Claude read each invoice, checks every value against the original document, and logs the result in Google Sheets. Every email gets a log row, including the ones that fail, and anything that needs a person triggers an email alert.

**Design rule: blank beats invented.** Claude does the reading; code decides what to trust. A value that can't be found in the source is cleared and the row is marked `needs_review`, never filled with a guess.

**Stack:** n8n · Gmail · Claude (via the n8n Information Extractor) · Google Sheets

## How it works

![Invoice pipeline: intake, get text, read and verify, save and log, with alerts to the accounts team](images/how-it-works.png)

Emails that fail gate 1 (scans, empty emails, unreadable PDFs) never reach Claude: they are logged as `failed_*` and alerted. A resend with the same invoice number, vendor and total is `duplicate_skipped`; a changed total is `possible_revision`. A separate error workflow emails the team if a run crashes.

## How to use it

**One-time setup:**

1. Import `sheets/invoice-log-template.xlsx` into Google Sheets. Keep the column headers exactly as they are.
2. In n8n, import both files from `workflows/`.
3. Connect credentials: Gmail (OAuth2), Google Sheets (OAuth2) and Anthropic. The workflow files hold no API keys.
4. In the **Settings** node, set `sheet_id` (from the sheet's URL) and `alert_email`. Optionally change `high_value_threshold` (default 5000). Set the recipient in the error workflow too.
5. In the main workflow's **Settings → Error workflow**, select the error-alert workflow.
6. Publish the main workflow. Only emails that arrive after publishing are picked up.

**Day to day:** work from the alert emails. Each gives the reason and a link to the email.

| Status or flag | What to do |
| --- | --- |
| `logged` | Nothing. The invoice is in the Invoices tab and passed every check |
| `needs_review` | Open the email from `file_reference`, fix the fields in the Invoices row, set the status to `logged` |
| `possible_revision` | Same invoice, different total. Confirm with the vendor which to pay, then update the existing row |
| `duplicate_skipped` | Nothing. Already logged with the same total |
| `failed_*` | Enter the invoice by hand, or ask the vendor for a readable PDF |
| `bank_details_change` | **Possible fraud.** Never pay until the vendor confirms by phone on a number you already have |
| Error-workflow email | Check the failed execution, fix the cause, then handle that poll's remaining emails by hand |

## Known limits

- **Scanned PDFs** have no text layer and are logged as `failed_no_text_layer` for manual entry (no OCR).
- **Only the first PDF** in an email is processed; extra PDFs are noted in `error_note`.
- **The trigger only sees new mail.** Emails that arrive while the workflow is off, or after a crash in the same poll, must be handled by hand.
- **Invoices without a number** are de-duplicated on vendor + amount + date, so check them by hand.

Full detail: [system-documentation.md](system-documentation.md).
