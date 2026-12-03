# Help me spot schedule and milestone risks early

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/schedule-and-milestone-early-warning/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me spot schedule and milestone risks early"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Assesses one project's monthly schedule update for a project controls planner and raises early warnings while there is time to recover.**

<table>
<tr><td><b>Who it is for</b></td><td>Project controls planner</td></tr>
<tr><td><b>Industry</b></td><td>⚡ Energy and utilities</td></tr>
<tr><td><b>Function</b></td><td>📐 Project controls</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me spot schedule and milestone risks early</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Freezes the inputs → Reconciles changes → Flags early warnings → Drafts the brief</td></tr>
<tr><td><b>What you get</b></td><td>📊 Early-warning list with impact · 📝 Recovery options for the project team · 💬 Weekly controls report · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/schedule-and-milestone-early-warning/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/schedule-and-milestone-early-warning/schedule-and-milestone-early-warning.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/schedule-and-milestone-early-warning/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/schedule-and-milestone-early-warning/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/schedule-and-milestone-early-warning/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`schedule-and-milestone-early-warning.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/schedule-and-milestone-early-warning/schedule-and-milestone-early-warning.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/schedule-and-milestone-early-warning/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/schedule-and-milestone-early-warning/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/schedule-and-milestone-early-warning/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/schedule-and-milestone-early-warning/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"schedule-and-milestone-early-warning - sample files.zip" is `sample-files.zip`, "schedule-and-milestone-early-warning - test output.zip" is `example-output.zip` and
"schedule-and-milestone-early-warning - demo.html" is `movie.html`.</sub>

---

Cowork skill `schedule-and-milestone-early-warning` for the Get started with Cowork app.
Industry: Energy and utilities. Role: Project controls planner. Function: Engineering and projects (project
controls).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me spot schedule and milestone risks early
```

These prompts also start it, because the skill's description lists them:

- "Assess this month's schedule update"
- "Which key dates need an early warning"
- "Draft recovery options for the late key dates"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me spot schedule and milestone risks early with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the schedule-and-milestone-early-warning skill: Help me spot schedule and milestone risks early
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - schedule-and-milestone-early-warning.md | This guide. |
| schedule-and-milestone-early-warning.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| schedule-and-milestone-early-warning - sample files.zip | 12 made-up sources for the October 2026 update of the Eastfield substation project of Contoso Power Networks, plus a guide. Your own files are never touched. |
| schedule-and-milestone-early-warning - test output.zip | What the skill produced from the sample files: the early-warning workbook, the early-warning brief, the "What Cowork did" web page and the result card. |
| schedule-and-milestone-early-warning - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me spot schedule and milestone risks early".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm
   before it uses anything.
4. It freezes the inputs, reconciles the changes, flags the early warnings and drafts the brief, showing each step as
   a task. Scripts do every date calculation: the comparison of the three snapshots, the re-scheduling that splits
   each slip into progress and revisions, the agreed checks, the outage window and the recovery options.
5. It saves three files and shows a result card: the key figures, the items for review, every check with its result
   and which file to open first. The drafts to other people stay as drafts.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
sample files offered on the current scenario page (schedule updates and key dates, progress and procurement status,
change and risk registers, contractor correspondence): it finds the same late key dates, the unexplained revision,
the open end, the actual date after the data date and the registers behind events, and reports the outage window,
last month's open items and the draft report as not checked.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Installation complete, energization and substation handover moved 35 working days and are now 29 working days late: 25 follow P220 transformer manufacture, which made no progress after Fabrikam moved the factory test, and 10 come from the I100 revision | Late |
| 2 | Energization on Thursday 15 July 2027 misses the booked outage of 17 May to 4 June 2027 and falls in the summer moratorium: 29 working days must be recovered, the next window is 6 to 24 September 2027, and a change needs notice by Monday 25 January 2027 or costs the US$85,000 late change charge | Needs decision |
| 3 | Power transformer on site moved 25 working days to Thursday 8 April 2027 after Fabrikam's letter of 2 November 2026. Risk R-01 reached its trigger date on 15 October 2026, 11 working days before the data date, with no early warning | Late |
| 4 | I100 transformer installation was lengthened from 25 to 35 working days on the strength of a Teams message only | Unsupported |
| 5 | The draft October report says every key date is achievable: 5 of its 7 checkable claims conflict with the update | Conflict |
| 6 | A140 earthing grid design update was added with no successor and no change record | Gap |
| 7 | C410 control building fit-out shows an actual start of Monday 2 November 2026, after the data date of Friday 30 October 2026 | Fail |
| 8 | Six register entries are behind events: R-01 has happened but is still open, IS-14 has no time impact, R-05 can close after Litware's confirmation, the trigger dates of R-03 and R-06 sit on moved activities, and CHG-017 waits for a decision | Needs review |
| 9 | The proposed re-baseline BL-2 is a draft that sets every open key date to the October forecast, so it would hide every slip | Set aside |
| 10 | Switchgear on site holds Monday 28 December 2026 with 14 working days to spare, although manufacture is 68% against 76% planned | On track |
| 11 | Approved changes CHG-009, CHG-010 and CHG-012 are in the update, and the rejected CHG-015 and the pending CHG-017 are not | Pass |
| 12 | The contractor's site report carries an operative's identification number and health details: only the half-day stoppage is used | Pass |

