# Lead email template

Placeholders in `{{double_braces}}` are filled from the lead fields.
Reply-To is set to `{{email}}` so answering the notification replies
directly to the lead.

## Subject

```text
New lead: {{full_name}} ({{form_name}})
```

## Body

```text
A new lead just came in via Facebook Lead Ads.

Name:        {{full_name}}
Phone:       {{phone}}
Email:       {{email}}

Form:        {{form_name}}
Campaign:    {{campaign}}
Submitted:   {{submitted_at}} (Europe/Berlin)

Custom answers:
{{custom_answers}}

—
Lead ID: {{lead_id}} · Delivered automatically via Make/Zapier
```

## Rules

- Missing optional values render as `—`, never as an empty placeholder.
- `{{custom_answers}}` is one `Question: Answer` line per custom form
  question, or `—` when the form has none.
- The lead ID in the footer is the deduplication key described in
  `docs/error-handling.md`.
