# Help me with my weekly property performance review

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/weekly-property-performance-review/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me with my weekly property performance review"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the weekly property performance review for a hotel general manager.**

<table>
<tr><td><b>Who it is for</b></td><td>Hotel general manager</td></tr>
<tr><td><b>Industry</b></td><td>🛍️ Retail, consumer and hospitality</td></tr>
<tr><td><b>Function</b></td><td>📥 Hotel operations</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me with my weekly property performance review</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every source → Reconciles and checks → Drafts with sources → Lists open questions</td></tr>
<tr><td><b>What you get</b></td><td>📝 Weekly property review · 📊 Cost exceptions at constant activity · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/weekly-property-performance-review/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/weekly-property-performance-review/weekly-property-performance-review.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/weekly-property-performance-review/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/weekly-property-performance-review/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/weekly-property-performance-review/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`weekly-property-performance-review.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/weekly-property-performance-review/weekly-property-performance-review.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/weekly-property-performance-review/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/weekly-property-performance-review/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/weekly-property-performance-review/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/weekly-property-performance-review/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"weekly-property-performance-review - sample files.zip" is `sample-files.zip`, "weekly-property-performance-review - test output.zip" is `example-output.zip` and
"weekly-property-performance-review - demo.html" is `movie.html`.</sub>

---

Cowork skill `weekly-property-performance-review` for the Get started with Cowork app.
Industry: Retail, consumer and hospitality. Role: Hotel general manager. Function: Hotel operations.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me with my weekly property performance review
```

These prompts also start it, because the skill's description lists them:

- "Prepare the hotel manager weekly report"
- "Reconcile occupancy, ADR and RevPAR"
- "Show cost per occupied room at constant activity"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me with my weekly property performance review with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the weekly-property-performance-review skill: Help me with my weekly property performance review
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - weekly-property-performance-review.md | This guide. |
| weekly-property-performance-review.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| weekly-property-performance-review - sample files.zip | 12 made-up sources for week 46 of 2026 at Contoso Harbour Hotel, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| weekly-property-performance-review - test output.zip | What the skill produced from the sample files: the weekly review workbook, the Word review, the "What Cowork did" web page and the result card. |
| weekly-property-performance-review - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me with my weekly property performance review".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads every source", "Reconciles and checks", "Drafts
   with sources" and "Lists open questions".
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first. It offers to draft the review email to the area managing director, which stays unsent
   until the general manager approves the review.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the
