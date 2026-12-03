# Help me build my monthly people insight pack for business leaders

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-people-insight-pack/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me build my monthly people insight pack for business leaders"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the monthly people insight pack for an HR business partner.**

<table>
<tr><td><b>Who it is for</b></td><td>HR business partner</td></tr>
<tr><td><b>Industry</b></td><td>☂️ Insurance</td></tr>
<tr><td><b>Function</b></td><td>👥 Human resources (People, legal and IT)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me build my monthly people insight pack for business leaders</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads HR data → Builds each pack → Flags the risks → Drafts actions</td></tr>
<tr><td><b>What you get</b></td><td>📊 Regretted-attrition risk list · 📝 Monthly people pack per business unit · 📊 Actions for the leader · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/prepare-people-insight-pack/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-people-insight-pack/prepare-people-insight-pack.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-people-insight-pack/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-people-insight-pack/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/prepare-people-insight-pack/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`prepare-people-insight-pack.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-people-insight-pack/prepare-people-insight-pack.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-people-insight-pack/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-people-insight-pack/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-people-insight-pack/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-people-insight-pack/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"prepare-people-insight-pack - sample files.zip" is `sample-files.zip`, "prepare-people-insight-pack - test output.zip" is `example-output.zip` and
"prepare-people-insight-pack - demo.html" is `movie.html`.</sub>

---

Cowork skill `prepare-people-insight-pack` for the Get started with Cowork app.
Industry: Insurance. Role: HR business partner. Function: Human resources (People, legal and IT).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me build my monthly people insight pack for business leaders
```

These prompts also start it, because the skill's description lists them:

- "Prepare the monthly people pack for each business unit"
- "Which teams are most at risk of losing people"
- "Check the leaders' notes against the HR data"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me build my monthly people insight pack for business leaders with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the prepare-people-insight-pack skill: Help me build my monthly people insight pack for business leaders
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - prepare-people-insight-pack.md | This guide. |
| prepare-people-insight-pack.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes (finding the sources, writing the pack and the people data rules). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| prepare-people-insight-pack - sample files.zip | 11 made-up sources for the October 2026 people pack of Contoso Insurance, plus a guide. Your own files are never touched. |
| prepare-people-insight-pack - test output.zip | What the skill produced from the sample files: the regretted-attrition risk list, the monthly people pack by business unit, the "What Cowork did" web page and the result card. |
| prepare-people-insight-pack - demo.html | A 96-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me build my monthly people insight pack for business leaders".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user and the Chief People Officer stay in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads the HR data, builds each pack, flags the risks and drafts actions, showing each step as a task. Scripts do
   every calculation: headcount rolled forward month by month, attrition and regretted attrition annualised over six
   months, absence, the survey change, days open against the time-to-fill targets, the risk rating of each unit and
   the key people at risk. Cowork writes the commentary, the status of each leader statement, the actions and the
   drafts, and a check holds every number and citation to the evidence before anything is built.
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first.

Privacy is built in. Employees appear only by employee ID, and only on the restricted "Key people at risk" sheet of the
workbook. The document, the web page, the cards and the drafts carry no IDs and no names of employees, no individual
pay, no reason for absence and no result for a group below the reporting minimum, even where a leader's note or a
source file holds them.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
sample files offered on the current scenario page (HR system extracts, engagement survey results, hiring pipeline and
leader notes) on their own: it finds the same units at risk, the Claims statements that conflict with the data, the
transfers counted twice, the unsupported onboarding claim and the engineers the leader names, says which optional
sources are missing, and asks for the Chief People Officer's name for the approval block. Without the mail export it
cannot see the adviser pay request, so that decision does not appear.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Company regretted attrition is 3.7%, inside the 4% line, but Claims (5.1%), Customer Service (4.4%) and Technology and Operations (5.9%) are above it and hold 39 of the 46 regretted leavers in six months | At risk |
| 2 | The Claims note says two high performers left, attrition is in line with last year and morale is good. October had 5 regretted leavers, attrition is 19.3% against 13.3% a year ago, engagement fell 11 points, and headcount looks flat only because 12 joiners replaced 12 leavers | Conflict |
| 3 | The Claims note reports no hiring concern for the storm response team, but REQ-4104 (a critical role) has been open 142 days against 45, its 1 September start has passed and one candidate withdrew | Conflict |
| 4 | Distribution opens October at 237 after closing September at 234: three transfers from Commercial Lines on 1 October are still counted in Commercial Lines, so the company total of 2,514 should be 2,511 | Conflict (and a headcount check Warning) |
| 5 | The workforce plan holds a draft Q4 reforecast that is not approved | Set aside (check Warning) |
| 6 | A March 2025 market pay snapshot (advisers at 85% of market) is 19 months old, over the 12-month limit, and Reward's current benchmark (93%) is used instead | Set aside (check Warning) |
| 7 | Customer Service asks for an adviser pay review: 14 regretted leavers in six months and pay a comment theme with 40 mentions | Needs decision (Chief People Officer) |
| 8 | Three more requisitions become late within 14 days, including 8 contact centre adviser seats (REQ-4501) still at screening for a Monday 30 November start | At risk |
| 9 | The Storm response team (7 responses) and the Escalations desk (8) are below the reporting minimum of 10, and the Customer Service leader expects the desk's results to be low. Nothing is shown for either | Pass (and the statement is Not reported) |
| 10 | Technology and Operations names three platform engineers by employee ID: two meet the risk definition and the third has one signal. All three go on the restricted list | Partly supported |
| 11 | Distribution says agent onboarding is ahead of plan, but no source holds an onboarding plan | Unsupported |
| 12 | Personal Lines and Commercial Lines are inside every threshold and their notes are supported (the property underwriter offer was made on Monday 2 November) | Supported (one finding each) |

