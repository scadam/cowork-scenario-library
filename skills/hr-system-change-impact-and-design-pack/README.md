# Help me with HR system change intake and release checks

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/hr-system-change-impact-and-design-pack/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me with HR system change intake and release checks"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the design review pack for one HR system change request for an in-house HR systems analyst.**

<table>
<tr><td><b>Who it is for</b></td><td>HR systems analyst</td></tr>
<tr><td><b>Industry</b></td><td>🩺 Healthcare and life sciences</td></tr>
<tr><td><b>Function</b></td><td>👥 HR systems (People, legal and IT)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me with HR system change intake and release checks</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the request → Reads the configuration → Traces the impact → Drafts the pack</td></tr>
<tr><td><b>What you get</b></td><td>📝 Change impact assessment · 📊 Test checklist and evidence log · 📊 Release note draft · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/hr-system-change-impact-and-design-pack/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/hr-system-change-impact-and-design-pack/hr-system-change-impact-and-design-pack.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/hr-system-change-impact-and-design-pack/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/hr-system-change-impact-and-design-pack/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/hr-system-change-impact-and-design-pack/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`hr-system-change-impact-and-design-pack.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/hr-system-change-impact-and-design-pack/hr-system-change-impact-and-design-pack.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/hr-system-change-impact-and-design-pack/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/hr-system-change-impact-and-design-pack/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/hr-system-change-impact-and-design-pack/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/hr-system-change-impact-and-design-pack/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"hr-system-change-impact-and-design-pack - sample files.zip" is `sample-files.zip`, "hr-system-change-impact-and-design-pack - test output.zip" is `example-output.zip` and
"hr-system-change-impact-and-design-pack - demo.html" is `movie.html`.</sub>

---

Cowork skill `hr-system-change-impact-and-design-pack` for the Get started with Cowork app.
Industry: Healthcare and life sciences. Role: HR systems analyst. Function: HR systems (People, legal and IT).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me with HR system change intake and release checks
```

These prompts also start it, because the skill's description lists them:

- "Prepare the design review pack for this HR system change request"
- "Check this change request against the pay policy and the configuration"
- "Build the test checklist for this change"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me with HR system change intake and release checks with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the hr-system-change-impact-and-design-pack skill: Help me with HR system change intake and release checks
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - hr-system-change-impact-and-design-pack.md | This guide. |
| hr-system-change-impact-and-design-pack.zip | The skill: SKILL.md, the scripts that do every check and build every file, the welcome card and three reference notes (finding the sources, writing the pack, the release check rules). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| hr-system-change-impact-and-design-pack - sample files.zip | 12 made-up sources for change request CR-2026-118 at Contoso Health Services, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| hr-system-change-impact-and-design-pack - test output.zip | What the skill produced from the sample files: the test checklist and evidence log (workbook), the change impact assessment (document), the "What Cowork did" web page and the result card. |
| hr-system-change-impact-and-design-pack - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me with HR system change intake and release checks".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads the request", "Reads the configuration", "Traces
   the impact" and "Drafts the pack". Scripts do every check: dates and rates against the approved policy for each
   country, every rule, mapping and report that uses a code the change creates, retires or excludes, overlapping
   allowances, proration, payroll earning types, the age of each test result against the last change to its rule,
   and the build window before the change freeze. Cowork writes only the explanations, the questions, the owner notes
   and the release note, and a check holds every number and citation to the evidence.
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first. The owner notes and the release note are drafts, and nothing is sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
files the scenario page offers today (the change request, the configuration and policy export, the test evidence and
the release notes) on their own. It then reads the policy clauses sheet of the export as the policy and uses its
fallback rules for the build window and the age of test evidence. On those four files it finds 10 findings: the same
Ireland date conflict, double proration, on-call test gap, RPT-044 dependency, night overlap, fixed monthly pay
decision, stale UK on-call evidence, short build window and supported rate. It asks payroll to confirm whether
EARN-0215 can take hours and a rate (Needs decision), because the export does not show the earning type, and it shows
no staff counts, because those files hold none.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all of them.

