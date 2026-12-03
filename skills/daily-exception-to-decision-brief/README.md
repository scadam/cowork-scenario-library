# Help me turn today's exceptions into a decision brief

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/daily-exception-to-decision-brief/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me turn today&#39;s exceptions into a decision brief"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Turns this morning's exceptions into a decision brief for a chief executive or business unit leader.**

<table>
<tr><td><b>Who it is for</b></td><td>Business unit leader and chief of staff</td></tr>
<tr><td><b>Industry</b></td><td>🏗️ Engineering, construction and real estate</td></tr>
<tr><td><b>Function</b></td><td>📊 Executive office</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me turn today's exceptions into a decision brief</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every source → Reconciles and checks → Drafts with sources → Lists open questions</td></tr>
<tr><td><b>What you get</b></td><td>📝 Daily brief with decisions needed · 📊 Action tracker · 📝 Follow-up drafts (unsent) · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/daily-exception-to-decision-brief/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/daily-exception-to-decision-brief/daily-exception-to-decision-brief.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/daily-exception-to-decision-brief/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/daily-exception-to-decision-brief/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/daily-exception-to-decision-brief/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`daily-exception-to-decision-brief.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/daily-exception-to-decision-brief/daily-exception-to-decision-brief.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/daily-exception-to-decision-brief/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/daily-exception-to-decision-brief/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/daily-exception-to-decision-brief/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/daily-exception-to-decision-brief/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"daily-exception-to-decision-brief - sample files.zip" is `sample-files.zip`, "daily-exception-to-decision-brief - test output.zip" is `example-output.zip` and
"daily-exception-to-decision-brief - demo.html" is `movie.html`.</sub>

---

Cowork skill `daily-exception-to-decision-brief` for the Get started with Cowork app.
Industry: Engineering, construction and real estate. Role: Business unit leader and chief of staff. Function:
Executive office.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me turn today's exceptions into a decision brief
```

These prompts also start it, because the skill's description lists them:

- "Prepare my daily brief for the CEO"
- "What needs a decision today and which cash is blocked"
- "Which executive actions are overdue and who owns them"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me turn today's exceptions into a decision brief with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the daily-exception-to-decision-brief skill: Help me turn today's exceptions into a decision brief
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - daily-exception-to-decision-brief.md | This guide. |
| daily-exception-to-decision-brief.zip | The skill: SKILL.md, the scripts that do every date, comparison and ranking and build every file, the welcome card and three reference notes (the writing guide, the rules and how to find the sources). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| daily-exception-to-decision-brief - sample files.zip | 12 made-up sources for the daily brief of Thursday 19 November 2026 at Contoso Build Group, plus a guide. They include the three workbooks the scenario page offers today, under the same names. Your own files are never touched. |
| daily-exception-to-decision-brief - test output.zip | What the skill produced from the sample files: the action tracker workbook, the daily brief with the decisions needed, the "What Cowork did" web page and the result card. |
| daily-exception-to-decision-brief - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me turn today's exceptions into a decision brief".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm
   before it uses anything.
4. It works through four tasks named as on the scenario page: "Reads every source", "Reconciles and checks", "Drafts
   with sources" and "Lists open questions". Scripts read the reports, test their freshness, compare every figure
   with yesterday's snapshot against the approved thresholds, fold the append-only action register, match each
   decision to the chief executive's limits and calendar, and test what mail and Teams say against the records.
   Cowork writes only the words, and a check holds every number, citation and recipient to the evidence.
5. It saves three files and shows a result card: the decisions for today, the items for review, every check with its
   result and which file to open first. The delivery email and the follow-ups to owners are drafts that are never
   sent, and the proposed register events wait for the chief of staff to record them.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the
three workbooks the scenario page offers today on their own. It then takes the brief time from the day after
yesterday's snapshot (19 November 2026 at 07:30, the page's own answer), lists mail, Teams, the calendar, yesterday's
brief and the brief standard as missing, and still finds ten of the findings below: D-503 needs the chief executive
by Friday 20 November, D-501 is already signed in the commercial report, the Westbank retention waits on a defects
list that is 6 days late, the cash report is 28 hours old, four actions are late, A-306 has no owner, E-0908 is used
twice, the group cost total hides two projects over the rule, the Meadow Park delay notice has no slip behind it and
two exceptions have cleared.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all fourteen, each with the
expected status.

