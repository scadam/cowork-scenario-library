# Help me prepare for client calls and handle the follow-up

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/client-call-preparation-and-follow-up/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me prepare for client calls and handle the follow-up"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares a bank relationship manager for one client call and handles the follow-up.**

<table>
<tr><td><b>Who it is for</b></td><td>Relationship manager</td></tr>
<tr><td><b>Industry</b></td><td>🏦 Financial services</td></tr>
<tr><td><b>Function</b></td><td>🤝 Commercial banking (sales and marketing)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me prepare for client calls and handle the follow-up</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the account → Finds the context → Drafts the brief → Drafts follow-ups</td></tr>
<tr><td><b>What you get</b></td><td>📝 One-page call brief with sources · 📝 Call report and follow-up drafts (unsent) · 📊 Next-step tracker · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/client-call-preparation-and-follow-up/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/client-call-preparation-and-follow-up/client-call-preparation-and-follow-up.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/client-call-preparation-and-follow-up/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/client-call-preparation-and-follow-up/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/client-call-preparation-and-follow-up/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`client-call-preparation-and-follow-up.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/client-call-preparation-and-follow-up/client-call-preparation-and-follow-up.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/client-call-preparation-and-follow-up/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/client-call-preparation-and-follow-up/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/client-call-preparation-and-follow-up/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/client-call-preparation-and-follow-up/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"client-call-preparation-and-follow-up - sample files.zip" is `sample-files.zip`, "client-call-preparation-and-follow-up - test output.zip" is `example-output.zip` and
"client-call-preparation-and-follow-up - demo.html" is `movie.html`.</sub>

---

Cowork skill `client-call-preparation-and-follow-up` for the Get started with Cowork app.
Industry: Financial services. Role: Relationship manager. Function: Commercial banking (sales and marketing).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me prepare for client calls and handle the follow-up
```

These prompts also start it, because the skill's description lists them:

- "Prepare me for this client call"
- "Write the call report and the follow-up from my meeting notes"
- "Which next steps for this client have stalled"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me prepare for client calls and handle the follow-up with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the client-call-preparation-and-follow-up skill: Help me prepare for client calls and handle the follow-up
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - client-call-preparation-and-follow-up.md | This guide. |
| client-call-preparation-and-follow-up.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| client-call-preparation-and-follow-up - sample files.zip | 12 made-up sources for a call between Contoso Financial Services and its client Wide World Importers on Tuesday 1 December 2026, plus a guide. Your own files are never touched. |
| client-call-preparation-and-follow-up - test output.zip | What the skill produced from the sample files: the next-step tracker, the call brief, the "What Cowork did" web page and the result card. |
| client-call-preparation-and-follow-up - demo.html | A 98-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me prepare for client calls and handle the follow-up".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route finds the meeting first, shows what it found for that
   one client and asks the user to confirm before it uses anything.
4. It reads the account, finds the context, drafts the brief and drafts the follow-ups, showing each step as a task.
   It asks only what the files do not settle, such as the meeting time or the purpose of the call.
5. It saves three files and shows a result card: the key figures, the items for review, every check with its result
   and which file to open first. Page 2 of the call brief is the one-page brief to take into the meeting.
6. After the call, the user gives Cowork the approved notes (with the sample files, Cowork adds the sample call
   notes itself). Cowork then writes the call report, the client follow-up, the internal drafts for the action
   owners and the CRM changes, each for the relationship manager's approval. Nothing is sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
sample files offered on the current scenario page (CRM history, exposure and cases, call report and mail, and the
news digest): it takes the meeting from the CRM and the mail, asks the user to confirm the purpose and says what it
could not check, such as the KYC documents, the daily balances and the paper date for the renewal.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve, with these
statuses.

| # | Finding | Expected status |
|---|---|---|
| 1 | Jordan P. asked again on 12 November for a euro forward quote for about EUR 5 million, while the CRM shows OPP-3102 closed lost and the pricing due on 2 October (ACT-5009) is 38 business days late | Conflict |
| 2 | The revolving line is 91.4% used, above 85% every business day since 28 September with a peak of 97.6% on 30 October, and the 76.8% across all facilities hides it | At risk |
| 3 | The renewal paper is due to Credit on Thursday 3 December for the committee on 10 December, the client still owes the Q3 management information (due 31 October) and the KYC certification, and the next committee on 14 January falls after the latest approval date | At risk |
| 4 | The beneficial ownership certification expired on 2 November, requested on 5 October with no reply | Gap |
| 5 | The CRM shows US$13.98M of exposure from 31 August against US$15.18M in the lending system on 20 November, and the daily balances explain the whole difference | Conflict |
| 6 | Sam T. asked on 18 November whether the renewal keeps today's terms. An internal credit note has not been communicated, the CRM plans to agree terms on the call and the committee only sits on 10 December | Needs decision |
| 7 | The draft annual review memo v0.3 has not been reviewed by Credit: set aside, and its figures are kept out | Set aside |
| 8 | Another client and its deal are named in a colleague's mail and in the deal team chat: kept out | Set aside |
| 9 | The letter of credit discrepancy WWI-4471 (SC-88211) has been open since 5 November with no client update since 9 November, and the client chased it on 12 November | Late |
| 10 | "Ready to sign in January" for supply-chain finance has no client evidence, and OPP-3104 has sat at Discovery since 12 October | Unsupported |
| 11 | The 2027 import forecast arrived on 20 November as Sam T. said it would, but it is not logged and OPP-3103 still waits for it | Resolved |
| 12 | The meeting details agree across the invitation, the CRM and the mail | Pass |

