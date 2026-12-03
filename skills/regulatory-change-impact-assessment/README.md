# Help me assess the impact of a regulatory change

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/regulatory-change-impact-assessment/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me assess the impact of a regulatory change"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the source-traced impact assessment of a new or changed regulation for a regulatory change lead.**

<table>
<tr><td><b>Who it is for</b></td><td>Regulatory change lead</td></tr>
<tr><td><b>Industry</b></td><td>☂️ Insurance</td></tr>
<tr><td><b>Function</b></td><td>🛡️ Risk and compliance (Compliance)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me assess the impact of a regulatory change</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the rules → Maps to evidence → Checks dates and gaps → Drafts the pack</td></tr>
<tr><td><b>What you get</b></td><td>📊 Impact assessment workbook · 📝 Committee paper · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/regulatory-change-impact-assessment/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/regulatory-change-impact-assessment/regulatory-change-impact-assessment.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/regulatory-change-impact-assessment/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/regulatory-change-impact-assessment/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/regulatory-change-impact-assessment/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`regulatory-change-impact-assessment.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/regulatory-change-impact-assessment/regulatory-change-impact-assessment.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/regulatory-change-impact-assessment/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/regulatory-change-impact-assessment/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/regulatory-change-impact-assessment/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/regulatory-change-impact-assessment/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"regulatory-change-impact-assessment - sample files.zip" is `sample-files.zip`, "regulatory-change-impact-assessment - test output.zip" is `example-output.zip` and
"regulatory-change-impact-assessment - demo.html" is `movie.html`.</sub>

---

Cowork skill `regulatory-change-impact-assessment` for the Get started with Cowork app.
Industry: Insurance. Role: Regulatory change lead. Function: Risk and compliance (Compliance).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me assess the impact of a regulatory change
```

These prompts also start it, because the skill's description lists them:

- "Assess these new requirements against our policies and controls"
- "Prepare the impact assessment pack for this regulation"
- "Which first-line plans miss the regulator's dates"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me assess the impact of a regulatory change with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the regulatory-change-impact-assessment skill: Help me assess the impact of a regulatory change
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - regulatory-change-impact-assessment.md | This guide. |
| regulatory-change-impact-assessment.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes (finding the sources, writing the narrative, and the rating and date rules). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| regulatory-change-impact-assessment - sample files.zip | 11 made-up sources for Contoso Insurance Company, which is assessing a made-up Operational Resilience Standard for Insurers published on 29 September 2026, plus a guide. Your own files are never touched. |
| regulatory-change-impact-assessment - test output.zip | What the skill produced from the sample files: the impact assessment workbook, the committee paper, the "What Cowork did" web page and the result card. |
| regulatory-change-impact-assessment - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me assess the impact of a regulatory change".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads the rules, maps to evidence, checks dates and gaps and drafts the pack, showing each step as a task. It
   asks only what the files do not settle, such as the committee date or the house buffer, in one question card.
5. It saves three files and shows a result card: the key figures, the items for review, every check with its result
   and which file to open first. The challenges to owners, the reminder and the question to Legal are drafted in the
   paper and the workbook and are never sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
sample files offered on the current scenario page (final text, policy and control library, prior impact assessment and
first-line responses): it finds the same ratings and the same date problems, and says that no incident, third-party or
scenario test register was supplied, so those cross-checks could not run.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all thirteen.

| # | Finding | Expected status |
|---|---|---|
| 1 | The final text of 29 September 2026 is used. The consultation draft of 16 March 2026 is set aside and only lists the 5 paragraphs that changed: 4.2 moved from 24 to 12 hours, 5.1 to 5.3 now apply from 1 January 2028, and 6.2 became a "should" | Set aside |
| 2 | 4.2, notify a major incident within 12 hours: POL-02 clause 5 allows 48 hours, control CTL-131 failed its last test on 9 March 2026 and 2 of 3 major incidents in 2026 took longer than 12 hours, yet Operations rates it Met (R-07) | Gap |
| 3 | 4.2 applies from Friday 1 January 2027 and its latest house date, Wednesday 2 December 2026, passes before the committee on 8 December, so an interim arrangement needs a decision now | Needs decision |
| 4 | 3.3, service mapping: Technology rates it Met (R-05), but control CTL-120 was last tested on 30 August 2025, more than 12 months ago, and the audit re-test (ISS-2026-022) is overdue | Conflict (rated Partly met) |
| 5 | 4.4, post-incident review within 30 days: plan R-09 lands on 30 September 2027, 91 days after the 1 July 2027 operative date, and the policy allows 45 days | Late |
| 6 | 5.3, tested exit plans: POL-03 clause 9 does not mention testing, control CTL-142 is retired and plan R-12 has no owner. Procurement quotes exit plans for 52 of 60 arrangements (87%), which hides that only 3 of the 8 critical arrangements have one and none has been tested | Gap (plan needs an owner) |
| 7 | Plans R-11 (5.2), R-13 (6.1) and R-14 (6.2) land 17, 1 and 16 days before their operative dates, inside the 30-day house buffer | At risk |
| 8 | 2.3 and 7.1 rest on a draft policy (POL-06 v2) and a draft control (CTL-161), so both are Gap rather than the Partly met the first line claims | Unsupported |
| 9 | Claims has not responded on 3.2 (due 13 November 2026, 6 business days overdue, owner away until 30 November with a delegate named), and claims payment has no impact tolerance | Open |
| 10 | Paragraph 1.2: whether the home-market business of the Branch Office is in scope. Legal gives its view on 4 December 2026, after the papers date | Question for Legal |
| 11 | The incident register's Notes column holds policyholder initials, policy numbers and telephone numbers. The pack cites incidents by ID only | Pass |
| 12 | Clean passes: 7 of 17 requirements are Met on current evidence (2.1, 2.2, 3.1, 4.1, 4.3, 5.1 and 7.2) | Met |
| 13 | The 2025 action to add contract end dates to the third-party register was due on 30 September 2026 and is still open. It is linked to 5.1 rather than opened again | Open |

