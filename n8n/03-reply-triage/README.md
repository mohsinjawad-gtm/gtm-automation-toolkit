# 📥 Reply triage + drafted answers

Replies to your outreach get sorted, logged, and the good ones get a drafted answer waiting in Gmail. You open it, tweak a word, hit send.

By [Mohsin Jawad](https://github.com/mohsinjawad-gtm) · n8n template · free

## What happens to each reply

| Label | What you get |
|---|---|
| `interested` | Slack ping + a drafted reply with your booking link, saved in Gmail |
| `referral` | Slack ping + a draft thanking them and asking for the intro |
| `not_now` | A draft confirming when to follow up, plus the date in your log |
| `out_of_office` | Logged with their return date |
| `unsubscribe` | Logged and flagged `REMOVE FROM ALL SEQUENCES`. Never drafted |
| `not_interested`, `needs_review` | Logged for you to look at |

## How it works

```
Gmail (label: outreach-replies, every 5 min) → Claude labels it + drafts an answer
    ├─ Google Sheet: every reply
    ├─ Gmail: saves a draft (never sends)
    └─ Slack: heads-up for interested + referrals
```

## Set it up (about 10 min)

1. In Gmail, make a filter that adds the label `outreach-replies` to replies from your campaigns.
2. Import `workflow.json` into n8n.
3. Credentials: **Gmail**, **Anthropic** (Header Auth, name `x-api-key`), **Google Sheets**, **Slack**.
4. Make a sheet with a `Reply log` tab and a Slack channel `#hot-replies` (or rename it in the node).
5. Edit **Config**: what you sell, your booking link, your name. Then activate.

## Why it's built like this

- **Drafts, never sends.** The AI is right most of the time. "Most" isn't good enough for a prospect's inbox.
- **Unsubscribe always wins.** "Sounds cool, but take me off your list" counts as unsubscribe. Honour it in your sequencer right away. In a lot of places that's the law.
- **Cheap.** Uses Claude Haiku by default. Switch `model` in Config if you want.
