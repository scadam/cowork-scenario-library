# Help me analyze a corporate contract

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/corporate-contract-analysis/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me analyze a corporate contract"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares one corporate contract's renewal pack for a contract manager.**

<table>
<tr><td><b>Who it is for</b></td><td>Contract manager</td></tr>
<tr><td><b>Industry</b></td><td>📡 Telecom, media and advertising</td></tr>
<tr><td><b>Function</b></td><td>👥 Legal and commercial</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me analyze a corporate contract</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every agreement → Compares with billing → Flags each difference → Drafts corrections</td></tr>
<tr><td><b>What you get</b></td><td>📝 Contract analysis with risks and sources · 📊 Revenue recovery list · 💬 Renewal brief · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/corporate-contract-analysis/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/corporate-contract-analysis/corporate-contract-analysis.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/corporate-contract-analysis/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/corporate-contract-analysis/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/corporate-contract-analysis/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`corporate-contract-analysis.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/corporate-contract-analysis/corporate-contract-analysis.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/corporate-contract-analysis/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/corporate-contract-analysis/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/corporate-contract-analysis/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/corporate-contract-analysis/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"corporate-contract-analysis - sample files.zip" is `sample-files.zip`, "corporate-contract-analysis - test output.zip" is `example-output.zip` and
"corporate-contract-analysis - demo.html" is `movie.html`.</sub>

---

Cowork skill `corporate-contract-analysis` for the Get started with Cowork app.
Industry: Telecom, media and advertising. Role: Contract manager. Function: Legal and commercial.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me analyze a corporate contract
```

These prompts also start it, because the skill's description lists them:

- "Prepare the renewal pack for this account"
- "What are we billing versus delivering?"
- "Which price terms were never applied?"
- "Prepare the renewal brief and the billing correction request"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me analyze a corporate contract with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the corporate-contract-analysis skill: Help me analyze a corporate contract
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - corporate-contract-analysis.md | This guide. |
| corporate-contract-analysis.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes (writing the pack, finding the sources and the contract rules). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| corporate-contract-analysis - sample files.zip | 13 made-up sources for the renewal of Northwind Traders, a corporate customer of Contoso Telecom, with invoices to October 2026, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| corporate-contract-analysis - test output.zip | What the skill produced from the sample files: the revenue recovery list (workbook), the contract analysis with risks and sources, the "What Cowork did" web page, the renewal brief that Cowork offers at the end, and the result card. |
| corporate-contract-analysis - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me analyze a corporate contract".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads every agreement", "Compares with billing", "Flags
   each difference" and "Drafts corrections". Only signed amendments change a term, the rate and the quantity in
   force are worked out for every invoice month, the back-billing window comes from the rules, and credits owed to the
   customer are kept apart from the money to recover. It asks only for what the files do not settle, such as the date
   the correction request will carry, because that date sets the back-billing window.
5. It saves three files and shows a result card: the key figures, the items for review, every check with its result
   and which file to open first. The three drafts (the billing correction request to billing operations, a note to the
   general counsel and a note to the account owner) stay unsent. On request it also writes the renewal brief on its
   own, the "Ask Cowork" output on the scenario page.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the
four files the scenario page offers today (the services agreement, the billing and service delivery export, the
pricing rules and renewal calendar, and the CRM notes with the renewal email) on their own. With the correction
request date of 23 November 2026 from that page, those four files give the same position: US$45,126 to recover,
US$9,380 outside the back-billing window, US$2,100 of outage credits owed to the customer and notice due on Tuesday
1 December 2026. The run finds 8 items: the notice date (At risk), sites S11 and S12 and the annual increase
(Recover), the outage credits (Owed to customer), the customer's requests (Needs decision), clause 11.2 (For counsel),
and the SIP voice trunks and the absence of over-billing (Matched). Without a receivables export, a service desk export
or an account review there is no late payment interest, availability conflict or review claim to test, and the checks
say that the monitoring figures are used as they are.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve findings and both
checks, each with the expected status.

