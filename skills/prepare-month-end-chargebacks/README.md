# Help me with my month-end chargebacks and close

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-month-end-chargebacks/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me with my month-end chargebacks and close"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the month-end chargebacks and close for a property and project accountant.**

<table>
<tr><td><b>Who it is for</b></td><td>Property and project accountant</td></tr>
<tr><td><b>Industry</b></td><td>🏗️ Engineering, construction and real estate</td></tr>
<tr><td><b>Function</b></td><td>🧮 Finance (accounting)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me with my month-end chargebacks and close</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Ties out the inputs → Ranks the variances → Finds the drivers → Drafts commentary</td></tr>
<tr><td><b>What you get</b></td><td>📊 Chargeback journals draft · 📝 Errors and exceptions list · 📝 Close commentary · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/prepare-month-end-chargebacks/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-end-chargebacks/prepare-month-end-chargebacks.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-end-chargebacks/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-end-chargebacks/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/prepare-month-end-chargebacks/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`prepare-month-end-chargebacks.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-end-chargebacks/prepare-month-end-chargebacks.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-end-chargebacks/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-end-chargebacks/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-month-end-chargebacks/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-month-end-chargebacks/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"prepare-month-end-chargebacks - sample files.zip" is `sample-files.zip`, "prepare-month-end-chargebacks - test output.zip" is `example-output.zip` and
"prepare-month-end-chargebacks - demo.html" is `movie.html`.</sub>

---

Cowork skill `prepare-month-end-chargebacks` for the Get started with Cowork app.
Industry: Engineering, construction and real estate. Role: Property and project accountant. Function: Finance
(accounting).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me with my month-end chargebacks and close
```

These prompts also start it, because the skill's description lists them:

- "Check this month's chargebacks before they are billed"
- "Recalculate the levies and recharges from the lease rules"
- "Draft the correcting journals and the close commentary"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me with my month-end chargebacks and close with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the prepare-month-end-chargebacks skill: Help me with my month-end chargebacks and close
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - prepare-month-end-chargebacks.md | This guide. |
| prepare-month-end-chargebacks.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| prepare-month-end-chargebacks - sample files.zip | 12 made-up sources for the October 2026 close of Contoso Properties, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| prepare-month-end-chargebacks - test output.zip | What the skill produced from the sample files: the chargeback journals draft workbook, the close commentary, the "What Cowork did" web page and the result card. |
| prepare-month-end-chargebacks - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me with my month-end chargebacks and close".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge and the financial controller approves, and that everything stays in their Microsoft 365
   tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Ties out the inputs", "Ranks the variances", "Finds the
   drivers" and "Drafts commentary". Scripts tie the ledger to its control total, recalculate every chargeback from the
   rule in force (marketing levy, project management fee, utilities recharge, insurance recharge and office service
   charge), rank the errors and the variances against the materiality rule, check each owner's note against the
   evidence and route each question to the owner, the backup when the owner is away, or the financial controller
   when no owner covers the account. Cowork writes only the words, and a check holds them to the evidence.
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first. The correcting journals and the messages to owners are drafts. Nothing is posted or sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
files the scenario page offers today (the close working file, the chargeback rules, the prior journals and the business
notes) on their own. On those four files it finds the marketing levy charged at 1.2 percent rather than 1.5 percent
since July (118.3 to correct with DJ-01 and DJ-02), office repairs 112 above budget with no explanation (Unsupported),
account 7410 with no owner, and the retail utilities note of "about 18" against a variance of 46 (Conflict). Four
material variances have approved commentary, Lakeshore Residences is explained by its cost codes, the office service
charge shortfall of 60 stays open, and the utilities and insurance recharges are marked Not checked because their
source data is not in those files.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | The marketing levy is charged at 1.2 percent rather than 1.5 percent since 1 July 2026: October 118 against 147.0 due, July to September 351 against 440.3 due. 118.3 is under-recovered, hidden because the October variance (-29) is under the threshold of 40. The levy tab takes its rate from the 2025 rules and September's action to apply the new rate is still open. Journals DJ-01 (29.0) and DJ-02 (89.3) | Error |
| 2 | Litware's renewed lease L-2026-0412 (from 1 October 2026) dropped out of the office service charge schedule: 40.0 not charged. Journal DJ-03 | Error |
| 3 | Unit R-118 is counted twice in the utilities recharge (the estimate of 28 October and the actual of 2 November): 612 posted against 584.0 from the meter export, 28.0 over-charged. Journal DJ-04 | Error |
| 4 | Office repairs are 112 above budget, the owner's note is vague, and 96.0 is a lift modernisation invoice that the close policy treats as capital. Journal DJ-05 waits for the financial controller | Needs decision |
| 5 | Insurance recharges are 52 above budget. The renewal notice explains it and the recharge recalculates to 202.0, but account 7410 (renumbered from 7310) has no owner in the directory | Owner not matched |
| 6 | Retail utilities recharges are 46 above budget while the owner's note says about 18. The difference of 28 is the R-118 error | Conflict |
| 7 | The office portfolio manager is on leave from 4 to 6 November 2026, so the office questions go to the backup, Pradeep Gupta, before answers are due on Thursday 5 November 2026 | At risk |
| 8 | The 2025 chargeback rules (levy at 1.2 percent, insurance on 7310) are superseded and set aside, although the levy tab still points at them | Set aside |
| 9 | Four material variances have approved commentary that the evidence agrees with: Eastbridge Offices +220, turnover rent -180, retail utilities +61 and the cleaning contract +45 | Supported |
| 10 | Below materiality and explained: Lakeshore Residences -80 (fit-out and external works) and the office service charge -60 (Litware 40 and the vacant suite 3.01) | Supported |
| 11 | Clean passes: the project management fee (3.0 percent of 6,875) and the insurance recharge recalculate, office rent at exactly 40 above budget is not material, and all 7 tie-outs pass, including the control total of 34,584 | Pass |
| 12 | Two sentences about a resident's personal circumstances (one note, one channel message) are removed on reading. The resident appears only as unit P-1207 | Pass |

