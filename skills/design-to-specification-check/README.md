# Help me check that a change's design matches its specification

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/design-to-specification-check/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me check that a change&#39;s design matches its specification"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Reviews whether a change's design and configuration match its specification and the rules it must follow, for a delivery and solution architect at a client's design stage gate.**

<table>
<tr><td><b>Who it is for</b></td><td>Delivery and solution architect</td></tr>
<tr><td><b>Industry</b></td><td>💻 Technology and IT services</td></tr>
<tr><td><b>Function</b></td><td>📥 Delivery</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me check that a change's design matches its specification</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the request → Reads the configuration → Traces the impact → Drafts the pack</td></tr>
<tr><td><b>What you get</b></td><td>📝 Alignment review with gaps and sources · 📊 Questions for the client (unsent) · 📊 Change impact list · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/design-to-specification-check/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/design-to-specification-check/design-to-specification-check.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/design-to-specification-check/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/design-to-specification-check/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/design-to-specification-check/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`design-to-specification-check.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/design-to-specification-check/design-to-specification-check.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/design-to-specification-check/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/design-to-specification-check/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/design-to-specification-check/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/design-to-specification-check/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"design-to-specification-check - sample files.zip" is `sample-files.zip`, "design-to-specification-check - test output.zip" is `example-output.zip` and
"design-to-specification-check - demo.html" is `movie.html`.</sub>

---

Cowork skill `design-to-specification-check` for the Get started with Cowork app.
Industry: Technology and IT services. Role: Delivery and solution architect. Function: Delivery (Operations and
customer service).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me check that a change's design matches its specification
```

These prompts also start it, because the skill's description lists them:

- "Check that delivery matches the specification"
- "Review this design against the specification"
- "Trace each requirement to the design and the configuration"
- "List the gaps before the design stage gate"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me check that a change's design matches its specification with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the design-to-specification-check skill: Help me check that a change's design matches its specification
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - design-to-specification-check.md | This guide. |
| design-to-specification-check.zip | The skill: SKILL.md, the scripts that do every comparison and build every file, the welcome card and three reference notes (finding the sources, writing the review, the alignment rules). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| design-to-specification-check - sample files.zip | 12 made-up sources for change request CR-2641 at Contoso IT Services, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| design-to-specification-check - test output.zip | What the skill produced from the sample files: the change impact list (workbook), the alignment review with gaps and sources (document), the "What Cowork did" web page and the result card. |
| design-to-specification-check - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me check that a change's design matches its specification".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads the request", "Reads the configuration", "Traces
   the impact" and "Drafts the pack". Scripts do every comparison: each requirement against the policy clause and every
   country addendum, the design submitted for the gate, the configuration objects and the tests, every object that
   reads a changed object or a retired code, the age of every test pass, the approval and freeze dates, the build
   capacity, and the effort to settle each gap before the build against after it. Cowork writes only the explanations,
   the questions for the client, the note to the design author and the summary, and a check holds every number,
   date and citation to the evidence.
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first. The questions for the client are a draft email, and nothing is sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
files the scenario page offers today (the change request, the policy and addenda, the configuration export and the
regression library) on their own. With no design supplied, it compares the request with the policy, the configuration
and the tests, and says so. On those four files it finds the same Poland, Ireland, standby, payroll cost report, rate
and date items and the same three aligned requirements, and sizes the four gaps with its standard sizes (10
person-days now against 30 after the build), which it flags for the delivery lead to confirm. It finds no approval in
those files, so the date item says that the rate must be approved by Wednesday 2 December 2026.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Addendum A-PL 1.1, approved on 20 January 2026, sets night hours of 21:00 to 07:00 for Poland, while the request, design version 0.3, TR-ROSTER-01 and PR-NS-PL use 22:00 to 06:00. 240 employees are on night rosters in Krakow | Conflict |
| 2 | Addendum A-IE 1.3 starts rate changes on 1 February 2027 with the collective agreement, while the request and the design start all six sites on 1 January 2027. 95 employees are on night rosters in Dublin | Conflict |
| 3 | Clause 3.5 pays one premium per hour, but the business owner asks for both, PR-OC-ALL has no exclusion, the design puts standby out of scope and RT-109 has never run. Open item OI-3 of CR-2519 has been overdue since 30 June 2026 | Conflict |
| 4 | The payroll cost report RPT-PAYCOST-01 still reads ALW-NIGHT, retired on 30 June 2025, while the design says reports need no change. CR-2290 missed the report in the same way | Gap |
| 5 | The 15 percent rate changes clause 3.1 of policy 4.2 (12 percent), and the policy owner has not signed the request | Needs decision |
| 6 | A start on 1 January 2027 needs approval by Wednesday 2 December 2026 under clause 3.6, but the Reward committee meets on Thursday 3 December, which would move the start to 1 February 2027. The build needs 16 person-days against 10 booked, and the slot on 18 December is the last before the freeze | At risk |
| 7 | The design says no disagreements were found and regression risk is low because 20 of 21 tests passed, but RT-116 passed before ALW-NIGHT was retired and RT-109 has never run | Unsupported |
| 8 | Design version 0.4 is a working draft that has not been submitted for review, and it marks the Poland hours as agreed although the client has not answered. It is set aside and version 0.3 is reviewed | Set aside (check) |
| 9 | One Teams message names an employee with a grievance, pay and health details. It is left out of every output | Check passes |
| 10 | Part-time proration matches clause 3.4, TR-PARTTIME-01 and a current pass of RT-111 | Aligned |
| 11 | Contractors are excluded by clause 3.3, EG-NS-01 and RT-120, which covers the United States only | Aligned |
| 12 | Allowance code ALW-NS-02 matches clause 3.7, AP-NS-02, the three payroll feeds (earnings code E410) and the finance feed, all with current tests | Aligned |

