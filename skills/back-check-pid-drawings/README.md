# Help me check a new drawing and P&ID revision against the last review

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/back-check-pid-drawings/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me check a new drawing and P&amp;ID revision against the last review"></a><br>
<sub>Click the picture to play the 1:38 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Back-checks a new revision of P&IDs and drawings for a discipline engineer and document controller.**

<table>
<tr><td><b>Who it is for</b></td><td>Discipline engineer and document controller</td></tr>
<tr><td><b>Industry</b></td><td>⚡ Energy and utilities</td></tr>
<tr><td><b>Function</b></td><td>📐 Engineering</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me check a new drawing and P&amp;ID revision against the last review</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every revision → Traces each comment → Checks the standards → Reports findings</td></tr>
<tr><td><b>What you get</b></td><td>📊 Discrepancy list with locations · 📝 Back-check report · 💬 Comments for the originator · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/back-check-pid-drawings/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/back-check-pid-drawings/back-check-pid-drawings.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/back-check-pid-drawings/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/back-check-pid-drawings/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/back-check-pid-drawings/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`back-check-pid-drawings.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/back-check-pid-drawings/back-check-pid-drawings.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/back-check-pid-drawings/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/back-check-pid-drawings/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/back-check-pid-drawings/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/back-check-pid-drawings/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"back-check-pid-drawings - sample files.zip" is `sample-files.zip`, "back-check-pid-drawings - test output.zip" is `example-output.zip` and
"back-check-pid-drawings - demo.html" is `movie.html`.</sub>

---

Cowork skill `back-check-pid-drawings` for the Get started with Cowork app.
Industry: Energy and utilities. Role: Discipline engineer and document controller. Function: Engineering and projects
(Engineering).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me check a new drawing and P&ID revision against the last review
```

These prompts also start it, because the skill's description lists them:

- "Back-check drawings and P&IDs"
- "Trace the comments of the last drawing review"
- "List the discrepancies on these drawings by location"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me check a new drawing and P&ID revision against the last review with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the back-check-pid-drawings skill: Help me check a new drawing and P&ID revision against the last review
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - back-check-pid-drawings.md | This guide. |
| back-check-pid-drawings.zip | The skill: SKILL.md, the scripts that do every comparison and check and build every file, the welcome card and three reference notes (finding the sources, writing the narrative, and the back-check rules). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| back-check-pid-drawings - sample files.zip | 13 made-up sources for Contoso Energy, a fictional gas utility, for the revision C review of the P&IDs of its Northgate compressor station, Train 2 upgrade, in November 2026, plus a guide. Your own files are never touched. |
| back-check-pid-drawings - test output.zip | What the skill produced from the sample files: the discrepancy list with locations (workbook), the back-check report (document), the "What Cowork did" web page and the result card. |
| back-check-pid-drawings - demo.html | A 98-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me check a new drawing and P&ID revision against the last review".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads every revision, traces each comment, checks the standards and reports the findings, showing each step as a
   task. It asks only what the files do not settle, such as which earlier revision to compare with, in one question
   card.
5. It saves three files and shows a result card: the key figures, the items for review, every check with its result
   and which file to open first. The comments for the originator, the cover note, the note to the engineering manager
   and the query to process safety are drafted in the report and the workbook and are never sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
sample files offered on the current scenario page (P&ID register and drawing content, line list and data sheets,
standards extract and prior review comments): it finds the same comment trace, line list, pipe class and relief valve
results, and says that the comparison between revisions, the PDF cross-check, the originator's claims and the return
date were not checked, because no earlier revision, PDF set, transmittal or schedule was supplied.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | K-08 is reported closed, and the transmittal says every comment except K-09 is incorporated, but PSV-2103 is not on NG2-PID-1104 (grid B4). Only its outlet line VT-3404-A1A was drawn, and a verbal report in Teams is not evidence | Not incorporated, critical |
| 2 | PSV-2102 is drawn at 44 bar g on NG2-PID-1102 (grid B3), above the 40 bar g MAWP of V-2101 in the equipment data and the certified vendor data. Revision B showed 40 bar g, and the change has no revision triangle, comment or change-list entry | Conflict, critical (change unexplained) |
| 3 | VT-3604-A1A has a design pressure of 21 bar g, added to close K-11, which is above the 17 bar g limit of class A1A (NG2-PID-1106, grid B1) | Fail, critical |
| 4 | NG-3402-D1A is drawn 6 inch on NG2-PID-1104 (grid D2) but listed 4 inch. The resize is in the change list, and the line list was not updated | Conflict, major |
| 5 | The line list rows for NG2-PID-1103 are based on revision B while the register shows revision C, so NG-3306-B1A, drawn for K-04 (grid D5), has no row | Gap, major |
| 6 | 30 lines are drawn and 30 are listed, so the counts agree, but NG-3306-B1A is not listed and NG-3206-B1A is still listed although revision C deleted it | Conflict, major |
| 7 | Drain valve HV-2131 on DR-3303-D1A was removed from NG2-PID-1103 (grid D3) with no revision triangle, comment or change-list entry | Unexplained, major |
| 8 | NG2-PID-1105 is still at revision B with K-09 deferred, and Litware Engineering asks Contoso to accept both. V-2102 has no relief valve and no stated reason on the drawing, although Fabrikam's certified data gives the basis | Needs decision (two items) |
| 9 | Line list revision 2 is superseded by revision 3 and is set aside. Using it would make K-11 and K-12 look not incorporated and hide finding 3 | Set aside |
| 10 | The comments must reach Litware Engineering by Wednesday 25 November 2026 to hold the issue for construction on Wednesday 9 December 2026. The contract allows until Tuesday 1 December 2026 (10 working days, with holidays on 26 and 27 November), which would move the issue to Friday 11 December 2026 | At risk |
| 11 | A Teams message gives the medical reason for a colleague's absence. The pack says only that Kat Larsson is away until Friday 4 December 2026 and that Debra Berger covers process safety | Withheld |
| 12 | Clean passes: 12 of 14 comments verified with evidence, line numbers and pipe classes, test pressures at 1.5 times design, certified vendor data, the PDF set against the content export, tags and fail actions, title blocks, and no discrepancy on NG2-PID-1101 | Verified, Pass |

