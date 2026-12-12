# Sales research prompt library

Copy-paste prompts for the research and writing work around outbound. Each one comes from SDR and sales-management experience: what a rep needs before a first touch, and what makes a manager trust the output.

Works with Claude, ChatGPT or any capable LLM. Replace everything in `{{double braces}}`.

By [Mohsin Jawad](https://github.com/mohsinjawad-gtm), GTM automation engineer and former Senior SDR / Sales Manager.

---

## The 4 rules behind every prompt

1. **Give it the source text.** Don't ask a model what it "knows" about a company. Paste the website, the job post or the transcript.
2. **Demand evidence.** Make it quote or cite the source for each claim. That turns hallucinations into visible gaps.
3. **Give it a way out.** "If the text doesn't say, return an empty field" stops it from filling silence with guesses.
4. **Ask for JSON when a machine reads the answer**, and prose when a human does.

---

## 1. ICP fit score with evidence

**Use when:** ranking a list of accounts before anyone spends time on them.

```text
You are a B2B sales researcher. Score how well this company fits our ideal customer profile.

ICP: {{one paragraph: industry, size, model, must-haves, deal-breakers}}

Company source text:
<<<
{{website text, LinkedIn About, or job post}}
>>>

Rules:
- Use only facts in the source text. Never invent.
- For each reason, include a short exact quote from the source.
- If a deal-breaker is present, score below 30 and say which one.
- If the text is too thin to judge, score below 40 and say "insufficient data".

Return JSON only:
{"fit_score": 0-100, "reasons": [{"reason": "", "quote": ""}], "deal_breakers": [], "missing_info": []}
```

**Good output:** `"reason": "Sells to multi-location clinics", "quote": "trusted by 40+ clinic groups"`
**Bad output (what the rules prevent):** `"reason": "Likely growing fast"` with no quote. That's a guess dressed up as research.

---

## 2. Signal-based first line

**Use when:** you have one real trigger (hiring, launch, expansion) and want an opener that doesn't sound automated.

```text
Write 3 options for the first line of a cold email to {{role}} at {{company}}.

The trigger: {{exact signal, e.g. "posted 3 SDR roles in Austin last week"}}
What we sell, in one sentence: {{offer}}

Rules:
- One sentence each, under 22 words.
- Reference the trigger specifically. No compliments, no "I noticed", no "hope you're well".
- Don't pitch in the first line. Connect the trigger to a likely consequence.
- If the trigger doesn't plausibly connect to our offer, say so instead of forcing it.
```

**Good:** *"Three SDR roles opening in Austin usually means a ramp plan is being written right now."*
**Bad:** *"I noticed your amazing growth and wanted to reach out!"* This works for any company, so it says nothing about this one.

---

## 3. Pre-call account brief (cited)

**Use when:** a meeting is booked and the AE has 5 minutes to prepare.

```text
Prepare a pre-call brief for a seller of {{your product}} meeting {{name, title}} at {{company}}.

Sources (numbered):
[1] {{url}}: {{text}}
[2] {{url}}: {{text}}

Sections: Snapshot · Signals · Likely priorities for this buyer · 3 discovery questions · Risks
Rules: every factual bullet ends with its source number like [2]. Label guesses with "Inference:". Max 200 words.
```

**Why numbered sources:** a rep can check any line in seconds, and a manager can spot-check a brief without redoing the research.

---

## 4. Reply classifier

**Use when:** replies from sequences pile up, and interested leads go cold while they wait.

```text
Classify this reply to a cold email. Pick one label:
interested | not_now | referral | not_interested | out_of_office | unsubscribe | needs_review

Reply:
<<<
{{email body}}
>>>

If any sentence asks to stop contact, the label is unsubscribe, regardless of the rest.
Return JSON: {"label": "", "confidence": 0-1, "summary": "max 20 words", "next_step": "", "referral_contact": "", "return_date": ""}
```

**Edge case this handles:** *"Interesting, but please take me off your list."* → `unsubscribe`. A naive classifier calls that interested.

---

## 5. Call transcript → follow-up email

**Use when:** turning a discovery call into a follow-up the same day.

```text
From this call transcript, write the follow-up email from {{rep name}} to {{prospect name}}.

Transcript:
<<<
{{transcript}}
>>>

Structure:
1. One line thanking them, referencing one specific thing they said (quote it).
2. Their 2-3 priorities in their own words.
3. Agreed next step with date/time. If none was agreed, propose one, clearly marked as a proposal.
4. Any open questions they asked that we owe answers to.

Rules: under 150 words. No new claims about our product that weren't said on the call. Plain text, no bullet emojis.
```

**Manager tip:** the "no new claims" rule matters most. Follow-ups that promise features nobody discussed create problems at renewal.

---

## 6. Objection → talk track

**Use when:** coaching SDRs on the objections they hear most.

```text
Our product: {{one sentence}}
Objection heard: "{{exact words the prospect used}}"
Context: {{persona, stage}}

Give me:
1. What the prospect probably means (2 possible readings).
2. A one-line acknowledgement that doesn't argue.
3. One question that tells me which reading is true.
4. A short response for each reading.

Keep it conversational, as if said on a phone call. No "I understand your concern".
```

---

## Using these in automation

Prompts 1, 3 and 4 are already wired into the [n8n templates](../n8n) in this repo, with parsing, batching and human-review flags.

*Found one useful? A ⭐ on the repo helps other GTM folks find it.*
