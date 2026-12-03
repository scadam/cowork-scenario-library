# Help me with my weekly executive brief and decision log

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-weekly-executive-brief/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me with my weekly executive brief and decision log"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the one-page weekly executive brief and updates the decision log for an executive or chief of staff.**

<table>
<tr><td><b>Who it is for</b></td><td>Executive and chief of staff</td></tr>
<tr><td><b>Industry</b></td><td>☂️ Insurance</td></tr>
<tr><td><b>Function</b></td><td>📊 Executive office and governance</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me with my weekly executive brief and decision log</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every source → Reconciles and checks → Drafts with sources → Lists open questions</td></tr>
<tr><td><b>What you get</b></td><td>📝 One-page weekly brief · 📊 Decision log with owners and dates · 💬 Questions to challenge · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/prepare-weekly-executive-brief/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-weekly-executive-brief/prepare-weekly-executive-brief.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-weekly-executive-brief/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-weekly-executive-brief/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/prepare-weekly-executive-brief/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`prepare-weekly-executive-brief.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-weekly-executive-brief/prepare-weekly-executive-brief.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-weekly-executive-brief/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-weekly-executive-brief/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-weekly-executive-brief/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-weekly-executive-brief/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"prepare-weekly-executive-brief - sample files.zip" is `sample-files.zip`, "prepare-weekly-executive-brief - test output.zip" is `example-output.zip` and
"prepare-weekly-executive-brief - demo.html" is `movie.html`.</sub>

---

Cowork skill `prepare-weekly-executive-brief` for the Get started with Cowork app.
Industry: Insurance. Role: Executive and chief of staff. Function: Executive office and governance.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me with my weekly executive brief and decision log
```

These prompts also start it, because the skill's description lists them:

- "Prepare this week's executive brief"
- "Update the decision log for the executive committee"
- "Which decisions are due this week"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me with my weekly executive brief and decision log with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the prepare-weekly-executive-brief skill: Help me with my weekly executive brief and decision log
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - prepare-weekly-executive-brief.md | This guide. |
| prepare-weekly-executive-brief.zip | The skill: SKILL.md, the scripts that do every count, date and check and build every file, the welcome card and three reference notes (finding the sources, writing the brief, the rules and defaults). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| prepare-weekly-executive-brief - sample files.zip | 11 made-up sources for week 47 of 2026 at Contoso Insurance Group, plus a guide. Your own files are never touched. |
| prepare-weekly-executive-brief - test output.zip | What the skill produced from the sample files: the decision log workbook, the one-page weekly brief, the "What Cowork did" web page and the result card. |
| prepare-weekly-executive-brief - demo.html | A 98-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me with my weekly executive brief and decision log".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge and the Group CEO approves the brief, and that everything stays in their Microsoft 365
   tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads every source, reconciles and checks them, drafts the brief with sources and lists the open questions,
   showing each step as a task. It asks only what the files do not settle (the reporting date, the readers and the
   source cut-off), in one question card.
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first. Notes to owners stay as drafts and nothing is sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the three
sample files offered on the current scenario page (business unit updates and KPIs, risk and incident reports, and the
decision and commitment register) on their own: it names the sources it did not get, uses the defaults that match the
page's "If Cowork asks" answers and still finds the D-121 deadline, the D-118 and availability conflicts, the D-125
route, the complaints status, the Commercial Lines gap, C-305 and the D-122 and D-127 items.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve, with the
expected status.

| # | Finding | Expected status |
|---|---|---|
| 1 | D-121: the Group CEO and the Group General Counsel must decide by 11:40 on Monday 23 November whether to notify the regulator about INC-2045 (37 customers), when its 72-hour clock ends. The paper is a draft | Needs decision |
| 2 | D-118: the register records the 40 temporary claims handlers as approved, while the Claims update and its owner say they still await approval. The minutes made the approval subject to the Group CFO confirming the funding by 20 November (action A-18-1, missing from the register). The Group CFO's Saturday mail is after the cut-off | Conflict |
| 3 | Technology and Operations reports 99.7% availability and "two short interruptions", but INC-2041 and INC-2043 were P1 outages of 95 minutes each, about 98.1% for the week | Conflict |
| 4 | D-124: the fix plan paper is not started and Executive Committee papers are due at 12:00 on Monday. The estimate of US$0.8 million to US$1.2 million straddles the CEO's US$1.0 million limit, and the vendor's root cause arrives after C-303 is due | At risk |
| 5 | D-125: US$3.2 million a year is above the CEO's US$3.0 million limit for a new supplier, so the Board decides on Thursday 10 December (papers by Thursday 3 December), while the register lists the Executive Committee | Needs decision |
| 6 | The draft delegation of authority update v0.4 would raise that limit to US$5.0 million but is not approved, so it is set aside and the delegation in force is used | Set aside |
| 7 | Complaints at 1.7 per 1,000 policies against 1.5 are 13.3% worse than target and beyond the red threshold, but reported Amber and called stable | Unsupported |
| 8 | Group premium is 2.9% below plan for the week and on plan for the year, which hides Commercial Lines at 12.9% below plan this week and 4.8% below for the year | At risk |
| 9 | C-305: the cyber awareness training committed to the Audit Committee was due on Friday 20 November and stands at 91% | Late |
| 10 | R-02: policy platform stability is rated 15 against an appetite of 12, and its risk acceptance expired on Sunday 15 November | Late |
| 11 | Customer initials, policy and employee numbers and individual pay in restricted notes, mail and Teams stay out of every output | Pass |
| 12 | Clean checks: unit premium agrees with the Group Finance flash, claims figures agree with the claims system, both outages stayed inside the 4-hour tolerance, and D-118, D-121 and D-123 follow the delegation | Pass |

