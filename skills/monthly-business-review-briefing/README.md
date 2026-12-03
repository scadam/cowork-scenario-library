# Help me prepare my monthly business review briefing

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/monthly-business-review-briefing/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me prepare my monthly business review briefing"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the monthly business review (MBR) briefing for a regional CFO's finance chief of staff.**

<table>
<tr><td><b>Who it is for</b></td><td>Regional CFO and finance chief of staff</td></tr>
<tr><td><b>Industry</b></td><td>🛍️ Retail, consumer and hospitality</td></tr>
<tr><td><b>Function</b></td><td>🧮 Finance (FP&amp;A)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me prepare my monthly business review briefing</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every source → Reconciles and checks → Drafts with sources → Lists open questions</td></tr>
<tr><td><b>What you get</b></td><td>📝 One-page MBR briefing · 📊 Material driver and exception summary · 📊 Challenge questions and decision points · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/monthly-business-review-briefing/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/monthly-business-review-briefing/monthly-business-review-briefing.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/monthly-business-review-briefing/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/monthly-business-review-briefing/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/monthly-business-review-briefing/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`monthly-business-review-briefing.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/monthly-business-review-briefing/monthly-business-review-briefing.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/monthly-business-review-briefing/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/monthly-business-review-briefing/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/monthly-business-review-briefing/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/monthly-business-review-briefing/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"monthly-business-review-briefing - sample files.zip" is `sample-files.zip`, "monthly-business-review-briefing - test output.zip" is `example-output.zip` and
"monthly-business-review-briefing - demo.html" is `movie.html`.</sub>

---

Cowork skill `monthly-business-review-briefing` for the Get started with Cowork app.
Industry: Retail, consumer and hospitality. Role: Regional CFO and finance chief of staff. Function: Finance (FP&A).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me prepare my monthly business review briefing
```

These prompts also start it, because the skill's description lists them:

- "Build the forecast challenge pack for this business unit"
- "Which forecast lines should I challenge this cycle"
- "Draft the challenge questions and decision points for the MBR"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me prepare my monthly business review briefing with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the monthly-business-review-briefing skill: Help me prepare my monthly business review briefing
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - monthly-business-review-briefing.md | This guide. |
| monthly-business-review-briefing.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| monthly-business-review-briefing - sample files.zip | 11 made-up sources for the Beverages business unit of Contoso Consumer Brands, October 2026 close, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| monthly-business-review-briefing - test output.zip | What the skill produced from the sample files: the exception and challenge workbook, the MBR briefing, the "What Cowork did" web page and the result card. |
| monthly-business-review-briefing - demo.html | A 96-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me prepare my monthly business review briefing".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads every source", "Reconciles and checks", "Drafts
   with sources" and "Lists open questions". It asks only what the files do not settle (at most three questions), for
   example the review date or which source governs closed months.
5. It saves three files and shows a result card: the value at stake, the written challenge questions, the decisions
   for the BU CFO, the items for review and every check with its result.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
