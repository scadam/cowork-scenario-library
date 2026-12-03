# Help me work through today's payment investigations queue

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/payment-investigations-queue/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me work through today&#39;s payment investigations queue"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Works through the morning's payment investigations queue for a payments operations specialist.**

<table>
<tr><td><b>Who it is for</b></td><td>Payments operations specialist</td></tr>
<tr><td><b>Industry</b></td><td>🏦 Financial services</td></tr>
<tr><td><b>Function</b></td><td>📥 Payment operations</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me work through today's payment investigations queue</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the case → Finds the documents → Applies the policy → Drafts the reply</td></tr>
<tr><td><b>What you get</b></td><td>📊 SLA risk list for the team lead · 📝 Case summary and next action per item · 📊 Reply drafts (unsent) · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/payment-investigations-queue/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/payment-investigations-queue/payment-investigations-queue.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/payment-investigations-queue/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/payment-investigations-queue/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/payment-investigations-queue/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`payment-investigations-queue.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/payment-investigations-queue/payment-investigations-queue.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/payment-investigations-queue/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/payment-investigations-queue/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/payment-investigations-queue/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/payment-investigations-queue/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"payment-investigations-queue - sample files.zip" is `sample-files.zip`, "payment-investigations-queue - test output.zip" is `example-output.zip` and
"payment-investigations-queue - demo.html" is `movie.html`.</sub>

---

Cowork skill `payment-investigations-queue` for the Get started with Cowork app.
Industry: Financial services. Role: Payments operations specialist. Function: Payment operations.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me work through today's payment investigations queue
```

These prompts also start it, because the skill's description lists them:

