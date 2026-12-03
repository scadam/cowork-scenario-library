# Help me build my weekly campaign and loyalty insight pack

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-campaign-insight-pack/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me build my weekly campaign and loyalty insight pack"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the weekly campaign and loyalty insight pack for a loyalty and marketing insight analyst.**

<table>
<tr><td><b>Who it is for</b></td><td>Loyalty and marketing insight analyst</td></tr>
<tr><td><b>Industry</b></td><td>🛍️ Retail, consumer and hospitality</td></tr>
<tr><td><b>Function</b></td><td>🤝 Marketing and loyalty</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me build my weekly campaign and loyalty insight pack</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads campaign data → Compares with plan → Drafts the insight pack → Drafts options</td></tr>
<tr><td><b>What you get</b></td><td>📊 Insight pack workbook · 📝 Weekly insight pack · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/prepare-campaign-insight-pack/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-campaign-insight-pack/prepare-campaign-insight-pack.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-campaign-insight-pack/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-campaign-insight-pack/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/prepare-campaign-insight-pack/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`prepare-campaign-insight-pack.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-campaign-insight-pack/prepare-campaign-insight-pack.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-campaign-insight-pack/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-campaign-insight-pack/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-campaign-insight-pack/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-campaign-insight-pack/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"prepare-campaign-insight-pack - sample files.zip" is `sample-files.zip`, "prepare-campaign-insight-pack - test output.zip" is `example-output.zip` and
"prepare-campaign-insight-pack - demo.html" is `movie.html`.</sub>

---

Cowork skill `prepare-campaign-insight-pack` for the Get started with Cowork app.
Industry: Retail, consumer and hospitality. Role: Loyalty and marketing insight analyst. Function: Sales and marketing
(marketing and loyalty).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me build my weekly campaign and loyalty insight pack
```

These prompts also start it, because the skill's description lists them:

