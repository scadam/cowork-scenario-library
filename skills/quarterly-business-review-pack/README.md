# Help me prepare my quarterly business review pack

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/quarterly-business-review-pack/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me prepare my quarterly business review pack"></a><br>
<sub>Click the picture to play the 1:39 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the quarterly business review (QBR) pack for one key retail account.**

<table>
<tr><td><b>Who it is for</b></td><td>Key account manager</td></tr>
<tr><td><b>Industry</b></td><td>🏭 Manufacturing</td></tr>
<tr><td><b>Function</b></td><td>🤝 Sales and account management</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me prepare my quarterly business review pack</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the account → Finds the context → Drafts the brief → Drafts follow-ups</td></tr>
<tr><td><b>What you get</b></td><td>📽️ QBR deck draft with sources · 📊 Reconciliation workbook · 📝 Growth actions and commitments list · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/quarterly-business-review-pack/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/quarterly-business-review-pack/quarterly-business-review-pack.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/quarterly-business-review-pack/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/quarterly-business-review-pack/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/quarterly-business-review-pack/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`quarterly-business-review-pack.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/quarterly-business-review-pack/quarterly-business-review-pack.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/quarterly-business-review-pack/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/quarterly-business-review-pack/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/quarterly-business-review-pack/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/quarterly-business-review-pack/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"quarterly-business-review-pack - sample files.zip" is `sample-files.zip`, "quarterly-business-review-pack - test output.zip" is `example-output.zip` and
"quarterly-business-review-pack - demo.html" is `movie.html`.</sub>

---

Cowork skill `quarterly-business-review-pack` for the Get started with Cowork app.
Industry: Manufacturing. Role: Key account manager. Function: Sales and account management.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me prepare my quarterly business review pack
```

These prompts also start it, because the skill's description lists them:

- "Prepare the quarterly business review pack for this key retail account"
- "Reconcile the retailer's sell-out with our sell-in"
- "Which growth actions should we propose at the QBR"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me prepare my quarterly business review pack with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the quarterly-business-review-pack skill: Help me prepare my quarterly business review pack
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - quarterly-business-review-pack.md | This guide. |
| quarterly-business-review-pack.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| quarterly-business-review-pack - sample files.zip | 12 made-up sources for the fiscal Q3 2026 business review between Contoso Manufacturing and its retailer Northwind Traders, plus a guide. Your own files are never touched. |
| quarterly-business-review-pack - test output.zip | What the skill produced from the sample files: the reconciliation workbook, the QBR deck draft, the "What Cowork did" web page and the result card. |
| quarterly-business-review-pack - demo.html | A 100-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me prepare my quarterly business review pack".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads the account, finds the context, drafts the brief and drafts the follow-ups, showing each step as a task.
   It asks only what the files do not settle (for example the review date or the approver), in one question card.
5. It saves three files and shows a result card: the key figures, the items for review, every check with its result
   and which file to open first. Every growth action stays "Proposed" until both sides confirm it in writing, and the
   five drafted messages are never sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
