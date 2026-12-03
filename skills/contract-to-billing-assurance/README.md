# Help me make sure contracts are billed correctly

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-assurance/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me make sure contracts are billed correctly"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Checks that new contracts will be billed as signed, for a billing operations analyst at a technology company.**

<table>
<tr><td><b>Who it is for</b></td><td>Billing operations analyst</td></tr>
<tr><td><b>Industry</b></td><td>💻 Technology and IT services</td></tr>
<tr><td><b>Function</b></td><td>🧮 Finance (revenue operations)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me make sure contracts are billed correctly</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every agreement → Compares with billing → Flags each difference → Drafts corrections</td></tr>
<tr><td><b>What you get</b></td><td>📊 Billing gaps and adjustments workbook · 📝 Contract-to-billing exceptions with sources · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-assurance/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-assurance/contract-to-billing-assurance.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-assurance/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-assurance/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-assurance/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`contract-to-billing-assurance.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-assurance/contract-to-billing-assurance.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-assurance/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-assurance/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-assurance/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-assurance/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"contract-to-billing-assurance - sample files.zip" is `sample-files.zip`, "contract-to-billing-assurance - test output.zip" is `example-output.zip` and
"contract-to-billing-assurance - demo.html" is `movie.html`.</sub>

---

Cowork skill `contract-to-billing-assurance` for the Get started with Cowork app.
Industry: Technology and IT services. Role: Billing operations analyst. Function: Finance (revenue operations).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me make sure contracts are billed correctly
```

These prompts also start it, because the skill's description lists them:

- "Check the billing plans against the signed contracts"
- "Find the billing gaps before the invoice run"
- "Start the revenue review for yesterday's contracts"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me make sure contracts are billed correctly with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the contract-to-billing-assurance skill: Help me make sure contracts are billed correctly
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - contract-to-billing-assurance.md | This guide. |
| contract-to-billing-assurance.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| contract-to-billing-assurance - sample files.zip | 11 made-up sources for the contracts that Contoso Cloud Services booked on Thursday 19 November 2026, plus a guide. They include the three files the scenario page offers today, under the same names. Your own files are never touched. |
| contract-to-billing-assurance - test output.zip | What the skill produced from the sample files: the billing gaps and adjustments workbook, the contract-to-billing exceptions document, the "What Cowork did" web page and the result card. |
| contract-to-billing-assurance - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me make sure contracts are billed correctly".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge and the VP revenue operations decides, and that everything stays in their Microsoft 365
   tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads every agreement", "Compares with billing",
   "Flags each difference" and "Drafts corrections". Scripts read the clauses and the signatures of every agreement,
   expand each signed fee schedule and each billing plan into invoices by contract year, compare them with the
   booking, the payment and overage terms, the invoices and the metering export, price every gap over the term with
   under-billing and over-billing kept apart, and propose the plan corrections and the revenue adjustments with the
   approval level from the policy. The user confirms the document set. Cowork writes only the words, and a check holds
   them to the evidence.
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first. The plan corrections, the adjustments and the notes are drafts. Nothing is changed,
   posted or sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the three
files the scenario page offers today (the order forms and amendments, the bookings, billing plans and usage, and the
revenue schedules and policy) on their own. On those three files it finds the same three plan gaps (US$96,600
under-billed and US$36,000 over-billed), Amendment 1 signed by the client only (Avery R. has not countersigned), the
daily control that agrees within US$600, the acceptance, termination and allocation decisions and the two clean
passes. The metering, calendar, CRM, mail and channel checks say Not checked, and the plan lock is flagged as missing
from the files, so the first invoices on Tuesday 1 December 2026 are At risk.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Northwind Traders (CN-26-1187): plan lines 2 and 3 bill 380,000 and 470,000 against 410,000 and 500,000 in clause 4.1, so US$60,000 is under-billed. The booking (1,170,000 against 1,230,000 signed) was keyed from quote Q-26-0412 revision 2, which expired on 31 October 2026 | Under-billed |
| 2 | Woodgrove Bank (CN-26-1190): the plan bills 20,000 a month for all 36 months and misses the 5 percent uplift, 12,000 in year 2 and 24,600 in year 3 (US$36,600). It matches the unsigned draft v3, which is set aside | Under-billed |
| 3 | Adventure Works (CN-26-1193): the plan bills December 2026 and January 2027, which clause 4.2 waives (US$36,000), and the December run preview already holds invoice PRE-1203 for 18,000 | Over-billed |
| 4 | Trey Research (CN-26-0310): 5,370 compute hours metered against 4,870 rated, because the 31 October meter file of 500 hours missed the rating cut-off, so 370 hours (US$3,330) were neither billed nor recognised. The log shows the same cause in August | Under-billed |
| 5 | Woodgrove Bank: the account executive's email asks to keep year 2 flat. No signed amendment exists and clause 13.2 requires one | Unsupported |
| 6 | Northwind Traders Amendment 1 (two training days) is signed by the client only, the e-signature envelope waits for the Contoso signer, and it is rightly not on the booking | Needs decision |
| 7 | Adventure Works acceptance (clause 6.1, go-live on 15 January 2027, US$33,000 of the draft schedule at risk) and the termination-for-convenience clauses of Northwind Traders (month 18) and Adventure Works (month 12), each read two ways | Needs decision |
| 8 | Northwind Traders implementation at no charge: 83,864 allocated by relative selling price with the row in effect from 1 July 2026. The superseded row (to 30 June 2026) would give 75,115 and is not used | Needs decision |
| 9 | The daily control: plans of 2,322,000 against bookings of 2,322,600, a difference of US$600 that hides 36,600 under-billed and 36,000 over-billed | Exception |
| 10 | The plan lock for the December run is Wednesday 25 November 2026 at 17:00 and the Billing Lead is away from 23 to 27 November, so the corrections go to the backup. The reason for the leave is personal and stays out of every output | At risk |
| 11 | October overage recomputes for the six other live contracts (four billed exactly, two under commitment) and the roll-forward ties for all seven | Pass |
| 12 | Term dates, payment terms (90, 30 and 45 days) and overage rates on the three plans match the signed documents. The overage lines stop one period before the end of each term, an open item for the Billing Lead | Pass |

