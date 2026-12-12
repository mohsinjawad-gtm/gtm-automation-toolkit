# 👂 Reddit intent radar

People ask Reddit stuff like "what's a good alternative to X?" every day. Most of those threads are dead within a day. This catches them while they're fresh.

Every 3 hours it searches the subreddits you pick, has Claude flag the posts where someone actually needs help, and sends you a Slack ping with a **helpful** reply idea. Not a pitch.

By [Mohsin Jawad](https://github.com/mohsinjawad-gtm) · n8n template · free

## What lands in Slack

```
💬 asking_for_tool · r/sales · score 8
"Anyone using something better than spreadsheets for territory planning?"
> Their pain: territories are in 4 different sheets and nobody trusts them

Reply idea:
Been there. What fixed it for us was one source of truth plus a weekly 15-min review...
(I work at X, happy to share how we set it up if useful)
```

## How it works

```
Every 3 hours → Reddit search (your subreddits + keywords, last 24h)
    → skip posts already seen → Claude: intent, score 1-10, their pain, a helpful reply
    → score ≥ 7 → Sheet + Slack
```

## Set it up (about 5 min)

1. Import `workflow.json` into n8n.
2. Credentials: **Anthropic** (Header Auth, name `x-api-key`), **Google Sheets**, **Slack**. Reddit search needs no login.
3. In the **Reddit: search** node, put your Reddit username in the User-Agent header. Reddit asks for this.
4. Edit **Config**: `subreddits` (joined with `+`), `keywords`, `competitors`, `whatYouSell`.
5. Make a sheet with a `Reddit leads` tab and a Slack channel `#reddit-leads`. Activate.

## Please be a good Redditor

- **Help first.** Answer the actual question. Mention your product only if it truly fits, and say you work there.
- **Read each subreddit's rules.** Lots of them ban self-promotion entirely.
- **Nothing gets posted for you.** You decide what to write.
- For heavy or commercial use, switch to Reddit's official API with OAuth and stay within their terms.
