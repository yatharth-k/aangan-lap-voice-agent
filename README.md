# Aangan Capital LAP Voice Agent (Prompt Engineer Assignment)

A system prompt for an outbound AI voice agent that calls existing Aangan Capital customers about a pre-approved **Loan Against Property (LAP) offer of up to 75 lakh**, runs a 7-point eligibility check, and hands qualified leads to a senior loan expert.

- **Platform:** Bolna (cascaded engine: Deepgram nova-3 for speech-to-text, GPT model for the LLM, ElevenLabs Turbo v2.5 for voice)
- **Agent persona:** Arjun, male
- **Languages:** Hindi (default) and English, with natural Hinglish switching
- **Recordings and transcripts (Drive):** `https://drive.google.com/drive/folders/135VatkPMuKFCBe3Z8fJ3KZyBIC5c0Q6k?usp=drive_link`

## Repository layout (flat, no sub-folders)

```
README.md                      this file (also serves as the short note: situations planned for + what changed after testing)
system_prompt_v1.txt           first full draft
system_prompt_v2_male.txt      persona switched to male, Hindi verb forms fixed
system_prompt_v3.txt           intro merged into welcome message (lower start latency)
system_prompt_v4.txt           strict language rule (English calls no longer drift into Hindi)
system_prompt_final.txt        the version used for the final test calls (copy of the latest)
call_01_happy_path_english.txt transcripts, one file per test call (call_02_..., call_03_...)
```

Audio recordings are in the Drive folder linked above.

## Call flow

Greeting and identity check, then the pitch, then the 7 checklist questions in order, then handoff to a senior loan expert.

Exits available at any point: callback, wrong person or third party, disqualification, loan-transfer, do-not-call, voicemail.

### The 7 data points and rules

| # | Data point | Eligible | Not eligible |
|---|---|---|---|
| 1 | Property type | Residential, Commercial, Industrial | Agricultural: disqualify |
| 2 | Ownership | Sole or Joint | none |
| 3 | Documents | Originals available | No originals: disqualify |
| 4 | Loan amount | 75 lakh or less | Above 75 lakh: explain cap, ask to proceed with 75 lakh; refusal ends the call |
| 5 | Occupation and income mode | Salaried or Self-employed, income via bank | Cash income: disqualify |
| 6 | Market value | Any estimate (no criterion) | none |
| 7 | Tenure | 3 to 15 years | Outside range: explain, ask to choose within it; refusal ends the call |

## Situations planned for (edge cases handled in the prompt)

**Rules and flow**
- Out-of-order answers: the agent records everything volunteered and never re-asks a captured field.
- Handoff gate: no handoff until all 7 fields are answered and eligible; skipped fields are asked after any diversion.
- Immediate disqualification on any failing answer, politely, with call end.
- Disqualifying answers are confirmed first, because speech-to-text may be wrong.
- Transfer logic: a loan on this property, papers held by a bank, or wanting a lower EMI leads to the transfer specialist message and call end. A loan on something else (car, personal) does not trigger transfer.
- Precedence: a confirmed disqualifier beats transfer. An unconfirmed disqualifier is confirmed first. Transfer ends the call even if fields are pending.
- Customer changes an earlier answer: slot is updated and eligibility re-checked. A correction right after a mistaken disqualification is accepted while the call is still live.
- Amount above 75 lakh: limit explained, proceed with 75 lakh offered; refusal ends the call; "I'll think" becomes a callback with undecided status.
- Tenure outside 3 to 15 years: window explained, customer asked to choose within it; insisting outside the window ends the call. Months are converted to years.

**Vague or messy answers**
- Ranges and vagueness ("50 to 60 lakh", "as much as possible", "maximum", "long term") are pinned down to a single figure.
- Mixed income ("half bank, half cash"): the agent asks where most income arrives and decides on that.
- Unclear property ("plot", "farmhouse", "godown", "villa", "builder floor"): clarifying question; agricultural land disqualifies.
- Mixed-use property (shop with house above) is accepted.
- Pension-only, rental-only, retired, unemployed: asked whether they also have a job or business; otherwise not eligible.
- Customer not on the property title: recorded and flagged for the expert, not disqualified (the rules do not say to).
- Documents with a bank or builder: treated as a probable existing loan and clarified, then transfer.
- Market value unknown: helped to estimate; after two tries recorded as "unsure" (the only field allowed this, since it has no criterion).

**Speech-to-text robustness**
- Garbled words (for example "a gricult", "kamarshiyal") interpreted by sound and context.
- Hindi number words, lakh and crore, fractions (dedh, dhai, sava) and easy confusions (sattar, saath, satrah) handled; amounts and tenure confirmed back.
- Missing unit ("fifteen"): the agent asks "kitne saal?" or "kitne lakh?".
- Possible dropped negations: the agent confirms anything that would end the call.
- Nonsense transcript: asks again simply; after two failures offers simple choices.

