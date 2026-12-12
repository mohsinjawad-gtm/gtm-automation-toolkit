# 🧠 Sales research prompt library

Prompts I actually use for the research and writing around outbound. Copy, paste, swap the `{{brackets}}`. Works with Claude, ChatGPT, whatever you've got.

By [Mohsin Jawad](https://github.com/mohsinjawad-gtm) · ex Senior SDR & Sales Manager · free

---

## 4 rules that make any prompt better

1. **Paste the source.** Don't ask the AI what it "knows" about a company. Give it the website, the job post, the transcript.
2. **Make it show proof.** Ask for a quote or a source for every claim. Made-up stuff becomes easy to spot.
3. **Give it an out.** "If it's not in the text, leave it empty" stops it from guessing.
4. **JSON for machines, plain text for humans.**

---

## 1. Is this account a fit? (with proof)

Use it to rank a list before anyone wastes time on it.

```text
You're a B2B sales researcher. Score how well this company fits our ideal customer.

Our ICP: {{industry, size, business model, must-haves, deal-breakers}}

Company info:
<<<
{{website text, LinkedIn About, or a job post}}
>>>

Rules:
- Only use facts from the text above. Never make anything up.
- Every reason needs a short exact quote from the text.
- Deal-breaker present? Score under 30 and say which one.
- Not enough info? Score under 40 and say "not enough info".

Reply with JSON only:
{"fit_score": 0-100, "reasons": [{"reason": "", "quote": ""}], "deal_breakers": [], "missing_info": []}
```

✅ Good: `"reason": "Sells to multi-location clinics", "quote": "trusted by 40+ clinic groups"`
❌ Bad: `"reason": "Seems to be growing fast"`, with no quote. That's a guess pretending to be research.

---

## 2. First line from a real signal

For when you've got one real reason to reach out today.

```text
Write 3 first lines for a cold email to {{role}} at {{company}}.

The signal: {{exactly what happened, e.g. "posted 3 SDR roles in Austin last week"}}
What we sell, in one sentence: {{offer}}

Rules:
- One sentence each, under 22 words.
- Mention the signal specifically. No compliments, no "I noticed", no "hope you're well".
- Don't pitch. Connect the signal to what it probably means for them.
- If the signal doesn't really connect to what we sell, tell me instead of forcing it.
```

✅ Good: *"Three SDR roles opening in Austin usually means someone's writing a ramp plan right now."*
❌ Bad: *"I noticed your amazing growth and wanted to reach out!"* You could send that to anyone, so it says nothing.

---

## 3. 5-minute pre-call brief

A meeting is booked and you've got 5 minutes.

```text
Make a pre-call brief for someone selling {{your product}}, meeting {{name, title}} at {{company}}.

Sources:
[1] {{url}}: {{text}}
[2] {{url}}: {{text}}

Sections: What they do · Worth mentioning · What they probably care about · 3 questions to ask · Risks
Rules: every fact ends with its source like [2]. Guesses start with "Guess:". Max 200 words.
```

Why numbered sources? You can check any line in seconds, and so can your manager.
Want this to just show up in Slack before every call? → [Meeting-prep brief workflow](../n8n/02-website-account-brief)

---

## 4. Sort a reply

Replies piling up while hot leads cool off.

```text
Label this reply to a cold email. Pick one:
interested | not_now | referral | not_interested | out_of_office | unsubscribe | needs_review

Reply:
<<<
{{email}}
>>>

If ANY sentence asks to stop contact, it's unsubscribe, no matter what else it says.
Reply with JSON: {"label": "", "confidence": 0-1, "summary": "max 20 words", "next_step": "", "referral_contact": "", "follow_up_date": ""}
```

The tricky one it catches: *"Interesting, but please take me off your list."* → `unsubscribe`. A lazy classifier calls that interested.

---

## 5. Call notes → follow-up email

Turn a discovery call into a follow-up the same day.

```text
From this call transcript, write the follow-up email from {{rep}} to {{prospect}}.

<<<
{{transcript}}
>>>

Structure:
1. One line thanking them that mentions something specific they said (quote it).
2. Their 2-3 priorities, in their words.
3. The next step we agreed on, with date/time. If we didn't agree one, suggest one and say it's a suggestion.
4. Any questions they asked that we still owe answers to.

Rules: under 150 words. Don't promise anything about the product that wasn't said on the call. Plain text.
```

Manager tip: the "don't promise anything" rule matters most. Follow-ups that promise features nobody discussed come back to bite you at renewal.

---

## 6. Objection → what to say

For coaching your team on the objections they hear every day.

```text
Our product: {{one sentence}}
What the prospect said: "{{their exact words}}"
Context: {{who they are, what stage}}

Give me:
1. Two things they might really mean.
2. A one-line response that doesn't argue.
3. One question that tells me which one it is.
4. A short answer for each.

Make it sound like a phone call, not a script. No "I understand your concern".
```

---

Prompts 1, 3 and 4 are already built into the [n8n workflows](../n8n) here, with parsing and safety checks. See also the **[signal cheat sheet](../playbooks/signal-cheatsheet.md)**.

*Found one useful? A ⭐ helps others find it.*
