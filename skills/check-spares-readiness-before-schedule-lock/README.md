# Help me check spares readiness before the schedule lock

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/check-spares-readiness-before-schedule-lock/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me check spares readiness before the schedule lock"></a><br>
<sub>Click the picture to play the 1:34 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Checks that every spare for the next maintenance window is inspected, allocated and usable before the schedule locks, for a maintenance scheduler.**

<table>
<tr><td><b>Who it is for</b></td><td>Maintenance scheduler</td></tr>
<tr><td><b>Problem</b></td><td>Before each schedule lock I chase parts across four reports, and jobs still slip for a spare nobody checked.</td></tr>
<tr><td><b>Who decides</b></td><td>Maintenance scheduler</td></tr>
<tr><td><b>KPI</b></td><td>Locked jobs with every spare verified</td></tr>
<tr><td><b>Industry</b></td><td>🏭 Manufacturing</td></tr>
<tr><td><b>Function</b></td><td>📥 Operations (maintenance planning)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me check spares readiness before the schedule lock</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Confirms the scope → Matches every spare to its supply → Separates risk from accepted changes → Prepares the readiness review</td></tr>
<tr><td><b>What you get</b></td><td>📊 Spares readiness workbook · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/check-spares-readiness-before-schedule-lock/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-spares-readiness-before-schedule-lock/check-spares-readiness-before-schedule-lock.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-spares-readiness-before-schedule-lock/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-spares-readiness-before-schedule-lock/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/check-spares-readiness-before-schedule-lock/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`check-spares-readiness-before-schedule-lock.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-spares-readiness-before-schedule-lock/check-spares-readiness-before-schedule-lock.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-spares-readiness-before-schedule-lock/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-spares-readiness-before-schedule-lock/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/check-spares-readiness-before-schedule-lock/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/check-spares-readiness-before-schedule-lock/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

---

Cowork skill `check-spares-readiness-before-schedule-lock` for the Get started with Cowork app.
Industry: Manufacturing. Role: Maintenance scheduler. Function: Operations (maintenance planning).
Problem: Before each schedule lock I chase parts across four reports, and jobs still slip for a spare nobody checked.
Who decides: Maintenance scheduler.
KPI: Locked jobs with every spare verified.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me check spares readiness before the schedule lock
```

These prompts also start it, because the skill's description lists them:

- "Check spares for next week's schedule"
- "Which work orders are at risk from late parts?"
- "Run a spares readiness check before schedule lock"
- "Are the parts ready for next fortnight's jobs?"

To go straight to the sample files without the question, add "with the sample files", for example "Help me check
spares readiness before the schedule lock with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the check-spares-readiness-before-schedule-lock skill: Help me check spares readiness before the schedule lock
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README.md | This guide. |
| check-spares-readiness-before-schedule-lock.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and 5 reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| sample-files.zip | 6 made-up sources for Fabrikam Paper Mills, plus a guide. Your own files are never touched. |
| example-output.zip | What the skill produced from the sample files: the spares readiness workbook, the "What Cowork did" web page and the result card. |
| movie.html | A 94-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the example output. |

## How the run goes

1. The user asks "Help me check spares readiness before the schedule lock".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Confirms the scope", "Matches every spare to its
   supply", "Separates risk from accepted changes" and "Prepares the readiness review".
5. It saves its files and shows a result card: the result, the items for review, every check with its result and
   which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. Scripts do every
calculation and every check, and Cowork writes only the words, each held to its sources.

## What a good run finds in the sample files

Use this to judge a test run. The example run on the sample files found these, numbered as the run numbers them.

| # | Finding | Expected status |
|---|---|---|
| 1 | Press felt: supply dates disagree. WO-71058 needs 1 EA of the press felt by 14 January 2027. The register shows delivery on 11 January 2027. The supplier confirmation shows dispatch on 25 January 2027 | Remaining risk |
| 2 | Vacuum pump mechanical seal: not confirmed as usable. WO-71063 needs 1 EA of the vacuum pump mechanical seal by 18 January 2027. It arrived at goods-in on 5 January 2027 with no goods receipt, inspection or allocation | Unknown |
| 3 | WO-71077: accepted change keeps the original date. WO-71077 moved from 4 January 2027 to 20 January 2027 by an accepted decision. The wet-end conveyor belt became usable on 6 January 2027 | Accepted rescheduling |
| 4 | Doctor blade holder: promise only. WO-71090 needs 1 EA of the doctor blade holder by 21 January 2027. The supplier confirms delivery on 15 January 2027, and nothing is in stores yet | Remaining risk |

Headline: 2 of 5 work orders are verified ready, 2 carry a remaining risk and 1 cannot be confirmed yet.

## If Cowork asks

| Question | Answer |
|---|---|
| Work centre and window | PM2-MECH, 11 to 24 January 2027, both days included. |
| Schedule lock and cut-off | The lock is at 12:00 UTC on 8 January 2027. The evidence cut-off is 15:00 UTC on 7 January 2027. |
| Freshness limits | ERP, register and stores: 3 days. Supplier evidence: 7 days. Rules SR-3 set them. |
| Who decides | The maintenance scheduler decides the lock. The maintenance superintendent confirms date changes with the scheduler. |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up files for Fabrikam Paper Mills, a fictional paper manufacturer, for the maintenance window of 11 to 24 January
2027 on paper machine 2. They stand for the ERP work order and component export, the spares follow-up register, the
stores stock report, the buyer's log of supplier confirmations, the readiness rules and the schedule change log. Two
issues are planted on purpose: the supplier's dispatch date for the press felt contradicts the delivery date in the
register, and the vacuum pump seal has arrived at goods-in without a goods receipt, inspection or allocation. One
conveyor belt job was moved by an accepted decision, to show that a moved date is not a recovered part. It is safe to
use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Work orders and components, PM2, 11 to 24 January 2027 | The ERP export of every work order and component for the work centre, with original and current need dates. Made-up sample data. |
| Spares follow-up register, 7 January 2027 | The approved register that links each requirement to its stock row, purchase requisition or purchase order. A stage or a confirmed delivery is not proof that a part is usable. |
| Stores stock and allocations, 7 January 2027 | What stores holds, whether it is inspected and released, and which requirement it is allocated to. Quantities are net of allocations outside this window. |
| Supplier confirmations, 7 January 2027 | The buyer's log of the latest supplier confirmation for each purchase order line not yet at goods-in, with the date type and the words of the confirmation. |
| Spares readiness rules SR-3 | The approved rules for what counts as usable stock, how fresh each source must be and what follow-ups may be proposed. |
| Schedule change log, January 2027 | Authorised changes to work order need dates, with the original date, the reason and who decided. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Spares readiness workbook | Every work order and component in the window with its physical status, original-date status, owner and source rows, opening on a Summary sheet. Workbook. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Fabrikam Paper Mills and every person named are fictional.
- The skill reads and drafts only. It never sends a message, posts anything or changes a source file: every draft stays
  a draft until a person approves it.
- The movie is a re-creation of the Cowork screens, built from the real cards and files in the example output. The
  processing steps are shown as a time-lapse.
- The skill is named `check-spares-readiness-before-schedule-lock` after its prompt, so that Cowork picks it when
  someone types the prompt.
