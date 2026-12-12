# 📅 Auto meeting-prep brief in Slack

You've got a call in 45 minutes and you know nothing about the company. This fixes that without you doing anything.

Every 15 minutes it checks your calendar. If a meeting with someone **outside your company** starts within the hour, it reads their website and DMs you a short brief in Slack. Every fact has a source.

By [Mohsin Jawad](https://github.com/mohsinjawad-gtm) · n8n template · free

## What lands in your DMs

```
📅 Demo with Acme · 2:00 PM
Jane Doe <jane@acme.io>

What they do: Scheduling software for multi-location clinics [1]
Worth mentioning:
• Launched a patient app last month [1]
• "Trusted by 40+ clinic groups" [2]
Probably cares about:
• Guess: rolling the app out across all locations
Ask them:
• How are you handling the rollout across sites?
• ...
Open with: ...

Sources: [1] https://acme.io  [2] https://acme.io/about
```

## How it works

```
Every 15 min → Google Calendar (next 60 min) → keep meetings with outside guests
    → fetch their homepage + /about → Claude writes a cited brief → Slack DM
```

It skips internal meetings and Gmail/Outlook addresses, and it remembers what it already briefed, so you get one DM per meeting.

## Set it up (about 10 min)

1. Import `workflow.json` into n8n.
2. Credentials: **Google Calendar**, **Anthropic** (Header Auth, name `x-api-key`), **Slack**.
3. Edit **Config**:
   - `yourDomain`: your company's email domain, so your teammates get skipped
   - `whatYouSell`: one sentence; the brief is written around it
   - `slackUser`: who gets the DM
4. Turn it on (activate). The "already briefed" memory only saves on live runs, not manual test runs.

## Good to know

- It only reads the homepage and `/about`. Want LinkedIn or news too? Add an Apify step before Claude.
- If a site has no readable text, the brief says so and just gives you questions to ask. No made-up facts.
