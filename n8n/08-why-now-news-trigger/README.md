# 📰 "Why now" news trigger

"Congrats on the Series B" works when it's 3 days old. Not when it's 3 months old.

Every Monday this checks Google News for each of your target accounts (last 7 days), has Claude keep only the news that's a real reason to reach out, and posts **one Slack digest** with a first line for each.

By [Mohsin Jawad](https://github.com/mohsinjawad-gtm) · n8n template · free

## What lands in Slack

```
📰 Why-now digest · 3 accounts with a reason to reach out this week

Acme Robotics · funding · 85
Acme Robotics raises $20M to expand into Europe
Why now: new money + new market, they'll be hiring and buying
First line: Saw the news about Europe. Is the sales team growing with it?
```

## How it works

```
Mondays 8am → read "Target accounts" tab → Google News RSS per company (7 days)
    → skip links you've already seen → Claude: is this a reason to reach out?
    → keep relevance ≥ 60 → Slack digest + Sheet log
```

## Set it up (about 10 min)

1. Import `workflow.json` into n8n.
2. Credentials: **Anthropic** (Header Auth, name `x-api-key`), **Google Sheets**, **Slack**.
3. Make a sheet with a `Target accounts` tab (column `company`) and a `Why-now log` tab. Add a Slack channel `#why-now`.
4. Edit **Config**: what you sell, the minimum relevance and the account cap.
5. Run it once by hand with 10 accounts. Then activate.

## Good to know

- **Same-name companies happen.** Claude is told to ignore headlines about a different company, but use full names ("Acme Robotics", not "Acme").
- **Quiet weeks stay quiet.** No relevant news means no Slack post.
- **Bad news is handled with care.** Layoffs usually score low. Don't open with someone's bad week.
- **Free data.** Google News RSS needs no API key. One Claude Haiku call per account with news.
