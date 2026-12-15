# Help me check a complaint reply against the evidence before team-lead review

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/check-complaint-reply-against-evidence/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me check a complaint reply against the evidence before team-lead review"></a><br>
<sub>Click the picture to play the 1:33 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Checks an escalated complaint reply and dispute scheme response against the evidence for a complaint specialist, before team-lead review, and drafts a sourced quality note.**

<table>
<tr><td><b>Who it is for</b></td><td>Complaint specialist</td></tr>
<tr><td><b>Problem</b></td><td>Escalated replies reach the team lead with facts the evidence does not support, and the same missed check comes back.</td></tr>
<tr><td><b>Who decides</b></td><td>Complaint quality lead</td></tr>
<tr><td><b>KPI</b></td><td>First-time-right reply rate</td></tr>
<tr><td><b>Industry</b></td><td>⚡ Energy and utilities</td></tr>
<tr><td><b>Function</b></td><td>📥 Customer service (complaints)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me check a complaint reply against the evidence before team-lead review</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Checks the facts and figures → Checks the reply requirements → Finds what the first reply missed → Drafts the quality note</td></tr>
<tr><td><b>What you get</b></td><td>📝 Quality note · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/check-complaint-reply-against-evidence/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-complaint-reply-against-evidence/check-complaint-reply-against-evidence.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-complaint-reply-against-evidence/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-complaint-reply-against-evidence/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/check-complaint-reply-against-evidence/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`check-complaint-reply-against-evidence.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-complaint-reply-against-evidence/check-complaint-reply-against-evidence.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-complaint-reply-against-evidence/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-complaint-reply-against-evidence/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/check-complaint-reply-against-evidence/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/check-complaint-reply-against-evidence/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

---

Cowork skill `check-complaint-reply-against-evidence` for the Get started with Cowork app.
Industry: Energy and utilities. Role: Complaint specialist. Function: Customer service (complaints).
Problem: Escalated replies reach the team lead with facts the evidence does not support, and the same missed check comes back.
Who decides: Complaint quality lead.
KPI: First-time-right reply rate.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me check a complaint reply against the evidence before team-lead review
```

These prompts also start it, because the skill's description lists them:

- "Check the drafts before I send them to the team lead"
- "What did the first reply miss?"
- "Tag the root cause for this complaint"
- "Review this reply against the confirmed evidence"

To go straight to the sample files without the question, add "with the sample files", for example "Help me check a
complaint reply against the evidence before team-lead review with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the check-complaint-reply-against-evidence skill: Help me check a complaint reply against the evidence before team-lead review
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README.md | This guide. |
| check-complaint-reply-against-evidence.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and 4 reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| sample-files.zip | 8 made-up sources for Contoso Energy, plus a guide. Your own files are never touched. |
| example-output.zip | What the skill produced from the sample files: the quality note, the "What Cowork did" web page and the result card. |
| movie.html | A 94-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the example output. |

## How the run goes

1. The user asks "Help me check a complaint reply against the evidence before team-lead review".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Checks the facts and figures", "Checks the reply
   requirements", "Finds what the first reply missed" and "Drafts the quality note".
5. It saves its files and shows a result card: the result, the items for review, every check with its result and
   which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. Scripts do every
calculation and every check, and Cowork writes only the words, each held to its sources.

## What a good run finds in the sample files

Use this to judge a test run. The example run on the sample files found these, numbered as the run numbers them.

| # | Finding | Expected status |
|---|---|---|
| 1 | F-C1. The draft calls an estimated reading actual. The reply and the scheme response say the bill used an actual reading of 23,575 kWh on 13 April 2026 | Open |
| 2 | F-C2. A balance is stated as final before a validated reading. The drafts say usage of 960 kWh and a balance of £56.73 are correct and final | Open |
| 3 | F-C4. A goodwill credit is offered against the decision. The reply and the scheme response offer a goodwill credit of £25.00 | Open |
| 4 | F-C5. The scheme response asks to close a case the decision keeps open. The scheme response asks the scheme to close the complaint, as the bill is correct | Open |

Headline: The draft reply is not ready for the team lead. It has four High findings, from an estimate called actual to
a request to close.

## If Cowork asks

| Question | Answer |
|---|---|
| Case and account | Complaint CMP-7342, account ACC-51906, reply CMP-7342-R1. |
| Review date | 7 December 2026. |
| Mode | Create. Review draft version 2. Do not edit the draft. |
| Who decides the findings, the tag and any feedback | The complaint quality lead. |
| Who approves the reply and decides the remedy | The team lead. |
| Who validates readings | The metering team. |
| Can other customers' cases be opened | No. Only earlier cases on the same account and anonymised summaries. |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up files for Contoso Energy, a fictional household energy supplier, and escalated complaint CMP-7342 about a
quarterly bill that ignored a reading the customer entered online. They stand for the draft customer reply and dispute
scheme response, the customer's web form message, the first reply, the accepted findings and remedy decision, a
billing and readings export, the tariff terms, the complaint handling standard and the root-cause catalogue with case
history. One issue is planted on purpose: the draft goes beyond the evidence and the decision. It calls the estimated
13 April closing reading actual, states a balance built on it as final, offers a goodwill credit and asks the scheme
to close, although the remedy decision withholds a final balance, allows no goodwill payment and keeps the case open.
The draft has every section the standard requires. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Draft customer reply and dispute scheme response, version 2 | The drafts under review, written by the complaint specialist for team-lead review. |
| Customer complaint from the web form | The original complaint, as the website's contact form delivered it to the customer service mailbox. |
| First reply to the customer | The first-level team's reply, sent before the complaint was escalated. |
| Accepted findings and remedy decision | The complaint specialist's accepted chronology and findings, and the team lead's remedy decision. |
| Billing and readings export for account ACC-51906 | Bills, meter readings with their type, and payments, as exported from the billing system. |
| Steady Price tariff terms | The customer's tariff and prices. |
| Complaint handling standard, version 4 | The rules every complaint reply and scheme response follows. |
| Root-cause catalogue and case history | The approved root-cause codes and the case history export for comparisons. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Quality note | Each finding beside its two sources, the check the first reply missed, proposed feedback, a root-cause tag with comparisons and the open points for the complaint quality lead. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Energy and every person named are fictional.
- The skill reads and drafts only. It never sends a message, posts anything or changes a source file: every draft stays
  a draft until a person approves it.
- The movie is a re-creation of the Cowork screens, built from the real cards and files in the example output. The
  processing steps are shown as a time-lapse.
- The skill is named `check-complaint-reply-against-evidence` after its prompt, so that Cowork picks it when someone
  types the prompt.
