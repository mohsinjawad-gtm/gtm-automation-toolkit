# 📝 Post-call follow-up

The call ends, the next one starts, and the follow-up email waits until 6pm. Or never.

Send the transcript to a webhook and in under a minute you get: a summary, their pains in their own words, next steps with owners, a CRM note to paste, and a follow-up email saved as a **Gmail draft**.

By [Mohsin Jawad](https://github.com/mohsinjawad-gtm) · n8n template · free

## What you get

| Where | What |
|---|---|
| Slack DM | Summary, deal risk, next steps, CRM note ready to paste |
| Gmail drafts | Follow-up email to the outside attendees. Never sent |
| Google Sheet | One row per call: pains, objections, next steps, risk |

## How it works

```
Webhook /call-ended → clean transcript → Claude: summary, pains, next steps, email
    ├─ Google Sheet: Call notes
    ├─ Gmail: save draft (never sends)
    └─ Slack: DM the rep
```

## Set it up (about 15 min)

1. Import `workflow.json` into n8n.
2. Credentials: **Anthropic** (Header Auth, name `x-api-key`), **Gmail**, **Google Sheets**, **Slack**.
3. Make a sheet with a `Call notes` tab.
4. Edit **Config**: your company domain (so teammates aren't emailed), what you sell, your name, booking link and default Slack user.
5. Send transcripts to the webhook. Fathom, Fireflies, tl;dv and Zoom can post one directly or through Zapier/Make. The body needs `transcript` (text, or a list of `{speaker, text}`). Optional: `title`, `attendees`, `rep_slack`.
6. Test with one old call first. Read the draft. Then turn it on.

## Why it's built like this

- **Pains are quotes, not guesses.** If they didn't say it, it's not in the email.
- **Drafts only.** You know things the transcript doesn't. Read it, then send.
- **Long calls stay cheap.** Transcripts over ~40k characters keep the start and the end, where intros and next steps live.