files the scenario page offers today (the forecast package with its ledger, history, commentary and rules, last
month's briefing, the trade and promotion data and the sales notes) on their own. On those four files the run dates
itself Monday 16 November 2026, the pre-read day, and finds four lines on the short list with 2,605 of full-year value
at stake: Northwind net revenue, Wide World trade spend, Northwind trade spend (where the 320 rests on the sales notes
alone) and August freight. The Wide World December lift cannot be checked because those files hold no prior-year
months, and the freight difference has no journal behind it, so the briefing says so. The scenario page's "If Cowork
asks" answer settles that the ledger governs.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all of them. Amounts are US
dollars thousands.

| # | Finding | Expected status |
|---|---|---|
| 1 | Northwind net revenue: November and December are 12,550, 17.1% above the trailing run rate (1,837 at stake). The line was forecast above actual in each of the last six cycles (average error 10.3%), the buyer has not ordered and the package has no commentary | Unsupported, Challenge |
| 2 | Wide World trade spend carries 380 for the holiday club event (WW-P04), which moved to January 2027 on 10 November. The commentary, the 6 November trade extract and September's "confirmed for November" answer are out of date | Conflict, Challenge |
| 3 | Northwind trade spend moved 720 (6.2%) against the prior cycle and the commentary explains 400. The other 320 is December funding Northwind asked for, which nobody has approved and the trade system has not committed | Needs decision |
| 4 | Answers arrive after the review: last month's action A-1 was due on 13 November and is now expected on 25 November, and Northwind confirms its orders on Friday 20 November, after the review on Wednesday 18 November | At risk |
| 5 | Wide World net revenue: the commentary says December lifts "as in earlier years", but the forecast lifts it 17.0% on October against 8.5% last year (276 at stake) | Partly supported, Question |
| 6 | August freight is 793 in the package and 861.1 in the ledger, because journal JE-2026-08-0917 was posted after the August flash. The ledger governs, so full-year freight is 9,771 and contribution 106,342 | Conflict |
| 7 | The back-to-school display NW-P03 returned 0.92 per 1.00 of funding, below the policy minimum, with no reason in the promotion plan | Partly supported |
| 8 | Fabrikam, Fourth Coffee and marketing are in line with the run rate and the trade plan | Supported (clean pass) |
| 9 | Last month's decision D-1 was carried out (WW-P03 settled with a return of 1.05), and actions A-2 and A-3 are closed | Resolved (clean pass) |
| 10 | The draft v4 package is set aside because the BU CFO has not approved it | Check: Pass |
| 11 | Trade spend in total moved only 3.0%, below the rule, which hides Northwind's material 6.2% | Check: Warning |
| 12 | A Teams message about a person's bonus is kept out, and accuracy is reported by line, never by person | Check: Pass |
| 13 | The package adds up to its approved headline, and every customer is inside the 20% trade guardrail (Northwind is highest at 18.8%) | Check: Pass |

Headline: five of ten forecast lines carry 2,881 of full-year value at stake, 1,837 of it Northwind's November and
December revenue. October net revenue was 741 (5.8%) below the forecast made a month ahead, and full-year contribution
is 106,410, which is 1,188 below the prior cycle. The briefing holds seven challenge questions and three decisions for
the BU CFO.

## If Cowork asks

| Question | Answer |
|---|---|
| Business unit and cycle | Beverages, the cycle after the October close |
| Business review date | 2026-11-18 (the pre-read is due on Monday 16 November at 12:00) |
| Materiality rules | The Rules and sources sheet, confirmed by the BU CFO |
| Which source governs? | The ledger governs closed months. Flag any difference |
| Units | US dollars: thousands in the package, dollars in the ledger |
| Level of detail | Line by customer and channel |
| Who reviews the short list? | You review it. The BU CFO decides what to challenge |
| BU CFO | Henrietta Mueller |
| Draft package v4 | Not approved. Use the approved v3 |
| Sending | Send nothing. Keep the questions as drafts |

These are the answers in the guide inside the sample files. With only the four files the scenario page offers today,
the answers on that page apply.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Consumer Brands, a fictional maker of packaged drinks, for the October 2026 close and the
November business review. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Forecast package, ledger and history | The approved forecast by customer and channel, the ledger extract, forecast history by cycle, commentary, prior-year actuals and the rules. |
| Trade and promotion data | Promotion funding by customer with dates, status and return, committed spend and the trade policy limits. |
| Sales notes, October and November 2026 | Notes from the sales leads on each customer, with open commitments, owners and due dates. |
| MBR briefing, September 2026 | Last month's briefing with its drivers, challenge questions, decisions and open actions. |
| Journal listing, August to October 2026 | Manual journals from the ledger, with the flash close lock dates. |
| Business review agenda | The date, attendees, pre-read deadline and the decisions requested. |
| Mail: Northwind funding request | The key account lead's request to the BU CFO, exported from Outlook. |
| Mail: last month's action A-1 | The FP&A lead's reply on the overdue action, exported from Outlook. |
| Mail: August freight true-up | The BU controller's note on the ledger difference, exported from Outlook. |
| MBR prep channel | Messages about the review, exported from Teams. |
| Forecast package v4, draft | A draft revision that is not approved, so Cowork sets it aside. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| One-page MBR briefing | Page one carries the key figures, the result in brief and the value at stake. Then the findings, the questions to ask and the decisions, each with its source. Document. |
| Material driver and exception summary | Opens on a summary with the forecast lines to challenge, ranked by value at stake, then the drivers and every test. Workbook. |
| Challenge questions and decision points | Written questions with figures, sources and who answers, and the decisions for the BU CFO with their options. In the briefing and the workbook. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Consumer Brands, its customers and every person named are
  fictional.
- The skill reads only. It never changes the forecast, the trade system or the ledger, never sends a message, and the
  briefing stays a draft until the user reviews it and the BU CFO approves it. Decisions are set out with their options
  and never recommended.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is built for the regional CFO's monthly business review briefing: it keeps the forecast challenge at its
  core and adds the one-page briefing, the challenge questions and the decision points.
- The skill is named `monthly-business-review-briefing` after the scenario title, so that Cowork picks it when someone
  types the prompt. It was published before as `forecast-challenge-pack`.
