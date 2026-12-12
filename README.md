<div align="center">

# 🎁 GTM Automation Toolkit

**Free, import-ready n8n workflows and sales research prompts for B2B outbound teams.**

Scrape → enrich → research → score → route, with a human approving every send.

<a href="https://github.com/mohsinjawad-gtm"><img src="https://img.shields.io/badge/by-Mohsin%20Jawad-4F46E5?style=for-the-badge" alt="by Mohsin Jawad"/></a>
<img src="https://img.shields.io/badge/n8n-templates-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n templates"/>
<img src="https://img.shields.io/badge/license-MIT-22C55E?style=for-the-badge" alt="MIT license"/>

</div>

---

## What's inside

| | Resource | What you get | Tools |
|---|---|---|---|
| 🗺️ | **[Google Maps → AI-scored lead list](n8n/01-google-maps-lead-scoring)** | Local businesses ranked by ICP fit, with quoted evidence and a drafted first line, in a review sheet | n8n · Apify · Claude · Sheets |
| 📄 | **[Website → cited account brief](n8n/02-website-account-brief)** | A form your reps use to get a pre-call brief where every fact cites its source page | n8n · Apify · Claude · Sheets |
| 📥 | **[Inbound reply triage](n8n/03-reply-triage)** | Replies labelled and logged, with Slack alerts for interested leads and unsubscribes flagged | n8n · Gmail · Claude · Slack |
| 🧠 | **[Sales research prompt library](prompts)** | 6 copy-paste prompts for ICP scoring, first lines, briefs, reply triage, follow-ups and objections | Any LLM |

## Quick start

1. Download a `workflow.json` from one of the folders above.
2. In n8n, choose **Workflows → Import from file**.
3. Follow that template's README to add credentials. **No API keys are included in any file.**
4. Run on 5 records first, check the output, then scale.

> **Status: v0.1.** Every template is checked against n8n's own node definitions (node types, versions, parameters) and its JavaScript is unit-tested. Found an edge case in a live run? Open an issue and it'll be fixed.

## Principles

- **Human in the loop.** These workflows prepare work for a rep. None of them send messages to prospects.
- **Evidence over vibes.** AI output must quote or cite its source, so wrong answers show up as gaps, not as confident claims.
- **Fail visibly.** Thin data and unparseable model output are flagged in a `needs_human_check` column, not hidden.
- **Cheap by default.** Dedupe before paid steps, batch API calls, and use the smallest model that does the job.

## FAQ

**Who made this?**
[Mohsin Jawad](https://github.com/mohsinjawad-gtm), a GTM automation engineer who has worked as a Senior SDR and Sales Manager. He builds outbound systems with n8n, Make, Clay, Apify and Claude.

**Is it really free?**
Yes, MIT licensed. You pay only for the tools you connect (Apify, Anthropic and so on), on their own pricing.

**Can I use Make instead of n8n?**
The logic carries over directly. Make versions are planned. ⭐ the repo to get notified.

**Do these work with OpenAI instead of Claude?**
Yes. Change the HTTP node URL, auth header and response parsing. The prompts work with any capable model.

**Want this built for your team?**
Reach out on [LinkedIn](https://www.linkedin.com/in/mohsinjawad/) or at mohsin.salespro@gmail.com.

---

<div align="center">

If this saved you time, a ⭐ helps other GTM folks find it.

</div>
