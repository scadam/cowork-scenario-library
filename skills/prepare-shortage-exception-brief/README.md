# Help me with my shortage and S&OP exception brief

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-shortage-exception-brief/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me with my shortage and S&amp;OP exception brief"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the daily shortage brief and the S&OP exceptions for a production and materials planner.**

<table>
<tr><td><b>Who it is for</b></td><td>Production and materials planner</td></tr>
<tr><td><b>Industry</b></td><td>🏭 Manufacturing</td></tr>
<tr><td><b>Function</b></td><td>📦 Supply chain planning</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me with my shortage and S&amp;OP exception brief</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads planning exceptions → Ranks shortages by impact → Sets out the options → Drafts expedite requests</td></tr>
<tr><td><b>What you get</b></td><td>📊 Shortage list with impact and options · 📊 Expedite request drafts (unsent) · 📝 S&amp;OP exceptions summary · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/prepare-shortage-exception-brief/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-shortage-exception-brief/prepare-shortage-exception-brief.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-shortage-exception-brief/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-shortage-exception-brief/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/prepare-shortage-exception-brief/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`prepare-shortage-exception-brief.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-shortage-exception-brief/prepare-shortage-exception-brief.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-shortage-exception-brief/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-shortage-exception-brief/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-shortage-exception-brief/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-shortage-exception-brief/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"prepare-shortage-exception-brief - sample files.zip" is `sample-files.zip`, "prepare-shortage-exception-brief - test output.zip" is `example-output.zip` and
"prepare-shortage-exception-brief - demo.html" is `movie.html`.</sub>

---

Cowork skill `prepare-shortage-exception-brief` for the Get started with Cowork app.
Industry: Manufacturing. Role: Production and materials planner. Function: Supply chain planning.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me with my shortage and S&OP exception brief
```

These prompts also start it, because the skill's description lists them:

- "Build today's shortage brief"
- "Which shortages will stop a line"
- "Rank the shortages by the customer orders at risk"
- "Prepare the S&OP exceptions for the supply review"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me with my shortage and S&OP exception brief with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the prepare-shortage-exception-brief skill: Help me with my shortage and S&OP exception brief
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - prepare-shortage-exception-brief.md | This guide. |
| prepare-shortage-exception-brief.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes (planning rules, writing guide, finding the sources). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| prepare-shortage-exception-brief - sample files.zip | 12 made-up sources for the planning run of 22 November 2026 at the Cedar plant of Contoso Manufacturing, plus a guide. Your own files are never touched. |
| prepare-shortage-exception-brief - test output.zip | What the skill produced from the sample files: the shortage workbook, the S&OP exceptions summary, the "What Cowork did" web page and the result card. |
| prepare-shortage-exception-brief - demo.html | A 98-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me with my shortage and S&OP exception brief".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads the planning exceptions, ranks the shortages by impact, sets out the options and drafts the expedite
   requests, showing each step as a task. Scripts take the newest supplier date for every purchase order, net stock
   week by week against the work orders, rank shortages by the value of customer orders at risk and re-run the plan
   for every option.
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first. The drafts stay drafts.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the three
sample files offered on the current scenario page (MRP exceptions and PO confirmations, supplier mail, schedule and
customer orders). On those alone it finds the same five shortages in the same order. Without a bill of materials,
parts are needed when each work order starts, so the panel air freight shortens the delay rather than removing it, and
it says that the penalty terms and the motor premium are not priced.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Bearings CM-BR-205: A. Datum moved PO-4468 from 27 November to 8 December, which MRP does not show. WO-5202 on Line 3 is 180 short in week 49 and SO-7713 (US$158,700) is at risk. Air freight of 300 on 1 December for US$2,400 covers it | Needs decision |
| 2 | Terminal boxes CM-TB-190 are 90 short in week 48 for WO-5201, already running on Line 3 (US$151,800). The approved alternate CM-TB-195 covers it, and the scheduler needs an answer before 14:00 today | Needs decision |
| 3 | Seals CM-SL-130 look covered over six weeks, but the partial shipment leaves WO-5203 14 short in week 50 (SO-7714, US$147,200). Ten seals from Birch and 124 of 128 pumps on time leave US$4,600 late | Needs decision |
| 4 | Control panels CM-CP-700 for penalty order SO-7731 (Alpine Ski House, US$124,000): waiting costs a US$6,200 penalty, and Trey Research holds the US$1,800 air freight only until Tuesday 24 November at 12:00, before the review | Needs decision |
| 5 | Motors CM-MOT-030: the portal shows 60 on 1 December, Litware's newer mail says 40 on 1 December and 20 on 22 December. 20 are short in week 51, and the shutdown pushes SO-7707 and SO-7708 into January unless the US$960 premium is approved | Conflict |
| 6 | SO-7716 repeats SO-7714 (reference NT-88412). Counted once, else seals would show US$294,400 and rank first | Query |
| 7 | Wide World Importers is "doing our best" on the PO-4475 balance, with no date or quantity, so it is not counted | Unsupported |
| 8 | The alternate seal CM-SL-135 cannot be used: deviation DV-0412 expired on 31 October and covers P-500 only | Gap |
| 9 | Last week's confirmation log (16 November) still shows the old dates and would hide the seal shortage | Set aside |
| 10 | O-ring set CM-OR-170 falls to 30 in week 48 against a safety stock of 150, with no work order short | Watch |
| 11 | A Teams message gives employee IDs and absence reasons. Only "Line 3 runs one shift" is used | Pass |
| 12 | 12 of 17 parts are covered, and the cancel and reschedule-out messages for PO-4480 and PO-4479 agree with the stock | Pass |

