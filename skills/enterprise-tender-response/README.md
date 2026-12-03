# Help me respond to an enterprise tender

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/enterprise-tender-response/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me respond to an enterprise tender"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Builds the requirements register and compliance matrix for an enterprise tender for an enterprise bid manager, then drafts the response from the approved bid library with a source under every answer and routes every gap to a named owner with a needed-by date.**

<table>
<tr><td><b>Who it is for</b></td><td>Enterprise bid manager</td></tr>
<tr><td><b>Industry</b></td><td>📡 Telecom, media and advertising</td></tr>
<tr><td><b>Function</b></td><td>🤝 Enterprise sales and bids</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me respond to an enterprise tender</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every page → Builds the matrix → Drafts from approved content → Routes the gaps</td></tr>
<tr><td><b>What you get</b></td><td>📊 Compliance matrix · 📝 Response draft with sources · 💬 Gaps and owners · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/enterprise-tender-response/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/enterprise-tender-response/enterprise-tender-response.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/enterprise-tender-response/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/enterprise-tender-response/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/enterprise-tender-response/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`enterprise-tender-response.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/enterprise-tender-response/enterprise-tender-response.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/enterprise-tender-response/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/enterprise-tender-response/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/enterprise-tender-response/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/enterprise-tender-response/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"enterprise-tender-response - sample files.zip" is `sample-files.zip`, "enterprise-tender-response - test output.zip" is `example-output.zip` and
"enterprise-tender-response - demo.html" is `movie.html`.</sub>

---

Cowork skill `enterprise-tender-response` for the Get started with Cowork app.
Industry: Telecom, media and advertising. Role: Enterprise bid manager. Function: Enterprise sales and bids.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me respond to an enterprise tender
```

These prompts also start it, because the skill's description lists them:

- "Respond to an enterprise pursuit and tender"
- "Build the requirements register for this RFP"
- "What are the mandatory requirements in this tender?"
- "Draft our tender response from the bid library"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me respond to an enterprise tender with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the enterprise-tender-response skill: Help me respond to an enterprise tender
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - enterprise-tender-response.md | This guide. |
| enterprise-tender-response.zip | The skill: SKILL.md, the scripts that read the pack, build the register, match every question to the bid library and build every file, the welcome card and three reference notes (finding the sources, writing the draft, the tender rules). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| enterprise-tender-response - sample files.zip | 11 made-up sources for Contoso Networks' response to a Woodgrove Bank tender received in November 2026, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| enterprise-tender-response - test output.zip | What the skill produced from the sample files: the requirements register and compliance matrix workbook, the response draft with sources, the "What Cowork did" web page and the result card. |
| enterprise-tender-response - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me respond to an enterprise tender".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads every page", "Builds the matrix", "Drafts from
   approved content" and "Routes the gaps".
5. After "Builds the matrix" it shows the register in brief (the questions against the client's index, the mandatory
   requirements by status and the business days to each deadline) and asks the bid manager to confirm it before any
   drafting starts. This is the one person step, and the only question when the sample files are used.
6. It drafts every answer from approved, current bid library wording, gives every gap one named owner and a needed-by
   date, saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first. The requests to owners, the clarification and the decision note are drafts that are never
   sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
files the scenario page offers today (the invitation, the questionnaire and pricing schedule, the bid library and
partner input, and the June 2025 past response) on their own. When Cowork asks which date to count deadlines from,
answer 20 November 2026, as the page says. On those four files it finds 30 of the 31 questions (5.4 missing), Appendix
C missing, 15 mandatory requirements with 8 met or planned, four-hour on-site response not met at the island branches,
requirement 7.2 with no question and no approved answer for the priority 1 target. 17 of 30 answers are drafted from
approved content. With no bid team contacts in those files, each of the 23 open items goes to the library owner team.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Question 5.4 is missing: the invitation's index lists 31 questions, the workbook holds 30, and question 5.6 builds on 5.4. The clarification asking for it needs confirming by 12:00 UTC on Tuesday 24 November | Needs decision |
| 2 | Appendix C (data processing terms) is listed in the invitation but is not in the pack, so requirement 4.4 and question 4.5 cannot be confirmed | Gap |
| 3 | Requirement 7.2, a named implementation lead with at least five years of experience, has no question. The cover letter names Lee Gu, who offered in the Teams channel | No question |
| 4 | On-site response within 4 hours is required at every branch. 114 of 120 branches are reached within 4 hours and the 6 island branches within 8. Fabrikam offers resident engineers at US$9,800 a month | Not met, decision for Patti Fernandez |
| 5 | 99.95% availability at every branch is approved only where a branch has two links, and the serviceability check finds 9 branches with one link (99.0 to 99.5% by design) | Not met, decision for Patti Fernandez |
| 6 | Clarifications close in 2 business days and the response is due in 9, both under the bid team's flags | At risk |
| 7 | Version trap: the May 2026 library export and the June 2025 Tailspin Toys response say 99.99% at every site and a 72-hour incident notice, both superseded. The draft uses the current library (24 hours, so requirement 6.6 is met) | Set aside, resolved |
| 8 | Prices must be firm for 180 days, to Tuesday 1 June 2027, beyond the rate card's validity of 31 March 2027, and no approved answer states a price validity | Needs decision |
| 9 | Priority 1 resolution within 8 hours has no approved answer. SL-16 is a draft and is not used, and the service review that would approve it meets after the clarification window closes | Gap, Nestor Wilke by 24 November |
| 10 | Capacity planning (SL-18) was last reviewed 13 months ago and service credits (SL-10) refer to a "standard schedule" that is not in the pack | To confirm |
| 11 | References: the library says five are cleared, but the register shows A. Datum Corporation lapsed on 30 September 2026 and Tailspin Toys never cleared. The draft names three current references by contact role only, with no contact details | Supported, privacy guard |
| 12 | Clean passes: ISO 27001 valid to 31 July 2029, a 24-hour service desk, 13 implementation waves finishing on 23 July 2027 against 30 September 2027, and 8 of 8 pricing lines mapped to the rate card | Pass |