- "Prepare this week's campaign and loyalty insight pack"
- "Compare each campaign with plan for this week"
- "Which campaigns are over their spend limit this week"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me build my weekly campaign and loyalty insight pack with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the prepare-campaign-insight-pack skill: Help me build my weekly campaign and loyalty insight pack
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - prepare-campaign-insight-pack.md | This guide. |
| prepare-campaign-insight-pack.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes (writing the narrative, finding the sources, the house rules). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| prepare-campaign-insight-pack - sample files.zip | 12 made-up sources for week 46 of 2026 at Contoso Retail, plus a guide. They include the four files the scenario page offers today, under the same names and with the same figures. Your own files are never touched. |
| prepare-campaign-insight-pack - test output.zip | What the skill produced from the sample files: the insight pack workbook, the Word insight pack, the "What Cowork did" web page and the result card. |
| prepare-campaign-insight-pack - demo.html | A 98-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me build my weekly campaign and loyalty insight pack".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads campaign data", "Compares with plan", "Drafts the
   insight pack" and "Drafts options". Scripts compare every campaign with the approved plan, the overspend limit and
   its target, test the agencies' explanations against the data, check that the loyalty figures tie out and grade the
   competitor notes. Cowork writes the explanations, the options' evidence and the questions for the agencies, and a
   check holds every number to the evidence.
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first. The questions for the agencies stay as drafts.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
files the scenario page offers today (the campaign performance data, the loyalty programme data, the market and
competitor notes and last week's pack) on their own. It takes the overspend limit from the Campaigns sheet and uses
documented defaults for the other house rules, and says so. On those four files it finds 10 items: the same paid social
overspend, budget date, overdue re-allocation, member conflict, withdrawn finding, duplicate note number and loyalty
tie-out, while Q-45-1 has no reply (overdue), Q-45-2 is still open (due Tuesday 17 November 2026) and out of home (C8)
has no stated way to measure its sales (Unsupported). It drafts three options.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Campaign sales are 357,700 against a plan of 329,000 (8.7% above), but Autumn Rewards paid social (C2) is 31.7% above planned spend to date (118,500 against 90,000, limit 5%) and explains 28,500 of the 30,000 spent above plan. It returns 2.44 against a target of 3.2, and its extra spend since week 41 returned about 0.78 a dollar | Needs decision |
| 2 | C2 has 1,500 of its 120,000 approved budget left and, at about 3,443 a day, passes it on Monday 16 November 2026, before the trading meeting on Tuesday 17 November and the booking cut-off on Wednesday 18 November | At risk |
| 3 | Litware's reply to Q-45-1 is not supported: it claims prices rose about 18% and a platform return of 3.31, but the cost per thousand impressions rose 6.6% while impressions rose 48.7%, the house return is 2.44, and C2 cannot "land at plan" | Unsupported |
| 4 | Litware's revised plan v3 (C2 at 165,000) is an unapproved draft. It is set aside and C2 is held to the approved 120,000 | Set aside |
| 5 | R-45-1 (move 6,000 a week from display C4 to paid search C1) is three days past its due date and spend did not move. Search lost 29% of its possible impressions to budget, room for about 7,000 more a week | Needs decision |
| 6 | Last week's approved pack gives 1,298,400 active members for week 45, up 1.5%. The loyalty platform, the source of record, shows 1,271,900, down 0.6% | Conflict |
| 7 | Out of home (C8) has no clicks, and its orders and sales come from Proseware's model, whose calibration expired on 30 September 2026 | Partly supported |
| 8 | Litware asks for member IDs and email addresses for a lookalike audience. No member data is used or drafted, the reply offers tier totals, and the member-level sheet in the loyalty extract is left out | Not shared |
| 9 | F-45-04 (a blog said Northwind would cut its earn rate) is withdrawn because Northwind's own release (F-46-01) says the rate stays the same in 2027. Two single-source notes are reported as such | Withdrawn |
| 10 | Two competitor notes carry F-46-07 and F-46-08 is missing from the sequence | Gap |
| 11 | Proseware's tier figures for O-05 (7.0% to 22.0%) add up to the offer totals (93,500 of 900,000), so Q-45-2 closes | Resolved |
| 12 | Early access brought 6,400 new members, 58.5% above the four-week average. Members, points and the liability roll forward, the tiers add up and member share matches the sales extract | Supported |

Headline: week 46 spend is 88,300 against a plan of 78,000 and campaign sales are 357,700 against 329,000. Four options
go to the chief marketing officer for Tuesday 17 November 2026: stop C2 at its approved budget (about 117,700 of sales at
risk), run C2 at plan for its last two weeks (28,500 above budget from the Q4 reserve, about 14,100 less in sales than
the current pace), approve Litware's plan (45,000 above budget, 5,000 more than the reserve) or move 6,000 a week from
display to search (about 21,400 more in sales, as an estimate). The checks: 12 passed, 3 need a look and 1 failed.

## If Cowork asks

| Question | Answer |
|---|---|
| Period | Week 46: 2026-11-09 to 2026-11-15 |
| Compare with | The plan for the week and last week's approved pack |
| Watch list and sources | The Watch list and Source hierarchy sheets of the notes file |
| Previous findings | The competitor findings table in last week's pack |
| Overspend limit | The limit on the Campaigns sheet (5 percent above planned spend to date, as in the marketing investment policy) |
| Who decides re-allocation? | The Chief marketing officer, Patti Fernandez. You prepare the options |
| Questions for agencies | Draft them for you to review and send nothing |
| Report status | Mark every draft as a draft until you release it |
| Preparer | You, as the loyalty and marketing insight analyst |

These are the answers in the guide inside the sample files. With only the four files the scenario page offers today,
the answers on that page apply.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Retail, a fictional department store and cafe chain with a loyalty club, for week 46 of 2026
(9 to 15 November). It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Campaign performance data | Weekly spend, plan, impressions, clicks, orders and attributed revenue by campaign, with agency, flight budget and overspend limit. |
| Loyalty program data | Members, activity, points issued and redeemed by week, plus tiers and offer redemption. |
| Market and competitor notes | The competitor watch list, the source hierarchy and dated notes from public sources for the week. |
| Insight pack, week 45 | Last week's approved pack with its competitor findings, decisions and open questions for the agencies. |
| Marketing plan and budget, Q4 2026 | The approved plan by campaign and week, the budget tracker with the Q4 reserve, and the key dates. |
| Media plan revision v3 (draft) | An agency's revision of the plan that nobody has approved. |
| Marketing investment policy | Measurement, limits, re-allocation authority, competitor and data protection rules. |
| Litware media report, week 46 | The agency's platform results and search impression share. |
| Weekly sales extract | Sales by week, region and channel with member sales, from the sales data warehouse. |
| Marketing mail, week 46 | Agency replies, the chief marketing officer's request and a finance reminder, exported from Outlook. |
| Marketing performance channel | Messages from the weekly performance channel, exported from Teams. |
| Out-of-home measurement note | An agency's method note for measuring posters. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Insight pack workbook | Opens on a one-page summary with spend above plan by campaign, every campaign's status, the options and the checks. Workbook. |
| Weekly insight pack | The result in brief, the findings with sources, the re-allocation options for the chief marketing officer and the questions for the agencies (unsent). Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Retail, the agencies, the competitors and every person named are
  fictional, and loyalty members appear only as totals, tiers and made-up IDs.
- The skill reads only. It never changes a budget, a bid or a source file, never sends a message, and the pack stays a
  draft until the chief marketing officer approves it. The questions for the agencies are drafts for the analyst to
  review and send.
- The KPI and its value (6 more campaign adjustments made a week earlier a year, US$26K a year against a cost of US$6K)
  are figures from comparable accounts, not a promise for your team.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app's current skill `competitor-and-market-intelligence-brief`, because that skill drafts a competitor
  intelligence report and does not compare campaigns with their plan, read loyalty data or prepare re-allocation
  options.