| # | Finding | Expected status |
|---|---|---|
| F1 | Notice must be given by Tuesday 1 December 2026: Amendment 2 changed clause 14.1 to 120 days, while the renewal calendar, the CRM and the Q3 account review still show 31 December 2026, and the customer's board meets on 8 December | At risk |
| F2 | Sites S11 and S12, added by Amendment 1 and live since 1 September 2025, were never billed: US$40,981.64, of which US$35,213.64 can be recovered. The billing set-up request of August 2025 was never actioned | Recover |
| F3 | The 3% annual increase of clause 9.2 was never applied in April 2025 or April 2026: US$13,524.36, of which US$9,912.36 can be recovered | Recover |
| F4 | Outage credits of US$2,100 for January 2026 (99.71%) and June 2026 (99.42%) were never applied. A Teams message proposes to offset them against the missed increase, which the rules do not allow, so they are listed apart | Owed to customer |
| F5 | June 2026 availability is 99.42% in monitoring and 99.60% in the service desk record, US$700 of credit apart. The service definitions make monitoring govern | Conflict |
| F6 | The customer asks for a longer term, no annual increase and two more sites "at the current site rate" (billed at US$1,400.00, in force at US$1,485.26). The unsigned draft Amendment 3 would grant them and is set aside | Needs decision |
| F7 | The Q3 account review calls billing in line with the contract because it compares it with the value at signing (US$206,400), while the contract entitles US$251,526 in the same 12 months | Unsupported |
| F8 | Late payment interest of US$627.69 on four invoices paid late was never charged. The general counsel decides whether to bill or waive it | Needs decision |
| F9 | Clause 11.2 credits a share of "the invoiced monthly charge": once January and June are re-invoiced, the credits could be US$547.51 higher | For counsel |
| F10 | SIP voice trunks: 8 bundles delivered and billed in every month | Matched |
| F11 | Nothing was billed above what was delivered or above the contract rate | Matched |
| F12 | The volume discount of clause 8.1 needs 20 sites, so it is rightly not applied | Matched |
| Check | The unsigned draft Amendment 3 and the September export are set aside, and none of their terms or figures are used | Pass |
| Check | The CRM contact note holds a personal phone number and a health detail, and neither is carried into the pack | Pass |

Headline: 19 invoice months from April 2025 to October 2026, with US$326,800 billed against US$381,306 that agreement
MSA-2024-0187 entitles. US$45,126 can be recovered for November 2025 to October 2026 under rule BB-01, US$9,380 falls
outside the window, US$2,100 is owed to the customer, billing is short by US$4,018 a month until it is corrected, and
notice is due on Tuesday 1 December 2026. The pack also holds 16 checks (4 failed, 3 warnings), 8 correction lines, 7
questions to expect and 3 drafts, none of them sent.

## If Cowork asks

| Question | Answer |
|---|---|
| Which customer? | Northwind Traders, the only customer in the folder |
| Renewal cutoff date | 31 October 2026, the last invoice month |
| Correction request date | 23 November 2026 |
| Billing and delivery exports | The Billing export and Service delivery sheets, taken 6 November 2026. The September export is older and is not used |
| Rules for recovery | The Back-billing rules sheet of the rules workbook |
| Who reviews and who decides | You review the pack. The general counsel, Lidia Holloway, decides what goes to the customer |
| Send anything? | No. Keep the correction request and the brief as drafts |

These are the answers in the guide inside the sample files. With only the four files the scenario page offers today,
the answers on that page apply.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Telecom, a fictional telecom operator, for a corporate customer's renewal in autumn 2026. It
is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Services agreement and amendments | The signed master services agreement with its rate schedule, site list and Amendments 1 and 2, for a corporate customer. |
| Billing and service delivery export | Monthly invoice lines, the service delivery record with monthly availability and the site list, taken 6 November 2026. |
| Pricing rules and renewal calendar | Pricing and back-billing rules, service definitions, the renewal calendar and the layouts for the pack. |
| CRM notes and renewal email | The notes and contacts kept in the CRM and the customer's renewal email, saved as a document. |
| Billing account set-up | How the billing account is configured, with its change log, from the billing system. |
| Receivables, 2025 to 2026 | Invoices, due dates and payments for the account, from the ERP. |
| Service desk incidents, 2026 | Incidents raised for the customer in 2026, from the IT service management system. |
| Account review, Q3 2026 | The account team's quarterly review of 14 October 2026. |
| Enterprise accounts channel | Messages about the account, exported from Teams. |
| Billing operations email, 12 November 2026 | Billing operations on the account set-up and the next bill run, exported from Outlook. |
| Commercial desk email, 16 November 2026 | The commercial desk on pricing commitments for the renewal, exported from Outlook. |
| Amendment 3, draft | An unsigned draft amendment prepared by the account owner, which the pack must not apply. |
| Billing and service export, September 2026 | Last month's export, taken 6 October 2026, which the pack must set aside. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Contract analysis with risks and sources | The renewal brief with the notice date first, the terms clause by clause, billing month by month, the draft billing correction request with the credits apart, and an approval block for the general counsel. Document. |
| Revenue recovery list | Opens on a one-page summary with a bridge from billed to entitled, then every amount to recover by clause and month, the correction lines and the checks. Workbook. |
| Renewal brief | The brief on its own for the account owner: the notice date, the customer's requests, key dates, the position, risks and options, with no prices. Ask Cowork. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Telecom, Northwind Traders and every person named are fictional,
  and the customer's contacts appear only by first name and initial.
- The skill reads only. It never sends a message, raises an invoice or a credit, changes billing, the CRM or the
  renewal calendar, or proposes a price, and the pack stays a draft until the general counsel approves it. Billing
  operations and the commercial desk act on their own items.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill adds the scripts, the checks and the three outputs to the earlier single-file skill.
- The skill is named `corporate-contract-analysis` after the scenario title, so that Cowork picks it when someone
  types the prompt. It was published before as `renewal-brief-drafter`.