| # | Finding | Expected status |
|---|---|---|
| 1 | D-503, a US$220K second shift for Marina Quarter Tower (the chief executive approves above US$200K), costs US$36K for every day of delay. The topping out slipped overnight from 2 to 7 business days late, a new exception against the 5-day rule, and the crane supplier needs the instruction by 12:00 on Friday while the chief executive is at the board, so it goes to the 11:30 decision slot today | Needs decision |
| 2 | D-501 still asks the chief executive to sign interim application 14 (US$3.1M) and the stale cash report says "Awaiting signature", but the commercial report of 19 November shows it signed on 18 November and the finance director's mail confirms it went to the client | Conflict |
| 3 | The Westbank retention of US$1.15M (RET-07) waits on the defects list, whose action A-302 is 6 days late. The client walks the shell on Friday and pays in its run of 27 November, otherwise 11 December, and D-502 needs the chief executive today because she is away on Friday | At risk |
| 4 | The cash and collections report was extracted 28 hours before the brief, so every cash line is as at 17 November, and the overnight extract failed | Stale |
| 5 | Four of six open actions are past the deadline: A-302 (6 days), A-301 (3 days), A-306 (2 days) and A-303 (1 day) | Overdue |
| 6 | A-306, the Marina Quarter risk register update, has no owner. Morgan D. offered in Teams to take it from Monday, so an owner event (E-0909) is proposed rather than assumed | Gap |
| 7 | The append-only register uses event ID E-0908 twice (A-305 closed and A-307 raised). A correcting event (E-0910) is proposed, and old events are never edited | Conflict |
| 8 | The group cost forecast is 3.7% over plan, inside the 5% rule, but Marina Quarter Tower (6.9%) and Meadow Park School (6.6%) are over it | At risk |
| 9 | Two exceptions cleared since yesterday: Central Station cost (4.5%, from 6.7%) and Riverside collections (850 behind plan, from 1,020, in the stale cash report) | Resolved |
| 10 | The Meadow Park roof delay notice (D-505, US$380K) claims 15 days lost, but the roof milestone is forecast on its baseline date and no record is attached. A new action (E-0911) asks for the record | Unsupported |
| 11 | Yesterday's project report (v211) is in the folder and is set aside: it still shows the Marina Quarter topping out on 1 December | Set aside |
| 12 | Privacy guard: two private calendar entries (a private appointment and an HR hearing) keep only their times, and the health details in two Teams messages are withheld at read time and appear in no output | Pass |
| 13 | A reportable safety incident at Northgate Logistics Hub is shown with its site, time, status and next step only | Open |
| 14 | Invoice 2208 (US$850K) is 21 days overdue, and the client's telephone commitment to pay this week has no remittance behind it | Unsupported |

Clean passes also show: Dockside's final account agreed in both sources, Northgate's interim application 9 submitted
in both sources, fresh project and commercial reports, a snapshot that covers every project, rules that come from
the approved Thresholds sheet and a delivery draft that goes only to the two approved recipients. Headline: two
decisions need the chief executive by 11:30 (D-503 and D-502), US$1.15M of cash waits on an overdue action, 4 of 6
open actions are late, 3 new exceptions and 2 cleared since yesterday, 1 of 3 reports is stale. 14 checks, 5 fail
and 3 warnings.

## If Cowork asks

| Question | Answer |
|---|---|
| View | CEO view across projects and cash |
| Reader | Chief executive officer |
| Brief date and time | 19 November 2026, 07:30 |
| Compare with | Yesterday's snapshot of 18 November 2026 |
| Rules to apply | The Thresholds sheet of the decision log |
| Release approver | Chief of staff |
| Delivery | Draft email only, nothing sent |
| Who you are | Kevin Sturgis, the chief of staff, who prepares and releases the brief |
| Mail, calendar and Teams | In the sample files, four Outlook messages, the executive office Teams channel and the chief executive's calendar are included as files. With your own data, Cowork reads your mail, calendar and Teams only when you allow it. |

These are the answers in the guide inside the sample files. With only the three workbooks the scenario page offers
today, the answers on that page apply, and the skill takes the brief time from the snapshot.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Build Group, a fictional construction and property group, for the daily brief of 19 November
2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Project and commercial reports, 19 November 2026 | Project milestones and cost against plan, and commercial positions, each with its extraction time, from the project controls and commercial systems. |
| Cash and collections, extracted 18 November 2026 | Collections against plan, payment applications, invoices and retention waiting on someone, with the extraction time, from the finance system. |
| Decision log, actions and thresholds | The decision log, the append-only action register, the approved thresholds, yesterday's snapshot and the approved recipients. |
| Overnight mail | Four Outlook messages from credit control, a client, the finance director and a project director. |
| Executive office Teams channel | Yesterday's messages about owners, a tender, a delay claim, a safety incident and the cash extract. |
| Chief executive's calendar | Today and tomorrow, with a decision slot and the board day. |
| Daily brief, 18 November 2026 | Yesterday's brief as released, so Cowork can see what was carried over. |
| Daily brief standard | The executive office's rules for sources, decisions, actions, release and privacy. |
| Project and commercial reports, 18 November 2026 | Yesterday's extract, superseded by today's, so Cowork must set it aside. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Daily brief with decisions needed | Today's decisions ranked by the cost of delay, the cash blockers, the exceptions since yesterday and the late actions, with a source on every line and a release block. Document. |
| Action tracker | Opens on a one-page summary with the milestone chart and every decision, cash blocker and action with its owner and due date. Workbook. |
| Follow-up drafts (unsent) | The delivery email to the approved recipients and one follow-up to each owner, never sent. Email. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Build Group, its clients and every person named are fictional.
  Project directors appear as initials and the injured operative by an ID only.
- The skill reads only. It never sends the brief or a follow-up, never records an event in the action register and
  never changes a source file. The brief stays a draft until the chief of staff releases it, and the decisions in it
  are the chief executive's. Unlike the skill the app shows today, it proposes register events for the chief of
  staff to record rather than recording them itself.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `daily-exception-to-decision-brief` after the scenario title, so that Cowork picks it when
  someone types the prompt. It was published before as `daily-executive-brief`.
