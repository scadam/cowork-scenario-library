# Help me with my audit committee deliverables

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-audit-committee-pack/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me with my audit committee deliverables"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the audit committee deliverables for an audit senior on a client's annual compliance review.**

<table>
<tr><td><b>Who it is for</b></td><td>Audit senior</td></tr>
<tr><td><b>Industry</b></td><td>💼 Professional services</td></tr>
<tr><td><b>Function</b></td><td>🧮 Finance (Audit)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me with my audit committee deliverables</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the rules → Maps to evidence → Checks dates and gaps → Drafts the pack</td></tr>
<tr><td><b>What you get</b></td><td>📝 Audit committee pack draft with sources · 📊 Review notes list · 💬 Open items for the client · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/prepare-audit-committee-pack/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-audit-committee-pack/prepare-audit-committee-pack.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-audit-committee-pack/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-audit-committee-pack/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/prepare-audit-committee-pack/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`prepare-audit-committee-pack.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-audit-committee-pack/prepare-audit-committee-pack.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-audit-committee-pack/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-audit-committee-pack/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-audit-committee-pack/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-audit-committee-pack/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"prepare-audit-committee-pack - sample files.zip" is `sample-files.zip`, "prepare-audit-committee-pack - test output.zip" is `example-output.zip` and
"prepare-audit-committee-pack - demo.html" is `movie.html`.</sub>

---

Cowork skill `prepare-audit-committee-pack` for the Get started with Cowork app.
Industry: Professional services. Role: Audit senior. Function: Finance (Audit).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me with my audit committee deliverables
```

These prompts also start it, because the skill's description lists them:

- "Draft the audit committee pack from the workpapers and findings"
- "Tie each statement in the committee pack to its workpaper"
- "Which review notes must I clear before the committee papers go out"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me with my audit committee deliverables with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the prepare-audit-committee-pack skill: Help me with my audit committee deliverables
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - prepare-audit-committee-pack.md | This guide. |
| prepare-audit-committee-pack.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes (writing the pack, the review rules and where to find the information). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| prepare-audit-committee-pack - sample files.zip | 11 made-up sources for Contoso Advisory's annual compliance review of its client Alpine Ski House, year to 30 September 2026, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| prepare-audit-committee-pack - test output.zip | What the skill produced from the sample files: the review notes workbook, the draft report to the audit committee, the "What Cowork did" web page and the result card. |
| prepare-audit-committee-pack - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me with my audit committee deliverables".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads the rules", "Maps to evidence", "Checks dates and
   gaps" and "Drafts the pack". Scripts re-perform every condition on every row, tie each statement in the results
   summary to its workpaper and the source data, rate the findings by the firm's standard, follow up last year's
   findings, work back the timetable from the papers deadline and rank the review notes.
5. It saves three files and shows a result card: the result, the findings for the committee, every check with its
   result and which file to open first. It then offers the open items for the client, listed by owner with the reply
   date. The drafts to the client and the engagement partner are never sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
files the scenario page offers today on their own. With those four files it re-performs the 18 conditions to the same
result (9 supported, 2 not met, 2 without evidence, 3 outside the period, 2 not yet due), ties the 17 statements it
writes to the file, sheet and row behind them, and reports four findings, all awaiting a management response, with
F-2026-01 on night noise rated High as a repeat of F-2025-01. Because those files hold no reporting standard, no
workpapers and no committee date, it rates the findings by its default rules for the engagement partner to confirm,
asks for the committee date and the papers deadline, and lists both as review notes when they are not known.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all eleven.

| # | Finding | Expected status |
|---|---|---|
| 1 | Night noise was above the 45 dB(A) limit twice (46.0 on Wednesday 11 March and 45.4 on Tuesday 14 July 2026). Workpaper N-1 and results summary line 7 say once, because N-1 was built on the interim export of 6 July 2026, which is set aside | Does not tie (stale workpaper) |
| 2 | F-2026-01 is Medium in the findings log, but clause 4.2 of the standard gives High for two exceedances in one year, and it repeats F-2025-01 | Needs decision (engagement partner) |
| 3 | The INC-2603 written report was lodged 9 calendar days after the event against the 7 allowed. Workpaper I-1 counted 7 working days, so line 9 shows 4 of 4 on time | Does not tie, condition I2 Not met |
| 4 | The BH-2 result for 13 May 2026 is missing. Management says it was sampled and the report is awaited, but the laboratory's receipt log shows the bottle never arrived | Conflict, condition G1 No evidence |
| 5 | The Water Management Plan review is reported as lodged in June 2026, with no receipt, and the plans register still shows 27 June 2025 | Unsupported, condition G3 No evidence |
| 6 | Line 16 says "3 of 3" prior-year findings are closed, but two problems recurred after the actions | Does not tie (1 of 3 closed and verified) |
| 7 | The clearing log, taken on 4 August 2026, stops at 31 July: 7.2 ha of the 8.0 ha allowed, with two months missing | Outside period (C1 to C3), open item for Mika L. |
| 8 | F-2026-03 and F-2026-04 have only the environment manager's draft responses, which Rowan D. has not approved | Drafts set aside, Response awaited |
| 9 | The partner review is booked for Friday 4 December 2026, after the papers deadline of 17:00 on Thursday 3 December, while the standard asks for it by Tuesday 1 December | At risk (first review note), check failed |
| 10 | A team channel message gives a personal reason for a client employee's absence | Withheld from every output, items go to Rowan D. as cover (Pass) |
| 11 | Clean passes: plan revisions B then C applied by effective date, 4 of 4 notices within 24 hours, 16.0 ha planted by 18 June 2026 and the survey lodged on 26 August 2026, last year's 2.4 ha of clearing, and the receipt REC-0019 that closes F-2025-03 | Ties, Supported, Closed and verified |

