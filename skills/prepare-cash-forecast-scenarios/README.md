# Help me build my cash forecast with base, low and high price scenarios

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-cash-forecast-scenarios/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me build my cash forecast with base, low and high price scenarios"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the Treasury cash forecast view for an FP&A and treasury analyst.**

<table>
<tr><td><b>Who it is for</b></td><td>FP&amp;A and treasury analyst</td></tr>
<tr><td><b>Industry</b></td><td>⚡ Energy and utilities</td></tr>
<tr><td><b>Function</b></td><td>🧮 Finance and treasury</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me build my cash forecast with base, low and high price scenarios</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the deal data → Builds each forecast view → Flags exceptions → Drafts commentary</td></tr>
<tr><td><b>What you get</b></td><td>📝 Function forecast view with drivers · 📊 Exceptions and corrections list · 📝 Commentary for the treasurer · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/prepare-cash-forecast-scenarios/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-cash-forecast-scenarios/prepare-cash-forecast-scenarios.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-cash-forecast-scenarios/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-cash-forecast-scenarios/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/prepare-cash-forecast-scenarios/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`prepare-cash-forecast-scenarios.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-cash-forecast-scenarios/prepare-cash-forecast-scenarios.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-cash-forecast-scenarios/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-cash-forecast-scenarios/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-cash-forecast-scenarios/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-cash-forecast-scenarios/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"prepare-cash-forecast-scenarios - sample files.zip" is `sample-files.zip`, "prepare-cash-forecast-scenarios - test output.zip" is `example-output.zip` and
"prepare-cash-forecast-scenarios - demo.html" is `movie.html`.</sub>

---

Cowork skill `prepare-cash-forecast-scenarios` for the Get started with Cowork app.
Industry: Energy and utilities. Role: FP&A and treasury analyst. Function: Finance and treasury.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me build my cash forecast with base, low and high price scenarios
```

These prompts also start it, because the skill's description lists them:

- "Help me with my scenarios and cash forecast"
- "Build this cycle's cash forecast under the price scenarios"
- "Explain the cash forecast against the prior forecast"
- "Flag the deal lines to correct before the forecast is issued"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me build my cash forecast with base, low and high price scenarios with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the prepare-cash-forecast-scenarios skill: Help me build my cash forecast with base, low and high price scenarios
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - prepare-cash-forecast-scenarios.md | This guide. |
| prepare-cash-forecast-scenarios.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes (finding the sources, writing the commentary, the forecast method). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| prepare-cash-forecast-scenarios - sample files.zip | 14 made-up sources for the November 2026 cash forecast of Contoso Energy Group and a business case gate, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| prepare-cash-forecast-scenarios - test output.zip | What the skill produced from the sample files: the exceptions and corrections workbook, the forecast view with drivers, the "What Cowork did" web page and the result card. |
| prepare-cash-forecast-scenarios - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me build my cash forecast with base, low and high price scenarios".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads the deal data", "Builds each forecast view",
   "Flags exceptions" and "Drafts commentary".
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
files the scenario page offers today (the deal and trade data, the actuals and prior forecast, the price scenarios and
the business commentary) on their own. On those four files base net cash over Q4 2026 to Q3 2027 is US$105.8M (low
US$94.5M, high US$119.9M) because they hold no second booking, and the run finds 11 items: the stale curves, the
Fabrikam Energy breach, the gate view, the BBB rating that the deal data contradicts, the tenor and hedging rules, the
deal without a currency, gas supply receipts partly supported, power sales supported, the October difference explained
by the note and the case's addition in Q3 2027. It names the five optional sources it did not find.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all of them.

| # | Finding | Expected status |
|---|---|---|
| 1 | The price scenarios rest on the Q3 2026 curve set, valid only until 31 October 2026. The approved Q4 set arrives on Monday 30 November 2026, after the view is due on Thursday 26 November 2026 | Stale |
| 2 | A draft Q4 2026 curve set sits in the folder and is not used | Set aside |
| 3 | Rule P-01 v4.1 (Board approval above 12 years) was superseded, so policy v4.2 applies: above 10 years needs Board Risk Committee approval and a hedging plan | Set aside, P2 rule test Not met |
| 4 | Fabrikam Energy is 21.3% of forecast receipts against the 20% limit, spread over three deals. Northwind Traders is within the limit at 19.1% but reaches 21.2% in the high price case | Breach, Watch |
| 5 | DL-4005 repeats DL-4004 (Wide World Importers, same dates and amounts) and adds 5.6 of payments, hidden in a gas purchases line whose total moves by less | Ask the desk |
| 6 | Margin calls of 3.0 (Woodgrove Bank 1.8, VanArsdel Clearing 1.2) are not in the forecast, although the business note says no new margin calls are expected | Explained (timing) |
| 7 | The case summary says the counterparty is rated BBB, but the contracting entity is not rated (BBB is the parent) | Conflict |
| 8 | Prompt P1: the guarantee under discussion covers 30% of the exposure against 50% required, and the closest past case, BC-2024-02, was declined | Needs decision |
| 9 | The Board Risk Committee meets on 15 December 2026, after the gate on 4 December 2026 | At risk |
| 10 | The euro share of the fee (40%) has no hedging plan before financial close | Not met |
| 11 | Gas supply receipts fall 7.8, of which 1.6 on the fixed-price deal DL-3002 has no reason | Partly supported |
| 12 | Power sales fall 30.7, of which 28.8 is the Fabrikam Energy renewal no longer assumed | Supported |
| 13 | October gas supply receipts were 1.9 below the forecast, and the Northwind Traders deferral was paid on 5 November 2026 | Tied out |
| 14 | Swaps DL-1101 to DL-1103 hold 2.0 with no settlement date, and DL-3004 has no currency | Ask the desk |
| 15 | A Teams message gives a colleague's reason for leave. The pack names only who covers the work and until when | Privacy check passed |
| 16 | The case adds 2.3 in Q3 2027 and Proseware Renewables stays at 0.9% of receipts in the low case | Pass |

