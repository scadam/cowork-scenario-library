# Help me with my approval conditions compliance report

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/approval-conditions-compliance-report/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me with my approval conditions compliance report"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the evidence-mapped compliance assessment for one environmental approval and one reporting year, for an environmental approvals specialist.**

<table>
<tr><td><b>Who it is for</b></td><td>Environmental approvals specialist (mining)</td></tr>
<tr><td><b>Industry</b></td><td>🏭 Manufacturing</td></tr>
<tr><td><b>Function</b></td><td>🛡️ Environment and approvals</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me with my approval conditions compliance report</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the rules → Maps to evidence → Checks dates and gaps → Drafts the pack</td></tr>
<tr><td><b>What you get</b></td><td>📊 Conditions evidence workbook · 📝 Compliance report draft · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/approval-conditions-compliance-report/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/approval-conditions-compliance-report/approval-conditions-compliance-report.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/approval-conditions-compliance-report/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/approval-conditions-compliance-report/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/approval-conditions-compliance-report/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`approval-conditions-compliance-report.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/approval-conditions-compliance-report/approval-conditions-compliance-report.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/approval-conditions-compliance-report/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/approval-conditions-compliance-report/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/approval-conditions-compliance-report/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/approval-conditions-compliance-report/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"approval-conditions-compliance-report - sample files.zip" is `sample-files.zip`, "approval-conditions-compliance-report - test output.zip" is `example-output.zip` and
"approval-conditions-compliance-report - demo.html" is `movie.html`.</sub>

---

Cowork skill `approval-conditions-compliance-report` for the Get started with Cowork app.
Industry: Manufacturing. Role: Environmental approvals specialist (mining). Function: Risk and compliance (Environment
and approvals).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me with my approval conditions compliance report
```

These prompts also start it, because the skill's description lists them:

- "Which conditions have no evidence yet this year"
- "Were all trigger exceedances reported in time"
- "Draft the annual compliance report"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me with my approval conditions compliance report with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the approval-conditions-compliance-report skill: Help me with my approval conditions compliance report
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - approval-conditions-compliance-report.md | This guide. |
| approval-conditions-compliance-report.zip | The skill: SKILL.md, the scripts that do every check and build every file, the welcome card and three reference notes (finding the sources, writing the report, and the status and evidence rules). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| approval-conditions-compliance-report - sample files.zip | 11 made-up sources for the Site North quarry of Contoso Manufacturing, for the reporting year ending 30 September 2026, plus a guide. Your own files are never touched. |
| approval-conditions-compliance-report - test output.zip | What the skill produced from the sample files: the conditions evidence workbook, the compliance report draft, the "What Cowork did" web page and the result card. |
| approval-conditions-compliance-report - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me with my approval conditions compliance report".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads the rules, maps to evidence, checks dates and gaps and drafts the pack, showing each step as a task. It
   asks only what the files do not settle, such as the reporting period, the deadline or who signs, in one question
   card.
5. It saves three files and shows a result card: the key figures, the items for review, every check with its result
   and which file to open first. The queries to owners and the letters to the regulator are drafted in the report and
   the workbook and are never sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
