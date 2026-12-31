# Zapier Zap: Facebook Lead Ads → Gmail

The same pipeline as the Make scenario, built as a Zap. I have run both;
the design is identical, only the tooling differs.

## Steps

1. **Trigger — Facebook Lead Ads: New Lead**
   - Account: the Facebook account with access to the Page.
   - Page and form selected explicitly (not "all forms"), so field mapping
     stays stable when new campaigns start.

2. **Action — Formatter by Zapier: Text / Date**
   - Clean the phone number (strip spaces, keep the country code).
   - Format `created_time` to `dd.MM.yyyy HH:mm` Europe/Berlin.

3. **Action — Gmail: Send Email**
   - To: the enquiries inbox.
   - Subject and body from [`../templates/lead-email.md`](../templates/lead-email.md).
   - Reply-To: the lead's email field.

## Make or Zapier?

| Aspect            | Make                              | Zapier                          |
| ----------------- | --------------------------------- | ------------------------------- |
| Flow view         | Visual canvas, easy to extend     | Linear steps, very quick setup  |
| Error handling    | Per-module handlers, retries      | Task history + auto-replay      |
| Field mapping     | Flexible functions inline         | Formatter steps                 |
| My pick when      | Flow will grow (CRM, sheets, …)   | One simple, stable route        |

For a single form → inbox route both are fine. As soon as a second
destination appears (spreadsheet log, CRM, WhatsApp notification), Make's
router and error handlers earn their keep.

## Setup checklist

1. Connect Facebook Lead Ads and Gmail accounts in Zapier.
2. Select Page + form, pull a test lead, map the fields.
3. Send a test email and verify subject, Reply-To, and time zone.
4. Turn the Zap on; check the first real lead in the task history.
