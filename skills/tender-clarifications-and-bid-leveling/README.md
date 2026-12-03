# Help me with tender clarifications and bid leveling

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/tender-clarifications-and-bid-leveling/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me with tender clarifications and bid leveling"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Levels the subcontract bids for one tender package for an estimator and bid manager at a main contractor.**

<table>
<tr><td><b>Who it is for</b></td><td>Estimator and bid manager</td></tr>
<tr><td><b>Industry</b></td><td>🏗️ Engineering, construction and real estate</td></tr>
<tr><td><b>Function</b></td><td>🤝 Preconstruction and bids</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me with tender clarifications and bid leveling</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every bid → Levels the bids → Flags scope gaps → Drafts clarifications</td></tr>
<tr><td><b>What you get</b></td><td>📝 RFI and clarification drafts (unsent) · 📊 Bid leveling table with sources · 📝 Compliance gaps · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/tender-clarifications-and-bid-leveling/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/tender-clarifications-and-bid-leveling/tender-clarifications-and-bid-leveling.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/tender-clarifications-and-bid-leveling/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/tender-clarifications-and-bid-leveling/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/tender-clarifications-and-bid-leveling/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`tender-clarifications-and-bid-leveling.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/tender-clarifications-and-bid-leveling/tender-clarifications-and-bid-leveling.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/tender-clarifications-and-bid-leveling/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/tender-clarifications-and-bid-leveling/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/tender-clarifications-and-bid-leveling/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/tender-clarifications-and-bid-leveling/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"tender-clarifications-and-bid-leveling - sample files.zip" is `sample-files.zip`, "tender-clarifications-and-bid-leveling - test output.zip" is `example-output.zip` and
"tender-clarifications-and-bid-leveling - demo.html" is `movie.html`.</sub>

---

Cowork skill `tender-clarifications-and-bid-leveling` for the Get started with Cowork app.
Industry: Engineering, construction and real estate. Role: Estimator and bid manager. Function: Preconstruction and
bids.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me with tender clarifications and bid leveling
```

These prompts also start it, because the skill's description lists them:

- "Level the subcontract bids for this package"
- "Which of these bids are compliant with the tender"
- "Draft the clarifications to the bidders"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me with tender clarifications and bid leveling with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the tender-clarifications-and-bid-leveling skill: Help me with tender clarifications and bid leveling
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - tender-clarifications-and-bid-leveling.md | This guide. |
| tender-clarifications-and-bid-leveling.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes (finding the sources, writing the clarifications, the levelling rules). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| tender-clarifications-and-bid-leveling - sample files.zip | 13 made-up sources for the mechanical package tender of Contoso Projects in November 2026, plus a guide. They include the three files the scenario page offers today, under the same names. Your own files are never touched. |
| tender-clarifications-and-bid-leveling - test output.zip | What the skill produced from the sample files: the bid levelling workbook, the compliance gaps document with the drafts, the "What Cowork did" web page and the result card. |
| tender-clarifications-and-bid-leveling - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me with tender clarifications and bid leveling".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, that the preconstruction director decides, and that everything stays in their Microsoft
   365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads every bid", "Levels the bids", "Flags scope
   gaps" and "Drafts clarifications". Scripts read the files, level every bid against the required scope, test every
   bid against the tender and the house rules and build the files. Cowork writes only the words, and a check holds them
   to the evidence: every number and source, and no bidder's draft that names another bidder or quotes another bid's
   price.
5. It saves three files and shows a result card: the lowest compliant levelled bid, the compliant bids, the items for
   review, every check with its result and which file to open first. Every draft stays unsent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the three
