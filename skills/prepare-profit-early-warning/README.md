# Help me catch profit risks early on my projects

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-profit-early-warning/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me catch profit risks early on my projects"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the monthly profit early-warning report for a project commercial manager.**

<table>
<tr><td><b>Who it is for</b></td><td>Project commercial manager</td></tr>
<tr><td><b>Industry</b></td><td>🏗️ Engineering, construction and real estate</td></tr>
<tr><td><b>Function</b></td><td>📐 Project commercial management</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me catch profit risks early on my projects</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Freezes the inputs → Reconciles changes → Flags early warnings → Drafts the brief</td></tr>
<tr><td><b>What you get</b></td><td>📊 Early-warning workbook · 📝 Profit early-warning report · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/prepare-profit-early-warning/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-profit-early-warning/prepare-profit-early-warning.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-profit-early-warning/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-profit-early-warning/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/prepare-profit-early-warning/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`prepare-profit-early-warning.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-profit-early-warning/prepare-profit-early-warning.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-profit-early-warning/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-profit-early-warning/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-profit-early-warning/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-profit-early-warning/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"prepare-profit-early-warning - sample files.zip" is `sample-files.zip`, "prepare-profit-early-warning - test output.zip" is `example-output.zip` and
"prepare-profit-early-warning - demo.html" is `movie.html`.</sub>

---

Cowork skill `prepare-profit-early-warning` for the Get started with Cowork app.
Industry: Engineering, construction and real estate. Role: Project commercial manager. Function: Project commercial
management.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me catch profit risks early on my projects
```

These prompts also start it, because the skill's description lists them:

- "Prepare the monthly profit early-warning report"
- "Which projects show increasing non-recoverable cost?"
- "Flag the notice deadlines on my projects"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me catch profit risks early on my projects with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the prepare-profit-early-warning skill: Help me catch profit risks early on my projects
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - prepare-profit-early-warning.md | This guide. |
| prepare-profit-early-warning.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| prepare-profit-early-warning - sample files.zip | 11 made-up sources for the September 2026 month-end of Contoso Construction, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| prepare-profit-early-warning - test output.zip | What the skill produced from the sample files: the early-warning workbook, the profit early-warning report, the "What Cowork did" web page and the result card. |
| prepare-profit-early-warning - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me catch profit risks early on my projects".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Freezes the inputs", "Reconciles changes", "Flags early
   warnings" and "Drafts the brief".
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
files the scenario page offers today (cost reports and signals, variations and recoverability, subcontract statements
and site reports) on their own. On those four files the same three projects carry a warning, with the same US$795K of
non-recoverable cost, and the run finds the same conflict, the same project left out, the same back-charge and
treatment questions, the profit that hides the margin fall and the credit note. Those files hold no notice periods, so
no deadline can be worked out: the three projects show as Review rather than Act now, and the report asks the
commercial team for the notice periods.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | P-103 Hillview night shifts: US$120K of out-of-hours working has no instruction or reference, the project manager relies on a verbal assurance, and the 56-day window to notify Tailspin Education Trust of the late asbestos survey closes on the run date, Monday 12 October 2026 | Unsupported (project: Act now) |
| 2 | P-101 Riverside variation V-101-07: the client will assess it at US$150K rather than the US$260K quoted unless the breakdown arrives by Friday 16 October 2026, with US$210K of cost pending | At risk (project: Act now) |
| 3 | P-101 facade rework and temporary protection (US$350K): the client rejected the claim, but the fixings were out of tolerance and a contra-charge notice went to Fabrikam Cladding on 20 August. No amount has been raised before the certificate of 28 October | Needs decision |
| 4 | P-101 facade rework is US$260K in the cost report but US$225K in the recoverability workbook. The cost report figure ties to the project's US$410K, and the US$225K matches the draft re-forecast | Conflict |
| 5 | P-102 Eastgate crane standing time (US$60K) is missing from the Tailspin Steel back-charge, and the contra-charge notice is due on Friday 23 October 2026 | At risk (project: Review) |
| 6 | P-102 replacement steel erection (US$205K) is classed as non-recoverable while its back-charge is open, with only US$95K of retention as security | Needs decision |
| 7 | P-109 Seaview's report was extracted on 24 September, before the period end, and its signal is awaiting review, so the project is left out | Gap (project: Not assessed) |
| 8 | Recognised gross profit rose US$494K while the project teams' forecast margin at completion fell US$1,550K | Watch |
| 9 | P-105 Northpoint non-recoverable cost fell US$15K after credit note CN-0912, confirmed by the subcontract statement and the site report | Resolved |
| 10 | Six projects do not meet the increase rule, and recognised gross profit recomputes for all ten projects | Pass |
| 11 | The draft P-101 re-forecast is set aside because the project director has not approved it | Check: Pass |
| 12 | Employee IDs, individual pay rates and an injury in the night-shift timesheets and a Teams post are kept out of every output | Check: Pass |

