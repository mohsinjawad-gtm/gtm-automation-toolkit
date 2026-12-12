# 🗺️ Google Maps → ready-to-call lead list

Type "dental clinic, Austin" and get back a sheet of real businesses with emails, a fit score, the proof behind it, and a first line you can actually send.

By [Mohsin Jawad](https://github.com/mohsinjawad-gtm) · n8n template · free

## What you get in the sheet

| Column | What it is |
|---|---|
| `fit_score` | 0–100, how well they match the ICP you wrote |
| `emails_found` | Emails pulled straight off their homepage |
| `online_booking` / `chat_widget` | Tools spotted on their site (Calendly, Zocdoc, Intercom…), great for personalizing |
| `why` + `proof` | Why it scored that way, with exact quotes from their site |
| `first_line` | One sentence opener. Empty if their site was too thin to say anything real |
| `check_this` | Tells you when something looks off |

Good fits land in the `Hot` tab, everything else in `Maybe later`.

## How it works

```
Run → Config → Apify (Google Maps) → dedupe → fetch homepage → read it (emails, tools, socials)
    → Claude scores + writes a line (must quote the site) → Hot or Maybe later
```

## Set it up (about 10 min)

1. Import `workflow.json` into n8n.
2. Add credentials:
   - **Apify:** Query Auth, name `token`, value = your Apify token
   - **Anthropic:** Header Auth, name `x-api-key`, value = your key
   - **Google Sheets:** sign in with Google
3. Make a sheet with two tabs: `Hot` and `Maybe later`. Paste the sheet URL into both Sheet nodes.
4. Edit **Config**: what to search, where, your ICP, and the min score.
5. First run: set `maxPlaces` to 5. Check the sheet. Then go bigger.

## Good to know

- Apify charges per place. Check their pricing before you scrape 1,000 businesses.
- Some sites block bots. Those rows get flagged instead of getting a made-up opener.
- Emails come from the homepage only. For a specific person's email, add Clay or Hunter after this.

## Make it yours

- Swap the manual trigger for a schedule and loop through a list of cities.
- Send `Hot` straight into your CRM instead of a sheet.
- Change the ICP text and you've got a totally different list. That's the whole trick.
