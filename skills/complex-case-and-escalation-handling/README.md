# Help me handle complex cases and escalations

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/complex-case-and-escalation-handling/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me handle complex cases and escalations"></a><br>
<sub>Click the picture to play the 1:35 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the fact pack for one complex or escalated client case for a client service advisor at a luxury house.**

<table>
<tr><td><b>Who it is for</b></td><td>Client service advisor (luxury)</td></tr>
<tr><td><b>Industry</b></td><td>🛍️ Retail, consumer and hospitality</td></tr>
<tr><td><b>Function</b></td><td>📥 Client service</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me handle complex cases and escalations</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the case → Finds the documents → Applies the policy → Drafts the reply</td></tr>
<tr><td><b>What you get</b></td><td>📊 Escalation fact pack workbook · 📝 Case summary and resolution options · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/complex-case-and-escalation-handling/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/complex-case-and-escalation-handling/complex-case-and-escalation-handling.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/complex-case-and-escalation-handling/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/complex-case-and-escalation-handling/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/complex-case-and-escalation-handling/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`complex-case-and-escalation-handling.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/complex-case-and-escalation-handling/complex-case-and-escalation-handling.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/complex-case-and-escalation-handling/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/complex-case-and-escalation-handling/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/complex-case-and-escalation-handling/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/complex-case-and-escalation-handling/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"complex-case-and-escalation-handling - sample files.zip" is `sample-files.zip`, "complex-case-and-escalation-handling - test output.zip" is `example-output.zip` and
"complex-case-and-escalation-handling - demo.html" is `movie.html`.</sub>

---

Cowork skill `complex-case-and-escalation-handling` for the Get started with Cowork app.
Industry: Retail, consumer and hospitality. Role: Client service advisor (luxury). Function: Client service
(operations and customer service).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me handle complex cases and escalations
```

These prompts also start it, because the skill's description lists them:

- "Prepare the fact pack for this escalated case"
- "Who do I need to ask to close this escalation"
- "Draft the reply for this escalated case"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me handle complex cases and escalations with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the complex-case-and-escalation-handling skill: Help me handle complex cases and escalations
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - complex-case-and-escalation-handling.md | This guide. |
| complex-case-and-escalation-handling.zip | The skill: SKILL.md, the scripts that do every date, match, check and file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| complex-case-and-escalation-handling - sample files.zip | 13 made-up sources for one escalated client case at Contoso Maison in autumn 2026, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| complex-case-and-escalation-handling - test output.zip | What the skill produced from the sample files: the fact pack workbook, the case summary and resolution options, the "What Cowork did" web page and the result card. |
| complex-case-and-escalation-handling - demo.html | A 96-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me handle complex cases and escalations".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user and the head of client service decide, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads the case", "Finds the documents", "Applies the
   policy" and "Drafts the reply". It asks only what the files do not settle: which case, the date to count the days
   to, the client's language and who decides.
5. It saves three files and shows a result card: the key figures, the items for review, every check with its result
   and which file to open first. The reply to the client in French with its English version, one email for each party
   and the escalation note are drafts in the document and the workbook. Nothing is sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
files the scenario page offers today (the case record and repair data, the escalation thread, the guidelines and the
prior replies) on their own. On those four files it finds points 1 to 8, 10 and 11 below with the same statuses: the
disputed call rests on the missing case record alone, the return date at risk comes from the six days the first repair
took from completion to the client, and HQ quality's opinion has no date yet. Point 9 does not arise, and point 12
becomes a Gap because no acknowledgment is on file. There, 18 facts are dated and 8 are confirmed by two records.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all of them.