Headline: 7 of 17 requirements are met, 5 are partly met and 5 are gaps, and paragraph 1.2 is a question for Legal.
6 of 7 first-line plans land within their regulatory dates (86%), but only 2 clear the 30-day house buffer with a named
owner. 16 checks ran: 3 passed, 4 need a look and 9 failed. The pack proposes 3 actions where no plan exists, asks the
committee for 3 decisions and drafts 6 messages, none of them sent.

On the four files from the current scenario page alone, the run finds findings 2 to 10, 12 and 13 with the same
statuses, without the details that only the registers, mail and Teams messages hold (the incident times, the 87% figure,
the Claims delegate and the date of Legal's view). Finding 1 shows as a pass because no consultation draft is among
those files, and finding 11 needs the incident register.

## If Cowork asks

| Question | Answer |
|---|---|
| Assessment | Operational Resilience Standard for Insurers |
| Entity and market | Contoso Insurance Company, home market only |
| Text to use | The final text published on 29 September 2026, not the draft |
| Committee date | Executive Risk Committee, Tuesday 8 December 2026 |
| Papers due | Tuesday 1 December 2026 |
| Rating scale | Met, Partly met, Gap, Question for Legal |
| Date buffer | The house buffer in the House rules sheet (30 calendar days) |
| Approvals | Everything is a proposal for you to review. Nothing is sent |
| Evidence date | Monday 23 November 2026, as in the intake note |
| Who approves the paper | Lidia Holloway, Chief Compliance Officer |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Insurance, a fictional insurer, assessing a made-up resilience standard published on
29 September 2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Regulatory text and guidance | The final standard with each requirement and its operative date, the regulator's response to feedback, and its questions and answers. |
| Policy and control library | Policy clauses with version and status, the control library with owner, status and last test result, and the open issues and actions. |
| Prior impact assessment | Last year's impact assessment paper for a third-party guideline, with its actions, decisions and lessons. |
| First-line responses and intake | Business unit self-assessments with evidence and planned actions, the intake note, the owner directory and the house rules. |
| Consultation draft | The March 2026 consultation draft, kept only to show what changed. It is never assessed. |
| Regulatory change procedure | The house procedure: roles, rating scale, evidence rules, date buffer, risk acceptance, the paper and privacy. |
| Major incident register | The 2026 major incidents with their classification and notification times, from the IT service management tool. |
| Third-party register | Every active third-party arrangement, with criticality, due diligence and exit plans, from the vendor management system. |
| Scenario testing results | Important business services, impact tolerances and this year's scenario tests, from the business continuity tool. |
| First-line owner emails | Replies from first-line owners, Legal and the Chief Compliance Officer, exported from Outlook. |
| Regulatory change channel | Messages about the standard, exported from Teams. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Impact assessment workbook | Opens on a one-page summary with readiness by operative date, then the obligations register, the clause-to-control mapping and the first-line plans checked against their dates. Workbook. |
| Committee paper | The impact assessment with the clause-to-control mapping, the first-line action plan drafts, the decisions for the committee and the open questions for owners and Legal. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Insurance, the Operational Resilience Standard for Insurers, the
  Regulator and every person named are fictional.
- The skill reads only. It never sends a message, submits a return, approves a plan, accepts a risk or changes a
  policy, control, register or source file. The pack stays a draft until the Chief Compliance Officer approves it, and
  only the Executive Risk Committee can accept a risk that runs beyond an operative date.
- Customer details in the registers stay out of every output. Incidents are cited by their ID.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `regulatory-change-impact-assessment` after the scenario title, so that Cowork picks it when
  someone types the prompt. It was published before as `impact-assessment-pack`.
