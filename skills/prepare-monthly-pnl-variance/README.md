# Help me write my monthly P&L variance commentary

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-monthly-pnl-variance/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me write my monthly P&amp;L variance commentary"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the monthly P&L variance pack for an FP&A analyst.**

<table>
<tr><td><b>Who it is for</b></td><td>FP&amp;A analyst</td></tr>
<tr><td><b>Industry</b></td><td>🏦 Financial services</td></tr>
<tr><td><b>Function</b></td><td>🧮 Finance (FP&amp;A)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me write my monthly P&amp;L variance commentary</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Ties out the inputs → Ranks the variances → Finds the drivers → Drafts commentary</td></tr>
<tr><td><b>What you get</b></td><td>📊 Variance workbook · 📝 Commentary with sources · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/prepare-monthly-pnl-variance/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-monthly-pnl-variance/prepare-monthly-pnl-variance.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-monthly-pnl-variance/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-monthly-pnl-variance/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/prepare-monthly-pnl-variance/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`prepare-monthly-pnl-variance.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-monthly-pnl-variance/prepare-monthly-pnl-variance.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-monthly-pnl-variance/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-monthly-pnl-variance/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-monthly-pnl-variance/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-monthly-pnl-variance/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"prepare-monthly-pnl-variance - sample files.zip" is `sample-files.zip`, "prepare-monthly-pnl-variance - test output.zip" is `example-output.zip` and
"prepare-monthly-pnl-variance - demo.html" is `movie.html`.</sub>

---

Cowork skill `prepare-monthly-pnl-variance` for the Get started with Cowork app.
Industry: Financial services. Role: FP&A analyst. Function: Finance (FP&A).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me write my monthly P&L variance commentary
```

These prompts also start it, because the skill's description lists them:

- "Prepare the monthly P&L variance pack"
- "Explain this month's P&L against budget"
- "Which P&L variances are material this month"
- "Flag unsupported variances"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me write my monthly P&L variance commentary with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the prepare-monthly-pnl-variance skill: Help me write my monthly P&L variance commentary
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - prepare-monthly-pnl-variance.md | This guide. |
| prepare-monthly-pnl-variance.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and two reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| prepare-monthly-pnl-variance - sample files.zip | 13 made-up sources for the October 2026 close of Contoso Financial Services, plus a guide. They include the three files the scenario page offers today, under the same names. Your own files are never touched. |
| prepare-monthly-pnl-variance - test output.zip | What the skill produced from the sample files: the variance workbook, the commentary, the "What Cowork did" web page and the result card. |
| prepare-monthly-pnl-variance - demo.html | A 96-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me write my monthly P&L variance commentary".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Ties out the inputs", "Ranks the variances", "Finds the
   drivers" and "Drafts commentary".
5. It saves three files and shows a result card: the result, the items for the review, every check with its result and
   which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the three
files the scenario page offers today (the P&L close extract, last month's commentary and the budget owner notes) on
their own. It reads the Mapping and Materiality sheets of the close extract, which also name the approved plan as the
comparator, so no extra question is needed. On those three files October profit before tax is 27,080, which is 3,920
below budget, because they hold no late journal. Legal fees stay unsupported, collective provisions still need a
reason and account 6890 is still found missing from the mapping.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all ten.

| # | Finding | Expected status |
|---|---|---|
| 1 | The tie-out passes only after two identified items: a 300 provision top-up posted after the 07:00 extract (JE-2026-10-0918) and a new account 6890 (120) missing from the mapping | Found in checks |
| 2 | The draft Q4 forecast in the planning export is set aside because it is not approved | Check |
| 3 | Net interest income is 2,080 below budget: margin about -1,708 and lending volume about -372. Retail Banking says lending was on budget, Treasury shows it 300 million below | Partly supported |
| 4 | Fee income is 1,850 above budget: advisory fees +1,210 and a one-off 640 partnership fee with no budget | Supported |
| 5 | Credit losses are 1,530 above budget: Wide World Importers 1,100 plus the 300 top-up, collective +130. The risk note mentions only 1,100 | Supported |
| 6 | Technology is 1,220 above budget because cloud migration started early. It reverses in November, and last month's open item closes | Supported |
| 7 | Legal fees are 850 above budget with a vague reply and an accrual marked only "est." Last month's legal open item stays open | Unsupported |
| 8 | Marketing is 740 below budget because a campaign moved to November, but it is still 310 over budget year to date | Supported |
| 9 | Trading income is material only year to date (1,600 below budget) and the Head of Markets is out of the office | Unsupported |
| 10 | Premises looks flat (-45) but hides a 560 rent catch-up offset by a 350 tax refund and 210 of branch closures | Supported |

Units, signs and balance sheet rows also differ between the ledger and the plan, as they do in real exports. The skill
converts them and says so. Headline: October profit before tax is 26,780, which is 4,220 below budget (13.6%).

## If Cowork asks

| Question | Answer |
|---|---|
| Period | October 2026 |
| Scope | Contoso Financial Services, all P&L lines, both company codes |
| Comparator | Budget FY2026 (approved), with the approved Q3 forecast alongside |
| Currency and units | US dollars, thousands |
| Mapping and materiality | From the mapping file and the finance policy |
| Preparer | You, as the FP&A analyst |
| P&L reviewer and approver | Diego Siciliani, Finance Director |

These are the answers in the guide inside the sample files. With only the three files the scenario page offers today,
the answers on that page apply: the approved plan in the close extract, and its Mapping and Materiality sheets.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Financial Services, a fictional bank, for the October 2026 close. It is safe to use and share.
Use your own files when you are ready.

| File | Description |
|---|---|
| P&L close extract, October 2026 | Ledger balances by account and cost centre, in US dollars with credits negative, as exported from the ERP. |
| Plan and forecast export, FY2026 | The approved budget, the approved Q3 forecast and a draft Q4 forecast, by month. |
| P&L mapping and cost centres | Accounts to P&L lines, cost-centre owners and the mapping change log. |
| Reported P&L, October 2026 | The management P&L from the reporting system, used for the tie-out. |
| Journal listing, October 2026 | Large and manual journals, with the accruals schedule. |
| Treasury NII drivers, October 2026 | Average balances, rates and margin by product, and the month's rate events. |
| Credit provisions, October 2026 | Provision movement, new specific provisions and the watchlist. |
| Business driver reports, October 2026 | Headcount, wealth activity, campaigns, project milestones and real estate events. |
| Close calendar and checklist, October 2026 | The October close timetable and open checklist items. |
| Finance policy | Materiality, tie-out, explanation and approval rules. |
| Variance commentary, September 2026 | Last month's variance commentary, so Cowork can match the style and carry over open items. |
| Budget owner notes, October 2026 | The budget owners' replies to the request for explanations, exported from Outlook. |
| FP&A close channel | Messages about the close, exported from Teams. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Variance workbook | Opens on a one-page summary with a profit bridge and the items for the review. Workbook. |
| Commentary with sources | Every explanation cites its source, with questions to expect and an approval block. Document. |
| What Cowork did | A one-page summary of the run and the KPIs it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Financial Services, the other companies and every person named are
  fictional.
- The skill reads only. It never posts a journal, sends a message or changes a source file, and the pack stays a draft
  until the P&L reviewer approves it.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