Headline: 6 drawings read, 5 at revision C. 9 discrepancies are located by drawing and grid, 3 critical, 4 major and 2
decisions for the engineering manager. 12 of 14 comments are verified with evidence, and 2 of the 17 changes between
revisions B and C are unexplained. 20 checks ran: 8 passed, 3 need a look and 9 failed. The pack drafts 9 comments for
Litware Engineering and 3 messages, none of them sent.

On the four files from the current scenario page alone, the run finds findings 1, 3, 4, 5 and both decisions of 8 with
the same statuses, and the clean passes of the comment trace, numbering, classes, test pressures and title blocks.
There the line counts differ (30 drawn, 29 listed), so finding 6 shows as a missing line rather than a hidden one.
Findings 2, 7, 9, 10 and 11 need sources that only the full sample set holds (the set pressures drawn at revisions B
and C, the superseded line list, the transmittal, the schedule and the Teams channel), and the pack says which checks
could not run.

## If Cowork asks

| Question | Answer |
|---|---|
| Package or tender | Northgate compressor station, Train 2 upgrade |
| Revision cycle | P&ID revision C against line list revision 3 |
| Standard to apply | The standards extract, piping class table release 2026-R2 |
| Originator | Litware Engineering |
| Who decides | The engineering manager, Henrietta Mueller |
| Output | Findings with locations. Nothing goes to the originator |
| Previous revision to compare with | Revision B, from the content extract kept from the last review |
| Date to work from | Monday 23 November 2026 |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Energy, a fictional gas utility, for the revision C drawing review of its Northgate compressor
station upgrade in November 2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| P&ID register and drawing content | The drawing register, the input register, and the lines, tags, valves and set pressures shown on each P&ID at revision C, with their grid. |
| P&ID drawings, revision C | The six P&IDs as issued for review, with title blocks, grids and revision triangles, as a PDF set. |
| P&ID content, revision B | The drawing content kept from the last review, so that each change between revisions can be found. |
| Line list and data sheets | The line list, equipment data and relief valve data from the originator, with the P&ID revision each line is based on. |
| Line list, revision 2 | The superseded line list left in the review folder. It must not be used. |
| Prior review comments | The comment log from the last review, with the originator's responses and what is reported as closed. |
| Piping and P&ID standards extract | The line numbering rule, the pipe class table, the P&ID content rules, the back-check rules, severity and the review period. |
| Transmittal of revision C | The originator's transmittal, with its claims and the list of changes that do not come from comments. |
| Originator's query | Litware Engineering asks Contoso to accept one drawing at revision B and to defer one comment. |
| Certified vendor data | Certified data for the suction scrubber and the flare knock-out drum, from the vessel vendor. |
| Engineering manager's instructions | What to check, the date the comments must go back, and that nothing goes to the originator before approval. |
| Schedule extract | The review, the issue for construction, the durations and the project holidays, exported from Primavera P6. |
| P&ID review channel | Messages about the review, exported from Teams. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Discrepancy list with locations | Opens on a one-page summary with discrepancies by drawing and severity, then every discrepancy with its drawing, grid, clause and status, the comment trace, the line list and relief valve checks and the changes between revisions. Workbook. |
| Back-check report | The results of every check, the critical findings with their locations, the comment trace, the decisions for the engineering manager and an approval block. Document. |
| Comments for the originator | One comment per discrepancy in the form of the comment resolution sheet, with a cover note, drafted in the workbook and the report and never sent. Ask Cowork. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Energy, Litware Engineering, Fabrikam, the Northgate compressor
  station, the piping and P&ID standard and every person named are fictional.
- The skill reads only. It never changes a drawing, the register, the line list or the comment log, never closes a
  comment and never sends, posts or uploads anything to the originator. The comments stay drafts until the engineering
  manager approves them, and the engineering manager decides what goes back.
- Personal details stay out of every output. A message that gives a reason for an absence is withheld, and the pack
  says only who is away and until when.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces `estimating-input-quality-check`, which the scenario page shows today, because that skill checks
  estimating inputs for a tender rather than back-checking drawings and P&IDs against comments, line lists and
  standards.
