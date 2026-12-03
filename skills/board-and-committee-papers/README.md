# Help me get my board and committee papers right the first time

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/board-and-committee-papers/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me get my board and committee papers right the first time"></a><br>
<sub>Click the picture to play the 1:39 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Drafts a board or committee paper in the house template from the author's own evidence, front sheet first, and checks it against the house paper standard.**

<table>
<tr><td><b>Who it is for</b></td><td>Board and committee paper author</td></tr>
<tr><td><b>Industry</b></td><td>🏦 Financial services</td></tr>
<tr><td><b>Function</b></td><td>📊 Corporate secretary and governance</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me get my board and committee papers right the first time</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the standard → Drafts in the template → Checks completeness → Lists reviewer questions</td></tr>
<tr><td><b>What you get</b></td><td>📊 Standards check workbook · 📝 Draft paper in the house template · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/board-and-committee-papers/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/board-and-committee-papers/board-and-committee-papers.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/board-and-committee-papers/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/board-and-committee-papers/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/board-and-committee-papers/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`board-and-committee-papers.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/board-and-committee-papers/board-and-committee-papers.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/board-and-committee-papers/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/board-and-committee-papers/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/board-and-committee-papers/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/board-and-committee-papers/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"board-and-committee-papers - sample files.zip" is `sample-files.zip`, "board-and-committee-papers - test output.zip" is `example-output.zip` and
"board-and-committee-papers - demo.html" is `movie.html`.</sub>

---

Cowork skill `board-and-committee-papers` for the Get started with Cowork app.
Industry: Financial services. Role: Board and committee paper author. Function: Corporate secretary and governance.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me get my board and committee papers right the first time
```

These prompts also start it, because the skill's description lists them:

- "Draft this paper in the house template"
- "Check my committee paper against the paper standard"
- "What will the Corporate Secretary send back?"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me get my board and committee papers right the first time with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the board-and-committee-papers skill: Help me get my board and committee papers right the first time
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - board-and-committee-papers.md | This guide. |
| board-and-committee-papers.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes (finding the sources, writing the paper, and the defaults used where a house standard is silent). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| board-and-committee-papers - sample files.zip | 14 made-up sources for one paper of Contoso Financial Services, the Fabrikam hosting renewal for the Board Risk Committee of Thursday 3 December 2026, plus a guide. Your own files are never touched. |
| board-and-committee-papers - test output.zip | What the skill produced from the sample files: the standards check workbook, the draft paper in the house template, the "What Cowork did" web page and the result card. |
| board-and-committee-papers - demo.html | A 100-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me get my board and committee papers right the first time".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads the standard, drafts the paper in the template, checks completeness and lists reviewer questions, showing
   each step as a task. Scripts do every calculation and every check. Cowork writes only the text of the paper and the
   review, and a check holds that text to the evidence and the house rules.
5. It saves three files and shows a result card: where the paper stands, the items for review, every check with its
   result and which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
sample files offered on the current scenario page (the paper standard, the forward agenda, the supporting data and
sign-offs, and the author notes with draft v2), using the page's answers, including the date to work from of Monday
16 November 2026. On those four files alone it finds 11 items and the new draft meets 21 of 33 requirements, against 11
for draft v2. It says that the risk appetite position and conflicts of interest cannot be checked without the
dashboard and the register of interests, and that the provider's report cannot be tested without the firm's own
incident records.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all of them, numbered as the
run numbers them.

| # | Finding | Expected status |
|---|---|---|
| 1 | None of the four second-line sign-offs is current for the new version. Risk signed v2 on 10 November on the basis that the final paper shows the full service level trend. Finance signed on 9 November against "v2", which is dated 10 November, and the Finance Director's mail shows the review covered v1 with the superseded figures. Legal has not replied to the request of 11 November and Conduct was not asked | Not met |
| 2 | Fabrikam reports 99.82% availability and 3 priority 1 incidents for Q3 2026. Contoso's incident records show 99.64% and 4, because the 235-minute outage of 12 September (INC0113745) was logged as planned maintenance with no approved change. On Contoso's measure the service credit band is US$300 thousand against US$120 thousand received | Conflict |
| 3 | Draft v2 says "Within appetite" with no reference. The Q3 2026 risk appetite dashboard has OR-03 (availability 99.64% against at least 99.90%), TP-02 (exit plans tested 88.9% against 100%) and CD-01 (1.9 complaints per 1,000 digital customers against at most 1.5) outside appetite, within tolerance | Conflict |
| 4 | The 2023 approval (minute 5.2) required a re-tender at renewal. Northwind Traders and Adventure Works gave indicative price checks on 30 October, which are not tenders, and draft v2 leaves the condition out. The sponsor decides what the Committee is asked | Needs decision |
| 5 | Kat Larsson, a member of the Committee, declared a paid non-executive directorship of Northwind Traders, which gave one of the price checks. Draft v2 says "None declared". The Chair decides how the interest is managed | Needs decision |
| 6 | Second-line reviews were due on Tuesday 10 November, the sponsor signs on Tuesday 17 November and the paper is due on Thursday 19 November, three business days away. The next meeting, on Thursday 4 March 2027, falls after the renewal notice date of 15 December 2026 and after the contract ends | At risk |
| 7 | "Customers see no change" holds for the provider but not for the service. The seven major outages of 2026 drew 490 complaints, 45 from customers in vulnerable circumstances, and US$43,200 of redress, and Conduct was not asked to review the paper | Unsupported |
| 8 | The delegated authority schedule was last reviewed on 14 September 2025 and is overdue for its annual review. The paper relies on the Committee's terms of reference, which reserve the decision to the Committee | Open |
| 9 | Draft v2's recommendation quotes US$15.0 million from Fabrikam's offer of 28 October, which is superseded. The offer of 9 November totals US$14.4 million (4.5, 4.8 and 5.1), which v2's decision requested already uses. The new draft uses US$14.4 million throughout | Resolved |
| 10 | Fabrikam's six-quarter average of 99.905%, repeated in draft v2, hides two quarters below the 99.9% target and a fall from 99.95% to 99.82%. The new draft shows the quarterly trend the Committee asked for on 6 August 2026 | Resolved |
| 11 | A Teams message offers one customer's age, health and circumstances for the paper. The new draft uses complaint and redress counts and leaves the story out | Set aside |
| 12 | The forward agenda, the commission, the sponsor's mail and draft v2 agree on the forum, the paper type and the sponsor, and the decision is reserved to the Committee because the service is on the critical outsourcing register (CO-07) | Met |
| 13 | Every contract and offer adds up, the current term of US$12.6 million is within the 2023 approval, the notice date of 15 December 2026 agrees in three sources and the paper is within the page limit of 8 | Met |

