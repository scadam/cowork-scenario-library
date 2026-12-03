# Help me get bills of quantities ready for pricing

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/bills-of-quantities-pricing-readiness/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me get bills of quantities ready for pricing"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Gets a client's bill of quantities ready for pricing for a quantity surveyor.**

<table>
<tr><td><b>Who it is for</b></td><td>Quantity surveyor</td></tr>
<tr><td><b>Industry</b></td><td>🏗️ Engineering, construction and real estate</td></tr>
<tr><td><b>Function</b></td><td>🤝 Commercial and estimating</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me get bills of quantities ready for pricing</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every revision → Traces each comment → Checks the standards → Reports findings</td></tr>
<tr><td><b>What you get</b></td><td>📊 Structured BoQ ready for pricing · 📝 Arithmetic and source defects list · 📝 Queries for the client (unsent) · 💬 Email · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/bills-of-quantities-pricing-readiness/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/bills-of-quantities-pricing-readiness/bills-of-quantities-pricing-readiness.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/bills-of-quantities-pricing-readiness/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/bills-of-quantities-pricing-readiness/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/bills-of-quantities-pricing-readiness/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`bills-of-quantities-pricing-readiness.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/bills-of-quantities-pricing-readiness/bills-of-quantities-pricing-readiness.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/bills-of-quantities-pricing-readiness/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/bills-of-quantities-pricing-readiness/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/bills-of-quantities-pricing-readiness/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/bills-of-quantities-pricing-readiness/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"bills-of-quantities-pricing-readiness - sample files.zip" is `sample-files.zip`, "bills-of-quantities-pricing-readiness - test output.zip" is `example-output.zip` and
"bills-of-quantities-pricing-readiness - demo.html" is `movie.html`.</sub>

---

Cowork skill `bills-of-quantities-pricing-readiness` for the Get started with Cowork app.
Industry: Engineering, construction and real estate. Role: Quantity surveyor. Function: Commercial and estimating.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me get bills of quantities ready for pricing
```

These prompts also start it, because the skill's description lists them:

- "Prepare this BoQ for pricing review"
- "Check this bill of quantities against the addenda and drawings"
- "Build a pricing overlay from our approved rates"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me get bills of quantities ready for pricing with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the bills-of-quantities-pricing-readiness skill: Help me get bills of quantities ready for pricing
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - bills-of-quantities-pricing-readiness.md | This guide. |
| bills-of-quantities-pricing-readiness.zip | The skill: SKILL.md, the scripts that read the bill, run every check and calculation and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| bills-of-quantities-pricing-readiness - sample files.zip | 13 made-up sources for revision C of the Riverside Distribution Centre bill at Contoso Construction, plus a guide. They include the three files the scenario page offers today, under the same names. Your own files are never touched. |
| bills-of-quantities-pricing-readiness - test output.zip | What the skill produced from the sample files: the structured bill and defects workbook, the defects and client queries document, the "What Cowork did" web page and the result card. |
| bills-of-quantities-pricing-readiness - demo.html | A 98-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me get bills of quantities ready for pricing".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads every revision, traces each comment, checks the standards and reports the findings, showing each step as a
   task. It asks only for what the files do not settle, such as the revision to price, the pricing freeze or who
   approves release.
5. It saves three files and shows a result card: how many items are ready to price, the defects for review, every
   check with its result and which file to open first. The questions for the client stay as drafts.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the three
sample files offered on the current scenario page (the bill, the specification extract and the rate library): there it
finds 7 findings (the page 5 total, the dock shelters, the floor slab grade, the office fit-out without a
specification, the four items without a usable rate, the query deadline and the precast panels without an approved
rate) and marks the PDF match, the revision comparison, the query and review trace and the drawing checks Not
checked, because those sources are not among the three files.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all of them.

