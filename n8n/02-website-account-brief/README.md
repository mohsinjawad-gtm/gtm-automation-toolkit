# Website → cited account brief (n8n template)

A rep pastes a company website into a form. A minute later, a pre-call brief lands in Google Sheets: snapshot, buying signals, likely priorities, three discovery questions and an opening line. **Every fact cites the page it came from.**

Built by [Mohsin Jawad](https://github.com/mohsinjawad-gtm), GTM automation engineer and former Senior SDR / Sales Manager.

## What it does

```
Form (website) → Config → Apify Website Content Crawler (up to 6 pages)
    → Number sources [1]..[n] → Claude (brief with citations) → Count uncited bullets → Sheet
```

| Output column | Meaning |
|---|---|
| `brief` | Markdown brief; factual bullets end with a source like `[2]` |
| `sources` | The numbered list of pages read |
| `uncited_bullets` | Bullets with no citation (should be 0) |
| `needs_human_check` | `yes` if any bullet is uncited or no pages could be read |

## Setup

1. Import `workflow.json` into n8n.
2. Credentials: **Apify** (Query Auth, name `token`), **Anthropic** (Header Auth, name `x-api-key`), **Google Sheets** (OAuth2).
3. Create a sheet with a tab named `Account briefs` and paste its URL into the Sheet node.
4. In **Config**, replace `whatYouSell` with one sentence about your product. The brief is tailored to it.
5. Activate the workflow and open the form's production URL. Share it with your reps.

## Why citations matter

Reps stop trusting AI research the first time it invents a fact on a live call. Numbered sources make every bullet checkable in seconds. The workflow also counts uncited bullets, so you can spot drift without reading every brief.

## Limits

- Sites that render only with JavaScript may return little text with the fast `cheerio` crawler. Switch `crawlerType` to `playwright:firefox` in the Apify node for those (slower and more expensive).
- The brief covers only what's on the company's own site. Add news or LinkedIn sources if you need more.

MIT licensed.