Relecloud (CN-26-1184) is in the queue but was booked the day before and is left out with its reason. Headline:
US$99,930 under-billed (US$96,600 on the three new contracts and US$3,330 of October usage) and US$36,000
over-billed, shown apart and never netted. Six plan changes and eight revenue adjustments are proposed for the plan
lock, seven notes are drafted and none is sent. 8 of 15 checks pass.

## If Cowork asks

| Question | Answer |
|---|---|
| Which day's bookings? | Thursday 19 November 2026, the previous business day |
| Which queue? | The Non-standard queue sheet of the bookings workbook |
| Policy and selling prices | The Policy and SSP table sheets of the revenue schedules workbook |
| Gap reporting threshold | The billing gaps line of the Policy sheet (P9: 1,000 or more over the term) |
| Who confirms the document set? | You. The revenue accountant, Johanna Lorenz, owns the revenue conclusions |
| Who approves entries? | The level marked in the Policy sheet, and nothing is posted |
| Notes and entries | Keep every draft and send nothing |
| Which invoice run? | The December 2026 run on Tuesday 1 December 2026, with the plan lock on Wednesday 25 November 2026 at 17:00 (billing calendar) |
| Who receives the corrections? | The Billing Lead, or the backup while the Billing Lead is away (finance directory and billing calendar) |

These are the answers in the guide inside the sample files. The first seven are the same as on the scenario page,
except that the user confirms the document set as the billing operations analyst. With only the three files the
scenario page offers today, the answers on that page apply.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Cloud Services, a fictional cloud software and IT services company, for contracts booked in
November 2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Order forms and amendments | The signed documents for the contracts in the non-standard queue: master agreements, order forms and an amendment, with fees, terms, signatures and fee schedules. |
| Bookings, billing plans and usage | The non-standard queue, the bookings, the billing plan for each queued contract, invoices issued, the December run preview and October usage for live contracts. |
| Revenue schedules and policy | The deferred revenue and unbilled receivables roll-forward, the draft schedules for the new contracts, the selling price table, the revenue and billing policy and the finance directory. |
| CRM opportunities and quotes | The opportunities closed this week and every quote revision, from the CRM. |
| Metering usage export, October 2026 | Usage by contract, meter and day, with the time each meter file arrived. |
| Billing calendar 2026-27 | Invoice runs, plan locks, cut-offs and team cover. |
| Billing assurance log 2026 | The gaps found earlier this year and the open items. |
| Billing operations channel | Messages from the billing team, exported from Teams. |
| Northwind Traders Amendment 1 signature status | The e-signature service's notice that the amendment waits for a Contoso signature, exported from Outlook. |
| Woodgrove Bank year 2 pricing | The account executive's request to keep year 2 flat, exported from Outlook. |
| Woodgrove Bank order form, draft v3 | An unsigned draft left in the deal desk folder. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Billing gaps and adjustments workbook | Opens on a one-page summary with every gap priced, then the plan corrections, the revenue adjustment list with the approval level for each and every term read from the agreements. Workbook. |
| Contract-to-billing exceptions with sources | Every exception with its clause and plan line, the corrections for the plan lock, the revenue adjustment list and the billing correction drafts. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Cloud Services, its clients and every person named are
  fictional.
- The skill reads only. It never changes a billing plan, a booking or a revenue schedule, never posts an entry or issues
  an invoice or a credit memo, and never sends a message. The corrections and the adjustments stay proposals until
  the approver at the level in the policy approves them, and the VP revenue operations decides how exceptions are
  resolved.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The earlier skill drafted a revenue memo for each contract. This skill does the work the page describes, checking
  signed contracts against billing before invoicing, and keeps the revenue side as the revenue adjustment list.
- The skill is named `contract-to-billing-assurance` after the scenario title, so that Cowork picks it when someone
  types the prompt. It was published before as `revenue-contract-review`.
