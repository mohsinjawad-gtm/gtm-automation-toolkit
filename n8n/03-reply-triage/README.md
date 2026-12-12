# Inbound reply triage (n8n template)

Stop digging through outreach replies. Every reply is labelled (interested, not now, referral, not interested, out of office, unsubscribe, needs review), logged to Google Sheets, and **interested replies and referrals ping Slack** so a rep answers while the lead is warm.

Built by [Mohsin Jawad](https://github.com/mohsinjawad-gtm), GTM automation engineer and former Senior SDR / Sales Manager.

## What it does

```
Gmail (label: outreach-replies, every 5 min) → Normalize → Claude (classify) → Parse → Build row
    ├─ Sheet: Reply log (every reply)
    └─ IF urgent → Slack #hot-replies
```

| Label | What happens |
|---|---|
| `interested`, `referral` | Logged + Slack alert with summary and suggested next step |
| `not_now` | Logged with the date they mentioned, for a follow-up task |
| `out_of_office` | Logged with return date |
| `unsubscribe` | Logged with `REMOVE FROM ALL SEQUENCES` in `compliance_flag` |
| `not_interested`, `needs_review` | Logged for a human |

## Setup

1. In Gmail, create a filter that applies the label `outreach-replies` to replies from your sequences.
2. Import `workflow.json` into n8n.
3. Credentials: **Gmail** (OAuth2), **Anthropic** (Header Auth, name `x-api-key`), **Google Sheets**, **Slack**.
4. Create a sheet with a tab `Reply log`, and a Slack channel `#hot-replies` (or change it in the Slack node).
5. Activate.

## Design choices

- **No auto-replies.** Classification is right most of the time, and "most" isn't good enough for a prospect's inbox. A human replies.
- **Unsubscribe wins.** If any sentence asks to stop contact, the label is `unsubscribe`, even when the rest sounds positive. Honour these in your sequencer right away. In many countries that's a legal requirement.
- **Cheap model.** Classification uses Claude Haiku by default. Change `model` in Config if you prefer.

MIT licensed.