The checks also pass where they should: data dates in order, unique IDs and joined links, counts that reconcile (27
activities plus 1 added gives 28), a recalculation that reproduces the update's dates and float, progress and
delivery forecasts that agree, no out-of-sequence progress, no new constraints and no long lags. Last month's open
items close for the switchgear test and the cable laying finish, and carry forward for the transformer test slot.

Headline: 4 of 7 key dates are late, and handover is forecast on Thursday 12 August 2027, 29 working days after its
contract date. Of 7 changes since September, 4 are explained, 2 have no explanation and 1 is not supported. 12 of 18
checks pass. The four recovery options are holding I100 at 25 working days (10 working days back at no cost on
record), recovering 29 working days on P220 (or 19 with the first option, against Fabrikam's informal offer of about
two weeks for about US$60K), rebooking the outage to September, and revising key dates through change control.

## If Cowork asks

| Question | Answer |
|---|---|
| Project | Eastfield substation project, one project only |
| Snapshots to compare | Baseline, September update and October update |
| Data date of the update | 30 October 2026 |
| Who has authorised the assessment | The project controls planner, Tim Deboer |
| Checks to apply | The Assessment checks sheet, with no other exceptions |
| Who decides | The project director, Patti Fernandez |
| Who reviews the assessment | Nestor Wilke, Project controls manager |
| Assessment date | Wednesday 4 November 2026 |
| The proposed re-baseline BL-2 | Not approved. Do not use it for any comparison |

The corrections and justifications requested from the planner (the return note) are a section of the brief and a
sheet of the workbook. Like every draft in the pack, nothing is sent.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Power Networks, a fictional electricity network company, for the monthly forecast update of
October 2026 on its Eastfield substation project. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Schedule updates and key dates | Baseline, September and October exports of activities and relationships from the scheduling tool, the contract key dates and the agreed assessment checks. |
| Progress and procurement status | Progress evidence for the activities under way, and the forecast deliveries and factory test dates for the transformer, switchgear and cables. |
| Change and risk registers | The change and issue register with time impacts and decisions, the risk register with owners and trigger dates, and the project team. |
| Contractor and supplier correspondence | Four messages from the civil contractor and the transformer supplier that bear on dates, with their From, To, Date and Subject lines. |
| Schedule assessment procedure | The project controls procedure PCP-07: deadlines, thresholds, early warnings and privacy. |
| Last month's assessment | The September 2026 assessment, with its open items. |
| Network outage plan | Booked connection outages, moratoria, notice periods and the late change charge for 2027. |
| Project controls channel | Teams messages about the update from 2 October to 3 November 2026. |
| Switchgear supplier email | The switchgear supplier confirms its factory acceptance test and delivery dates. |
| Contractor's weekly site report | The civil contractor's report for week 44, exported from Outlook. |
| Draft report section | The draft schedule section of the October monthly report. |
| Proposed re-baseline | A proposed re-baseline that the project director has not approved. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Early-warning list with impact | Every key date with its forecast, movement, margin, driver and status, on a one-page summary with the checks. Workbook. |
| Recovery options for the project team | The early-warning brief: the late key dates, where each slip comes from, the outage window, recovery options with days, cost on record and decide-by dates, and the corrections requested. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |
| Weekly controls report | Ask Cowork after the run to turn the assessment into the weekly controls report. Ask Cowork. |

## Notes

- Everything in the sample files is made up. Contoso Power Networks, Proseware, Fabrikam, Litware, Wide World
  Importers, City Power & Light, the Eastfield project and every person named are fictional. The contractor's
  operative appears only as an identification number, and the skill leaves even that out of the pack.
- The skill reads only. It never changes the schedule, a register, a report or a source file, never assigns
  responsibility for delay and never sends a message. The pack stays a draft until the project controls manager
  reviews it and the project director decides on the early warnings and the recovery options.
- The KPI and its value (key-date slips found in the month they arise, 50% to 80%, about US$391K a year) are figures
  from comparable accounts, not a forecast for this project.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `schedule-and-milestone-early-warning` after the scenario title, so that Cowork picks it when
  someone types the prompt. It was published before as `schedule-assessment-pack`.
