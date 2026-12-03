# Help me build a decision briefing pack

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-decision-briefing-pack/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me build a decision briefing pack"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares a decision briefing pack in the house template for a ministerial or board briefing officer.**

<table>
<tr><td><b>Who it is for</b></td><td>Ministerial and board briefing officer</td></tr>
<tr><td><b>Industry</b></td><td>🏛️ Public sector</td></tr>
<tr><td><b>Function</b></td><td>📊 Ministerial and board office</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me build a decision briefing pack</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every source → Reconciles and checks → Drafts with sources → Lists open questions</td></tr>
<tr><td><b>What you get</b></td><td>📝 Briefing pack in the house template · 📊 Decision options and open questions · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/prepare-decision-briefing-pack/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-decision-briefing-pack/prepare-decision-briefing-pack.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-decision-briefing-pack/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-decision-briefing-pack/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/prepare-decision-briefing-pack/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`prepare-decision-briefing-pack.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-decision-briefing-pack/prepare-decision-briefing-pack.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-decision-briefing-pack/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-decision-briefing-pack/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-decision-briefing-pack/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-decision-briefing-pack/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"prepare-decision-briefing-pack - sample files.zip" is `sample-files.zip`, "prepare-decision-briefing-pack - test output.zip" is `example-output.zip` and
"prepare-decision-briefing-pack - demo.html" is `movie.html`.</sub>

---

Cowork skill `prepare-decision-briefing-pack` for the Get started with Cowork app.
Industry: Public sector. Role: Ministerial and board briefing officer. Function: Executive office and governance
(ministerial and board office).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me build a decision briefing pack
```

These prompts also start it, because the skill's description lists them:

- "Prepare the briefing pack for the decision meeting"
- "Draft the briefing note in the house template"
- "Set out the decision options with sources"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me build a decision briefing pack with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the prepare-decision-briefing-pack skill: Help me build a decision briefing pack
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - prepare-decision-briefing-pack.md | This guide. |
| prepare-decision-briefing-pack.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| prepare-decision-briefing-pack - sample files.zip | 11 made-up sources for the winter top-up decision of the Contoso Ministry of Transport, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| prepare-decision-briefing-pack - test output.zip | What the skill produced from the sample files: the briefing workbook, the briefing pack in the house template, the "What Cowork did" web page and the result card. |
| prepare-decision-briefing-pack - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me build a decision briefing pack".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads every source", "Reconciles and checks", "Drafts
   with sources" and "Lists open questions".
5. It saves three files and shows a result card: the requested amount, the funds left, the options the Deputy Minister
   can take on the day, the items for review, every check with its result and which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the
four files the scenario page offers today (the forecast and actuals, the departmental submissions, the policy
workbook and the stakeholder correspondence) on their own. With those four files the skill uses the page's "If Cowork
asks" answers for the dates (pack due Friday 27 November 2026, decision on Wednesday 2 December 2026), because no file
gives them. On those four files the reserve shows US$4,200K, so both requests in full are US$300K short and Option B
leaves US$880K. The Rail Operations request is partly supported (US$1,420K of US$1,500K invoiced), and Finance's
review is an open point rather than a gap, because the reserve procedure is not among those files. Every other
finding below is still found.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Roads Maintenance asks US$3,000K, above the Deputy Minister's US$2,500K limit for the reserve, and the Minister is away from 30 November to 4 December (next Minister's meeting 9 December) | Needs decision |
| 2 | The requests need US$4,500K but the reserve has US$3,950K left. The Finance note of 10 November (US$4,200K, nothing drawn) predates the US$250K draw under DR-26-21 on 18 November | Gap, and the funds check fails |
| 3 | US$1,180K of the Roads request is northern corridor resurfacing brought forward from 2027-28, which section 40 of the act and clause 12.2 of the reserve procedure exclude | Not met |
| 4 | Finance has not reviewed the Roads forecast, which clause 12.3 requires before a draw above US$1,000K, and cannot finish before Tuesday 1 December | Gap |
| 5 | The conditions of DR-26-14 (approval in principle of US$2,000K) were not met: the resubmission came six days after 30 October and there is no approved winter works plan | Late |
| 6 | The only works plan in the folder is draft v0.2, not approved by the Branch Director | Set aside, check warning |
| 7 | Fleet fuel and repairs for September is US$598K in the forecast and US$684K in the ledger, so the overrun is US$3,069K rather than US$2,983K | Conflict, and the ledger check fails |
| 8 | Winter maintenance materials rose US$718K with no explanation and was forecast too low in each of the last six months (25.8% average error). US$1,063K of the US$2,813K rise has no explanation | Unsupported |
| 9 | Fabrikam County Council believes US$2,000K was approved in September, and its newsletter repeats it, while DR-26-14 was an approval in principle | Unsupported |
| 10 | The northern corridor works have no dates, and Wide World Importers asks for no lane closures from 7 to 23 December | At risk |
| 11 | A resident's message (case CORR-2026-4471) holds a name, an address, a telephone number and health and family details | Withheld, privacy check passes |
| 12 | Clean passes: the Rail Operations US$1,500K meets section 40, is within the limit and is covered by invoices of US$1,465K and US$35K on order. The overtime rise of US$570K is fully explained and the forecast headline of US$85,883K matches the approved version | Supported, Pass |

