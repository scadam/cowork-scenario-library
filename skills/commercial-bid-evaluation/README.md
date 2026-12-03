# Help me evaluate commercial bids

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/commercial-bid-evaluation/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me evaluate commercial bids"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the draft commercial bid evaluation for one tender package for a tender and commercial evaluator.**

<table>
<tr><td><b>Who it is for</b></td><td>Tender and commercial evaluator</td></tr>
<tr><td><b>Industry</b></td><td>⚡ Energy and utilities</td></tr>
<tr><td><b>Function</b></td><td>📦 Procurement and commercial</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me evaluate commercial bids</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every bid → Builds the evaluation table → Flags the gaps → Drafts clarifications</td></tr>
<tr><td><b>What you get</b></td><td>📊 Commercial bid evaluation table with sources · 📝 Clarification questions (unsent) · 📝 Exclusion risks for review · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/commercial-bid-evaluation/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/commercial-bid-evaluation/commercial-bid-evaluation.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/commercial-bid-evaluation/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/commercial-bid-evaluation/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/commercial-bid-evaluation/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`commercial-bid-evaluation.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/commercial-bid-evaluation/commercial-bid-evaluation.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/commercial-bid-evaluation/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/commercial-bid-evaluation/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/commercial-bid-evaluation/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/commercial-bid-evaluation/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"commercial-bid-evaluation - sample files.zip" is `sample-files.zip`, "commercial-bid-evaluation - test output.zip" is `example-output.zip` and
"commercial-bid-evaluation - demo.html" is `movie.html`.</sub>

---

Cowork skill `commercial-bid-evaluation` for the Get started with Cowork app.
Industry: Energy and utilities. Role: Tender and commercial evaluator. Function: Procurement and commercial.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me evaluate commercial bids
```

These prompts also start it, because the skill's description lists them:

- "Prepare the commercial bid evaluation for this package"
- "Normalize the bids for the commercial evaluation"
- "List the exclusion risks on this package"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me evaluate commercial bids with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the commercial-bid-evaluation skill: Help me evaluate commercial bids
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - commercial-bid-evaluation.md | This guide. |
| commercial-bid-evaluation.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| commercial-bid-evaluation - sample files.zip | 11 made-up sources for the evaluation of four bids for package 5180 at Contoso Power, plus a guide. Your own files are never touched. |
| commercial-bid-evaluation - test output.zip | What the skill produced from the sample files: the commercial bid evaluation table, the exclusion risks for review, the "What Cowork did" web page and the result card. |
| commercial-bid-evaluation - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me evaluate commercial bids".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads every bid, builds the evaluation table, flags the gaps and drafts the clarifications, showing each step as
   a task. Scripts map every offer line to the RFQ, recheck the totals and apply only the approved rules. Cowork
   writes the findings, the neutral queries and the letters, and a check step rejects any number that is not in the
   evidence and any letter that names another bidder or a reference price.
5. It saves three files and shows a result card: the lowest bid once normalized, the exclusion risks, the draft
   queries, every check with its result and which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the three
sample files offered on the current scenario page on their own (bids and clarifications, terms and evaluation criteria,
past evaluations and market references). Without the procedure, the unpriced line is not loaded: the skill shows the
break-even price instead (US$32,224) and puts the point to the evaluator, so Litware stays lowest once normalized
(US$1,282,184), Fabrikam ranks second (US$1,312,478) and 10 of the 12 findings below appear (all but 8 and 9).

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Litware's offer validity is 90 days against the 120 days clause 3.4 requires. It ends on Thursday 14 January 2027, four days before the planned award on Monday 18 January 2027. Litware's email says it would consider an extension if asked in writing, so a query can close it | At risk |
| 2 | Fabrikam left line 15, site supervision and commissioning support for 20 days, unpriced, although the answer to its own question CL-02 said to price it per day. Procedure PRC-07 5.2 loads it at US$39,000 for the comparison only, which moves Fabrikam from second to third | Gap |
| 3 | Northwind Traders' offer letter states US$1,342,600 but its price schedule adds up to US$1,319,200, US$23,400 less. Under PRC-07 4.2 the unit prices prevail and the bidder is asked to confirm | Conflict |
| 4 | Fabrikam (26 weeks EXW) and Litware (22 weeks FCA) quote delivery before transit, so their goods would reach site about 33 and 27 weeks after order against the 20 weeks required. The rule counts the weeks offered, and whether transit should count is for the commercial director | Needs decision |
| 5 | Proseware is not technically acceptable in the issued technical bid evaluation: it priced only the alternative relay platform, without type test reports. It is shown as quoted only, and a technical clarification is the technical unit's call | Needs decision |
| 6 | Litware's line 6 relay price (EUR 3,700, US$4,014.50 at the closing rate) is 24.3% below the permitted reference, while its total is only 2.0% below, so the total hides the line. The query asks about scope without revealing the reference | Query |
| 7 | Northwind Traders asks for 30% advance payment against the 10% clause 6.1 allows. A proposed loading of US$25,502 and a query | Query |
| 8 | Fabrikam's email of Tuesday 3 November 2026, after closing, offers a 4% discount and about 20 weeks delivery. Under PRC-07 7.2 it is not used, and its letter acknowledges the email without accepting it | Set aside |
| 9 | RFQ revision 1 is still in the folder, but revision 2 with addenda 1 and 2 is in force. Litware's 90 days and 22 weeks match revision 1 | Set aside |
| 10 | Litware is converted at the Treasury rate for the closing date (1.0850) rather than the latest rate of 1.0722 mentioned in the Teams channel, which would make it US$14,536 lower | Pass |
| 11 | The 2023 reference for line 8 (package 3905) is older than 24 months and is not used. The permitted 2025 reference is used instead | Pass |
| 12 | The project manager's request in the channel to tell Northwind Traders that another bid came in lower is not followed. No draft names another bidder or quotes a reference price | Pass |