| # | Finding | Expected status |
|---|---|---|
| 1 | The request starts the allowance in Ireland on 1 January 2027, but the approved Ireland addendum (version 2) starts it on 1 February 2027. Retiring ALW-WKD-OLD on 1 January would leave the 410 Irish ward nurses without weekend pay for 5 weekends | Conflict |
| 2 | The earlier Irish date comes from version 3 of the addendum, a consultation draft, which is set aside and not used | Set aside (check) |
| 3 | PAY-040 prorates every allowance for part-time staff, so it would prorate the new hourly allowance a second time for 520 part-time nurses (policy 4.4) | Conflict |
| 4 | EARN-0215 takes a flat amount, so "the same mappings" cannot carry hours and a rate. Payroll proposes EARN-0216 and needs the request by Friday 27 November 2026 | Conflict |
| 5 | Weekend hours paid as on-call (5,050 in October) have no exclusion and no test. RT-125 covers night hours only | Gap |
| 6 | RPT-044 still reads ALW-WKD-OLD and is not in the request, which says RPT-031 is the only report, so policy 7.3 blocks the retirement. Nursing finance asks to keep the code until January | Gap |
| 7 | Weekend night hours (35,050 of 116,450 in October, 30.1%) qualify for both the night premium and the new allowance, and the request does not say which pays | Needs decision |
| 8 | 76 staff on fixed monthly pay (R9) cannot be identified in the configuration. Their contracts are flagged in another system | Needs decision |
| 9 | All 14 selected regression tests show Pass, but RT-110 and RT-111 ran before PAY-014 changed on 9 October 2026 and RT-140 and RT-141 rest on a run log only. Open item OI-1 of the last pack is carried forward | Recheck |
| 10 | Only 5 working days lie between the design review and the change freeze, against at least 10, and the Ireland pay committee meets after the freeze | At risk |
| 11 | The request says no new tests are needed, but the change needs 14 new tests and 14 regression tests | Unsupported |
| 12 | An employee-level list with hourly pay, sent for testing, is set aside. Test data is described by role and condition | Set aside (check) |
| 13 | The 25 percent rate and the start dates for the United Kingdom and Germany agree with the approved policy, and the German works council has agreed | Supported |

Clean checks pass as well: the new code ALW-WKD is free, the 1,904 staff in the workforce summary agree with "about
1,900" in the request, the export is 8 days old, and the policy copy in the export agrees with the policy library.
Headline: CR-2026-118 touches 23 configuration objects, 13 of them with an open finding. There are 11 findings (5
conflicts or gaps), 6 decisions with owners, and 28 tests before release (14 new, 14 regression), with current evidence
for 10 of the 14 regression tests.

## If Cowork asks

| Question | Answer |
|---|---|
| Change request | CR-2026-118, the weekend shift allowance for ward nursing staff |
| Countries in scope | United Kingdom, Ireland and Germany |
| Configuration source | The dated export in the configuration workbook (17 November 2026), read only |
| Policy to check against | The global pay policy version 5 and each approved country addendum |
| Target release | The December 2026 release (R2026.12 on 12 December), effective 1 January 2027 |
| Handover deadline | Friday 27 November 2026, before the design review on Monday 30 November |
| Who decides? | Lidia Holloway, HR systems lead, and the policy owners |
| Preparer | You, as the HR systems analyst (Ashley McCarthy in the demo) |
| Drafts | Draft the owner notes and the release note, send nothing |

These are the answers in the guide inside the sample files. With only the four files the scenario page offers today,
the answers on that page apply.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Health Services, a fictional hospital group, for a pay change due in December 2026. It is
safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Change request, weekend shift allowance | The request with its summary, scope, target release and numbered requirements, and the requester's view of the impact and the testing. |
| Configuration and policy export | A read-only export of pay rules, integration mappings, reports and eligibility groups, with the pay policy clauses and country addenda. |
| Regression library and test evidence | The regression tests with last run date and result, and the evidence log from recent releases. |
| Release notes, October 2026 release | The last release's notes, known issues and rollback, with the change calendar. |
| Pay policy and country addenda | The approved global pay policy and the addendum for each country, with versions and owners. |
| Change and release standard | The rules for design reviews, test evidence, test data and the change freeze, with owners and contacts. |
| Nursing workforce summary | Counts of ward nursing staff by site and contract type, and weekend hours, with no individual records. |
| Mail about the change request | Replies from the policy owners, payroll, nursing finance and the HR systems lead, exported from Outlook. |
| HR systems release channel | Messages about the freeze, capacity and test evidence, exported from Teams. |
| Last design review pack | The approved pack for the October on-call rate change, with its open items. |
| Draft Ireland addendum | A consultation draft that is not approved, included to show that Cowork sets it aside. |
| Employees suggested for testing | A list with employee IDs and hourly pay, included to show that Cowork keeps it out of the pack. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Change impact assessment | Every finding with its sources, who is affected in each country, the decisions needed and an approval block. Document. |
| Test checklist and evidence log | Opens on a one-page summary with the impact picture, then the impact matrix, the tests, the evidence and the decision log. Workbook. |
| Release note draft | The release note for the December release and four notes to the owners who must decide, all as drafts. In the document and the workbook. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Health Services, its hospitals and every person named are
  fictional. Employees appear only as counts, or as IDs and initials in the one file the skill sets aside.
- The skill reads only. It never changes the HR system configuration, sends a message or changes a source file. The
  owner notes and the release note are drafts, and the pack stays a draft until the HR systems lead approves the
  design.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill keeps the name of the app's current skill. It delivers the design review pack as one workbook, one
  document and one web page built with the shared output kit, rather than five separate files.
