# Facebook Lead Ads → Gmail Automation

Documentation of a lead-routing automation I built and ran in practice with
**Make** and **Zapier**: new leads from Facebook Lead Ads are delivered to a
Gmail inbox as a clean, structured email within minutes, so no lead waits
unnoticed inside Ads Manager.

> This repository documents real automation work. It contains no client
> data, no credentials, and no production code — only the scenario design,
> setup steps, message template, and the error handling that made it
> reliable. All example data is fictional.

## The problem

Facebook Lead Ads collect name, phone, and email inside Meta's platform.
Without automation someone has to open Ads Manager (or the CRM tab in Meta
Business Suite) and check for new leads manually — leads go stale, and the
first response is slow. The fix is a small, boring, reliable pipeline:

```mermaid
flowchart LR
    A[Facebook Lead Ads form] -->|new lead| B{Make scenario<br/>or Zapier Zap}
    B --> C[Map fields:<br/>name, phone, email,<br/>form, campaign, time]
    C --> D[Format email<br/>from template]
    D --> E[Gmail inbox]
    B -.->|error| F[Error handler:<br/>retry + notify]
```

## What is documented here

- [`docs/make-scenario.md`](docs/make-scenario.md) — the Make version:
  module by module, field mapping, scheduling/webhook choice
- [`docs/zapier-zap.md`](docs/zapier-zap.md) — the Zapier version of the
  same flow, and when I would pick which tool
- [`docs/error-handling.md`](docs/error-handling.md) — deduplication,
  retries, missing fields, and what happens when Meta or Gmail is down
- [`templates/lead-email.md`](templates/lead-email.md) — the exact email
  template with placeholders
- [`examples/sample-lead.json`](examples/sample-lead.json) — a fictional
  lead payload in the shape Meta delivers

## Result

Every new lead arrives as one readable email with the contact details, the
form and campaign it came from, and the submission time — ready to reply to
or forward, with no manual checking of Ads Manager.

## Limits of this setup

- E-mail is the destination, not a CRM. For a sales team with stages
  and assignments this would need to write into a real CRM instead.
- The deduplication log is a small spreadsheet/data store. It works
  at low lead volume and would be the first thing to replace at scale.
- If the Facebook Page access breaks, the flow stops silently on
  Meta's side; the error notification only helps once a run fails.

## What I would change today

- Add a second destination (spreadsheet row) as an audit trail
- Include the ad name, not only form and campaign, in the subject
- A weekly test lead reminder, so permission breaks are found early