The security lead, Isaiah Langer, is on leave for most of the window, so the security item goes to the backup,
Henrietta Mueller, as the bid team contacts say. Headline: 23 of 30 answers are drafted from approved content (17 ready, 4 to confirm and 2 in
conflict), 6 are gaps and the pricing schedule is priced separately. 10 of 17 mandatory requirements are met or
planned. 19 open items go to 9 people, with 3 decisions for Patti Fernandez by 12:00 UTC on Tuesday 24 November 2026.
The response is due at 12:00 UTC on Thursday 3 December 2026. The run lists 12 findings and 18 checks (8 passed, 5
warnings and 5 failed).

## If Cowork asks

| Question | Answer |
|---|---|
| Which tender? | The Woodgrove Bank managed network and voice tender, WGB-RFP-2026-07 |
| Folder and client boundary | The Woodgrove Bank tender pack and Contoso Networks' own bid sources in this folder, Woodgrove Bank only |
| Count deadlines from | 20 November 2026 |
| Where to save the register | In the same folder, as a new Excel workbook, with the response draft beside it |
| Who confirms the register | You, as bid manager, before any drafting starts |
| Send clarifications? | No. List them for the bid manager to confirm |
| Who approves the submission | Patti Fernandez, Head of enterprise sales |
| Preparer | Saki Wada, Enterprise bid manager |

These are the answers in the guide inside the sample files. With only the four files the scenario page offers today,
the answers on that page apply.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Networks, a fictional telecom provider, for a bank's tender received in November 2026. It is
safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Tender invitation | The bank's invitation from its supplier portal: scope, the documents in the pack, the index of questions, the timetable, the submission rules and the mandatory requirements. |
| Questionnaire and pricing schedule | The questionnaire with its limits and scoring, and the structure of the pricing schedule, as tabs of a workbook. |
| Bid library and partner input | Approved answers with owner, review date and status, the rate card, the partner's coverage and response times, and the bid team's rules. |
| Past response, June 2025 | A response Contoso Networks submitted to an earlier tender, with the answers it gave. |
| Site serviceability check | Every branch and operations centre with its primary access, second link and design availability, from the network planning tool. |
| Assurance and reference register | Certificates and policies from the compliance system, and the reference customers with their clearance dates. |
| Bid team contacts and RACI | Owners and backups by topic, planned leave and the internal bid plan. |
| Decision to bid | The email from the head of enterprise sales with the conditions for this bid. |
| Partner response | The partner's email on coverage, response times, lead times and an option for the island branches. |
| Bid team channel | Messages from the bid team's Teams channel for this tender. |
| Bid library export, May 2026 | An older export of the same library, left in the folder. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Compliance matrix | Opens on a one-page summary with the mandatory requirements that need action first, the answers by section and the checks. Workbook. |
| Response draft with sources | Every answer in the client's order from approved library content, with its source and a review note, and the cover letter. Document. |
| Gaps and owners | Every gap with one named owner and a needed-by date, with the requests drafted for each owner. Ask Cowork. |
| What Cowork did | A one-page summary of the run and the KPI it moves, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Networks, Woodgrove Bank, the other companies and every person
  named are fictional.
- The skill reads only. It never submits anything to a client portal, sends a message, enters a price or changes a
  source file. The bid manager confirms the register, and the response stays a draft until the head of enterprise
  sales approves the submission.
- The skill also delivers the response draft from the bid library and the gaps with owners that the scenario page
  promises, after the bid manager confirms the register.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `enterprise-tender-response` after the scenario title, so that Cowork picks it when someone types
  the prompt. It was published before as `tender-intake-register`.
