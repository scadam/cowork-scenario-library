# Help me check my interactions and draft complaint records

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/check-interactions-and-draft-complaint-records/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me check my interactions and draft complaint records"></a><br>
<sub>Click the picture to play the 1:32 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Checks a contact centre adviser's recent calls, chats and messages for complaints, including ones fixed on the call, and drafts source-linked complaint records for team manager review.**

<table>
<tr><td><b>Who it is for</b></td><td>Contact centre adviser</td></tr>
<tr><td><b>Problem</b></td><td>Complaints fixed on the call go unrecorded, and records miss the customer's words and the date it arrived.</td></tr>
<tr><td><b>Who decides</b></td><td>Team manager</td></tr>
<tr><td><b>KPI</b></td><td>Complaints missed at first contact</td></tr>
<tr><td><b>Industry</b></td><td>🏦 Financial services</td></tr>
<tr><td><b>Function</b></td><td>📥 Customer service (complaints handling)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me check my interactions and draft complaint records</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the interactions → Spots possible complaints → Drafts the complaint records → Checks dates and exceptions</td></tr>
<tr><td><b>What you get</b></td><td>📝 Complaint review pack · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/check-interactions-and-draft-complaint-records/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-interactions-and-draft-complaint-records/check-interactions-and-draft-complaint-records.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-interactions-and-draft-complaint-records/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-interactions-and-draft-complaint-records/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/check-interactions-and-draft-complaint-records/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`check-interactions-and-draft-complaint-records.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-interactions-and-draft-complaint-records/check-interactions-and-draft-complaint-records.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-interactions-and-draft-complaint-records/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-interactions-and-draft-complaint-records/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/check-interactions-and-draft-complaint-records/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/check-interactions-and-draft-complaint-records/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

---

Cowork skill `check-interactions-and-draft-complaint-records` for the Get started with Cowork app.
Industry: Financial services. Role: Contact centre adviser. Function: Customer service (complaints handling).
Problem: Complaints fixed on the call go unrecorded, and records miss the customer's words and the date it arrived.
Who decides: Team manager.
KPI: Complaints missed at first contact.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me check my interactions and draft complaint records
```

These prompts also start it, because the skill's description lists them:

- "Check my recent calls for complaints I may have missed"
- "Draft complaint records from these interactions"
- "Is this quick fix still a complaint"
- "Prepare these complaint notes for my team manager"

To go straight to the sample files without the question, add "with the sample files", for example "Help me check my
interactions and draft complaint records with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the check-interactions-and-draft-complaint-records skill: Help me check my interactions and draft complaint records
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README.md | This guide. |
| check-interactions-and-draft-complaint-records.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and 4 reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| sample-files.zip | 8 made-up sources for Woodgrove Bank, plus a guide. Your own files are never touched. |
| example-output.zip | What the skill produced from the sample files: the complaint review pack, the "What Cowork did" web page and the result card. |
| movie.html | A 92-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the example output. |

## How the run goes

1. The user asks "Help me check my interactions and draft complaint records".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads the interactions", "Spots possible complaints",
   "Drafts the complaint records" and "Checks dates and exceptions".
5. It saves its files and shows a result card: the result, the items for review, every check with its result and
   which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. Scripts do every
calculation and every check, and Cowork writes only the words, each held to its sources.

## What a good run finds in the sample files

Use this to judge a test run. The example run on the sample files found these, numbered as the run numbers them.

| # | Finding | Expected status |
|---|---|---|
| 1 | Fee complaint fixed on the call is not recorded. The fee on CH-1101 was refunded, but the customer says they are not happy and nobody told them why. The log codes it as a closed query | Needs decision |
| 2 | Receipt dates disagree for the missed rent payment. The CH-1104 transcript gives 24 November at 16:30, and the contact log gives 25 November at 08:05 | Needs decision |
| 3 | Payment break complaint needs the financial support team. The customer on CH-1102 says they lost their job and asked for a mortgage payment break | Needs decision |
| 4 | Written explanation requested. The customer on CH-1104 asks for a written explanation of what went wrong | Needs decision |
| 5 | Existing record has no outcome sought. CR-26-0431 has a blank outcome sought. The customer said they need an answer before the payment on 1 December | Gap |
| 6 | Possible repeat fee issue. CR-26-0412 is an overdraft fee charged on a salary day, flagged as a possible repeat issue | Needs decision |

Headline: Three of five contacts look like complaints, and two of them are not in the register.

## If Cowork asks

| Question | Answer |
|---|---|
| Which contacts | CH-1101 to CH-1105, received 23 to 25 November 2026, reviewed as at 26 November 2026. |
| Who decides whether each contact is a complaint | You, the contact centre adviser who took the contacts. No decisions have been given yet. |
| Who reviews the records | The team manager. The complaints team and the financial support team handle exceptions. |
| Working-day calendar | None supplied. Working-day limits are not assessed. |
| Output | One Word review pack and the What Cowork did page. Nothing is recorded or sent. |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up files for Woodgrove Bank, a fictional retail bank: five contact centre transcripts from 23 to 25 November
2026, the complaints handling procedure, a complaints register extract and the contact log. They stand for transcript
exports, the procedure kept in SharePoint and two system exports. Two issues are planted on purpose so the checks have
something to find: an overdraft fee refunded on the call where the customer is still unhappy, coded in the log as a
closed query and missing from the register, and a receipt date that differs between a transcript and the contact log.
All names, references and amounts are invented. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Call transcript CH-1101 | A phone call, as exported from the contact centre recording tool. Made-up data. |
| Chat transcript CH-1102 | A secure chat, as exported from the chat tool. Made-up data. |
| Call transcript CH-1103 | A phone call, as exported from the contact centre recording tool. Made-up data. |
| Secure message and callback CH-1104 | A secure message and the adviser's callback, as exported from the messaging tool. Made-up data. |
| Call transcript CH-1105 | A phone call, as exported from the contact centre recording tool. Made-up data. |
| Complaints handling procedure, version 3 | How the contact centre recognises, records and acknowledges complaints. Made-up data. |
| Complaints register extract, 26 November 2026 | Recent complaint records, as exported from the complaints system at 07:00 on 26 November 2026. Made-up data. |
| Contact log, 23 to 25 November 2026 | Contact start times and wrap-up codes, as exported from the contact centre system on 26 November 2026. Made-up data. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Complaint review pack | A review index of every contact, draft records with the customer's words beside each fact, notes for existing records, exceptions for specialists and unsent acknowledgement wording. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Woodgrove Bank and every person named are fictional.
- The skill reads and drafts only. It never sends a message, posts anything or changes a source file: every draft stays
  a draft until a person approves it.
- The movie is a re-creation of the Cowork screens, built from the real cards and files in the example output. The
  processing steps are shown as a time-lapse.
- The skill is named `check-interactions-and-draft-complaint-records` after its prompt, so that Cowork picks it when
  someone types the prompt.
