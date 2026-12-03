# Help me reconcile contracts to billing

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-reconciliation/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me reconcile contracts to billing"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Reconciles a month's client billing to the signed agreements for an agency billing and finance analyst.**

<table>
<tr><td><b>Who it is for</b></td><td>Agency billing and finance analyst</td></tr>
<tr><td><b>Industry</b></td><td>📡 Telecom, media and advertising</td></tr>
<tr><td><b>Function</b></td><td>🧮 Finance (billing)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me reconcile contracts to billing</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every agreement → Compares with billing → Flags each difference → Drafts corrections</td></tr>
<tr><td><b>What you get</b></td><td>📊 Reconciliation workbook · 📝 Billing corrections for approval · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-reconciliation/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-reconciliation/contract-to-billing-reconciliation.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-reconciliation/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-reconciliation/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-reconciliation/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`contract-to-billing-reconciliation.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-reconciliation/contract-to-billing-reconciliation.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-reconciliation/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-reconciliation/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-reconciliation/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-reconciliation/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"contract-to-billing-reconciliation - sample files.zip" is `sample-files.zip`, "contract-to-billing-reconciliation - test output.zip" is `example-output.zip` and
"contract-to-billing-reconciliation - demo.html" is `movie.html`.</sub>

---

Cowork skill `contract-to-billing-reconciliation` for the Get started with Cowork app.
Industry: Telecom, media and advertising. Role: Agency billing and finance analyst. Function: Finance (billing).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me reconcile contracts to billing
```

These prompts also start it, because the skill's description lists them:

- "Reconcile this month's billing to the signed agreements"
- "Which clients are under-billed this month?"
- "Draft the billing corrections for the close"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me reconcile contracts to billing with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the contract-to-billing-reconciliation skill: Help me reconcile contracts to billing
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - contract-to-billing-reconciliation.md | This guide. |
| contract-to-billing-reconciliation.zip | The skill: SKILL.md, the scripts that read the agreements, do every calculation and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| contract-to-billing-reconciliation - sample files.zip | 13 made-up sources for the October 2026 close of Contoso Media Agency, plus a guide. They include the three files the scenario page offers today, under the same names. Your own files are never touched. |
| contract-to-billing-reconciliation - test output.zip | What the skill produced from the sample files: the reconciliation workbook, the billing corrections for approval, the "What Cowork did" web page and the result card. |
| contract-to-billing-reconciliation - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me reconcile contracts to billing".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads every agreement", "Compares with billing",
   "Flags each difference" and "Drafts corrections".
5. It saves three files and shows a result card: the amounts under-billed, over-billed and on hold, the items for
   review, every check with its result and which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the
three files the scenario page offers today (the agreements extract, the agreements register workbook and the October
billing workbook) on their own. On those three files October billing is US$6,000 short for Fabrikam (September is not
checked, because they hold no earlier invoices), Northwind Traders is owed a US$2,050 credit, US$47,120 billed to
Adventure Works is on hold, the register's Tailspin Toys amendment is not among the signed documents, Coho Winery's
agreement ends on 31 December 2026, and Wingtip Toys and Alpine Ski House match. The Coho Winery question goes to the
billing lead, because the directory in those files names no account lead for that client.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Adventure Works was billed US$47,120 for October on INV-4703 after MSA-AW-2025 ended on 30 September 2026. The renewal is a draft v3 that neither party has signed (set aside), and the account lead's email says only that the client agreed it in principle | Exception, on hold for a decision |
| 2 | A US$36,000 Relecloud invoice (VR-9113) for Northwind Traders' October media was posted after the billing run. The cost sheet in the billing workbook ties to the invoice, which hides it. The commission on it is US$900 | Under-billed, US$36,900 |
| 3 | Wide World Importers change order CO-WWI-02 (US$24,000, accepted on 28 October) was never billed and has no billing rule, although the scope change log says it was billed | Under-billed, US$24,000 |
| 4 | Fabrikam was billed a retainer of US$42,000 rather than the US$48,000 that Amendment 2 sets from 1 September. Rule PC-FAB-01 and the register are out of date, and September was billed at the old fee too | Under-billed, US$12,000 (US$6,000 a month) |
| 5 | Fabrikam worked 31 hours above the 400 the retainer covers. The client approved up to 32 by email, which clause 11.4 allows, but no rule exists for additional hours | Under-billed, US$4,340 |
| 6 | Northwind Traders commission was billed at 3.0 percent on INV-4702, but Amendment 1 sets 2.5 percent from 1 October. Rule PC-NWT-02 and the register are out of date | Over-billed, US$2,050 (credit note) |
| 7 | Coho Winery's agreement ends on Thursday 31 December 2026 and renewal notice is due by Tuesday 1 December 2026, with no renewal in the files | At risk |
| 8 | The register records Tailspin Toys Amendment 1 at 2.0 percent, but only Contoso has signed it, so billing at 2.5 percent stands. US$1,200 a month is at stake | Register error, account lead confirms |
| 9 | The billing lead's message that there are no billing differences compares the invoices with the rules. The October lines net to +US$22,070, which hides US$71,240 owed by clients against US$49,170 billed without support | Check: Warning |
| 10 | The timesheet export holds employee ids, cost rates and a note about sick leave, and a Teams message gives a medical reason for an absence. All of it is kept out, hours are reported by role, and Adventure Works questions go to the account director without the reason | Check: Pass (kept out) |
| 11 | Wingtip Toys was billed US$18,540, the retainer with its 3 percent escalator | Matched |
| 12 | Alpine Ski House retainer, media at net cost and commission | Matched |

