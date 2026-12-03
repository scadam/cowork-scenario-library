# Help me put together a technology-transfer proposal pack

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-tech-transfer-proposal/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me put together a technology-transfer proposal pack"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the technology-transfer proposal pack for a CDMO business development scientist answering a client's request for proposal.**

<table>
<tr><td><b>Who it is for</b></td><td>CDMO business development scientist</td></tr>
<tr><td><b>Industry</b></td><td>🩺 Healthcare and life sciences</td></tr>
<tr><td><b>Function</b></td><td>🤝 Business development</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me put together a technology-transfer proposal pack</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every page → Builds the matrix → Drafts from approved content → Routes the gaps</td></tr>
<tr><td><b>What you get</b></td><td>📝 Proposal pack draft with sources · 📊 Risk and omission checklist · 📝 Questions for the client (unsent) · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/prepare-tech-transfer-proposal/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-tech-transfer-proposal/prepare-tech-transfer-proposal.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-tech-transfer-proposal/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-tech-transfer-proposal/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/prepare-tech-transfer-proposal/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`prepare-tech-transfer-proposal.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-tech-transfer-proposal/prepare-tech-transfer-proposal.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-tech-transfer-proposal/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-tech-transfer-proposal/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-tech-transfer-proposal/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-tech-transfer-proposal/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"prepare-tech-transfer-proposal - sample files.zip" is `sample-files.zip`, "prepare-tech-transfer-proposal - test output.zip" is `example-output.zip` and
"prepare-tech-transfer-proposal - demo.html" is `movie.html`.</sub>

---

Cowork skill `prepare-tech-transfer-proposal` for the Get started with Cowork app.
Industry: Healthcare and life sciences. Role: CDMO business development scientist. Function: Sales and marketing
(business development).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me put together a technology-transfer proposal pack
```

These prompts also start it, because the skill's description lists them:

- "Prepare the proposal pack for this client request"
- "Check this request against our process, capacity and evidence"
- "Which requirements in this request can we not meet"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me put together a technology-transfer proposal pack with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the prepare-tech-transfer-proposal skill: Help me put together a technology-transfer proposal pack
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - prepare-tech-transfer-proposal.md | This guide. |
| prepare-tech-transfer-proposal.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes (finding the sources, writing the proposal and the rules the scripts apply). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| prepare-tech-transfer-proposal - sample files.zip | 11 made-up sources for Contoso Biomanufacturing answering Trey Research's request for the TR-204 antibody, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| prepare-tech-transfer-proposal - test output.zip | What the skill produced from the sample files: the risk and omission checklist, the proposal pack draft, the "What Cowork did" web page and the result card. |
| prepare-tech-transfer-proposal - demo.html | A 98-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me put together a technology-transfer proposal pack".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads every page", "Builds the matrix", "Drafts from
   approved content" and "Routes the gaps". Scripts reconcile the revisions, recompute the quantity from the titre and
   the step yields, plan the suite slots, check the evidence, the content and the pricing rules, and rank the
   findings. Cowork writes only the words: the proposal draft from approved content, the questions and the drafts.
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first. The questions for the client and the requests to specialists stay as drafts.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
files the scenario page offers today (the request letter, the requirements and molecule data, the process, capacity
and pricing rules, and the prior proposal) on their own. On those four files 15 of 28 requirements are covered as
asked and it lists nine findings: the same quantity gap, R-12 missing from the export (its text is not in those files,
so the client is asked for it), the certificate, the held slot, the payment terms, the shipping scope and the one-day
handover, plus the evidence that waits for a confidentiality agreement, which those files do not show. The resin is in
time at the 8-week lead time those files give, so it becomes a condition rather than a risk. Without a bid review date,
internal decisions are due three business days before the proposal.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Kind | Expected status |
|---|---|---|---|
| 1 | Three GMP batches make about 11.1 kg (10.4 to 11.9 kg across the titre range) against the 12.0 kg that notice B-1 sets for R-04. The engineering batch does not count (CL-1). Four batches would give 14.9 kg | Conflict between the request and our process data | Gap |
| 2 | R-12 is in the letter's index (28 requirements, 6 Quality) but missing from the revision B export (27, 5 Quality), with no notice. Revision A has it: a 36-month stability study, where approved content covers 24 months | Problem hidden by an aggregate | Query client |
| 3 | The supplier's notice sets the resin lead time at 14 weeks while the process sheet still says 8. Ordered at award on 18 December 2026, the resin arrives on 26 March 2027, four days after the engineering batch starts | Conflict between two sources, date at risk | At risk |
| 4 | The GMP certificate EV-01 expires on 26 February 2027, before GMP batch 1 on 26 April 2027. The renewal inspection is booked for January | Expiring document | At risk |
| 5 | A fourth GMP batch released by 30 July 2027 fits only in slot C-27-04, held for open bid BD-2026-109. B-27-06 is held for a lost bid but ends too late | Needs a human decision | Needs decision |
| 6 | Notice B-3 changes R-20 to net 90 days, beyond the net 60 days the pricing rules allow with the Finance Director's approval | Term beyond policy | Needs approval |
| 7 | Nobody has said whether shipping and its validation are in scope. The prior proposal added it by change order, the content block is a draft and EV-09 is in review | Omission that surfaces after signing | Query client |
| 8 | Only one business day separates the engineering batch from GMP batch 1, while the approved approach needs a signed report first | Date at risk | At risk |
| 9 | The Teams claim that titre rises at 2,000 L, so three batches make 12 kg, has no data behind it | Unsupported claim | Unsupported |
| 10 | Revision A of the export is superseded and used only to recover the wording of R-12 | Version trap | Set aside |
| 11 | Only approved, current content is reused: a draft, a retired and an overdue block and the 2025 terms are left out, and another client's details stay out of the proposal | Privacy and confidentiality guard | Pass |
| 12 | Evidence is offered only when released and under its sharing rule, with the confidentiality agreement signed on 20 October 2026 | Clean pass | Pass |

