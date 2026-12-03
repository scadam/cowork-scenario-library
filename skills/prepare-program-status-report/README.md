# Help me write my weekly program status report

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-program-status-report/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me write my weekly program status report"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the weekly program status report and the escalation list for a program or project manager.**

<table>
<tr><td><b>Who it is for</b></td><td>Program and project manager</td></tr>
<tr><td><b>Industry</b></td><td>🏭 Manufacturing</td></tr>
<tr><td><b>Function</b></td><td>📐 Program and project management</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me write my weekly program status report</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every source → Reconciles and checks → Drafts with sources → Lists open questions</td></tr>
<tr><td><b>What you get</b></td><td>📝 Weekly status report with RAG and sources · 📊 Escalation list · 💬 Actions and owners · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/prepare-program-status-report/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-program-status-report/prepare-program-status-report.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-program-status-report/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-program-status-report/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/prepare-program-status-report/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`prepare-program-status-report.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-program-status-report/prepare-program-status-report.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-program-status-report/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-program-status-report/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-program-status-report/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-program-status-report/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"prepare-program-status-report - sample files.zip" is `sample-files.zip`, "prepare-program-status-report - test output.zip" is `example-output.zip` and
"prepare-program-status-report - demo.html" is `movie.html`.</sub>

---

Cowork skill `prepare-program-status-report` for the Get started with Cowork app.
Industry: Manufacturing. Role: Program and project manager. Function: Program and project management.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me write my weekly program status report
```

These prompts also start it, because the skill's description lists them:

- "Prepare this week's program status report"
- "Which milestone slips need escalating this week"
- "Rate the workstreams against the baseline"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me write my weekly program status report with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the prepare-program-status-report skill: Help me write my weekly program status report
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - prepare-program-status-report.md | This guide. |
| prepare-program-status-report.zip | The skill: SKILL.md, the scripts that do every rating, date and amount and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| prepare-program-status-report - sample files.zip | 12 made-up sources for week 47 of 2026 of program SK-26 at Contoso Manufacturing, plus a guide. Your own files are never touched. |
| prepare-program-status-report - test output.zip | What the skill produced from the sample files: the escalation list workbook, the weekly status report, the "What Cowork did" web page and the result card. |
| prepare-program-status-report - demo.html | A 98-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me write my weekly program status report".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads every source, reconciles and checks them, drafts with sources and lists the open questions, showing each
   step as a task. Every milestone is measured against the approved baseline, the week's decisions are applied, every
   customer date is checked and the escalation rule is applied to every Friday update since the baseline took effect.
5. It saves three files and shows a result card: the overall rating, the escalations, the items for review, every
   check with its result and which file to open first. On request it lists the actions and owners in the chat.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the
three sample files offered on the current scenario page (plan and tracker, logs and commitments, meeting notes and
mail): it finds the same seven escalations and eleven of the twelve findings (with no team channel there is no
capacity finding), says that the reporting standard, last week's report, the contract abstract and the escalation
log are missing, uses the default cost tolerance, and says the files hold no escalation record rather than that an
item was never escalated.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Batch 1 delivery (M19) is forecast for 16 December against the 11 December contract date (CC-01 and CC-09). It has met the escalation rule since week 44, the escalation log has no entry since then and last week's report escalated nothing. Liquidated damages are US$21,840 at the forecast and US$30,576 if the planned gaps between milestones hold, and notice of the delay was due on 6 November | Late |
| 2 | Decision D-14 moved the witnessed factory test of skid 1 (M14) to 9 December, as issue I-03 and the test lead's mail confirm, but the tracker still shows 2 December and Green and CC-02 still says On track | Conflict |
| 3 | The reply of 19 November told Alpine Ski House that both dates stand, two days after the test moved. The customer has booked the witness's flights and a crane, A-31 is overdue, notice of the delay is due on 23 November and of the new test date on 25 November, and only the VP operations can approve the correction | Needs decision |
| 4 | The revised delivery plan (CC-10) is 14 days overdue and its date was given again twice. The draft plan v0.3 is not approved and still shows the old test date, so it is set aside | Overdue |
| 5 | Four Amber milestones meet the two-week escalation rule: the motors (M07) and the batch 2 frames (M11) since week 45, batch 1 assembly (M12) and shipping (M18) this week | Escalate |
| 6 | The 27 November motor date is the date Contoso asked for (D-16). The purchase order's confirmation for 20 November has passed with four motors open, and the supplier only says it will do its best | Unsupported |
| 7 | Four tracker rows are rated against the superseded Baseline 1: on Baseline 2, M07 is 7 days late rather than 35, M12 4 rather than 11, M16 0 rather than 7 and M18 5 rather than 10 | Corrected |
| 8 | Program cost is 1.8% over budget and approved changes, but Manufacturing and assembly is 4.9%, US$0.5K below its 5% Red line, and the second weekend shift (US$9K) would take it to 6.4% | At risk |
| 9 | The change log holds US$304K of approved changes and the budget US$256K: CR-05 (US$48K, approved on 10 November) is missing | To confirm |
| 10 | A channel message gives a welder's health detail and employee ID. The report says only that one welder is away until 4 December, which puts the batch 2 frame recovery at risk, and the privacy check passes | At risk (privacy check Pass) |
| 11 | No change above US$50K waits for a decision (CR-06 US$22K, CR-07 US$15K) | Pass |
| 12 | Manuals, operator training and batch 2 delivery are on track against Baseline 2 (M16, M17, CC-03, CC-04, CC-06) | On track |