four files the scenario page offers today on their own. It reads the template, the definitions, the rule and the
checklist from last week's review, so no question is needed. On those four files the headline figures are the same
(occupancy 80.9%, US$2,134 above constant activity), laundry and electricity are exceptions whose cause is not in the
files, so they become questions for the executive housekeeper and the chief engineer, the room counts still conflict
(the same revenue points to rooms with no revenue, for the revenue manager to confirm), chilled water readings are
missing for a second week with A-45-3 overdue, check-in stays open and the heating theme gets an owner proposed by
role.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | The supplies and utilities extract of Friday 13 November stops before the week ends and is set aside. Monday's extract is used | Set aside (check C2) |
| 2 | The weekly history shows 1,262 rooms sold (81.9% occupancy, average daily rate US$186.01) against 1,246 paid rooms in the daily rows (80.9%, US$188.40), with the same room revenue. The night audit shows 12 complimentary and 4 house-use rooms, which the definitions exclude | Conflict (check C4 Fail) |
| 3 | Supplies and utilities per occupied room rose 3.3%, within the 5% rule as a total, while laundry and electricity broke the rule line by line | Found (two Exception lines) |
| 4 | Laundry rose from US$11.99 to US$13.40 per occupied room (+11.8%), US$1,760 above constant activity: same-day service US$930, the 4% price rise US$597 and a rewash US$248, with linen per room flat. Two pars of king sheets at US$6,800 are above the general manager's US$5,000 authority | Needs decision |
| 5 | Fabrikam's laundry agreement LSA-2024-07 expired on 31 October 2026, and the new price came with 7 days of notice against the 30 the agreement required | Needs decision |
| 6 | Electricity rose for a third week (US$17.80 in week 43 to US$18.95), US$557 above constant activity this week. The chief engineer gives the weather as the reason, but gas per occupied room fell and chiller CH-1 has run 24 hours a day since 29 October | Unsupported |
| 7 | Chilled water readings, required by the checklist, are missing for a third week: meter CHW-01 has been offline since 28 October, 13 working days against a 5-day fault response, and action A-45-3 is overdue | Gap (check C1 Fail), action Overdue |
| 8 | Check-in waiting time leads with 13 of 36 comments (9 in week 45). Action A-45-2 is due on Friday 20 November, but the third agent starts on Monday 23 November | At risk |
| 9 | Heating and temperature rose from 1 to 3 comments with an open fault on fourth floor east and no action. The standard names the chief engineer as owner | Open (Owner proposed on the app's four files) |
| 10 | Three guest comments still hold two room numbers and a telephone number although the extract says they were removed, and a Teams message gives a health reason for an absence. None of it reaches the outputs | Check C12 Warning |
| 11 | Room revenue agrees across the daily rows, the weekly history and the P&L (US$234,750), and the P&L supplies and utilities line agrees with the spend extract (US$66,270) | Pass (checks C5 and C8) |
| 12 | The week 45 figures in the approved review agree with this week's extracts (78.0%, US$184.90, US$144.20 and US$51.47 per occupied room) | Pass (check C11) |

Guest supplies, cleaning chemicals, gas and water are Steady, and action A-45-1 is overdue. Headline: supplies and
utilities cost US$2,134 more than week 45's cost per occupied room explains, almost all of it laundry and
electricity, while occupancy rose 2.9 points to 80.9% and revenue per available room rose 5.7% to US$152.44. 9 of 13
checks pass, and the review lists 7 findings, 8 questions, 3 carried and 9 new actions, and 5 draft messages.

## If Cowork asks

| Question | Answer |
|---|---|
| Hotel and week | Contoso Harbour Hotel, week 46: 2026-11-09 to 2026-11-15 |
| Week to compare with | Week 45: 2026-11-02 to 2026-11-08 |
| Template and definitions | Those in last week's approved review |
| Required sources | The checklist in last week's review |
| Where to save | A new versioned copy in the weekly reports folder |
| Who may receive it? | Nobody until you approve it |
| Review email | Draft it only if you ask, and leave it unsent |
| Who approves the review | You, Isaac Fielder, Hotel general manager |
| Who decides above your spending authority | Patti Fernandez, Area managing director (standard OPS-07, clause 7.2) |
| Owners of guest feedback themes | The owner table in standard OPS-07, clause 6 |

These are the answers in the guide inside the sample files. With only the four files the scenario page offers today,
the first seven answers apply, and owners of feedback themes are proposed by role for the general manager to confirm.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Harbour Hotel, a fictional city hotel, for week 46 of 2026 (9 to 15 November). It is safe to
use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Property P&L and occupancy | Rooms sold and room revenue by night for two weeks, the weekly history as the property system reports it, and the weekly P&L. |
| Supplies and utilities spend | Weekly spend by category for six weeks, the invoice and accrual lines for weeks 45 and 46, and the extraction details. |
| Guest feedback and incidents | A week of guest comments with their themes and ratings, and the incident log for the same week. |
| Weekly review, week 45 | Last week's approved review: figures, feedback themes, actions with owners, and the template, definitions and required sources. |
| Night audit statistics, week 46 | Paid, complimentary and house-use rooms, arrivals and departures by night, from the property system. |
| Energy meter readings, weeks 41 to 46 | Weekly meter totals, meter status, plant schedule changes and tariffs from the building energy management system. |
| Supplier agreements register | Supplier agreements with their dates, status and notice for price changes. |
| Laundry price notice | The laundry supplier's price notice, saved from Outlook. |
| Heads of department replies, week 46 | Replies to the request for week 46 updates, exported from Outlook. |
| Heads of department channel, week 46 | The week's messages, exported from Teams. |
| Weekly property reporting standard | The group's rules for the review: definitions, thresholds, owners of feedback themes, spending authority and privacy. |
| Supplies and utilities, week 46 to date | An earlier extract taken on Friday 13 November, before the week ended. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Weekly property review | The review in last week's template, with key figures, a source for every finding, actions for heads of department and an approval block. Document. |
| Cost exceptions at constant activity | Opens on a one-page summary with the cost bridge from last week and every supplies and utilities line per occupied room, with owners. Workbook. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Harbour Hotel, the other companies, standard OPS-07 and every
  person named are fictional, and guests appear only as comment IDs.
- The skill reads only. It never sends a message, approves a purchase, accepts a price or changes a source file. The
  review stays a draft until the general manager approves it, new actions stay proposed until the heads of department
  agree them, and decisions above the general manager's authority belong to the area managing director.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `weekly-property-performance-review` after the scenario title, so that Cowork picks it when
  someone types the prompt. It was published before as `weekly-hotel-report`.
