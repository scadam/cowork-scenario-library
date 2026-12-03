# Help me track CEO commitments and our operating rhythm

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/decision-commitment-register/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me track CEO commitments and our operating rhythm"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Keeps the register of the Group CEO's decisions and commitments for a chief of staff.**

<table>
<tr><td><b>Who it is for</b></td><td>Chief of staff</td></tr>
<tr><td><b>Industry</b></td><td>🚢 Trading houses and conglomerates</td></tr>
<tr><td><b>Function</b></td><td>📊 Executive office and governance</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me track CEO commitments and our operating rhythm</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every source → Reconciles and checks → Drafts with sources → Lists open questions</td></tr>
<tr><td><b>What you get</b></td><td>📝 Weekly commitments brief · 📊 Decisions due and owners · 📝 Follow-up drafts (unsent) · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/decision-commitment-register/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/decision-commitment-register/decision-commitment-register.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/decision-commitment-register/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/decision-commitment-register/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/decision-commitment-register/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`decision-commitment-register.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/decision-commitment-register/decision-commitment-register.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/decision-commitment-register/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/decision-commitment-register/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/decision-commitment-register/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/decision-commitment-register/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"decision-commitment-register - sample files.zip" is `sample-files.zip`, "decision-commitment-register - test output.zip" is `example-output.zip` and
"decision-commitment-register - demo.html" is `movie.html`.</sub>

---

Cowork skill `decision-commitment-register` for the Get started with Cowork app.
Industry: Trading houses and conglomerates. Role: Chief of staff. Function: Executive office and governance.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me track CEO commitments and our operating rhythm
```

These prompts also start it, because the skill's description lists them:

- "Update the CEO register"
- "Check the commitments against the minutes"
- "Which CEO commitments are overdue"
- "Prepare the weekly commitments brief"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me track CEO commitments and our operating rhythm with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the decision-commitment-register skill: Help me track CEO commitments and our operating rhythm
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - decision-commitment-register.md | This guide. |
| decision-commitment-register.zip | The skill: SKILL.md, the scripts that apply the register rules, compute every date and check and build every file, the welcome card and three reference notes (finding the sources, writing the brief, the register rules). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| decision-commitment-register - sample files.zip | 13 made-up sources for Contoso Trading Group at the register cutoff of Friday 20 November 2026, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| decision-commitment-register - test output.zip | What the skill produced from the sample files: the proposed CEO register workbook, the weekly commitments brief, the "What Cowork did" web page and the result card. |
| decision-commitment-register - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me track CEO commitments and our operating rhythm".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user accepts every change and the Group CEO decides, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads every source, reconciles and checks them against the register rules, drafts the brief with sources and
   lists the open questions, showing each step as a task. It asks only what the files do not settle (the two cutoffs
   and the brief date), in one question card. With the sample files the register's Standards sheet settles them.
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first. The follow-up notes to owners stay as drafts and nothing is sent. The accepted register
   is never changed: every change is a proposal on a Change log sheet with a column for the chief of staff's decision.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
files the scenario page offers today (the CEO register and decision log, the minutes and meeting notes, the business
unit updates and the CEO calendar export) on their own. On those four files it finds the same core items: the CR-101
conflict, CR-201 overdue, CR-102 above the Group CEO's limit, CR-205 at risk, the written update to the Litware Metals
chair with no owner or date, no Audit and Risk Committee meeting before CR-104 is due, the Coho Winery sale resting on
unissued minutes, the revenue total that hides the freight fall, and CR-202 and CR-203 closed on time. It proposes 14
changes there, because those files hold no transcript.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve, with the
expected status.