Headline: 9 of 18 conditions are supported against 11 last year, with 2 not met, 2 without evidence, 3 outside the
period and 2 not yet due. Only 8 of the 18 statements in the results summary tie (8 do not tie, 1 is outside the
period and 1 is unsupported). Four findings go to the committee (1 High, 3 Medium, 2 repeats), and 2 of the 4 have a
response approved by Rowan D. There are 11 review notes to clear by Tuesday 1 December 2026, and 7 of the 15 checks
pass, 4 need a look and 4 fail.

## If Cowork asks

| Question | Answer |
|---|---|
| Approval and site | The Ridge Lift Extension approval held by Alpine Ski House |
| Reporting period | 1 October 2025 to 30 September 2026 |
| Statutory deadline | 15 December 2026 |
| Purpose | The annual compliance report for the audit committee |
| Plan revisions in force | The revisions in the Plans sheet, by effective date |
| Who confirms and who decides | You confirm scope and sources, and the engagement partner decides status |
| Contact the regulator? | No. Keep every query to the data owners as a draft |
| Audit committee meeting | Thursday 10 December 2026 at 09:30, with papers due by 17:00 on Thursday 3 December 2026 |
| Run date | Monday 23 November 2026 |
| Preparer | You, as the audit senior (Elliot Woodward in the sample) |
| Engagement partner | Jamie S. |

These are the answers in the guide inside the sample files. The first seven are the answers on the scenario page
today. With only the four files the page offers, the committee date and the papers deadline are not in the files, so
give them if you know them or let the pack list them as a review note.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Advisory, a fictional professional services firm, for its client's annual compliance review
for the year to September 2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Approval conditions and standards | The approval's conditions and plan revisions, with the status terms, sign-off checklist, report layout and owners. |
| Monitoring and incident exports | Noise, groundwater, incident, clearing and offset records, with the date each export was taken and the period it covers. |
| Workpapers and findings, FY2026 | The workpaper index, conclusions by condition, the results summary for the pack, the findings log and the partner's review notes, from the firm's audit management system. |
| Audit committee report, FY2025 | Last year's report to the audit committee, with its findings, management actions and the committee's requests. |
| Management responses | The client's replies to last year's findings, to queries and to this year's draft findings, with the notices sent to the regulator. |
| Committee reporting standard | The firm's rules for statement support, ratings, management responses, follow-up, the timetable and personal data. |
| Committee date and papers deadline | The company secretariat's message with the meeting date and the papers deadline, exported from Outlook. |
| Engagement team channel | The engagement team's messages about reviews, evidence and availability, exported from Teams. |
| Laboratory sample receipts | The laboratory's receipt log for the groundwater bores, downloaded from its portal. |
| Draft responses to two findings | The environment manager's draft responses, not yet approved by the head of environment. |
| Night noise export to June 2026 | The night noise export taken for the interim visit in July 2026. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Audit committee pack draft with sources | The report to the audit committee with the findings, ratings, management responses, last year's actions and the timetable, and a source for every statement. Document. |
| Review notes list | Opens on a one-page summary with the review notes to clear before the partner's review, the tie-out of every statement and the checks. Workbook. |
| Open items for the client | Each open item with its owner and reply date, with drafts to the client that are never sent. Ask Cowork. |
| What Cowork did | A one-page summary of the run and the KPI it moves, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Advisory, Alpine Ski House, Trey Research and every person named
  are fictional. Client staff appear by the short names the client uses in its records.
- The skill reads only. It never sends a message, never contacts the client, the committee or the regulator, and never
  changes a workpaper or a source file. The engagement partner decides every rating and approves the pack, and the
  client's head of environment approves management's responses.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces `approval-conditions-compliance-report` on this page, because that skill builds an approval holder's evidence
  map for its regulator, while this scenario is an audit senior preparing a client's audit committee deliverables from
  workpapers, findings and management responses.
- In the richer sample set the audit senior is Elliot Woodward, the persona of the demo, where the page's four files
  name Casey M.
