# Error handling and reliability

A lead pipeline is only useful if it fails loudly instead of silently.
These are the safeguards built into both the Make and Zapier versions.

## Deduplication

- Meta can deliver the same lead more than once (retries, test sends).
- The lead ID is included in the email subject footer, and the scenario
  checks a small log (spreadsheet / data store) of processed lead IDs
  before sending; a known ID is skipped.
- Result: one email per lead, even when the trigger fires twice.

## Missing or empty fields

- Optional form fields may be empty. The template prints `—` instead of a
  blank gap or a broken placeholder.
- If the email field itself is empty, the notification is still sent (the
  phone number is usually the important part) and Reply-To is omitted
  instead of failing the whole run.

## Retries and outages

- Make: the Gmail module has an error handler with automatic retries
  (exponential backoff). If it still fails, a notification goes to the
  owner so the lead can be fetched manually from Ads Manager.
- Zapier: failed tasks appear in the task history and can be replayed;
  email alerts for Zap errors are turned on.
- Neither tool can deliver while Meta or Google is down — the point of the
  handler is that a human hears about it the same day, not never.

## Permissions

- The Facebook connection needs ongoing Page access. Password changes or
  removed Page roles break the trigger without any visible error in Ads
  Manager, so the error notification doubles as a permission alarm.
- After any account change, send a test lead and watch it arrive.

## Privacy

- Lead data goes only to the designated inbox — no extra copies in logs
  beyond the lead ID used for deduplication.
- This documentation uses fictional example data only.