Last month's five actions are matched with this month's evidence: two are closed (the Tailspin Steel back-charge was
raised and the paving credit note arrived) and three are carried forward. Headline: three of ten projects carry an
early warning. Their non-recoverable cost rose US$300K to US$795K, US$735K of it has a recovery route, and two
deadlines fall within five working days.

## If Cowork asks

| Question | Answer |
|---|---|
| Reporting period | September 2026 |
| Comparison period | August 2026, with July 2026 for the trend |
| Scope | All Contoso Construction projects in the portfolio, P-101 to P-110 |
| Units | US dollars, thousands |
| Evidence to use | Reviewed or validated signals and reports dated at the period end |
| Increase rule | As defined on the Data dictionary sheet |
| Who decides | Financial controller on treatment, operations director on recovery |
| Report date and review | Monday 12 October 2026, for the profit review on Thursday 15 October 2026 at 10:00 |
| Notice periods | From the contract and notice register: 56 days for most client contracts, 42 days for subcontract contra-charges |
| Preparer | You, as the project commercial manager |
| Operations director | Lynne Robbins |
| Financial controller | Christie Cline |
| Drafts | Draft the messages and the client notice, and send nothing |

These are the answers in the guide inside the sample files. With only the four files the scenario page offers today,
the answers on that page apply.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Construction, a fictional building and civil contractor, for the September 2026 month-end. It
is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Cost reports, signals and data dictionary | Monthly project cost reports with forecast final cost and non-recoverable cost, the reviewed signal register and the data dictionary. |
| Variations, client letters and recoverability | The variation and claim register, the client letters supplied and the recoverability workbook that classifies each cost. |
| Subcontract statements, September 2026 | Subcontract values, certified work, retention, back-charges and status for the main subcontracts. |
| Site reports, July to September 2026 | Dated site report entries on instructions, delays, inspections and out-of-hours working. |
| Contract and notice register | Notice periods for each contract and the log of notices issued to clients and subcontractors. |
| Commercial procedure CP-07 | Evidence rules, the increase rule, recoverability, notices, warning levels, decisions and personal data. |
| Profit early-warning report, August 2026 | Last month's approved report, so Cowork can follow up the actions agreed. |
| Project team mail | The project teams' replies to the month-end queries, exported from Outlook. |
| Client mail on variation V-101-07 | The client's cost manager asking for a breakdown by a set date. |
| Commercial team channel | Month-end and profit review messages, exported from Teams. |
| P-101 re-forecast (draft) | A draft re-forecast that the project director has not approved, which Cowork sets aside. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Early-warning workbook | Opens on a one-page summary with every project's warning, a chart of what moved and the checks. Workbook. |
| Profit early-warning report | Findings with sources, recovery actions and owners, questions for the project team and an approval block. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Construction, its clients and subcontractors, and every person
  named are fictional, and the forms of contract and the procedure are made up for the sample.
- The skill reads only. It never sends a notice, a claim, a back-charge or a message, never posts to the cost system
  and never changes a classification or a source file. The report stays a draft until the financial controller agrees
  the treatment and the operations director approves the recovery actions.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app's `profit-question-answerer`, which answers one profit question at a time, because the
  scenario calls for a monthly early-warning report across every project with recovery actions, owners and questions
  for the project team.