The register, fee schedules, billing rules and exports use different layouts, title rows and notes, as real exports
do, and last month's reconciliation carries two open items forward. Headline: US$77,240 under-billed (fees US$41,240,
media at net cost US$36,000), US$2,050 over-billed and US$47,120 on hold. 15 of 22 October lines match the signed
terms and 7 of 16 checks pass. Cowork drafts 17 corrections, 3 exceptions for the account leads, 6 terms for the
accountant to verify and 9 messages.

## If Cowork asks

| Question | Answer |
|---|---|
| Service period | October 2026, one calendar month |
| Clients in scope | All eight clients in the agreements register |
| Which register? | The Register sheet of the agreements workbook |
| Precedence and tolerance | The Close procedure sheet of the agreements workbook |
| Close date | Thursday 5 November 2026 |
| Who verifies the terms? | The accountant (Reese W.), before billing is compared |
| Who approves the corrections? | The chief financial officer (Avery K.). Journals are approved by the accounting manager up to US$50,000 and by the corporate controller above that |
| Notes and journals | Drafts only, and change nothing in the ERP |

These are the answers in the guide inside the sample files. With only the three files the scenario page offers
today, the answers on that page apply.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Media Agency, a fictional advertising and media agency, for the October 2026 close. It is
safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Client agreements and amendments | Extracts of the signed master services agreements, amendments and change orders for eight clients, with the billing clauses quoted. |
| Agreements register, fee schedules and billing rules | The client agreements register, fee schedules and rate cards, the ERP billing rules, the close procedure, client dimensions and the directory. |
| Billing, time and media costs, October 2026 | October invoice lines with the billing rule, time by role with approved hours, and the vendor costs recorded at the billing run. |
| Vendor invoices, October 2026 | Media, production and expense invoices as posted in accounts payable, with the client invoice each was billed on. |
| Invoice register, July to September 2026 | Posted invoice lines for the three months before, so that earlier months can be caught up. |
| Timesheet export, October 2026 | Hours by employee and client with their approval status, reported by role only. |
| Scope change log, 2026 | Scope changes, additional hours and rate changes, with the approval evidence and the billing status. |
| Client approval of additional hours | Fabrikam's email approving up to 32 additional hours, exported from Outlook. |
| Account lead note on a renewal | The account lead's reply about the Adventure Works renewal and October billing, exported from Outlook. |
| Billing close channel | Messages from the billing close channel, exported from Teams. |
| Reconciliation, September 2026 close | Last month's approved reconciliation, with the open items carried forward. |
| Adventure Works renewal, draft | A draft renewal that neither party has signed. |
| Tailspin Toys amendment awaiting signature | An amendment signed by Contoso only. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Reconciliation workbook | Opens on a one-page summary with the bridge from what was billed to what the agreements support, and every line billed against entitled. Workbook. |
| Billing corrections for approval | Invoice wording, the credit, exceptions for the account leads, rule changes and drafts, each cited to its clause. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Media Agency, its clients, the vendors and every person named are
  fictional. Employees in the timesheet export appear only as ids.
- The skill reads only. It never raises an invoice or a credit note, changes a billing rule or the register, posts a
  journal or sends a message, and the corrections stay drafts until the accountant has verified the terms, the
  account leads have agreed the wording and the chief financial officer has approved them.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app's `contract-billing-terms`, which only builds the billing terms register, because the
  scenario asks for the whole reconciliation of contracts to billing, so the terms are now read inside it and compared
  with the invoices, costs and earlier months, with a correction drafted for every gap.
- The skill is named `contract-to-billing-reconciliation` after the scenario title, so that Cowork picks it when
  someone types the prompt. It was published before as `billed-vs-entitled-reconciliation`.