The files also hold traps a careful HR business partner would catch, and the skill handles each: the absence case list
carries a restricted reason column (only case counts are used), the Customer Service note gives a health reason (the
pack does not repeat it), the approved establishment is in full-time equivalents while headcount counts people (a
Warning), people exactly on a signal line do not count, a new joiner is not yet rated, and two of last month's stay
conversation actions are late.

Headline: Contoso Insurance closes October 2026 with 2,514 people (2,511 after the transfer correction). Attrition is
16.0% and regretted attrition 3.7% over the six months, annualised. Three of six business units are at high risk, nine
key people are at risk, and 17 leader statements were checked: 3 conflict with the data, 3 are partly supported and 1
is unsupported. The run gives 10 findings, 14 checks (8 passed and 6 need a look), 16 actions for six leaders and 7
drafts, none of them sent.

## If Cowork asks

| Question | Answer |
|---|---|
| Period | October 2026, with the last six months for trends |
| Scope | All business units of Contoso Insurance |
| Readers | Business unit leaders and the Chief People Officer |
| Attrition basis | Annualised, using the six months to October 2026 |
| Thresholds | The Definitions and thresholds sheet of the HR extracts |
| Small groups | Show no results below the reporting minimum |
| Individuals | Employee IDs only, and the risk list stays with HR and the leader |
| Drafts | Keep every draft and send nothing |
| Preparer | You, as the HR business partner |
| Approver | Christie Cline, Chief People Officer |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Insurance, a fictional insurer, for the October 2026 people pack. It is safe to use and share.
Use your own files when you are ready.

| File | Description |
|---|---|
| HR system extracts | Month-end headcount, leavers and absence for each business unit, key talent signals, leaver records, internal moves, the same months last year, and the definitions and thresholds. |
| Engagement survey results | Pulse survey scores by business unit and team, response rates, comment themes and the reporting rules. |
| Hiring pipeline | Open requisitions with stage and candidates, the approved headcount for each business unit and the time to fill rules. |
| Leader notes | The Chief People Officer's request and a note from each business unit leader. |
| Workforce plan, FY2026 | The approved establishment for each business unit and a draft Q4 reforecast that is not yet approved. |
| People data reporting standard | How each measure is calculated, the privacy and small-group rules, freshness limits and who approves the pack. |
| People pack, September 2026 | Last month's pack, with the actions agreed with each leader. |
| Retention actions tracker, 2026 | Stay conversations for the people flagged this year, with due dates and outcomes. |
| Operations workload report, October 2026 | Claims volumes, contact centre calls, and technology incidents and on-call hours, month by month. |
| HR mailbox export | Messages from HR operations, Reward, talent acquisition and leaders about the October pack, exported from Outlook. |
| HR business partners' Teams channel | Messages about the October packs, exported from Teams. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Regretted-attrition risk list | Opens on a one-page summary with regretted attrition by business unit against the threshold, the units for review and the key people at risk by employee ID, kept with HR and each leader. Workbook. |
| Monthly people pack per business unit | One pack for each leader, highest risk first: key figures against the thresholds, what the leader said beside what the data shows, and the sources. Document. |
| Actions for the leader | Up to three actions for each leader with an owner and a date, and a draft note to each leader and to the Chief People Officer. Nothing is sent. In the document and the workbook. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Insurance and every person named are fictional, and employees
  appear only as IDs such as E-10914.
- The skill reads only. It never changes a record in the HR system, the survey platform or the applicant tracking
  system, never sends a pack, a risk list or a message, and the pack stays a draft until the Chief People Officer
  approves it. Each leader then sees only their own pack and their own rows of the risk list.
- The KPI, regretted leavers retained (3 more a year, about US$77K a year against a cost of US$12K, payback in 4
  months), comes from comparable accounts in the scenario library. It is not a promise, and time saved is never
  counted as money.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app's current skill `prepare-weekly-property-business-review-pack`, which prepares a hotel
  general manager's weekly operating review and does not cover HR data, regretted attrition or leader actions.