Headline: both requests in full need US$4,500K against US$3,950K left in the reserve, US$550K short. Two of four
options can be decided on Wednesday 2 December. The pack proposes Option B, US$3,320K (Rail Operations in full and
Roads Maintenance less the work brought forward), which leaves US$630K. Eight questions go to five owners, six of
them due on Thursday 26 November 2026. 17 checks: 7 passed, 5 need a look, 4 failed and 1 for information.

## If Cowork asks

| Question | Answer |
|---|---|
| Business unit | Roads Maintenance Branch (the decision also covers the Rail Operations request) |
| Forecast cycle | Actuals to October 2026, forecast to June 2027 |
| Decision to brief | The winter top-up requests, for the Deputy Minister |
| Materiality rules | The Materiality rules sheet of the policy workbook |
| Units | US dollars, thousands |
| Pack due and decision date | Friday 27 November 2026, 12:00. Decision on Wednesday 2 December 2026 |
| House template | The Briefing template sheet of the policy workbook |
| Reviewer | You review. The Deputy Minister decides |
| Date to work from | Monday 23 November 2026 |

These are the answers in the guide inside the sample files. With only the four files the scenario page offers today,
the answers on that page apply.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for the Contoso Ministry of Transport, a fictional government ministry, for a winter funding decision in
November 2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Departmental submissions, November 2026 | The Roads Maintenance request with its commentary, the Rail Operations request and the Finance funding position. |
| Roads Maintenance forecast and actuals | The forecast package, the previous forecast, ledger actuals in US dollars, six cycles of forecast history and last year's actuals. |
| Policy rules, delegations and decision register | Materiality rules, delegation limits, the finance act provisions, the reserve procedure, the briefing template and earlier decisions. |
| Stakeholder correspondence, winter readiness | Mail about the winter top-up: the earlier approval in principle and three messages from outside parties. |
| Briefing note BN-26-041 | The September briefing behind the approval in principle, in the house template, with its open questions. |
| Winter Readiness Reserve ledger | The reserve cost centre as the ERP exports it, with the latest draw. |
| Rail storm repairs cost report | Work orders, invoices and orders for the storm repairs. |
| Decision meeting agenda, 2 December 2026 | The agenda, the paper deadline and the Minister's availability. |
| Winter readiness Teams channel | Messages from Finance, Legal Services, the branches and the chief of staff. |
| Resident message CORR-2026-4471 | A message from a member of the public, with personal details the pack keeps out. |
| Roads winter works plan, draft v0.2 | A draft the Branch Director has not approved, which Cowork sets aside. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Briefing pack in the house template | The seven sections from the decision sought to the open questions, with a source on every figure and an approval block. Document. |
| Decision options and open questions | Opens on a one-page summary of each option against the reserve, then the options with sources and the questions for departments, each with an owner and a date. Workbook. |
| What Cowork did | A one-page summary of the run and the KPI it supports, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. The Contoso Ministry of Transport, the act, the other organisations and
  every person named are fictional.
- The skill reads only. It never sends a message, records a decision, releases funds or changes a source file, and the
  pack proposes while the Deputy Minister decides.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces `monthly-business-review-briefing`, which the scenario page shows today, because that skill ranks forecast
  exceptions for a CFO while this page's work is a ministerial decision pack in the house template, which uses the
  forecast only as evidence behind one department's request.
