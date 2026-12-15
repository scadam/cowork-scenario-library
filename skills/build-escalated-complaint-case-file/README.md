# Help me build the case file for an escalated complaint

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/build-escalated-complaint-case-file/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me build the case file for an escalated complaint"></a><br>
<sub>Click the picture to play the 1:31 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Builds the sourced factual case file for one escalated complaint for a complaint specialist at an energy supplier, with every event, date and deadline tied to its source.**

<table>
<tr><td><b>Who it is for</b></td><td>Complaint specialist</td></tr>
<tr><td><b>Problem</b></td><td>Gathering one complaint's records from the approved sources takes hours, and the dates in them do not always agree.</td></tr>
<tr><td><b>Who decides</b></td><td>Complaint specialist</td></tr>
<tr><td><b>KPI</b></td><td>On-time case files</td></tr>
<tr><td><b>Industry</b></td><td>⚡ Energy and utilities</td></tr>
<tr><td><b>Function</b></td><td>📥 Operations and customer service (complaints)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me build the case file for an escalated complaint</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the case and scope → Gathers the records → Builds the sourced chronology → Checks deadlines and gaps</td></tr>
<tr><td><b>What you get</b></td><td>📝 Escalated complaint case file · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/build-escalated-complaint-case-file/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-escalated-complaint-case-file/build-escalated-complaint-case-file.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-escalated-complaint-case-file/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-escalated-complaint-case-file/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/build-escalated-complaint-case-file/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`build-escalated-complaint-case-file.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-escalated-complaint-case-file/build-escalated-complaint-case-file.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-escalated-complaint-case-file/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-escalated-complaint-case-file/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/build-escalated-complaint-case-file/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/build-escalated-complaint-case-file/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

---

Cowork skill `build-escalated-complaint-case-file` for the Get started with Cowork app.
Industry: Energy and utilities. Role: Complaint specialist. Function: Operations and customer service (complaints).
Problem: Gathering one complaint's records from the approved sources takes hours, and the dates in them do not always agree.
Who decides: Complaint specialist.
KPI: On-time case files.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me build the case file for an escalated complaint
```

These prompts also start it, because the skill's description lists them:

- "Prepare the case pack for this escalated complaint"
- "Build a sourced chronology for this complaint"
- "When did we first receive this complaint and was our reply on time"
- "Refresh the case file with the new evidence"

To go straight to the sample files without the question, add "with the sample files", for example "Help me build the
case file for an escalated complaint with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the build-escalated-complaint-case-file skill: Help me build the case file for an escalated complaint
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README.md | This guide. |
| build-escalated-complaint-case-file.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and 4 reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| sample-files.zip | 6 made-up sources for Contoso Energy, plus a guide. Your own files are never touched. |
| example-output.zip | What the skill produced from the sample files: the escalated complaint case file, the "What Cowork did" web page and the result card. |
| movie.html | A 92-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the example output. |

## How the run goes

1. The user asks "Help me build the case file for an escalated complaint".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads the case and scope", "Gathers the records",
   "Builds the sourced chronology" and "Checks deadlines and gaps".
5. It saves its files and shows a result card: the result, the items for review, every check with its result and
   which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. Scripts do every
calculation and every check, and Cowork writes only the words, each held to its sources.

## What a good run finds in the sample files

Use this to judge a test run. The example run on the sample files found these, numbered as the run numbers them.

| # | Finding | Expected status |
|---|---|---|
| 1 | Two receipt dates disagree. The email reached customer service on 6 August 2026, and the case export records 14 August | Needs decision |
| 2 | The bill's estimate is above the customer's later reading. Bill BL-90412 closes on an estimated 15,480 kWh on 31 July, and the customer reports 14,905 kWh on 4 August | Needs decision |
| 3 | The customer's meter photo is missing. The email says the photo is attached, but the files do not hold it | Gap |
| 4 | The first reply does not mention the customer's reading. The reply says the estimate stands but does not address the 14,905 kWh reading | Needs decision |

Headline: Sixteen days remain to the scheme deadline of 30 December 2026, and the receipt date must be confirmed first
because it decides whether the first reply was late.

## If Cowork asks

| Question | Answer |
|---|---|
| Which case | CMP-2026-30517, account ACC-7781204 only |
| As-at date | 14 December 2026 |
| Reply window | 30 calendar days from first receipt, from the complaint handling policy |
| Who confirms the case file | You, the complaint specialist. The metering team confirms disputed readings. |
| Output language | British English |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up files for Contoso Energy, a fictional energy supplier, and one escalated complaint, CMP-2026-30517, as at 14
December 2026. They stand for the case system export, the billing system export, the customer's email from the
customer service mailbox, the first reply letter, the dispute scheme's notice and the complaint handling policy. On
purpose, the case export records the receipt date as 14 August 2026, the day the case was opened, while the customer's
email reached customer service on 6 August 2026, so the checks have a receipt conflict to find. The customer's meter
photo is mentioned but not included, and the bill closes on an estimated reading above the customer's later reading.
It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Complaint case and contact export | The case record and every contact on the account, as exported from the case system at 08:00 on 11 December 2026. |
| Billing and meter export | The account, its bills, its meter readings and its meter history, as exported from the billing system at 08:15 on 11 December 2026. |
| The customer's complaint email | The complaint as it arrived in the customer service mailbox in Outlook. The photo it mentions is not included. |
| First reply letter | The complaints team's first reply to the customer, as sent. |
| Dispute scheme notice | The dispute resolution scheme's notice that it has accepted the complaint. |
| Complaint handling policy | Contoso Energy's rules for receipt dates, reply windows, scheme deadlines and who confirms what. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Escalated complaint case file | A one-page summary, a chronology with a source for every event, the dates and deadlines, conflicts, missing evidence and a blank confirmation table. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Energy and every person named are fictional.
- The skill reads and drafts only. It never sends a message, posts anything or changes a source file: every draft stays
  a draft until a person approves it.
- The movie is a re-creation of the Cowork screens, built from the real cards and files in the example output. The
  processing steps are shown as a time-lapse.
- The skill is named `build-escalated-complaint-case-file` after its prompt, so that Cowork picks it when someone types
  the prompt.