sample files offered on the current scenario page (sell-in, plan and CRM history, retailer sell-out, stock and
forecast, supply and quality, and the last review's actions and terms). From those alone it takes the review date from
the CRM note of 2 November, maps the fiscal weeks, reconciles the stock and finds eight items: the payment terms
conflict (A-05), the tier 2 rebate gap (US$573K), the AR-100 markdown plan that needs a decision, the cover hidden by
the total, the unsupported claim C-03, the three weeks below the OTIF target, the out-of-date tracker and the clean
reconciliation, with three growth actions.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Sell-in is re-cut from ISO weeks to Northwind's fiscal weeks 27 to 39 (ISO week 32 is fiscal week 27). The stock bridge closes within 0.13% for every SKU, and sell-in agrees with receipts after goods in transit: 7,287 units at the start and 9,600 units (US$437K) at the end of the quarter, itemised from the deliveries export | Pass |
| 2 | The action tracker was last updated on 4 September: A-01 (AR-200 in 140 of 140 stores), A-02 (forecast first shared on 6 October) and A-06 (PU-320 supply plan sent on 25 September) are done although it shows them open | Resolved |
| 3 | A-05 (payment terms from 60 to 45 days) is Done on the tracker, but Northwind has not countersigned the terms letter and the receivables ledger still shows 60 days: about US$1.08M of cash at this quarter's sell-in | Conflict |
| 4 | Funding claim C-03 (US$24,000) is for the Volt charger multibuy P-03, which Northwind cancelled on 17 September and never ran, and Northwind deducted it on 4 November. Claims C-01 and C-02 are supported | Unsupported |
| 5 | Total cover of 8.5 weeks hides AR-100 at 15.2 weeks (A-03 asked for under 8 by 31 October) and AR-200 at 11.4 weeks. Aria sell-in ran 59% ahead of sell-out and Northwind's Aria stock rose from 21,200 to 46,265 units | Not met |
| 6 | Tier 2 of the volume rebate (2.5% if net sell-in reaches US$22M by 30 January 2027): US$15.63M year to date plus the US$5.80M fourth-quarter plan ends US$573K short, and Northwind's own order forecast leaves it US$1.04M short | At risk |
| 7 | Northwind asks for US$6 a unit of markdown support on 13,340 AR-100 units (US$80,040), above the account manager's US$25,000 authority. Quality notice QN-0914 (hinge cracks, batch 26-31) must be checked first, and A-07 is due on 15 November | Needs decision |
| 8 | The quarter's OTIF of 95.7% meets the 95% target but hides fiscal weeks 30, 31 and 36 below it, and Northwind's scorecard puts P9 at 94.7% while our measure shows 95.5% | Conflict |
| 9 | A CRM note and a channel post say Northwind agreed to feature PU-320 in the Black Friday flyer, but the buyer wrote the same day that the flyer is not yet agreed | Unsupported |
| 10 | Northwind's forecast of 4 November adds the new PU-330 from March 2027 at 300 units a week, and the CRM has no opportunity or quote: about US$1.23M a year | Gap |
| 11 | The draft 2027 trading terms (a Northwind proposal) and the superseded forecast of 6 October are set aside: the pack uses the terms in force and the publication of 4 November | Pass |
| 12 | A CRM note filed under another account and eight returns comments with consumer names, phone numbers and order numbers are kept out of every output | Pass |

The checks also show that 14 sell-in rows for the Northwind Home banner (C-1048) were set aside, that one mail and one
channel post dated after the knowledge cutoff were listed and not used, that the buyer changed from Lee Gu to Kat
Larsson on 5 October (so drafts go to Kat Larsson), that AR-100 returns run at 1.10% against a 1.0% target with
QN-0914 and QN-0933 still open, that A-04 is partly done (two of three promotions ran), and that the listing
commitment is met.

Headline: Northwind's fiscal Q3 2026 sell-out is US$7.12M at retail, up 9.9% on last year, and net sell-in is
US$6.58M, 3.6% above the US$6.35M plan. Of 20 checks, 10 pass, 6 need a look, 3 fail and 1 is for information. Four
growth actions are proposed: a quote for PU-330 (about US$1.23M a year), the Black Friday promotion calendar
(US$635K), a fourth-quarter order plan that reaches tier 2 (US$573K) and a funded markdown to clear AR-100 stock above
8 weeks of cover (US$240K, which needs the head of sales' decision).

## If Cowork asks

| Question | Answer |
|---|---|
| Customer and banner | Northwind Traders, Electronics banner |
| Review period | Northwind fiscal Q3 2026, 2 August to 31 October 2026 |
| Knowledge cutoff | 6 November 2026 |
| Review date | 19 November 2026 |
| Pack due | 12 November 2026 |
| Who approves | The Head of sales (Megan Bowen), before anything goes to the retailer |
| Preparer | You, as the key account manager (Emily Braun in the sample) |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Manufacturing, a fictional maker of consumer audio products, and its retailer Northwind
Traders, for fiscal Q3 2026 (August to October). It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Sell-in, plan and CRM history | Weekly sell-in by model, the quarter plan, year-to-date totals, trade funding claims, the customer notes from the CRM, open quotes, contacts and the product master. |
| Retailer sell-out, stock and forecast | The retailer's sell-out, receipts and stock on hand by week, its promotion results, its October forecast and its fiscal calendar. |
| Supply and quality performance | Weekly on-time in-full and fill rate, the retailer's scorecard, return rates by model, the open quality notices and the returns desk comments. |
| Last review: actions and terms | Notes from the previous review with the action list and tracker status, the figures reported and the trading terms in force. |
| Retailer forecast, November | The retailer's newest forecast publication: sell-out and orders by item and week. |
| Deliveries and receipts | Deliveries with ship, must-arrive-by and receipt dates, from the transport system. |
| Receivables and deductions | Payment terms, invoices, deductions and credit notes from accounts receivable. |
| Last review deck | The deck shown at the previous review. |
| Draft trading terms for 2027 | The retailer's proposal for next year's terms, a draft that is not in force. |
| Key account review standard | The rules for the review: timetable, figures, commitments, trade investment authority, growth actions and data protection. |
| Account mail | Mail with the retailer and the account team, exported from Outlook. |
| Account team channel | Messages from the account team's channel, exported from Teams. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| QBR deck draft with sources | The result, the key figures, the growth actions straight after performance, then stock, supply, commitments and asks, with sources in the speaker notes. Presentation. |
| Reconciliation workbook | Opens on a one-page summary with the stock build chart and the items for review, then every reconciliation: stock bridge, sell-in to receipts, weeks of cover, service, rebate and forecast. Workbook. |
| Growth actions and commitments list | Each growth action with a value, an owner, a date and what each side commits, and every prior action and trading term with its status from the evidence. A sheet in the workbook, and Cowork shows it in the chat when asked. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Manufacturing, Northwind Traders, VanArsdel and every person named
  are fictional, and consumers appear only as initials and invented numbers.
- The skill reads only. It never sends anything to the retailer, changes a CRM, ERP or tracker record or changes a
  source file. The pack stays a draft until the head of sales approves it, and a growth action counts as agreed only
  when both sides confirm it in writing.
- The KPI figures (12 more key accounts a year with an agreed growth action, worth US$51K a year against a cost of
  US$12K, with a payback of four months) come from comparable accounts. Time saved is never shown as money.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
