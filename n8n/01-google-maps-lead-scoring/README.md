# Google Maps → AI-scored lead list (n8n template)

Turn a Google Maps search into a ranked list of local businesses, each with an ICP fit score, the evidence behind it, and a drafted first line. Rows land in Google Sheets for a rep to review. **Nothing is sent to prospects.**

Built by [Mohsin Jawad](https://github.com/mohsinjawad-gtm), GTM automation engineer and former Senior SDR / Sales Manager.

## What it does

```
Run → Config → Apify (Google Maps) → Clean & dedupe → Fetch homepage → Extract text
    → Claude (score + first line, quotes required) → Parse → IF score ≥ min
        ├─ true  → Sheet: Review queue
        └─ false → Sheet: Nurture
```

| Output column | Meaning |
|---|---|
| `fit_score` | 0–100 fit against the ICP you wrote in Config |
| `reasons` | Why it scored that way |
| `evidence` | Each claim with an exact quote from the website, so you can check it |
| `first_line` | A one-sentence opener grounded in the evidence (empty if the site was too thin) |
| `needs_human_check` | `yes` when the site text was thin or the model output could not be parsed |

## Setup (about 10 minutes)

1. In n8n: **Workflows → Import from file** → `workflow.json`.
2. Create three credentials:
   - **Apify:** *Query Auth*, name `token`, value = your Apify API token.
   - **Anthropic:** *Header Auth*, name `x-api-key`, value = your Anthropic API key.
   - **Google Sheets:** OAuth2.
3. Make a Google Sheet with two tabs, `Review queue` and `Nurture`, and paste its URL into both Sheet nodes.
4. Edit the **Config** node: `search`, `location`, `maxPlaces`, `icp`, `minScore`, `model`.
5. Run it with **maxPlaces = 5** first and check the sheet before scaling up.

## Cost and limits

- Apify charges per place scraped (Google Maps scraper); check the actor's current pricing before large runs.
- One Claude call per business with a website. Calls are batched 5 at a time with a 2-second pause to stay under rate limits.
- Homepages that block bots return little text. Those rows get a low score and `needs_human_check = yes` instead of a made-up opener.

## Why it's built this way

- **Quotes required.** The model must quote the website for every claim. A first line you can't trace back to a source doesn't get sent.
- **Dedupe by domain.** Chains and duplicate listings otherwise burn credits.
- **Human in the loop.** The workflow stops at a sheet on purpose. A rep reads and decides.

## Ideas to extend

- Add a Clay or Hunter step to find the decision-maker's email.
- Swap the Manual trigger for a Schedule trigger and a list of cities.
- Push the Review queue into your CRM instead of a sheet.

MIT licensed. If you use it, a ⭐ on the repo helps others find it.
