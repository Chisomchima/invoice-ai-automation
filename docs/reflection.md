# Reflection

## 1. In a business setting, what clarifying questions would you ask when assigned this project?

- **Volume and inbox:** How many invoices arrive a week, and do they come to a shared inbox, or should we set up a dedicated invoices@ address?
- **Where the data ends up:** Is the Google Sheet the final record, or does it feed an accounting system like Xero or QuickBooks? That decides the field formats and whether Sheets will scale.
- **Duplicates:** What counts as the same invoice? How should resends, revised invoices and payment reminders be handled?
- **Review and approval:** Who checks flagged invoices, and how should they be told: email, Slack or a review queue? Is there an amount above which approval is required?
- **Scope:** Do scanned or photographed invoices need to be read, and is there a budget for that? Which currencies and languages should we expect?
- **Risk:** Do we keep a list of known vendors and their bank details, to catch fake invoices and changed payment details?
- **Data handling:** Where may invoice data be stored, and for how long?

## 2. What was the most significant challenge you faced while building this automation, and what was its root cause?

Reliably getting emails into the workflow. During testing I sent several emails, but only one was ever processed: clicking "Execute workflow" always returned the same Meridian email.

There were two causes. A manual run of the Gmail Trigger fetches only the single newest matching email. And once published, a polling trigger only picks up emails that arrive after it was switched on; anything sent earlier is never fetched.

I fixed my process: publish first, then send, with TP-01 logged before TP-05. I then confirmed the loop by sending three emails within one 5-minute window: one poll fetched all three and logged each separately. The underlying lesson is that a polling trigger reacts to new events; it doesn't track what has been processed. Emails sent before setup, during downtime or after a crash can be missed silently, which is why I added a separate error workflow that emails me if a run crashes.

## 3. If you were to start this project again with your current knowledge, what is the one thing you would do differently to make the solution more robust or efficient?

I'd design the intake as a queue from the start instead of using the Gmail Trigger: a Schedule Trigger every 5 minutes, a Gmail search for every likely invoice email that doesn't yet have a "processed" label, sorted oldest first, with each email labelled done or review only after its row is written.

Anything missed through downtime, a crash or arriving before setup is then picked up automatically on the next run. Re-running can't create duplicates, and the accounts team can see each email's status in Gmail. It also guarantees originals are processed before resends. I would also set up error handling and a single Sheets credential on day one, rather than adding them after problems appeared.

## 4. What edge cases did you account for, and how did you account for them?

- **Invented values:** Claude is told never to guess. A Code node then checks every value against the source text: an invoice number that isn't printed is cleared, a currency with no symbol or code is cleared, a total that doesn't appear in the text is flagged, and any issue sets the status to `needs_review`.
- **Look-alike emails** (portal reminders, newsletters): Claude classifies each email first as an invoice, credit note, paid receipt, payment reminder or not an invoice.
- **Broken, scanned and unsupported files:** a corrupt PDF goes down the extractor's error route; fewer than 30 readable characters stops the email before Claude; non-PDF attachments get their own status. Each is logged with a note saying what to do.
- **Duplicates and revisions:** matched on invoice number plus a cleaned-up vendor name, so forwarded copies match too. Same total is skipped; a different total is flagged as a possible revision.
- **Several emails at once:** a loop processes them one at a time, so data doesn't mix and two copies arriving together produce only one row.
- **Formats:** European numbers (4.312,50) and day-first dates; payment terms like "net 30" are kept as terms, not turned into a calculated date.
- **Business risks:** flags for changed bank details (a common invoice-fraud pattern), overdue and high-value invoices, credit notes, and invoices addressed to another company.
- **Failures:** Claude is retried 3 times, then logged; every email gets a Processing Log row; anything needing a person triggers an alert; a separate error workflow emails me if a run crashes; the bot skips its own alert emails.