Headline: three chargeback errors worth 186.3 (US$186K) are caught before the tenant billing run on Friday 6 November
2026. Tenant recoveries rise from 2,210 to 2,340.3 after the corrections. Seven of 24 lines are material, four have
approved commentary and three need an answer. Five questions go to owners and three draft messages are written, none
sent. 10 of 17 checks pass.

## If Cowork asks

| Question | Answer |
|---|---|
| Period | October 2026 close |
| Scope | Contoso Properties, all lines of business and projects |
| Currency and units | US dollars, thousands |
| Owner directory | The Owner directory sheet of the close working file |
| Answers needed by | 5 November 2026, before the review on 9 November |
| Output folder | The restricted close folder you choose |
| Delivery | Unsent drafts only, you decide when to send |
| Who approves | The financial controller, Henrietta Mueller, approves the journals and the close pack |
| Materiality | As the close policy says: more than 40 and more than 5 percent of budget |

These are the answers in the guide inside the sample files. The first seven are the same as on the scenario page.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Properties, a fictional property owner and manager, for the October 2026 month-end close. It
is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Close working file, October 2026 | The ledger and project extracts, the registered open items, approved commentary, the owner directory and the close calendar. |
| Chargeback rules and agreements | The chargeback rules with their rates and start dates, the agreements behind them and the close policy. |
| Prior journals, July to September 2026 | Chargeback and recharge journals posted in earlier months, with their basis. |
| Business notes, October 2026 | Notes from owners on what moved in October. |
| Chargeback workbook, October 2026 | The spreadsheet behind this month's chargebacks, with the journals as posted. |
| Rent roll, October 2026 | Retail and office leases with base rent, service charge and floor area, from the lease administration system. |
| Meter readings, October 2026 | Electricity readings and costs for the retail tenants, from the supplier's metering export. |
| Group insurance renewal | The renewal notice from Group Risk and Insurance, exported from Outlook. |
| Accounts payable invoices, October 2026 | Invoices posted to the reviewed cost lines, from the ERP. |
| Finance close channel | Messages about the close, exported from Teams. |
| Close commentary, September 2026 | Last month's approved commentary and its open items. |
| Chargeback rules 2025 | An old copy of the rules left in the close folder. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Chargeback journals draft | Opens on a one-page summary with the recoveries before and after the corrections, then the correcting journals for approval and every chargeback recalculated. Workbook. |
| Errors and exceptions list | Every error and exception ranked, with its amount, journal, owner and status. In the workbook and the document. |
| Close commentary | The journals to approve, commentary for every material line with sources, questions to owners and an approval block. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Properties, the other companies and every person named are
  fictional, and residents appear only as unit numbers.
- The skill reads only. It never posts or reverses a journal, bills a tenant, sends a message or changes a source file,
  and the journals and the pack stay drafts until the financial controller approves them.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app skill `close-question-routing`, which only turns open items into questions for owners,
  because the scenario's work is to check the chargebacks and draft the journals and the close commentary, with the
  questions to owners inside it.
