<div align="center">

# 🎁 GTM Automation Toolkit

**Free n8n workflows that do the boring parts of outbound for you.**

Find leads, prep for calls, catch buying signals, sort replies. You stay in charge of every message that goes out.

<a href="https://github.com/mohsinjawad-gtm"><img src="https://img.shields.io/badge/made%20by-Mohsin%20Jawad-4F46E5?style=for-the-badge" alt="made by Mohsin Jawad"/></a>
<img src="https://img.shields.io/badge/n8n-10%20templates-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="10 n8n templates"/>
<img src="https://img.shields.io/badge/Make-coming%20soon-6D00CC?style=for-the-badge&logo=make&logoColor=white" alt="Make versions coming soon"/>
<img src="https://img.shields.io/badge/price-free-22C55E?style=for-the-badge" alt="free"/>

</div>

---

## Why this exists

I've worked as a Senior SDR and a Sales Manager. Most of my week went to stuff that wasn't selling: digging through websites, checking who's hiring, prepping for calls, sorting replies.

And the timing matters more than the copy. A reply to "you just posted 3 SDR roles" lands. The same email two weeks later doesn't.

So I built the workflows I wish I'd had. They're free. Take them.

## Pick your workflow

| | Workflow | What it does for you | Runs |
|---|---|---|---|
| 🗺️ | **[Google Maps → ready-to-call leads](n8n/01-google-maps-lead-scoring)** | Pulls local businesses, reads their sites, grabs emails, scores fit, writes a first line | When you click run |
| 📅 | **[Auto meeting-prep brief](n8n/02-website-account-brief)** | 1 hour before any call with an outside company, a cited brief lands in your Slack DMs | Every 15 min |
| 📥 | **[Reply triage + drafted answers](n8n/03-reply-triage)** | Labels every reply, pings you about hot ones, and drafts your answer in Gmail | Every 5 min |
| 🧲 | **[Hiring-signal radar](n8n/04-hiring-signal-radar)** | Finds companies posting several roles you care about and tells you who to email and why | Weekday mornings |
| 👂 | **[Reddit intent radar](n8n/05-reddit-intent-radar)** | Catches people asking for a tool or venting about a competitor, with a helpful reply idea | Every 3 hours |
| ⚡ | **[Speed-to-lead router](n8n/06-speed-to-lead)** | A form fill gets researched, scored and routed to a rep, with a drafted reply in Slack, in about a minute | On every form fill |
| 📝 | **[Post-call follow-up](n8n/07-post-call-follow-up)** | Call transcript → summary, pains in their words, next steps, CRM note and a follow-up email in Gmail drafts | After every call |
| 📰 | **[Why-now news trigger](n8n/08-why-now-news-trigger)** | Funding, launches and hiring news on your target accounts, with a first line, in one Slack digest | Mondays |
| 🧊 | **[Stale-deal digest](n8n/09-stale-deal-digest)** | Open deals with no next step, no activity or a passed close date, grouped by rep. No AI, no cost | Weekday mornings |
| 🧹 | **[CRM hygiene check](n8n/10-crm-hygiene-check)** | Duplicates, bounced emails, role inboxes and missing fields, with a suggested fix for each. Changes nothing | Sundays |
| 🧠 | **[Prompt library](prompts)** | Copy-paste prompts for research, first lines, follow-ups and objections | Anytime |
| 📶 | **[Signal cheat sheet](playbooks/signal-cheatsheet.md)** | Which signal → who to email → how long you've got → what to say | Anytime |

**Not sure where to start?** Do the meeting-prep brief. Takes 10 minutes to set up and you'll feel it on your next call.

## How to use one

1. Download the `workflow.json` from the folder.
2. In n8n: **Workflows → Import from file**.
3. Open the yellow **Read me first** note on the canvas and follow it. It's usually 3-4 credentials and a Config node.
4. Test on a tiny batch (5 records). Look at the output. Then turn it on.

No API keys live in these files. You add your own.

## The rules every workflow follows

- **Nothing gets sent for you.** These prep the work. You hit send.
- **AI has to show its work.** Every fact comes with a quote or a source, so made-up stuff is easy to spot.
- **Problems get flagged, not hidden.** If a website was empty or the AI answer broke, there's a column telling you.
- **Cheap to run.** Dedupe before paid steps, small models where they're enough, batched calls.

## FAQ

**Who made this?**
[Mohsin Jawad](https://github.com/mohsinjawad-gtm). GTM automation engineer, ex Senior SDR and Sales Manager. I build outbound systems with n8n, Make, Clay, Apify and Claude.

**Is it really free?**
Yep, MIT license. You only pay for the tools you plug in (Apify, Anthropic, and so on).

**Make versions?**
On the way. ⭐ the repo and you'll see them land.

**Can I use OpenAI instead of Claude?**
Sure. Swap the URL, the auth header and the line that reads the response. The prompts work with any good model.

**Want this set up for your team?**
Ping me on [LinkedIn](https://www.linkedin.com/in/mohsinjawad/) or mohsin.salespro@gmail.com.

> **Status: v0.2.** Every node, setting and credential type is checked against n8n's own node definitions, and every code step is unit-tested. Hit a snag in a live run? Open an issue and I'll fix it.

<div align="center">

If this saved you an afternoon, a ⭐ helps the next person find it.

</div>