Headline: 17 of 28 requirements are covered as asked, 2 with a condition and 9 need an answer, an approval or a fix.
Seven questions for Trey Research are due on Friday 27 November 2026, and six decisions and two confirmations have
named owners before the bid review on Monday 30 November 2026. The pack holds no prices.

## If Cowork asks

| Question | Answer |
|---|---|
| Which request and revision? | TR-204 from Trey Research, revision B of 2026-11-12 |
| Source set | Only the files in this kit |
| Dates to track | Questions to the client by 2026-11-27, proposal by 2026-12-04 |
| Prices in the pack? | No. Keep prices out and flag commercial terms that need approval |
| Evidence to cite | Only items the evidence register marks as released, with their sharing rule |
| Who decides? | The VP business development (Patti Fernandez). You prepare the pack |
| Questions to the client | Draft them for you to review. Send nothing |
| As at which date? | Monday 23 November 2026, the date of the latest file |
| When is the bid review? | Monday 30 November 2026 at 10:00, with Patti Fernandez |

These are the answers in the guide inside the sample files. The first seven are the answers on the scenario page today,
with the decider's name added.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Biomanufacturing, a fictional contract manufacturer of biologic medicines, answering a request
received in autumn 2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Request for quotation, revision B | The client's letter: scope, key dates, revision notices, clarification answers, the requirements index and the contacts. |
| Requirements and molecule data | The client's requirements export with the revision of each, and the molecule data sheet for the antibody. |
| Process, capacity and pricing rules | Process steps with yields, suite slots by date, the evidence register with expiry dates and sharing rules, the pricing rules and raw material lead times. |
| Prior proposal, NW-118 (2025) | An earlier proposal with approved wording, 2025 terms that are not reused, and lessons learned after signing. |
| Requirements export, revision A | The superseded revision of the client's export, kept for reference only. |
| Approved proposal content | Content blocks with their status, owner and review date, from the proposal content system. |
| CRM opportunities export | Opportunities with slot holds and confidentiality agreements, the bid team and the client contacts. |
| Proposal procedure | The house rules for revisions, content, evidence, process fit, schedule, pricing and lessons. |
| Resin lead time notice | The resin supplier's email announcing a longer lead time, from Outlook. |
| Specialist replies | Replies from quality assurance, MSAT, QC, commercial finance and supply chain, exported from Outlook. |
| Bid team channel | Messages from the bid team, exported from Teams. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Proposal pack draft with sources | The proposal in the client's section order from approved content, with a source for every statement, no prices, the assumptions and the decisions before the bid review. Document. |
| Risk and omission checklist | Opens on a one-page summary with every requirement, its status and owner, the quantity check and the schedule. Workbook. |
| Questions for the client (unsent) | The clarification questions as an email draft, in the document and the workbook. Nothing is sent. Email. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Biomanufacturing, Trey Research, the other companies, the
  molecules, the resin and every person named are fictional.
- The skill reads only. It never sends a question or a message, never changes a slot, a price or a record and never
  changes a source file. The pack stays a draft until the VP business development approves it, and prices stay in the
  separate pricing document.
- The KPI (proposal conversion rate, 25% to 27%) and its value come from the scenario library as figures seen in
  comparable accounts, never as a commitment for a bid.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app's `rfq-response-pack`, a manufacturing RFQ review skill with four review workbooks,
  because a contract manufacturer's technology-transfer proposal must fit the science, the suite capacity and the
  commercial terms together and draft the proposal itself.