- "Assemble the case briefs"
- "Which cases breach the service level today"
- "Draft the unsent replies for the confirmed cases"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me work through today's payment investigations queue with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the payment-investigations-queue skill: Help me work through today's payment investigations queue
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - payment-investigations-queue.md | This guide. |
| payment-investigations-queue.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and two reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| payment-investigations-queue - sample files.zip | 12 made-up sources for the payment investigations queue of Contoso Financial Services on Monday 23 November 2026, plus a guide. Your own files are never touched. |
| payment-investigations-queue - test output.zip | What the skill produced from the sample files: the SLA risk list workbook, the case briefs and reply drafts, the "What Cowork did" web page and the result card. |
| payment-investigations-queue - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me work through today's payment investigations queue".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user and the team lead stay in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads the case, finds the documents, applies the policy and drafts the reply, showing each step as a task. It
   asks at most one more question card, and only for what the files do not settle (the run date and cutoff, the
   procedures in force, or the team lead's name).
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first. Every reply and bank message is a draft, and nothing is sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
sample files offered on the current scenario page (queue, payment messages, client mail and operating procedures): it
finds the same 20 cases, the status conflict, the candidate duplicates, the case with no payment, the stale evidence
and the claims, says which checks it could not run without client reference data, returns suspense or the previous
risk list, and marks the rules those procedures do not state (the approved reply texts and the deadline for a change
before the value date) for the team lead to confirm.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve, with these
statuses.

| # | Finding | Expected status |
|---|---|---|
| 1 | INV-26-4101 still says "Awaiting beneficiary bank", but status report M03 of 19 November reports the credit that day, and the client's chaser of 18 November has had no reply. The case is 4 business days past its service level | Conflict |
| 2 | Two interest claims wait for Wanda Howard, head of payment operations: Fabrikam (INV-26-4105, credited 6 days after the value date, US$167.09 by section 9 of RP-2026.3, 6 business days past its service level) and Margie's Travel (INV-26-4116, 3 days, US$1.98). The holding replies name no figure | Needs decision |
| 3 | INV-26-4111 and INV-26-4112: two identical Trey Research payments of US$140,000.00 to the same account on 17 November. PMT-7733842 is credited and PMT-7733841 only accepted, and the client asks to recall "the second payment" without naming it. Both sides are set out side by side and the group is not merged | Needs decision |
| 4 | INV-26-4114 and INV-26-4119: a second message about the Blue Yonder Airlines payment comes from blueyonder-airlines.net rather than the registered blueyonderairlines.com, asks for the full account number and gives new bank details. Nothing goes to that address, and the registered contact is called | Needs decision |
| 5 | INV-26-4102: the Northwind Traders recall went out on 19 November, but the client's recall indemnity expired on 31 October, and the chase planned for 20 November is not on file | Gap |
| 6 | INV-26-4106: Friday's SLA risk list and the Teams channel say Woodgrove Bank agreed by phone to return US$18,720.00, but no message from the bank confirms it, so the reply says only that the recall is with the bank | Unsupported |
| 7 | INV-26-4109: no payment ties to the Coho Winery case. Two payments name Coho Winery as beneficiary but belong to other clients, so the reply only asks for the payment details and names no payment | Gap |
| 8 | The run details say evidence validation passed and no case is blocked, but INV-26-4105 and INV-26-4110 come from Friday's 17:00 snapshot and INV-26-4109 has no payment | Gap |
| 9 | Two changes must reach the beneficiary bank before the value date: INV-26-4110 by 15:00 today and INV-26-4117 by 15:00 on Tuesday 24 November | At risk |
| 10 | The draft procedures RP-2026.4 are set aside because they are not approved, and RP-2026.3 is used for every case | Set aside |
| 11 | INV-26-4113: charge option SHA and the schedule of charges explain the US$35.00 an intermediary bank deducted from VanArsdel's payment. No procedure section covers a charges dispute, so the team lead sets the routing | Supported |
| 12 | INV-26-4115, INV-26-4118 and INV-26-4120 are on time and their records agree, so the replies are ready for review | Supported |

The checks also find returned funds for INV-26-4103 held past the 5-day limit, INV-26-4104, INV-26-4105 and INV-26-4107
with no recent note or no next action, and a reply on closed case INV-26-3988, which is set aside. Headline: 20 cases
were open at the 07:30 cutoff, 5 are already past the service level, 4 are due today and 3 more are due on Tuesday
24 November. Ten cases wait for a decision (8 for the team lead, 2 for the head of payment operations), and 18 replies
and 4 bank messages are drafted, 9 of them ready for review, none sent.

## If Cowork asks

| Question | Answer |
|---|---|
| Run date and cutoff | Monday 23 November 2026 at the morning cutoff |
| Queue | Payment investigations, every open case |
| Procedures and reference pack | The operating procedures file in the kit (RP-2026.3). The RP-2026.4 file is a draft for comment and is not in force. |
| Who confirms the register | The team lead, before any brief is built (Carlos Slattery, at 08:30) |
| Identity limits for held cases | Nothing transaction-specific until the lead confirms |
| Replies | Drafts only, never sent |
| Who decides claims | Wanda Howard, Head of payment operations |
| Preparer | You, as the payments operations specialist (Lee Gu in the demo) |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Financial Services, a fictional financial services firm, for the payment investigations queue
of Monday 23 November 2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Exceptions queue and case history | The open cases at the 07:30 cutoff with their aging, case notes and the run details of the snapshot, as exported from the case management system. |
| Payment messages and status | The payments behind the cases, every message exchanged with other banks, the latest status of each payment and the reference rates. |
| Client mail and prior replies | Client mail on the cases with the replies already sent, from the team's shared mailbox. |
| Operating procedures RP-2026.3 | Service levels, routing, the issue and duplicate rules, approved reply wording, requester checks, recalls, returns, claims and the brief template. |
| Operating procedures RP-2026.4 (draft) | The next procedures, circulated for comment and not in force. |
| Client reference data | Registered mail domains and contacts, call-back numbers and recall indemnities. |
| Returns suspense and nostro items | Returned funds held in the returns suspense account and open nostro items, from the reconciliation system. |
| SLA risk list, Friday 20 November | Friday's list with the actions promised for Monday morning. |
| Investigations channel | Messages from the team's Teams channel. |
| Schedule of payment charges | The charge options and fees for payment services. |
| Mail about the Fabrikam claim | From the head of payment operations, exported from Outlook. |
| Mail about the Trey Research payment | From a relationship manager, exported from Outlook. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| SLA risk list for the team lead | Opens on a one-page summary with the cases in review order, what each one needs today and the checks. Workbook. |
| Case summary and next action per item | One brief per case: facts with sources, conflicting evidence side by side, the next action and an approval block. Document. |
| Reply drafts (unsent) | A reply for each case from the approved wording, with bank messages and notes to the team lead and the head of payment operations, none sent. In the document and the workbook. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Financial Services, its clients, Woodgrove Bank and every person
  named are fictional, and account numbers show only their last four digits.
- The skill reads only. It never sends a reply or a bank message, changes a case, releases, returns or recalls a
  payment, or changes a source file. The team lead confirms the register and what may be said on held cases, the
  analysts check each brief, and the head of payment operations decides interest and compensation claims.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `payment-investigations-queue` after the scenario title, so that Cowork picks it when someone
  types the prompt. It was published before as `assemble-case-briefs`.