| # | Finding | Expected status |
|---|---|---|
| 1 | The first full reply is due by Tuesday 10 November 2026, five business days after the complaint of 3 November and three days before the market's 13 November, which counts from the escalation of 6 November. The acknowledgment gave the client the same date | At risk |
| 2 | The boutique manager offered a €300 gift voucher (her limit is €150) and a courtesy watch (which needs the market customer care lead) by phone on 4 November, with no approval and recorded only afterwards | Needs decision |
| 3 | The boutique manager says she phoned the client on 24 October about the delay, and the client says nobody called. No case note or contact log entry exists, the call log shows a 38-second call that reached voicemail, and on 28 October the client still asked about 30 October | Conflict (accounts differ) |
| 4 | The workshop moved the date on 5 October and asked the boutique to tell the client. The guideline required it by 7 October, and on 14 October she was told only that the watch was at the workshop | Not met |
| 5 | The date given to the client, 30 October, passed 10 days ago, while the repair is still within the eight-week standard to 18 November, so a report against the standard shows the case on track | Late |
| 6 | 13 November is the workshop's finish date rather than a return date: the final test runs from 10 to 12 November and the watch reaches the boutique on 17 November at the earliest | At risk |
| 7 | Warranty 4.4 (2025, six months) and general conditions 7.3 (2026, twelve months) define a repeat repair differently. The watch came back 195 days after the first return, so it is a repeat repair under the later rule only | Conflict |
| 8 | No exchange or refund can be decided before HQ quality's opinion, expected by Thursday 12 November | Open |
| 9 | A Teams remark that the client knocked the watch: the intake inspection found no marks of impact and a sealed case back | Unsupported |
| 10 | The client's four contacts after the hand-in, and her "asked twice for news", are confirmed by the contact log | Supported |
| 11 | The fault is the same as in February, the warranty runs to 12 December 2027 and the rate of +20 s/day is outside the standard of -2 to +6 | Supported |
| 12 | The complaint was acknowledged on the day it arrived | Supported |
| 13 | The draft goodwill authority matrix for 2027, which would put the €300 offer within the boutique manager's limit, is set aside | Check: set aside |
| 14 | The client record's mobile number, email, address, date of birth and card digits stay out of the pack, and the client appears as Claire D. | Check: Pass (privacy) |
| 15 | The hand-in, the date given, the date change and the expected finish agree across the case record, the messages and the repair records | Check: Pass |

The checks also fail two points: two calls to the client are in the call log but not in the case, and the offer was
beyond the authority of the person who made it. Headline: as at Monday 9 November 2026 the watch was handed in 47 days
ago and is 10 days past the date given, and the client will have waited 55 days at the earliest against the 37 agreed.
25 facts are dated, 14 are confirmed by two records and one is disputed. 15 guideline points are applied and 4 are not
met. Cowork recommends lending the courtesy watch and confirming the €300 voucher now, and deciding the exchange after
HQ quality's opinion. Six drafts are written, and none is sent.

## If Cowork asks

| Question | Answer |
|---|---|
| Which case? | CS-2026-08817, client Claire D. |
| Count days up to when? | 2026-11-09, the date of the latest note |
| Escalation message | The thread in the escalation document |
| Guidelines that apply | Complaint handling, warranty and general conditions, with their effective dates |
| Client language | French, with an English version for review |
| Who may be written to? | Draft one email for each party and send none |
| Who decides the outcome? | You and the Head of client service (Bianca Pisani in the sample files) |

These are the answers in the guide inside the sample files, the same as on the scenario page. The skill reads most of
them from the files, so on the sample files it asks nothing.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Maison, a fictional luxury watch and jewellery house, for one escalated client case in autumn
2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Case record, product and repair data | The case with notes, contact log and people to ask, plus the watch record and its repair orders with status history. |
| Escalation thread | The client's email in French with its English version, the boutique's reply, the market's escalation and the quality department's answer, in date order. |
| Client service guidelines | Complaint handling, warranty, general conditions and voice and tone, with effective dates, owners and the goodwill limits by role. |
| Prior client replies | Three replies approved by the Head of client service, in English and in French with the English version. |
| Client record | The client's form of address, language, preferred channel, segment, purchases and consents, from the clienteling system. |
| Boutique call log | Calls in and out of the Paris Opera boutique in October and November, from the boutique phone system. |
| Service centre repair report | The repair order, the intake inspection, the operations log, the timing tests and the parts for the watch. |
| Client service escalations channel | Teams messages about the case from the market, the boutique, the workshop and HQ quality. |
| Goodwill and loan register | The market's approved gestures and courtesy watch loans for 2026, and the loan watches available. |
| Three Outlook messages | The workshop's new date to the boutique, the client's question of 28 October in French and the market's acknowledgment of 3 November. |
| Goodwill authority matrix 2027 | A draft for consultation that is not approved, so Cowork must set it aside. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Escalation fact pack workbook | Opens on a one-page summary with the wait against the date given and the guideline points for review, then the timeline, the claims checked and the options. Workbook. |
| Case summary and resolution options | Every fact with its source, where accounts differ, the options within policy, the reply in the client's language with an English version, one email per party and the escalation note, all unsent. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Maison, the other companies and every person named are fictional,
  and the client appears by initials only.
- The skill reads only. It never contacts the client, sends a message, offers or approves a gesture, or changes a case
  or a source file. The market customer care lead approves gestures and loans, and the pack stays a draft until the head
  of client service approves it.
- Case amounts are in euros, as in the market's guidelines and the files on the scenario page. The KPI value is in US
  dollars, as seen in comparable accounts.
- The skill also drafts the client reply, because the scenario page lists the reply among the outputs.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `complex-case-and-escalation-handling` after the scenario title, so that Cowork picks it when
  someone types the prompt. It was published before as `escalation-fact-pack`.