The run also keeps three items on its watch list: the D-122 reinsurance paper is still in draft with Board Risk
Committee papers due on Friday 27 November (At risk), the delegation does not say who approves the D-127 marine
appetite change and action A-18-3 is missing from the register (Gap), and the open incidents INC-2042 and INC-2045 are
missing from their units' updates (Gap). A Saturday mail, a Saturday Teams message and a Saturday incident arrive after
the cut-off: they are listed and not used.

Headline: the Group CEO and the Group General Counsel must decide by 11:40 today whether to notify the regulator about
INC-2045, and none of the five decisions due in the next ten days has a final paper. 12 of 17 decisions in the last six
weeks were taken on time, 6 commitments are due or overdue (1 late, 4 at risk), and 20 checks ran (6 failed, 5 need a
look).

## If Cowork asks

| Question | Answer |
|---|---|
| Reporting date | Monday 23 November 2026 |
| Readers | The Group CEO |
| Source cut-off | Friday 20 November 2026, 18:00 |
| Drafts | Keep every draft and send nothing |
| Who prepares the brief | Joni Sherman, Chief of Staff to the Group CEO |
| Who approves the brief | Lynne Robbins, Group CEO |
| Next Executive Committee | Wednesday 25 November 2026, 09:00 |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso, a fictional insurance group, for the week of 16 to 20 November 2026. It is safe to use and
share. Use your own files when you are ready.

| File | Description |
|---|---|
| Business unit updates and KPIs | Targets, red thresholds, actuals, last week, status and a one-line update for 18 KPIs in six business units, with definitions. |
| Risk and incident reports | The risk register with appetite and acceptances, the incident log for the week with notification clocks, and the notification rules. |
| Decision and commitment register | Open decisions and commitments, the decision record, plus the Board calendar, who may approve what and the brief standard. |
| Group Finance weekly flash | Premium and ratios by business unit for the week and the year to date, from the ledger and planning system. |
| Claims service report | Open claims, settlements, days to settle and handlers by region, from the claims system. |
| Executive Committee minutes, 18 November 2026 | What the Executive Committee decided and noted, with its actions. |
| Weekly executive brief, week 46 | Last week's brief and its open items. |
| Incident notification procedure | Notification clocks, the impact tolerance for the policy platform and who decides. |
| Delegation of authority update (draft) | A draft update that is not approved, so Cowork sets it aside. |
| CEO office mail | Messages to the CEO office about the coming Executive Committee, exported from Outlook. |
| Executive Committee office channel | Messages about the coming meeting, exported from Teams. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| One-page weekly brief | The week on the first page, then the brief in the order of the brief standard with a source on every line, the questions to challenge, the drafts and an approval block. Document. |
| Decision log with owners and dates | Opens on a one-page summary with decisions on time and coming due, then every decision and commitment with its owner, date, paper, approver and status. Workbook. |
| Questions to challenge | Each with what the sources say and whom to ask, in the brief and the workbook. Ask Cowork. |
| What Cowork did | A one-page summary of the run and the KPI it supports, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Insurance Group and every person named are fictional, and the
  Data Protection Code and the Operational Resilience Standard for Insurers named in the files are made up.
- The skill reads only. It never sends, posts, approves or records anything, never changes a register or a source
  file, and the brief stays a draft until the Group CEO approves it. Notes to owners stay as drafts.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app's `ceo-daily-brief`, which prepares a brief for a single morning, because this scenario
  is the weekly one-page brief and the decision log that the Executive Committee runs on.