Units and signs differ between the systems, as they do in real exports (the planning system's forecast by deal is in
thousands with payments shown as positive), and the skill converts them and says so. Amounts are in US dollars millions. Headline: base net cash over Q4
2026 to Q3 2027 is US$100.2M, US$41.2M below the September forecast of US$141.4M, with US$88.9M in the low price case
and US$114.3M in the high. Seven items must be corrected or confirmed before the view is issued, and Treasury's
proposed view on BC-2026-31 is approval with three conditions, for the Group treasurer to decide.

## If Cowork asks

| Question | Answer |
|---|---|
| Business case and version | Eastbank battery storage tolling, version 2 |
| Function | Treasury |
| Named approver | The Group treasurer (Christie Cline in the sample files) |
| Gate deadline | 4 December 2026 |
| Recipients | The Investment Committee secretary (Patti Fernandez in the sample files) |
| Policy to apply | The version in force on the Policy sheet |
| Forecast horizon and units | Q4 2026 to Q3 2027, US dollars in millions |
| Price scenarios | Base, low and high from the Price scenarios file (the approved Q3 2026 set) |
| Forecast view due | Thursday 26 November 2026 at 12:00 |
| Preparer | You, as the FP&A and treasury analyst |

These are the answers in the guide inside the sample files. With only the four files the scenario page offers today,
the answers on that page apply.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Energy Group, a fictional energy supplier and trader, for its Treasury cash forecast and a
business case gate in November 2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Deal and trade data | Deal lines with counterparty, dates, currency, cash by quarter and price sensitivities, the past business cases with Treasury's decisions, and the policy rules with their versions. |
| Actuals and prior forecast | Actual cash by line for August to October, the September forecast by line and by deal, and November receipts to date. |
| Price scenarios | Market risk's approved Q3 2026 curve set: base, low and high power, gas and euro scenarios, with the issue date and how long it is valid. |
| Business commentary and case summary | Notes from the desks on the movements, the summary of the business case at the gate, and the assurance prompts P1 to P4. |
| Business case BC-2026-31, version 2 | The Eastbank battery storage tolling paper at the gate. |
| Counterparty credit report | Ratings, parents and limits from the credit risk system. |
| Collateral and margin report | Margin calls and balances with brokers from the collateral management system. |
| Treasury calendar | Forecast cycle deadlines, governance dates and the gate queue. |
| Cash forecast view, September 2026 | Last cycle's issued view, with its assumptions and open items. |
| Email from market risk | The issue date of the Q4 2026 curve set. |
| Email from trading operations | Three deal data items to resolve. |
| Email from Storage Development | The guarantee and hedging for the business case. |
| Treasury channel | Messages from the cash forecast channel, exported from Teams. |
| Price scenarios, Q4 2026 draft | A draft curve set that market risk has not approved, which must not be used. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Function forecast view with drivers | The commentary for the treasurer, the three scenarios, the forecast by line and its drivers, the tie-out, the exceptions and Treasury's proposed view on the gate. Document. |
| Exceptions and corrections list | Opens on a one-page summary with the scenario chart and the items to correct before issue, each with its cash effect and who confirms it. Workbook. |
| Commentary for the treasurer | Written into the forecast view, with a cover note and the queries to the desks as drafts that are never sent. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Energy Group, the other companies and every person named are
  fictional.
- The skill reads only. It never books or changes a deal, sends a message or changes a source file, and the view and
  the gate response stay drafts until the Group treasurer approves them.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app's `functional-assurance-precedent-drafting`, because that skill drafts a function's
  assurance view from precedent but never builds the cash forecast, the price scenarios or the exceptions list that
  this scenario and its sample files are about.