Headline: 5 of 17 parts run short and put US$649,700 of customer orders at risk across 7 orders, 2 with a penalty.
MRP flagged only 2 of the 5. The premiums for the VP supply chain total US$5,160, and two of the six decisions cannot
wait for the Wednesday supply review. 15 checks: 8 passed, 5 warnings, 1 failed (shortages MRP did not flag), 1 for
information.

## If Cowork asks

| Question | Answer |
|---|---|
| Planning run | MRP run of Sunday 22 November 2026 |
| Horizon | Weeks 48 to 53, to 3 January 2027 |
| Which dates to trust | Supplier-confirmed dates over MRP due dates |
| How to rank shortages | By customer order value at risk, then first week short, then penalty orders |
| Options to consider | Alternates, partial shipments, premium freight and resequencing |
| Who approves expedite cost | The VP supply chain |
| Drafts | Draft the expedite requests and send nothing |
| Preparer | You, as the production and materials planner |
| VP supply chain | Patti Fernandez |
| Supply review | Wednesday 25 November 2026 at 10:00 |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Manufacturing, a fictional maker of industrial pumps, for the planning run of 22 November 2026
and weeks 48 to 53. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| MRP exceptions and PO confirmations | The MRP and inventory position with weekly needs and exception messages, and the log of supplier confirmations by purchase order. |
| Schedule and customer orders | The production schedule with baseline, previous and current finish dates, the open customer orders, the planning rules and approved alternates. |
| Supplier mail, November 2026 | Mails from suppliers about a partial shipment, moved dates and expedite offers, and one from the production scheduler. |
| Reply from Wide World Importers | A supplier reply about the seal balance, saved from Outlook. |
| Bill of materials | Quantity per and the build day on which each part is fitted, for the three pump families. |
| Stock by plant | Free, reserved and blocked stock at the Cedar and Birch plants. |
| Alternates and deviations register | Engineering alternates and deviations with their validity. |
| Supplier expedite log | Expedite requests and the suppliers' replies. |
| Planning and expedite procedure | Which dates count, ranking, options, who decides and personal data. |
| Cedar plant supply channel | Messages from the plant's Teams channel. |
| S&OP exceptions summary, week 47 | Last week's approved summary with its open actions. |
| PO confirmations, week 47 | Last week's confirmation log, replaced by this week's. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Shortage list with impact and options | Opens on a one-page summary with the orders at risk by part and the ranked shortages. Workbook. |
| Expedite request drafts (unsent) | Expedite requests, the approval request and answers to colleagues, never sent. In the document and workbook. |
| S&OP exceptions summary | The decisions for the supply review, options side by side and where MRP and suppliers disagree. Document. |

## Notes

- Everything in the sample files is made up. Contoso Manufacturing, its suppliers and customers and every person named
  are fictional.
- The skill reads only. It never sends a message, places or changes an order, changes the schedule or approves a
  premium. The brief stays a draft until the VP supply chain approves it.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app's `schedule-and-milestone-early-warning`, because that skill assesses a monthly project schedule
  update, while this scenario is about MRP shortages, supplier dates and S&OP exceptions.
