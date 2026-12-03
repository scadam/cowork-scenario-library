# Help me align our offerings with the demand in our account pipeline

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/offering-and-pipeline-alignment/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me align our offerings with the demand in our account pipeline"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the quarterly practice-to-pipeline alignment review for a client account lead and practice lead.**

<table>
<tr><td><b>Who it is for</b></td><td>Client account lead and practice lead</td></tr>
<tr><td><b>Industry</b></td><td>💻 Technology and IT services</td></tr>
<tr><td><b>Function</b></td><td>🤝 Sales and practice management</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me align our offerings with the demand in our account pipeline</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the pipeline → Matches the offerings → Flags the gaps → Drafts recommendations</td></tr>
<tr><td><b>What you get</b></td><td>📊 Alignment workbook · 📝 Practice-to-pipeline alignment report · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/offering-and-pipeline-alignment/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/offering-and-pipeline-alignment/offering-and-pipeline-alignment.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/offering-and-pipeline-alignment/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/offering-and-pipeline-alignment/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/offering-and-pipeline-alignment/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`offering-and-pipeline-alignment.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/offering-and-pipeline-alignment/offering-and-pipeline-alignment.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/offering-and-pipeline-alignment/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/offering-and-pipeline-alignment/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/offering-and-pipeline-alignment/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/offering-and-pipeline-alignment/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"offering-and-pipeline-alignment - sample files.zip" is `sample-files.zip`, "offering-and-pipeline-alignment - test output.zip" is `example-output.zip` and
"offering-and-pipeline-alignment - demo.html" is `movie.html`.</sub>

---

Cowork skill `offering-and-pipeline-alignment` for the Get started with Cowork app.
Industry: Technology and IT services. Role: Client account lead and practice lead. Function: Sales and practice
management.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me align our offerings with the demand in our account pipeline
```

These prompts also start it, because the skill's description lists them:

- "Align my practice pipeline with our accounts"
- "Where is client demand this quarter, and are we building for it"
- "Which offerings should we build next"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me align our offerings with the demand in our account pipeline with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the offering-and-pipeline-alignment skill: Help me align our offerings with the demand in our account pipeline
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - offering-and-pipeline-alignment.md | This guide. |
| offering-and-pipeline-alignment.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| offering-and-pipeline-alignment - sample files.zip | 11 made-up sources for the fourth-quarter 2026 review of the Data and AI practice of Contoso Digital Services, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| offering-and-pipeline-alignment - test output.zip | What the skill produced from the sample files: the alignment workbook, the alignment report, the "What Cowork did" web page and the result card. |
| offering-and-pipeline-alignment - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me align our offerings with the demand in our account pipeline".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads the pipeline", "Matches the offerings", "Flags
   the gaps" and "Drafts recommendations". The scripts reconcile the CRM export to its header, map every open deal to
   one demand theme, call each theme by the coverage thresholds and check the platform signals, account plans and
   investment requests. Cowork writes the explanations, the board summary and the drafts, and a check holds them to
   the evidence.
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
files the scenario page offers today (the CRM pipeline export, the offering catalog and review references, the client
plans and the win and loss notes) on their own. The catalog workbook's Commission sheet settles the review period,
the board date, the population and the cutoff, so no extra question is needed. On those four files the result is the
same pipeline (46 opportunities worth US$18.16M in 8 themes) with 10 items for review: the contact-centre gap,
document intelligence at risk, four plans missing offerings, two plans out of date, the governance and forecasting
offerings partly covered, the knowledge search decision, the two excluded records, two offerings with no demand and
the two covered themes. The investment requests, the CRM tag conflict, the unsupported reference claim and the privacy
guard need the richer sample set.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all of them.