sample files offered on the current scenario page (conditions register, monitoring and incident exports, evidence index
and correspondence, and last year's report). With those four alone it finds findings 2, 4, 5, 6, 8, 9 and 12 below
with the same statuses, uses the day of the run as the run date, and addresses the queries to roles because that
register names no people. C-18 and C-20 then show as No evidence supplied, because no owner reply or portal receipt is
among those files, and C-09 shows as Compliant on the clearing log alone, because no as-cleared survey was supplied to
cross-check it. The result: 19 of 22 conditions evidenced and 3 potential non-compliances.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | C-09, clear only inside the Stage 2 footprint: the drone survey of 24 September 2026 shows 0.5 ha of area A5 outside the footprint (measured in square metres), while the operations clearing log records A5 as cleared inside it | Conflict (proposed Not compliant, for the Head of environment to decide, with a draft advice to the regulator) |
| 2 | C-01, night noise: 46.0 dB(A) at R1 on 14 May 2026 against the 45 dB(A) limit. The export's note gives an annual mean of 42.0 dB(A) and calls it within the limit, which hides the exceedance | Not compliant |
| 3 | C-18, weed and hygiene survey: the owner confirms it was not done before 30 September 2026 (it ran from 19 to 21 October 2026), and the evidence index cites a survey dated 28 August 2025, before the year. Last year's action A2 is overdue | Not compliant |
| 4 | C-11, written reports within 7 days: the INC-03 report was lodged on 23 May 2026, 9 days after the event | Late (Partially compliant) |
| 5 | C-07, quarterly groundwater sampling: GW3 (pump failure, work order WO-26-1187) and GW4 (dry) missed the April to June round, so 14 of 16 results are on file, and last year's resample step was never added to the procedure. Last year's action A1 is still open | Gap (Partially compliant) |
| 6 | C-15, Dust Management Plan: the evidence cites Rev 3 only, but Rev 2 was in force from 1 October 2025 to 31 January 2026. A Teams message points to Binder D-1, pages 2 to 19 | No evidence supplied (plan revision) |
| 7 | C-20, offset management annual report: lodged on the portal on 30 September 2026 at 16:42 with receipt OMR-2026-0412, found in mail rather than in the evidence index | Compliant (found in mail, add to the index) |
| 8 | C-16, Water Management Plan: two incidents, an overflow after 96 mm of rain against the 78 mm design storm and a diesel spill, both notified and reported on time | Compliant, Needs decision |
| 9 | C-17, rehabilitation within 12 months: nothing fell due in the year, but A1 was due on 17 November 2026 and is 6 days past it, and A2 is due on 2 December 2026 | Not applicable this period, At risk |
| 10 | A draft of this year's report left in the folder, rolled forward from last year, says no limit was exceeded | Set aside |
| 11 | The incident export holds an employee id and a first-aid note for INC-02. The pack cites the incident by its id only | Pass |
| 12 | Clean passes: the noise and dust series are complete (C-02, C-03, C-05), dust and nitrate stay within their limits (C-04, C-06), 38.6 ha cleared against 42 ha (C-08), three first notices within 24 hours (C-10), four complaints summaries within 14 days (C-12), and C-13, C-14, C-19, C-21 and C-22 are met on dated evidence | Compliant |

Headline: 20 of 22 conditions rest on evidence and 5 are potential non-compliances (3 Not compliant and 2 Partially
compliant), against none not compliant in last year's report. C-09 and C-15 must be settled before the Head of
environment signs by Tuesday 15 December 2026, 22 days after the run date. 149 records were checked and 15 checks ran:
7 passed, 3 need a look and 5 failed. Last year's four actions: one closed, two still open and one overdue. The pack
lists 9 gaps with their owners, with replies asked by Friday 27 November 2026, and drafts 5 queries and 2 letters to
the regulator, none of them sent.

## If Cowork asks

| Question | Answer |
|---|---|
| Approval and site | Site North Environmental Approval, one site only |
| Reporting period | 1 October 2025 to 30 September 2026 |
| Statutory deadline | 15 December 2026 |
| Purpose | Annual compliance report, not a readiness review |
| Plan revisions in force | As listed on the Management plans sheet, by effective date |
| Report layout | The layout of last year's report |
| Who signs off | The Head of environment, Patti Fernandez |
| Who prepares the report | Kat Larsson, Environmental approvals specialist |
| Date of the review | Monday 23 November 2026 |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Manufacturing, a fictional manufacturer with a quarry at Site North, for the reporting year
ending 30 September 2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Approval conditions register | Every condition of the Site North approval with its clause, type, limit or due date, supporting plan, owner and the evidence expected, with the status terms and the owners directory. |
| Monitoring and incident exports | Noise, dust, groundwater, incident and clearing exports for the reporting year, each with its extraction date and period covered. |
| Evidence index and correspondence | Which evidence backs each condition, the management plan revisions with effective dates, and the letters sent to and received from the regulator. |
| Prior annual compliance report | Last year's report in the regulator's template, with its status terms, the actions it carried forward, the sign-off checklist and the audit table. |
| Regulator's reporting guideline | How each condition is assessed: status terms, evidence dates, plan revisions, late reports and monitoring gaps. |
| As-cleared survey and rehabilitation | The surveyed cleared area of each Stage 2 area, inside and outside the footprint, and the rehabilitation status of each area, from the survey and GIS system. |
| Owner emails | Three emails from condition owners about the offset report, the groundwater round and the weed survey, exported from Outlook. |
| Environment channel | Messages in the Site North environment channel during the year, exported from Teams. |
| Draft of this year's report | A personal draft of this year's report, rolled forward from last year and left in the folder. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Conditions evidence workbook | Opens on a one-page summary with the status by condition group and the items for review, then the evidence map of every condition and the gaps and owner list. Workbook. |
| Compliance report draft | The report in last year's layout with the evidence for every condition, the sign-off checklist, and the queries and regulator letters as unsent drafts. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Manufacturing, the Environment Regulator and its guideline, Trey
  Research, A. Datum Corporation and every person named are fictional.
- The skill reads only. It never sends a message, contacts the regulator, lodges a report or changes a register, an
  export, the evidence index or a source file. It proposes each status from the evidence, and the pack stays a draft
  until the Head of environment decides the statuses and signs it.
- Personal details in the incident records stay out of every output. Incidents are cited by their id.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `approval-conditions-compliance-report` after the scenario title, so that Cowork picks it when
  someone types the prompt. It was published before as `conditions-evidence-map`.