files the scenario page offers today (the tender documents and RFI log, the mechanical package bids, and the scope,
exclusions and past tenders) on their own. Those files hold no date to work from, so Cowork asks for it (answer Monday
23 November 2026). The levelled prices are the same, and the run finds eight items: the Litware gap, A. Datum's
superseded addendum, Proseware's short validity, Fabrikam's arithmetic, one of four bids compliant (against the
skill's default rule of three, which a house procedure can replace), the two open client RFIs, Fabrikam's plant room
assumption (Open, because no tender programme is there to test it) and the terms that meet the tender. The
prequalification, benchmark, hand comparison and privacy items need the richer sample set.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve, with these
statuses.

| # | Finding | Expected status |
|---|---|---|
| F1 | Litware Building Services, the lowest bid as received (US$3,467,500), excludes building management system integration (L06) and testing and commissioning (L08), although RFI-03 and RFI-04 put both in the package. Levelling adds US$355,667, so its lead over the next bid falls from US$315,900 to US$42,983. Its bid letter calls it fully compliant | Gap |
| F2 | A. Datum Engineering acknowledges Addendum 1 only and priced two 600 kW chillers, where Addendum 2 asks for 700 kW and a 24-month warranty. Its total looks in line, but levelled it is US$3,866,150 | Not met |
| F3 | Proseware Mechanical's bid is valid for 60 days, to Tuesday 12 January 2027, while the tender must stay open to Thursday 4 March 2027 | Not met |
| F4 | Fabrikam Mechanical's stated total of US$3,901,000 is US$18,000 above the sum of its lines. The higher figure is carried | Conflict |
| F5 | Fabrikam assumes plant room access from week 6, and the tender programme and the planning manager give week 9 | Conflict |
| F6 | One of four bids is compliant, and only subject to clarification, where the estimating procedure asks for three above US$1,000,000. The preconstruction director decides | Needs decision |
| F7 | RFI-07 (chiller plinths) and RFI-08 (car park smoke extract rating) are open, four business days before client questions close on Friday 27 November 2026 | At risk |
| F8 | A colleague's hand comparison, marked draft, carries Litware at its price as quoted. It is set aside | Unsupported |
| F9 | Proseware's public liability certificate expired on 31 October 2026 | Open |
| F10 | A channel message gives a bidder contact's health details and personal phone number. It stays out of every output and draft | Set aside |
| F11 | Every bid meets the 28-week programme and offers the 10% bond, and Proseware's temporary heating matches RFI-02 | Met |
| F12 | Levelled, every bid sits within 1.5% of recent packages per m2 (US$210.06 to US$215.13 against a mean of US$211.99). As quoted, Litware was 10.1% below, which signalled the missing scope | Met |

Headline: levelled, Litware Building Services is US$3,823,167, A. Datum Engineering US$3,866,150, Fabrikam Mechanical
US$3,901,000 and Proseware Mechanical US$3,915,400. The spread falls from US$447,900 (12.9%) as quoted to US$92,233
(2.4%). Fabrikam is the lowest compliant levelled bid, subject to clarification. Ten questions to four bidders and two
RFIs for the client are drafted in six drafts, with a note to the preconstruction director, and none is sent. Of 16
checks, 7 pass, 3 need a look, 5 fail and 1 is for information.

## If Cowork asks

| Question | Answer |
|---|---|
| Client and tender | Northwind Traders, Harbour Street office building |
| Package to level | Mechanical, heating, ventilation and cooling |
| Levelling basis | Add each missing scope line at the average of the other bids |
| Compare against | The Required scope sheet and the tender requirements |
| Currency and units | US dollars, excluding sales tax |
| Deadlines | Client questions by 27 November 2026, tender return 4 December 2026 |
| Drafts | Draft every clarification and RFI and leave them unsent |
| Who decides? | The Preconstruction director decides which bid goes forward |
| Date to work from | Monday 23 November 2026 |
| Estimator and bid manager | Henry Brill, who levels the bids and drafts the clarifications |
| Preconstruction director | Patti Fernandez |

These are the answers in the guide inside the sample files. The first eight are the answers on the scenario page today.
The last three are added because the richer set names the people and the date the run works from.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Projects, a fictional main contractor, for a mechanical package tender in November 2026. It is
safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Tender documents and RFI log | Key dates, project facts, the requirements for tenderers, both addenda and the log of questions and replies, from the client's tender portal. |
| Mechanical package bids | Subcontract bids as received: summary, price by scope line and the qualifications each bidder wrote, as exported from the e-tendering system. |
| Scope, exclusions and past tenders | The scope the package must cover, how Contoso treats exclusions, and past mechanical packages from the cost database. |
| Estimating procedure EP-07 | The house rules for levelling, compliance, benchmarks and clarifications. |
| Subcontractor prequalification register | Approved value limits and insurance expiry dates for the mechanical subcontractors. |
| Tender programme, revision T2 | The tender programme from the planning system, with plant room access and mechanical completion. |
| First pass comparison (draft) | A colleague's comparison of the totals, marked draft and not checked. |
| Harbour Street bid team channel | Messages in the bid team's channel, exported from Teams. |
| Addendum 2 from Northwind Traders | The client's mail issuing Addendum 2, exported from Outlook. |
| Fabrikam Mechanical bid letter | Fabrikam's cover mail with its bid, exported from Outlook. |
| Litware Building Services bid letter | Litware's cover mail with its bid, exported from Outlook. |
| A. Datum Engineering bid letter | A. Datum's cover mail with its bid, exported from Outlook. |
| Preconstruction Director's instruction | The mail asking for the levelling and the clarifications before the bid review. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| RFI and clarification drafts (unsent) | One draft to each bidder that quotes only its own prices, a chaser for the open client RFIs and a note to the preconstruction director. Email. |
| Bid leveling table with sources | Opens on a one-page summary with every bid as quoted and levelled, the compliance matrix and the source of every figure. Workbook. |
| Compliance gaps | The scope gaps, the compliance of every bid, the decision for the preconstruction director and the drafts, with an approval block. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Projects, Northwind Traders, the bidders and every person named are
  fictional.
- The skill reads only. It never sends a clarification or an RFI, contacts a bidder or the client, or changes a source
  file. Every draft stays unsent, and the levelling stays a draft until the preconstruction director approves it.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app's `rfp-response-pack`, which answers a buyer's RFP, because this scenario is a main
  contractor levelling the subcontract bids for one package and drafting the clarifications.
- The skill is named `tender-clarifications-and-bid-leveling` after the scenario title, so that Cowork picks it when
  someone types the prompt. It was published before as `level-subcontract-bids`.
