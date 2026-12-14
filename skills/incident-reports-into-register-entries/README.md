# Help me turn this week's incident reports into register entries

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/incident-reports-into-register-entries/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me turn this week&#39;s incident reports into register entries"></a><br>
<sub>Click the picture to play the 1:35 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Turns the week's captured site incident reports into draft register entries, with severity, clocks and questions for site teams, for a site safety coordinator.**

<table>
<tr><td><b>Who it is for</b></td><td>Site safety coordinator</td></tr>
<tr><td><b>Industry</b></td><td>🏗️ Engineering, construction and real estate</td></tr>
<tr><td><b>Function</b></td><td>🛡️ Health and safety (risk and compliance)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me turn this week's incident reports into register entries</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Accounts for every report → Links reports to incidents → Checks severity and clocks → Drafts the register entries</td></tr>
<tr><td><b>What you get</b></td><td>📊 Draft incident register · 💬 Email to the safety manager · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/incident-reports-into-register-entries/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/incident-reports-into-register-entries/incident-reports-into-register-entries.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/incident-reports-into-register-entries/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/incident-reports-into-register-entries/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/incident-reports-into-register-entries/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`incident-reports-into-register-entries.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/incident-reports-into-register-entries/incident-reports-into-register-entries.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/incident-reports-into-register-entries/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/incident-reports-into-register-entries/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/incident-reports-into-register-entries/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/incident-reports-into-register-entries/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

---

Cowork skill `incident-reports-into-register-entries` for the Get started with Cowork app.
Industry: Engineering, construction and real estate. Role: Site safety coordinator. Function: Health and safety (risk and compliance).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me turn this week's incident reports into register entries
```

These prompts also start it, because the skill's description lists them:

- "Turn these site chats into register entries"
- "Which incident reports came in this week and are they all in the register?"
- "Reconcile the captured incident reports before the cut-off"
- "Which incidents are past the recording target?"

To go straight to the sample files without the question, add "with the sample files", for example "Help me turn this
week's incident reports into register entries with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the incident-reports-into-register-entries skill: Help me turn this week's incident reports into register entries
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README.md | This guide. |
| incident-reports-into-register-entries.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and 4 reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| sample-files.zip | 7 made-up sources for Woodgrove Construction, plus a guide. Your own files are never touched. |
| example-output.zip | What the skill produced from the sample files: the draft incident register, the "What Cowork did" web page and the result card. |
| movie.html | A 96-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the example output. |

## How the run goes

1. The user asks "Help me turn this week's incident reports into register entries".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Accounts for every report", "Links reports to
   incidents", "Checks severity and clocks" and "Drafts the register entries".
5. It saves its files and shows a result card: the result, the items for review, every check with its result and
   which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. Scripts do every
calculation and every check, and Cowork writes only the words, each held to its sources.

## What a good run finds in the sample files

Use this to judge a test run. The example run on the sample files found these, numbered as the run numbers them.

| # | Finding | Expected status |
|---|---|---|
| 1 | The voice note R-105 may describe a buried service strike. R-105 (draft entry DRAFT-03) is a voice note with no transcript. Its caption says an excavator stopped at the trench | Needs decision |
| 2 | The dropped clip DRAFT-01 is above the escalation threshold. R-101 and R-201 describe a scaffold clip dropped into the loading bay. Rules M1 and T1 of matrix revision C make it High potential and above the threshold. Rule N1 of guide revision B asks for the project director to be told within 4 hours, by 11:50 on 8 December | Needs decision |
| 3 | Harm from the dropped clip is disputed. The chat says nobody was hurt. The email says a labourer was struck on the shoulder and checked by the first aider | Needs decision |
| 4 | Two incidents are past the recording target. DRAFT-01 was due in the register by 07:50 on 10 December and DRAFT-02 by 14:05 on 11 December. The register export shows neither | Open |
| 5 | The dropped clip may repeat an investigated incident. INC-0398 at Riverside Depot was a spanner dropped from the scaffold in November. Its action CA-0398-1 is closed with no verification evidence | Open |

Headline: Six reports from 7 to 13 December become four incidents, and two need the safety manager's decision today.

## If Cowork asks

| Question | Answer |
|---|---|
| Scope | All files in the manifest for RD-11, EC-05 and NG-02, 7 to 13 December 2026. |
| Cut-off | 14 December 2026 at 10:00 UTC. |
| Who reviews | The safety manager confirms every proposal. An authorised register custodian enters records. |
| Statutory reporting | The sample guide sets no statutory clock. The responsible reporting person decides. |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up files for Woodgrove Construction, a fictional contractor, for the week of 7 to 13 December 2026 on three
fictional projects: Riverside Depot (RD-11), Eastfield Clinic (EC-05) and Northgate Offices (NG-02). They stand for an
approved site chat capture, a subcontractor email capture, the incident register export, the classification matrix,
the notification guide and the project directory. Issues are planted on purpose: the chat says nobody was hurt by a
dropped scaffold clip while the email says a labourer was struck, a voice note has no transcript and mentions an
excavator at a trench, the dropped clip may repeat an investigated incident, and the reports were captured after the
48-hour recording target. Every name, number and rule is made up and is for demonstration only. It is safe to use and
share. Use your own files when you are ready.

| File | Description |
|---|---|
| Approved source manifest, 7 to 13 December 2026 | The files approved for this review, with the period, the cut-off and the records each capture holds. |
| Site chat capture, 7 to 13 December 2026 | Incident reports posted in the three site chats, exported once a week by the safety coordinator. |
| Subcontractor email capture, 7 to 13 December 2026 | Incident emails from subcontractors, exported from the safety mailbox. |
| Incident register export, 14 December 2026 | The incidents and actions already in the register, with the time each was entered. |
| Incident classification matrix, revision C | How incidents are typed and rated, the escalation threshold and the recording target. |
| Notification guide, revision B | Who is told about an incident and by when. |
| Project directory | Who answers for each project, by role. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Draft incident register | Every report with its disposition, proposed severity, sources and owner, the incidents with their recording and notice clocks, and the questions for site teams. Workbook. |
| Email to the safety manager | What is ready, the decisions needed today and why, and what is past its recording or notice target. Draft message, never sent. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Woodgrove Construction and every person named are fictional.
- The skill reads and drafts only. It never sends a message, posts anything or changes a source file: every draft stays
  a draft until a person approves it.
- The movie is a re-creation of the Cowork screens, built from the real cards and files in the example output. The
  processing steps are shown as a time-lapse.
- The skill is named `incident-reports-into-register-entries` after its prompt, so that Cowork picks it when someone
  types the prompt.