| # | Finding | Expected status |
|---|---|---|
| 1 | Page 5 prints US$1,442,225 but items 5.1 to 5.6 add to US$1,452,125. The US$9,900 gap is exactly the 2 dock doors Addendum 2 added to item 5.6 at US$4,950. Collection C and the summary (US$9,782,839 rather than US$9,792,739) carry it, in the Excel copy and in the PDF | Fail |
| 2 | Item 6.2 stays at 22 dock shelters although Addendum 2, the answer to TQ-04 and clause 5.6 require 24 (US$2,700 at the client's estimate). Review comment RC-05 was closed as "Revision C has 24 dock positions" without the fix | Fail |
| 3 | Item 4.1 is 640 t of portal frames, measured from drawing S-201 revision C. S-201 revision D of Wednesday 18 November 2026, issued after the bill, schedules 668 t: 28 t more, US$96,600 at the client's estimate. Items 4.2 to 4.4 agree with the new schedule | Conflict |
| 4 | Item 3.5 still describes the floor slab as C32/40, while Addendum 1 amended clause 3.5 to C35/45 with 30 kg per m3 steel fibres. Review comment RC-01 asked for a tender query on Thursday 29 October 2026 and none was raised | Conflict |
| 5 | Items 7.1 (9,100 to 9,600 m2) and 7.2 (3,900 to 3,400 m2) changed between revisions B and C with no addendum behind them. The 500 m2 cancels out in area, so a check of totals misses it (US$22,750 at the client's estimate) | Unsupported |
| 6 | Item 6.4, the office block fit-out worth US$598,000 (6.1% of the bill), has no specification. The finishes schedule the client said would follow TQ-05 has not arrived, and the commercial manager decides how to carry it | Needs decision |
| 7 | Item 5.5 has no approved rate: the only library rate, RL-044, comes from tender CT-2308, which is not approved for reuse. The supplier price is due on Tuesday 1 December 2026, two days before the freeze | Gap |
| 8 | Four items need an estimator rate before the freeze: item 2.5 has only a 225 mm pipe rate for a 300 mm pipe, and items 1.5, 6.3 and 7.4 have none (US$277,840 at the client's estimate) | Gap |
| 9 | Tender queries close on Friday 27 November 2026, two days after the check, and 6 queries are drafted and not sent. The pricing freeze is Thursday 3 December 2026 | At risk |
| 10 | Revision B is in the folder but superseded by revision C. It is set aside for pricing and used only to compare the revisions | Pass (set aside) |
| 11 | The client's message says revision C incorporates both addenda in full, but three addendum changes are missing or only partly applied | Fail (check) |
| 12 | A Teams message gives a health reason for an absence. The pack keeps only who is away and when. The client queries carry no Contoso rates, rate references or internal tender numbers, and the check step rejects them | Pass (privacy and confidentiality checks) |
| 13 | Clean passes: the PDF tender document and the Excel copy agree on all 43 rows, all 43 extensions are right to the cent, the other addendum changes are in the bill, units match the specification, four answers in the query log agree with the bill, three rates older than 24 months carry an index step to 2026-Q3, the US$500,000 of fixed sums are carried as issued and no evidence rate is more than 15% from the client's estimate | Pass |

Headline: revision C is not ready to price as issued. 32 of 43 items are ready, 6 need the client or a decision and
5 need an estimator rate. The summary is US$9,900 short. There are 10 findings, 13 defects and 6 questions for the
client. 26 comments were traced, 6 with a problem, and 10 of 20 checks failed. The overlay prices 34 items from
approved past tenders for US$8,592,578, plus US$500,000 of fixed sums.

## If Cowork asks

| Question | Answer |
|---|---|
| Tender and revision | Riverside Distribution Centre, the latest bill revision with its addenda |
| Pricing basis | US dollars, metric units as printed, excluding sales tax |
| Rate sources | Past tenders marked approved for reuse, recent ones first |
| Calculation policy | The Pricing policy and Cost index sheets of the rate library |
| Pricing freeze | Thursday 3 December 2026 |
| Output layout | The client's own layout, with rates in a separate overlay |
| Client queries | Draft them and leave them unsent |
| Who approves release? | You prepare it, and the Commercial manager approves |
| Date of the check | Wednesday 25 November 2026 |
| You | Daisy Phillips, Quantity surveyor |
| Commercial manager | Allan Deyoung |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Construction, a fictional building contractor, for a distribution centre tender in autumn
2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Bill of quantities, revision C | The issued bill with page totals, collections, addenda and the drawing register. |
| Bill of quantities, revision C (PDF) | The same bill as the PDF tender document, which prevails where the two differ. |
| Bill of quantities, revision B | The earlier revision, superseded by revision C, to see what changed. |
| Specification extract | The clauses the bill items refer to, with how each item is measured. |
| Rate library and prior tenders | Approved rates with source tender and date, the past tender list, the pricing policy and the cost index. |
| Addendum 1 | The client's first addendum: two bill changes, an amended clause and two drawings. |
| Addendum 2 | The client's second addendum: four bill changes, three drawings and the query deadline. |
| Tender questions and answers | The questions tenderers asked and the client's answers, from the tender portal. |
| Drawing S-201, revision D | The steel frame drawing re-issued after the bill, with its weight schedule. |
| Bid review log | The bid team's comments on the bill and what was done about each. |
| Mail: revision C issued | The client's message issuing revision C, exported from Outlook. |
| Mail from the commercial manager | Instructions for the pricing freeze and the client queries, exported from Outlook. |
| Bid team channel | The bid team's messages about the tender, exported from Teams. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Structured BoQ ready for pricing | The client's layout unchanged, each item with its readiness, Excel row and PDF page, and a separate rate overlay from approved past tenders. Workbook. |
| Arithmetic and source defects list | Every defect with its source, its effect on the price and the action, at the front of the workbook and in the document. Workbook and document. |
| Queries for the client (unsent) | Questions that quote only the client's own documents, for the commercial manager to see first. Document. |
| Email | A draft note to the commercial manager with the result and the decisions needed, never sent. Ask Cowork. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Construction, Fabrikam Logistics, the other companies and every
  person named are fictional.
- The skill reads only. It never changes the bill, a drawing, the rate library or a log, never sends a query or a
  message, and never sets margin or the tender price. The pack stays a draft until the commercial manager approves
  release of the priced bill.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `bills-of-quantities-pricing-readiness` after the scenario title, so that Cowork picks it when
  someone types the prompt. It was published before as `boq-intake-read-build`.