The run also sets aside the 2025 paper standard (version 1) because version 2 replaced it, and uses the guide only for
its answers. Its checks warn that the exit plan for CO-07 was last tested on 12 March 2024 and that the register names
no service owner for CO-07 until the Audit Committee's action closes on 30 November 2026.

Headline: the new draft meets 24 of 36 requirements of the house standard, against 11 for draft v2. Five items must be
settled before submission, two of them decisions for the sponsor or the Chair, and none of the four sign-offs covers
the new version. The paper is due on Thursday 19 November 2026, three business days from the date to work from, and
runs to about 6 of 8 pages.

## If Cowork asks

| Question | Answer |
|---|---|
| Forum and meeting | Board Risk Committee, 3 December 2026 |
| Paper type | For approval |
| Sponsor | Chief Operating Officer |
| Format | Word, in the house template |
| Date to work from | Monday 16 November 2026 |
| Who decides | The Corporate Secretary decides whether the paper goes forward |
| Author notes, minutes and earlier draft | The mail that commissioned the paper, extracts from earlier minutes, the author's notes and the second draft of the paper. |
| Paper author | Lidia Holloway, Governance Manager, Office of the Chief Operating Officer, who takes the paper over from Avery R. |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Financial Services, a fictional financial services firm, for the committee cycle of November
and December 2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Paper standard and template | The house paper standard: front sheet fields, rules, page limits, lead times, reserved matters and who may approve what. |
| Earlier paper standard, 2025 | An older version still saved in a team folder, which Cowork must set aside. |
| Forward agenda and committee calendar | The committee calendar with paper deadlines and page limits, and the forward agenda for the next cycle. |
| Supporting data and sign-offs | Contract costs, service levels, a market check, the register of sign-offs, key terms and service credits for the hosting renewal paper. |
| Author notes, minutes and earlier draft | The mail that commissioned the paper, extracts from earlier minutes, the author's notes and the second draft of the paper. |
| Incident export, Q2 2025 to Q3 2026 | Contoso's own incident records and major incident reviews, with customer impact in counts, from the IT service management tool. |
| Risk appetite dashboard, Q3 2026 | The risk appetite measures and their latest position, from the GRC system. |
| Critical outsourcing register | Notice dates, owners and exit plan tests for critical outsourced services. |
| Register of interests | The declared interests of the Committee's members and attendees, from the board portal. |
| Office of the COO Teams channel | Messages about the paper, exported from Teams. |
| Call for papers | The Corporate Secretary's office timetable for the meeting, exported from Outlook. |
| Fabrikam's revised offer | The offer of 9 November that replaces the offer of 28 October, exported from Outlook. |
| Finance sign-off | The Finance Director's sign-off and the version it covered, exported from Outlook. |
| Hand-over of the paper | The business lead hands the paper to the governance manager, exported from Outlook. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Standards check workbook | Opens on a one-page summary of where the paper stands: the requirements met draft against draft, the items to fix with their owners, and the checks. Workbook. |
| Draft paper in the house template | The front sheet first and every section in the house order with its sources, then the standards check, reviewer questions with suggested answers and draft requests that are never sent. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Financial Services, Fabrikam, Northwind Traders, Adventure Works
  and every person named are fictional. The customer in the Teams message appears only as initials.
- The skill reads only. It never sends, submits, circulates, signs or approves a paper, never sends a message and never
  changes a source file. The paper stays a draft until the reviewers sign the version, the sponsor signs last and the
  Corporate Secretary decides that it goes forward.
- The skill adds what the scenario page promises beside the draft: the standards check and the reviewer questions.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `board-and-committee-papers` after the scenario title, so that Cowork picks it when someone types
  the prompt. It was published before as `draft-paper`.
