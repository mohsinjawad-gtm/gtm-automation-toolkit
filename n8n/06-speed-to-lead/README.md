# ⚡ Speed-to-lead router

A demo request that waits until tomorrow is half dead. This answers the "who is this and who takes it?" question in about a minute.

Your form posts the lead to a webhook. n8n reads their website, Claude scores the fit (with quotes, so you can check it), the lead gets a rep by round robin, and hot ones land in Slack with a **drafted** reply.

By [Mohsin Jawad](https://github.com/mohsinjawad-gtm) · n8n template · free

## What lands in Slack

```
⚡ New hot lead for sam · fit 82 · asked for a call/price
Priya Shah, Head of Sales at Fernway Labs (priya@fernwaylabs.io)
> 12-person SDR team, wants pricing and a demo this month
Why: "we're hiring 4 more SDRs" | "pricing for 12 seats"

Draft reply (not sent):
Hi Priya, thanks for reaching out...
```

Every lead, hot or not, goes to the `Inbound leads` tab with the score, the reasons, the rep and a `problem` column (website not read, AI answer broke, and so on).

## How it works

```
Webhook /new-lead → clean the fields → read their homepage → Claude scores + drafts
    → pick a rep (round robin) ─┬─ Google Sheet: every lead
                                 └─ Hot? → Slack #inbound
```

## Set it up (about 15 min)

1. Import `workflow.json` into n8n.
2. Credentials: **Anthropic** (Header Auth, name `x-api-key`), **Google Sheets**, **Slack**.
3. Make a sheet with an `Inbound leads` tab and a Slack channel `#inbound` (or rename it in the node).
4. Edit **Config**: what you sell, your ideal customer, your reps (comma list of Slack names), the hot score and your booking link.
5. Point your form at the webhook URL (Tally, Typeform, Webflow, HubSpot forms and Zapier can all send a POST). Common field names like `email`, `name`, `company`, `website`, `message` are picked up automatically.
6. Send 5 test leads. Check the sheet. Then activate.

## Why it's built like this

- **Drafts, never sends.** A fast human reply beats a fast robot reply.
- **Scores show their work.** Every reason quotes the form or their site. No quote, no point.
- **Personal emails still count.** A gmail.com lead isn't junk. It just gets scored on what they wrote.
- **Cheap.** One Claude Haiku call per lead. 100 leads costs a few cents.