| # | Finding | Expected status |
|---|---|---|
| 1 | Contact-centre agent assist has 7 open opportunities at 5 clients worth US$2.78M (US$850K weighted) and no offering. It grew from 2 opportunities at the last review, Margie's Travel was lost for want of an offering, and request INV-26-11 asks US$180K to build one on the generally available agent service | Gap |
| 2 | The CRM offering field tags 4 of those deals (US$1.66M) to OFF-01 Agentic service desk, so the CRM's own offering report credits OFF-01 with US$4.89M and shows no gap | Conflict |
| 3 | OFF-03 Document intelligence depends on the legacy document-processing API, which retires on 30 September 2027, within 12 months of the board on 10 December 2026. The platform alliance architect's mail adds that new deployments stop on 31 March 2027. Six open deals worth US$2.04M rely on it | At risk |
| 4 | Request INV-26-12 asks US$60K to extend OFF-03 on the retiring API, which it states as generally available | Redirect |
| 5 | OFF-06 Employee knowledge search is in build, and its clients need enterprise connectors that are only in preview. Relecloud was lost on this last quarter and request INV-26-13 builds on them | Needs decision |
| 6 | A Teams message says VanArsdel is OFF-04's first reference, but the catalog shows none and VanArsdel has only Qualify-stage opportunities | Unsupported |
| 7 | AI governance demand (5 deals, US$1.19M) runs ahead of OFF-05, which is in build with no price, while the Woodgrove Bank deal closes on 16 December 2026 | Partly covered |
| 8 | Request INV-26-15 asks US$50K for cloud cost optimization with no open demand, and OFF-08 has no open opportunity although three plans list it | No demand |
| 9 | Four account plans miss offerings in play: Northwind Traders (OFF-01 at Commit, US$720K), Adventure Works (OFF-01 at Negotiate, US$580K), Fabrikam (OFF-06) and Woodgrove Bank (the contact-centre need) | Gap |
| 10 | The Tailspin Toys plan (351 days) and the Adventure Works plan (73 days) are older than the 60-day rule. The Adventure Works lead is away until 11 January 2027, and the pack gives no reason for the absence | Out of date |
| 11 | OPP-26-0305 changed after the cutoff and OPP-26-0417 has no amount: 4.2% of records and 2.7% of value, within the 5% stop threshold | Excluded |
| 12 | The 13 November trial export (North America only) and the draft request INV-26-16 are set aside, and the platform signals were retrieved 24 days before the board against a 14-day rule | Set aside, Warning |
| 13 | Data platform modernization (US$6.27M) and the agentic service desk (US$3.23M) are covered by ready offerings, the export reconciles to its CRM header (48 records, US$18.67M, every stage total) and the board summary names no client | Covered, Pass |

Headline: client demand of US$18.16M (US$7.13M weighted) at 17 clients sits in 8 themes, and 64.7% of the weighted
pipeline has a ready offering. Of the 4 investment requests that build on a platform, 2 use a current one as
submitted and 3 would with the proposed redirect.

## If Cowork asks

| Question | Answer |
|---|---|
| Review period | Fourth quarter of 2026, October to December |
| Board date | Thursday 10 December 2026 |
| Authorized population | Data and AI practice, North America and Europe, open stages |
| Pipeline cutoff | Friday 20 November 2026 |
| Output location | The review folder for the practice and quarter |
| Credit limit | The limit in the Commission sheet of the catalog workbook |
| Who confirms the findings? | The practice analyst, then the platform alliance architect for At risk calls |
| Client names on slides | Keep client names and deal terms off the slides |
| Who prepares and who decides? | You prepare it as the client account lead and practice lead. Diego Siciliani, Market unit lead, chairs the investment board and decides. |

These are the answers in the guide inside the sample files. With only the four files the scenario page offers today,
the answers on that page apply, and the Commission sheet of the catalog workbook already holds them.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Digital Services, a fictional IT services firm, for the fourth quarter of 2026. It is safe to
use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| CRM pipeline export, 23 November 2026 | Open opportunities with stage, amount, close date, stage history, deal notes and the seller's offering field, and the CRM report header with the record count and totals. |
| Offering catalog and review references | The offerings with stage, readiness evidence and platform dependencies, the lens taxonomy, coverage thresholds, a platform signals log, the prior review mappings and the commission. |
| Client plans, fourth quarter 2026 | Plans for five clients: goals, offerings in the plan, open actions and the date each plan was last updated. |
| Win and loss notes, third quarter | Notes on eight closed deals: what the client chose and why, written by the account leads. |
| Offering investment requests, Q4 2026 | The requests to the investment board, with estimate, platform, stated demand and status. |
| Alignment review, third quarter of 2026 | Last quarter's approved review: themes, calls, board decisions and open actions. |
| Account planning and offering review standard | The house rules for plans, exports, board material and investment requests. |
| Commission from the offering development lead | The Outlook message that commissions the review. |
| Platform alliance architect on the legacy API | The Outlook message that confirms the retirement dates. |
| Practice leads channel, 16 to 20 November | Messages from the practice leads' channel, exported from Teams. |
| CRM pipeline export, 13 November 2026 (trial run) | An earlier trial export that should not be used. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Alignment workbook | Opens on a one-page summary with the demand picture and the coverage call for each theme, then an offering recommendation for every opportunity, the account plan updates, the requests and every check. Workbook. |
| Practice-to-pipeline alignment report | Where demand sits, a board summary with no client names or deal terms, the decisions for the investment board, the recommendations and the account plan updates, with sources, drafts and an approval block. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Digital Services, its clients and every person named are
  fictional.
- The skill reads only. It never sends a message, changes a CRM record, an account plan, the catalog or a request,
  and the pack stays a draft until the practice analyst and the platform alliance architect confirm it and the market
  unit lead decides.
- The scenario page names a document as the main output, so the review is a Word report whose board summary can go on
  the slides as it is, rather than a separate deck. Platform changes come from the signals log and the alliance
  architect's mail that the practice already keeps, and the skill does not search the public web unless the user asks.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `offering-and-pipeline-alignment` after the scenario title, so that Cowork picks it when someone
  types the prompt. It was published before as `offering-investment-pack`.
