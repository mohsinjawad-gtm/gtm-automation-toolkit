# 🧹 CRM hygiene check

Bad CRM data costs you twice: once when the email bounces, again when the rep stops trusting the CRM.

Every Sunday night this reads your HubSpot contacts and builds a **Fix list** sheet: what's wrong, a suggested fix, a link to the record and an empty `approved` column. A Slack summary tells you how bad it is. Nothing in HubSpot is changed.

By [Mohsin Jawad](https://github.com/mohsinjawad-gtm) · n8n template · free

## What it catches

| Problem | Suggested fix |
|---|---|
| Duplicate email | Merge into the oldest contact |
| Same name + company, different email | Check, then merge |
| Badly formed or bounced email | Fix it, or pull it from sequences |
| Role inbox (info@, sales@) | Find the right person |
| Personal email on a B2B contact | Add their work email |
| Missing company or job title | Fill it in (company is guessed from the email domain) |
| JOHN or john | "John" |

## How it works

```
Sundays 10pm → HubSpot contacts (paged) → simple rules → Slack summary + Fix list sheet
```

## Set it up (about 10 min)

1. In HubSpot: **Settings → Integrations → Private apps**, create one with `crm.objects.contacts.read`.
2. Import `workflow.json` into n8n, add the token as a **HubSpot App Token** credential, plus **Google Sheets** and **Slack**.
3. Make a `Fix list` tab and a `#revops` channel (or rename it in the node).
4. Edit **Config**: `portalId` and `b2bOnly` (turn off if you sell to consumers).
5. Run it by hand once. Big CRM? It reads up to 2,000 contacts per run; raise `maxRequests` in the HubSpot node for more.

## Why it's built like this

- **Suggest, don't change.** Merges can't be undone easily. A person approves each one.
- **No AI needed.** These are rules. Rules are free, fast and explainable.
