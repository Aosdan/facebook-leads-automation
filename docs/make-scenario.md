# Make scenario: Facebook Lead Ads → Gmail

## Modules

1. **Facebook Lead Ads — Watch Leads** (trigger)
   - Connected to the Facebook Page that runs the lead form.
   - Instant trigger (webhook), so a lead starts the scenario as soon as it
     is submitted instead of on a polling interval.
   - Selected form: the specific Lead Ads form for the campaign (one
     scenario per form keeps field mapping predictable).

2. **Tools — Set multiple variables** (normalisation)
   - `full_name`, `phone`, `email` from the lead's field data.
   - `form_name`, `campaign_name`, `ad_name` from the lead metadata.
   - `submitted_at` converted to Europe/Berlin time for readability.
   - Missing optional fields fall back to `—` instead of breaking the
     template (see `error-handling.md`).

3. **Gmail — Send an email**
   - To: the inbox that handles new enquiries.
   - Subject and body from [`../templates/lead-email.md`](../templates/lead-email.md).
   - Reply-To set to the lead's email address, so answering the notification
     writes straight back to the lead.

## Field mapping

| Lead Ads field        | Variable       | Used in email as        |
| --------------------- | -------------- | ----------------------- |
| `full_name`           | `full_name`    | Name                    |
| `phone_number`        | `phone`        | Phone (tap-to-call)     |
| `email`               | `email`        | Email + Reply-To        |
| form name (metadata)  | `form_name`    | Source form             |
| campaign (metadata)   | `campaign`     | Campaign                |
| `created_time`        | `submitted_at` | Submitted at (Berlin)   |

Custom form questions are appended as extra lines in the body, one
`Question: Answer` pair per line, so adding a question to the form never
silently drops information.

## Setup checklist

1. Connect the Facebook account with access to the Page in Make.
2. Pick the Page and the Lead Ads form in the trigger; send a test lead
   with Meta's Lead Ads Testing Tool.
3. Map the fields as above and run the scenario once with the test lead.
4. Check the email in Gmail (subject, Reply-To, time zone).
5. Turn the scenario on and set the error handler (see
   `error-handling.md`).

## Notes from practice

- Test leads from Meta's testing tool carry obviously fake data — filter or
  delete them so they are not mistaken for real enquiries.
- If the Page connection loses permissions (password change, revoked
  access), the trigger stops silently; the error notification is what makes
  that visible.