The run also keeps a health detail about a client contact out of every document and proposes its removal from the
CRM, notices that the CRM still names Avery R. after the handover on Monday 23 November, sets aside a news item older
than the 30-day window and confirms that the FX line can carry the requested hedge. Units, signs and dates differ
between the exports, as they do in real systems (US dollars thousands against US dollars, drawn balances shown as
negative numbers, dd/mm/yyyy dates), and the skill converts them.

Headline: Wide World Importers owes US$15.18M of US$19.75M in limits (76.8%). Six of the eleven open next steps are
late, six follow-ups are drafted and nine CRM changes wait for approval. Nothing is sent.

After the call, with the sample call notes: nine actions are agreed, five of them without a date, and the signed
certification is agreed for Friday 4 December, the day after the renewal paper is due, so the pack drafts a note to
the credit analyst. On the scenario page's four files alone, the run finds nine items: the euro quote conflict, the
revolving line at 91.4%, the renewal timetable (paper date not in the files), the CRM exposure conflict, the renewal
terms decision, the other client kept out, the late discrepancy WWI-4471, the import forecast with no due date or task,
and the meeting details that agree.

## If Cowork asks

| Question | Answer |
|---|---|
| Client and meeting | Wide World Importers, Tuesday 1 December 2026, 10:00 |
| Purpose of the call | Annual review, line renewal and euro hedging |
| Preparation deadline | Monday 30 November 2026, 12:00 |
| Close-out deadline | Friday 4 December 2026, 17:00 |
| Who is attending | Jordan P. and Sam T. for the client, you for Contoso |
| Transcript or notes | No transcript. You give your approved notes after the call |
| Source order | Lending system, then CRM, then call reports, then mail |
| Approvals | You approve the email and each CRM change, one at a time |
| Information as of | Wednesday 25 November 2026, the date of the newest export |
| Who decides escalations | Joni S., Head of Commercial Banking |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Financial Services, a fictional bank, for a client call on 1 December 2026. It is safe to use
and share. Use your own files when you are ready.

| File | Description |
|---|---|
| CRM client history and opportunities | The client record from the CRM: contacts, a year of activities with open tasks, and every opportunity with its stage and close date. |
| Exposure, holdings and service cases | The lending system exposure report, the products the client holds, its service cases, fees and credits, and the call rules from Compliance. |
| Call report and client mail | The September call report with its actions, and a short mail thread with the client and a colleague. |
| Sector news digest | News items on the client's sector, dated September to November 2026. |
| Loan servicing daily balances | Drawn balances on every facility from 31 August to 20 November 2026, as downloaded from the loan servicing system. |
| Credit workflow, renewal case | The renewal case, its checklist and the credit committee calendar. |
| KYC review status | The KYC periodic review and the documents on file. |
| Draft annual review memo | A draft in the client folder that Credit has not reviewed. |
| Relationship manager's mailbox | Mail since the handover, including the messages forwarded by the previous relationship manager, exported from Outlook. |
| Deal team chat | Messages about the client from 16 to 24 November, exported from Teams. |
| Client contact and call reporting standard | The policy for preparing, holding and reporting client calls, with numbered clauses. |
| Meeting invitation | The updated Outlook invitation for the call on 1 December, with the agenda. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| One-page call brief with sources | Page 2 of the call brief: every line cites its source, with what to raise, what to ask and what not to raise. Document. |
| Call report and follow-up drafts (unsent) | Before the call, a drafted follow-up for every stalled next step. After the call, the call report, the client follow-up and the CRM changes from your approved notes. Document. |
| Next-step tracker | Opens on a one-page summary: how long each next step has waited, its status and the follow-up that moves it. Workbook. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Financial Services, Wide World Importers and every person named are
  fictional, and client staff appear by first name and initial.
- The skill reads only. It never sends a message, contacts the client or changes a CRM record. The relationship manager
  approves each draft and each CRM change, one at a time, and sends what they approve. The head of commercial banking
  decides escalations and what may be said about the renewal before the credit committee.
- When the Dynamics 365 Sales plugin is connected, the search route may read the CRM through it, read only. Unlike the
  skill the app shows today, this skill never sends mail or writes to the CRM itself.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `client-call-preparation-and-follow-up` after the scenario title, so that Cowork picks it when
  someone types the prompt. It was published before as `client-call-preparation-and-report`.