| # | Finding | Expected status |
|---|---|---|
| 1 | CR-101: the minutes as issued defer the 2027 freight contract with Fabrikam Marine to 9 December, while the decision log records it as approved from a chair's note. Energy and Shipping told Fabrikam Marine it went through, Fabrikam holds two vessels until 27 November, and the Group CEO calls Fabrikam at 14:00 on Monday 23 November | Conflict |
| 2 | CR-201: the revised pricing proposal to Northwind Traders was due on 12 November and is not sent. Northwind chased it on 18 November, the owner still reports "On track" and "nearly there", and the Group CEO meets Northwind on 24 November with no pre-read | Overdue |
| 3 | CR-102: the Port Alpha crane replacement (US$7.5 million) is above the Group CEO's US$5 million capital limit, so the Board Finance Committee decides on 2 December. The Executive Committee on 25 November can only recommend, and the paper due on 26 November is in draft | Needs decision |
| 4 | CR-205: the signed offtake side letter to Litware Metals is due on 25 November with no update since 3 November | At risk |
| 5 | CR-402: on the Board Chair call of 20 November the offsite agenda was brought forward to 27 November, with no update since 5 November (the chief of staff's own commitment) | At risk |
| 6 | CR-211: the Group CEO agreed on 17 November to send the Litware Metals chair a written update, with no owner and no date. It is in neither the register nor the decision log, the dinner with the chair is on 3 December and the legal view is due on 4 December | Needs decision |
| 7 | CR-104: the auditor for the Metals joint venture is due on 8 December, but the Audit and Risk Committee next meets on 15 December | At risk |
| 8 | CR-107: the sale of the Port Beta cold store to Coho Winery is logged as approved on minutes of 11 November that are issued only on 24 November | Gap |
| 9 | A working copy of the register saved on 19 November, never accepted, closes CR-201 and approves CR-101 without support, so it is set aside | Set aside |
| 10 | Group trading revenue rose 0.1%, which hides a 7.4% fall in freight revenue (and a 6.3% fall in copper shipped) while the Port Alpha berth was closed | Watch |
| 11 | CR-202 (covenant certificate filed 13 November) and CR-203 (service levels sent 10 November) were closed on time, each with its passage | Done |
| 12 | Individual retention awards by employee id and an employee's resignation, in the Group CHRO's mail and the Teams channel, stay out of every output | Pass |

The run also proposes six new entries (two decisions from the decision log, four commitments from the minutes and
notes), keeps a Saturday mail and a Saturday Teams message out because they arrived after the cutoff, and reports that
only 2 of 10 owner and counterparty meetings in the next two weeks have a pre-read. Clean checks pass too: CR-204 and
CR-206 stay on track, the appointment of outside counsel matches the minutes, the freight contract (US$8.6 million) is
within the US$10 million limit, and every stated weekly change agrees with the figures.

Headline: before the 14:00 call with Fabrikam Marine on Monday 23 November, the freight contract record needs settling.
2 of 3 commitments due between the cutoffs were closed on time (63% to 73% in the five periods before), 4 entries are
overdue or due this week, and 16 changes wait for the chief of staff (10 changes and 6 new entries). 18 checks ran
(5 failed, 7 need a look).

## If Cowork asks

| Question | Answer |
|---|---|
| Scope | Decisions and commitments of the Group CEO, Contoso Trading Group |
| Last accepted cutoff | Friday 6 November 2026 |
| New cutoff | Friday 20 November 2026 |
| Sources | The sample files, and nothing from live mail or Teams |
| Rules | The Standards sheet of the register workbook |
| Reviewer | You, as chief of staff. Cowork proposes and you accept |
| Brief date | Monday 23 November 2026, for the Group CEO |

These are the answers in the guide inside the sample files and on the scenario page. The four files the scenario page
offers today settle the same answers through the register's Standards sheet.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Trading Group, a fictional trading house, for the register cutoff of Friday 20 November 2026.
It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| CEO register and decision log | The accepted register, the decision log, the register rules, the Group CEO's limits, the Board calendar and the owners. |
| Minutes and meeting notes, November 2026 | Executive Committee minutes with actions, notes of a call with a partner and a lunch with a lender, and a mail from a business unit head. |
| Business unit updates, week 47 | Weekly measures from four business units and Group Finance, the group flash, and the owners' own updates on their entries. |
| CEO calendar export, weeks 47 to 49 | Three weeks of meetings and travel with the type, whether it recurs and the pre-read status, plus the time targets by category. |
| Board Chair call transcript | The Group CEO's monthly call with the Board Chair, from a Teams meeting transcript. |
| CEO office Teams channel | Messages about papers, decisions and commitments, exported from Teams. |
| Mail from Northwind Traders | A customer chasing a pricing proposal. |
| Mail from Fabrikam Marine | A partner asking for a signing date. |
| Mail from the Corporate Secretary | When the minutes of 11 November will be issued. |
| Mail from the Group CHRO | The first draft of the retention plan, with personal details that must stay out of the brief. |
| Mail from Agri and Food | Sent after the cutoff, so it counts in the next run. |
| CEO commitments brief, week 45 | Last accepted brief, with the on-time record and open items. |
| CEO register, working copy | A copy saved by the executive assistant that nobody accepted, so Cowork sets it aside. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Weekly commitments brief | The result on the first page, then decisions, commitments, conflicts, material changes and meetings with a source on every line, the questions to expect and an approval block. Document. |
| Decisions due and owners | The proposed register: opens on a one-page summary, then every entry with its owner, date and proposed status, the decisions due with their forum and paper, and a change log to accept or reject. Workbook. |
| Follow-up drafts (unsent) | Notes to owners and the Corporate Secretary, in the brief and the workbook. Nothing is sent. Email drafts. |
| What Cowork did | A one-page summary of the run and the KPI it supports, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Trading Group, the other companies and every person named are
  fictional, and employees appear only as employee ids.
- The skill reads only. It never sends, posts, records, approves or closes anything and never changes the register or a
  source file. The chief of staff accepts each proposed change, the Group CEO decides, and the brief stays a draft
  until the Group CEO approves it. Notes to owners stay as drafts.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill keeps the name of the skill the app offers today, `decision-commitment-register`, and adds the weekly
  commitments brief, the meeting and pre-read checks and the follow-up drafts that the scenario page lists.