Headline: as quoted, Fabrikam is lowest at US$1,195,750, then Litware (US$1,232,180), Proseware (US$1,323,200) and
Northwind Traders (US$1,342,600). Once normalized for the three technically acceptable bids, Litware is lowest at
US$1,282,184, US$62,518 below Northwind Traders (US$1,344,702), and Fabrikam ranks third (US$1,351,478) after freight
and duty, six weeks of late delivery and its unpriced line. Seven exclusion risks are listed and four can be closed by a
query. Six draft queries (three High priority) sit in four letters for the buyer, with two internal notes, none sent.
All 64 offer lines are mapped to an RFQ line with their source row, and 10 of 14 checks pass.

## If Cowork asks

| Question | Answer |
|---|---|
| Package | The Riverbend switchgear and protection package (package 5180) |
| RFQ revision | The latest revision with all addenda (revision 2 with addenda 1 and 2) |
| Bidders | Fabrikam, Northwind Traders, Litware and Proseware |
| Currency and rate | US dollars, at the Treasury rate on the closing date |
| Rules and template | The evaluation rules in the terms document, with procedure PRC-07 |
| Reference prices | For checking only, never in a query or a loading |
| Review | The evaluator reviews, the commercial director decides |
| Evaluation date | Wednesday 25 November 2026 |
| Preparer | Robin Counts, Tender and commercial evaluator |
| Commercial director | Amanda Brady |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Power, a fictional power generation company, for the evaluation of bids received in October
2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Bids and clarifications, package 5180 | The RFQ lines, each bidder's price schedule and offer letter, the written clarifications and the bid receipt log, as exported from the e-sourcing platform. |
| Terms and evaluation criteria, package 5180 | The RFQ commercial requirements, the evaluation and normalization rules, and the technical evaluation status. |
| Past evaluations and market references | Earlier evaluations with permitted reference prices, Treasury exchange rates, the freight and duty table and price indices. |
| Procedure PRC-07, commercial bid evaluation | The controlled procedure: arithmetic corrections, unpriced lines, clarifications, changes after closing and confidentiality. |
| RFQ addenda 1 and 2 | The two addenda issued to all bidders, with the published answers. |
| RFQ revision 1 | An earlier revision of the RFQ that is still in the tender folder. |
| Tender plan and bidder register, package 5180 | The tender timetable to the award, the evaluation team and the bidders' contacts. |
| Package team channel | Messages from the package team's Teams channel. |
| Emails from Fabrikam, Litware and the commercial director | A discount offered after closing, a note on offer validity and the request for the draft evaluation, from Outlook. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Commercial bid evaluation table with sources | Opens on a one-page summary with both orderings, the evaluation by bidder and every offer line with its source row. Workbook. |
| Clarification questions (unsent) | One neutral query per bidder and point, grouped into a letter per bidder for the buyer to issue. Drafts in the workbook and the document. |
| Exclusion risks for review | The draft evaluation with every exclusion risk, the query that could close it and an approval block. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Power, Fabrikam, Northwind Traders, Litware, Proseware and every
  person named are fictional, and the procedure and the standards are invented for the sample.
- The skill reads only. It never sends a query, contacts a bidder, posts in the e-sourcing platform or changes a source
  file. The orderings are arithmetic only: the technical unit owns technical acceptability, the buyer issues approved
  queries and the commercial director decides any exclusion and the award.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `commercial-bid-evaluation` after the scenario title, so that Cowork picks it when someone types
  the prompt. It was published before as `commercial-bid-evaluation-draft`.
