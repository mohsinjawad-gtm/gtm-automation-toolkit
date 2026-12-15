# 🧊 Stale-deal digest

As a sales manager, my pipeline review always found the same three things: deals with no next step, deals nobody touched in weeks, and close dates that already passed.

This finds them every weekday morning and posts **one Slack message**, grouped by rep, worst first. No AI and no cost per deal. It only reads HubSpot.

By [Mohsin Jawad](https://github.com/mohsinjawad-gtm) · n8n template · free

## What lands in Slack

```
🧊 Stale-deal digest · 9 of 41 open deals need a nudge

Sam Lee (4)
• Acme Robotics · $12,000 · close date passed 5d ago, quiet 20d, no next step
• Kettle & Co · $4,500 · quiet 31d
...
```

The full list goes to a `Stale deals` tab with links straight to each deal.

## The checks

| Flag | Rule |
|---|---|
| close date passed | Close date is in the past and the deal is still open |
| quiet | No sales activity for `staleDays` (default 14) |
| no next step | The HubSpot "Next step" field is empty |
| no amount | Amount is empty or 0 |

## Set it up (about 10 min)

1. In HubSpot: **Settings → Integrations → Private apps**, create one with `crm.objects.deals.read` and `crm.objects.owners.read`.
2. Import `workflow.json` into n8n and add that token as a **HubSpot App Token** credential. Add **Google Sheets** and **Slack**.
3. Make a `Stale deals` tab and a `#pipeline` channel (or rename it in the node).
4. Edit **Config**: `staleDays`, `portalId` (the number in your HubSpot URL) and `maxPerRep`.
5. Run it once by hand. Then activate.

## Why it's built like this

- **Read-only.** It never edits a deal. The rep fixes it, so the rep owns it.
- **Rules, not AI.** Pipeline hygiene should be predictable. Anyone can read why a deal was flagged.
- **One message, not 40 pings.** Grouped by rep so it works in a stand-up.