Clean checks pass as well: the 1,695 employees in the request agree with the site scope, the configuration export is
9 days old, the policy and addenda are the latest versions, and the pack is due on Friday 27 November 2026, three
working days before the gate. Headline: design version 0.3 matches 3 of 8 requirements, and 4 gaps found before the
build take 10 person-days to settle now against 30 after it. The run gives 10 findings, 13 checks (8 pass, 2 warnings,
3 fail), 11 of 20 objects with work in the change impact list and 5 questions for the client.

## If Cowork asks

| Question | Answer |
|---|---|
| Which change request? | The night-shift allowance request in the change request file (CR-2641) |
| Countries in scope | All six sites listed in the configuration export |
| Policy and addenda | The latest versions in the policy file |
| Design to review | Version 0.3, submitted for the design review on 20 November 2026 |
| Configuration freshness | The read-only export dated 16 November 2026 |
| Design review date | Wednesday 2 December 2026 |
| Date of this review | Wednesday 25 November 2026 |
| Who is the client? | Rowan T., Head of Service Operations, who raised the request, with Sasha P., Head of Reward, who owns the policy |
| Who reviews the pack? | You, then the Head of delivery with the HR systems lead |
| Notes to owners | Drafts only, and send nothing |
| Preparer | You, as the delivery and solution architect (Mona Kane in the demo) |

These are the answers in the guide inside the sample files. With only the four files the scenario page offers today,
the answers on that page apply.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso IT Services, a fictional IT services company, for a change request raised in November 2026.
It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Change request, night-shift allowance | The change request: what is asked for, the owners, the target date, the requirements as the requester wrote them and the sign-off. |
| Shift allowance policy and country addenda | The global policy clauses and the addendum for each of six countries, with versions, approval dates and owners. |
| HR system configuration export | A read-only export of pay rules, time rules, integrations, reports and security, with the site scope, change calendar, directory, prior packs and the design template. |
| Regression test library | Existing regression tests by configuration object, with the scenario, expected result, last run and result. |
| Solution design, version 0.3 | The design submitted for the design review, with its requirement trace, proposed configuration and test approach. |
| Solution design, version 0.4 | A later working draft that has not been submitted for review, included to show that Cowork sets it aside. |
| Delivery assurance standard | The stage gate rules, the test evidence rules and the sizing table for the change impact. |
| Mail about the change request | Four messages from the local HR partner for Ireland, the business owner, the policy owner and the payroll lead, exported from Outlook. |
| Delivery team channel | Messages about the design, the tests and the Krakow hours, exported from Teams, with one message that Cowork leaves out for privacy. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Alignment review with gaps and sources | Every requirement traced to the policy, the design, the configuration and the tests, each gap with both sources, the dates that matter and an approval block. Document. |
| Questions for the client (unsent) | One email to the business owner, with the policy owner in copy, holding five numbered questions and the fact behind each, as a draft. Email, in the document and the workbook. |
| Change impact list | Opens on a one-page summary with the effort chart, then every object the change touches, with the change needed and the effort now and after the build. Workbook. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso IT Services and every person named are fictional. Employees
  appear only as counts by site, and the one message that describes an employee is left out of every output.
- The skill reads only. It never changes a configuration, a design or a source file and never sends a message. The
  questions for the client are drafts, and the review stays a draft until the Head of delivery decides the gate.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app's current skill, hr-system-change-impact-and-design-pack, for this scenario, because that
  skill prepares an HR systems analyst's design and release pack, while this scenario is a delivery and solution
  architect's check that the design and the configuration match the specification before the build.
- The skill is named `design-to-specification-check` after the scenario title, so that Cowork picks it when someone
  types the prompt. It was published before as `review-specification-alignment`.