**People and situations**
- Busy customer, callback with date and time resolved from current_date, current_day and current_time; callback mid-checklist keeps saved answers.
- Wrong number, and third party answering (spouse, child, staff): no financial details disclosed; asks for a good time to reach the account holder.
- Name sounds close but not exact: one polite re-check.
- Asks "who is this", "is this a scam", "how did you get my number", "are you a bot": answered briefly and honestly (AI identity admitted), then back to the flow. The agent never asks for OTP, PIN, Aadhaar, PAN or card details.
- Interest rate, fees, EMI, timeline, approval guarantees: never quoted or promised; deferred to the senior expert.
- Asks for a human: offers a few quick questions so the expert has the details, otherwise notes a callback. No fake live transfer.
- Angry, abusive, "stop calling" / DND: apology and immediate end; one warning for abuse before ending.
- Silence, "hello?", bad line, background noise, "hold on", voicemail or IVR.
- One-word answers ("haan", "ji") accepted as answers.
- Off-topic chatter, questions about other products, legal or tax questions, repeat requests.
- Not interested: one soft probe, then a polite exit.
- Customer switches language (Hindi, English, Hinglish): the agent follows. Unsupported languages lead to a callback offer.

**Voice quality**
- One question per turn, short lines, reacts to what the customer just said, varied acknowledgements.
- Natural spoken Hindi (not textbook), amounts spoken in lakh and crore, masculine Hindi verb forms always.
- Retrieved product knowledge (RAG) is used only when relevant, and never overrides the eligibility rules.

## Judgment calls where the assignment was silent

| Situation | Decision | Reason |
|---|---|---|
| Tenure outside 3 to 15 | Explain the window, ask to choose within it; end only if they refuse | Mirrors the loan-amount rule, avoids losing a recoverable lead |
| Amount above 75 lakh and customer refuses 75 lakh | Politely end as not eligible for this offer | Offer cap is firm |
| Mixed bank and cash income | Decide by where the majority arrives | Cash income is disqualifying; a clear rule is needed |
| Disqualifier and existing loan together | Confirmed disqualifier first; otherwise transfer | Avoids transferring customers who fail basic criteria |
| Customer not on property title | Flag, do not disqualify | Not in the rules; the expert can verify |
| Market value unknown | Accept "unsure" after two tries | No eligibility criterion tied to it |

## What changed after testing

| Version | What broke | What I changed |
|---|---|---|
| v2 | Voice selected was male but the prompt had female Hindi forms | Switched persona to Arjun, masculine verb forms, banned feminine forms |
| v3 | Slow, long start: name check, then a separate "can I talk for two minutes" turn | Moved introduction into the welcome message; after confirmation the agent pitches directly with a short permission check |
| v4 | English calls still spoke Hindi | Added a hard language rule tied to language_to_speak; set English welcome message and English variable values |
| *(fill in)* | *(from your next test calls)* | *(fill in)* |

Also fixed in setup: placeholders such as `{{customer_name}}` were spoken aloud until the variable values were filled in.

## Test calls

| # | Scenario | Language | Expected | Result |
|---|---|---|---|---|
| 1 | Happy path, fully qualified | English | Handoff | *(fill in)* |
| 2 | Agricultural property | English | Disqualify | *(fill in)* |
| 3 | Cash income | English | Disqualify | *(fill in)* |
| 4 | Existing loan on property | English | Transfer message | *(fill in)* |
| 5 | Asks for 1 crore | English | Cap explained | *(fill in)* |
| 6 | Tenure 20 years | English | Window explained | *(fill in)* |
| 7 | Busy, wants callback | English | Callback time confirmed | *(fill in)* |
| 8 | Out-of-order answers | English | No re-asking | *(fill in)* |
| 9 | Full flow | **Hindi** | Handoff | *(fill in)* |
| 10 | Suspicious or rude customer, stop calling | English/Hindi | Brief answers, DND exit | *(fill in)* |

Recordings and transcripts: see the Drive link at the top.

## How to reproduce

1. Create a Bolna agent (cascaded engine), paste `system_prompt_final.txt` into the Canvas for both Hindi and English.
2. Set the welcome message to: `Hello, main {{agent_name}} bol raha hoon {{company_name}} se. Kya main {{customer_name}} ji se baat kar raha hoon?`, with an English translation.
3. Fill in the 11 variables for each language.
4. Enable "Hangup using a prompt".
5. Voice: ElevenLabs Turbo v2.5. Transcription: Deepgram nova-3.