A channel message after the Friday 17:30 cut-off is listed and not used. Headline: program SK-26 is Red for week 47,
against Amber in last week's report. Seven items need the VP operations and four of them met the escalation rule one
to three weeks earlier. Five ratings are corrected, and 16 checks run (7 failed, 4 warnings).

## If Cowork asks

| Question | Answer |
|---|---|
| Reporting week | Week 47, 16 to 20 November 2026 |
| Program | SK-26, snowmaking pump skids for Alpine Ski House |
| Report date and reader | Monday 23 November 2026, for the VP operations |
| Baseline to use | Baseline 2, approved on 21 October 2026 |
| Status rules | The reporting rules in the meeting notes document, which match the reporting standard |
| Source cut-off | Friday 20 November 2026, 17:30 |
| Drafts | Keep every draft and send nothing to the customer |
| Preparer | You, as Irvin Sayers, Program manager |
| Approver | Patti Fernandez, VP operations |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Manufacturing, a fictional maker of industrial pumps, for week 47 of 2026 (16 to
20 November) of a customer delivery program. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Program plan and tracker, week 47 | Milestones with two baselines, forecast, status, predecessors and owners, the weekly forecast history, the budget, the baseline approvals and the program team. |
| Logs and customer commitments | The risk register, issue log, change log, escalation log and the commitments made to the customer. |
| Meeting notes and mail, week 47 | Notes of the weekly program meeting with decisions and actions, a mail thread with the customer, and the reporting rules. |
| Program reporting standard | Ratings, escalation, cost tolerance, sources and personal information, in numbered clauses. |
| Status report, week 46 | Last week's issued report, with its ratings, escalations and actions. |
| Steering committee minutes | The meeting of 21 October 2026 that approved Baseline 2, with the decision rights. |
| Contract abstract | Key dates, notice periods and liquidated damages for the Alpine Ski House contract. |
| Purchase order status | Open purchase order lines for the program, with the supplier confirmations, from the ERP. |
| Supplier mail | The motor supplier's reply about the first four motors, exported from Outlook. |
| Customer mail | Alpine Ski House on the witness's travel and the crane booking, exported from Outlook. |
| Program team channel, week 47 | Messages from the program team, exported from Teams. |
| Revised delivery plan (draft) | A draft plan that is not approved. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Weekly status report with RAG and sources | Every workstream rating with its source, the escalations with the decision asked and the date, and an approval block. Document. |
| Escalation list | Opens on a one-page summary with the escalation chart, then every milestone, commitment, risk, cost line and owner. Workbook. |
| Actions and owners | The open and proposed actions with owners and dates, in the workbook and listed in the chat when you ask. Ask Cowork. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Manufacturing, Alpine Ski House, Proseware and every person
  named are fictional.
- The skill reads only. It never sends a message, changes the tracker or a log, or contacts the customer or a
  supplier. The drafts stay drafts, and the VP operations decides the escalations and approves any message to the
  customer.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces `monthly-business-review-briefing`, which the scenario page offers today, because that skill ranks
  finance forecast exceptions for a CFO rather than writing a program status report with escalations.
