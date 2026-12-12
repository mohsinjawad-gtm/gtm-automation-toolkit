# 🧲 Hiring-signal radar

When a company posts 3 SDR roles in a week, something's changing over there. Budget got approved, a leader is under pressure, a team is about to grow. That's your window, and it closes fast.

This radar checks job posts every weekday morning, groups them by company, and tells you **who to email, why now, and what to say**. Top 5 go to Slack. Everything goes to a sheet.

By [Mohsin Jawad](https://github.com/mohsinjawad-gtm) · n8n template · free

## What lands in Slack

```
🔍 Today's hiring signals

1. Acme · 3 role(s) · fit 86
Email: VP of Sales
Why now: Building an outbound team from scratch, all three posts mention "first SDR hires"
Opener: "Three SDR seats in one week usually means someone's writing a ramp plan right now."
```

## How it works

```
Weekdays 8am → Apify job scraper → group by company (fresh posts only, 2+ roles)
    → Claude: who to email, why now, opener, fit score (quotes the job post)
    → Sheet (all) + Slack (top 5)
```

## Set it up (about 10 min)

1. Import `workflow.json` into n8n.
2. Credentials: **Apify** (Query Auth, name `token`), **Anthropic** (Header Auth, name `x-api-key`), **Google Sheets**, **Slack**.
3. Make a sheet with a `Hiring signals` tab and a Slack channel `#signals`.
4. Edit **Config**:
   - `jobTitle`: the role that signals a need for what you sell (selling to sales teams? use "SDR". Selling dev tools? "DevOps engineer")
   - `country`, `location`, `maxAgeDays` (default 7), `minRoles` (default 2)
   - `icp`, `whatYouSell`
5. Run it once by hand, check the sheet, then activate.

## Tips that make this work

- **Email the hiring manager, not HR.** The prompt already does this. Don't undo it.
- **Speed matters.** A signal from today beats a better email next week. That's why it runs every morning.
- **Two signals beat one.** If a company is hiring *and* just raised money, move it to the top.
- Job sites change their layouts. If the scraper returns odd fields, the grouping step handles common variations, but check the first run.
