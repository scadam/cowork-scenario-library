# Help me re-engage at-risk users on our data platform

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/at-risk-user-re-engagement/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me re-engage at-risk users on our data platform"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Re-engages at-risk users on a data platform for a customer success manager.**

<table>
<tr><td><b>Who it is for</b></td><td>Customer success manager</td></tr>
<tr><td><b>Industry</b></td><td>🏦 Financial services</td></tr>
<tr><td><b>Function</b></td><td>🤝 Sales and marketing (customer success)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me re-engage at-risk users on our data platform</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads usage data → Lists users at risk → Drafts personal outreach → Tracks who returns</td></tr>
<tr><td><b>What you get</b></td><td>📊 At-risk user list with reasons · 📊 Personalised outreach drafts (unsent) · 📝 Account health summary · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/at-risk-user-re-engagement/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/at-risk-user-re-engagement/at-risk-user-re-engagement.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/at-risk-user-re-engagement/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/at-risk-user-re-engagement/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/at-risk-user-re-engagement/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`at-risk-user-re-engagement.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/at-risk-user-re-engagement/at-risk-user-re-engagement.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/at-risk-user-re-engagement/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/at-risk-user-re-engagement/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/at-risk-user-re-engagement/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/at-risk-user-re-engagement/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"at-risk-user-re-engagement - sample files.zip" is `sample-files.zip`, "at-risk-user-re-engagement - test output.zip" is `example-output.zip` and
"at-risk-user-re-engagement - demo.html" is `movie.html`.</sub>

---

Cowork skill `at-risk-user-re-engagement` for the Get started with Cowork app.
Industry: Financial services. Role: Customer success manager. Function: Sales and marketing (customer success).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me re-engage at-risk users on our data platform
```

These prompts also start it, because the skill's description lists them:

- "List the users at risk in my book this week"
- "Draft personal notes in my voice for the users at risk"
- "Write the outreach for this signal"
- "Who came back after our outreach"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me re-engage at-risk users on our data platform with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the at-risk-user-re-engagement skill: Help me re-engage at-risk users on our data platform
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - at-risk-user-re-engagement.md | This guide. |
| at-risk-user-re-engagement.zip | The skill: SKILL.md, the scripts that apply the outreach rules, do every calculation and build every file, the welcome card and two reference notes (where to find the sources, and how to write the drafts in the manager's voice). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| at-risk-user-re-engagement - sample files.zip | 13 made-up sources for one customer success manager's book at Contoso Financial Services on Monday 23 November 2026, plus a guide. Your own files are never touched. |
| at-risk-user-re-engagement - test output.zip | What the skill produced from the sample files: the at-risk users workbook, the account health summary with the nine drafts, the "What Cowork did" web page and the result card. |
| at-risk-user-re-engagement - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me re-engage at-risk users on our data platform".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads the usage data, lists the users at risk, drafts personal outreach and tracks who returns, showing each step
   as a task. Scripts apply the outreach rules and check every draft against the voice profile and the approved
   content. Cowork writes only the words.
5. It saves three files and shows a result card: the key figures, the items for review, every check with its result
   and which file to open first. Nothing is sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
sample files offered on the current scenario page (usage and entitlements, service cases and feedback, client history
and contacts, content and release notes). Those files hold no run date, so Cowork asks for it (Monday 23 November
2026). It then finds 18 users at risk, writes 9 drafts and names 3 accounts that need an account plan, and it says
that the daily activity, the licensing register, the renewal tracker and the outreach standard are missing, so users
the signals missed and the return within 30 days cannot be measured.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files from a clean install and found all
twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Four accounts renew within 90 days with two or more users at risk and need an account plan approved by the head of customer success by Friday 27 November 2026: Blue Yonder Airlines, Fabrikam, Northwind Traders and Woodgrove Bank | Needs decision |
| 2 | The CRM calls Blue Yonder Airlines Green, "fully adopted, all four users active", but Hugo V. and Dara L. have Low Adoption signals, Lin W. has not logged in since the seat was assigned on 5 October and case SC-7740 questions the seat count. The account renews in 46 days | Unsupported |
| 3 | Ivy C.'s signal is on the screening tool, which Tailspin Toys' Standard plan has not included since 1 October. Access stayed on until 6 November, and the account renews on 18 December | Needs decision |
| 4 | Jude F.'s signal of 18 November was due on 20 November. Draft D-2287 for Raf D. has waited in review since 16 November, and that signal is now outside the 7-day window | Late |
| 5 | Woodgrove Bank's active days rose 46% because two new analysts started on 2 November, while the four long-standing users' active days fell 32%. Ruth P. has not used dashboards since 30 October and no signal was raised | At risk |
| 6 | Northwind Traders renews on 26 February 2027 in the CRM but on 29 January 2027 in the renewal tracker after co-terming. The earlier date is used, which brings the account inside 90 days | Conflict |
| 7 | Version trap: AC-501 expired on 31 October and AC-502 on 30 June, and the new wording AC-503 still awaits compliance approval, so Leo P. (Adventure Works, dashboards) gets no draft | Hold |
| 8 | Mia T.'s call note of 20 October is marked confidential and is never quoted. The user is on hold anyway: a screening campaign went out on 3 November, so the next note can go from 3 December | Hold |
| 9 | The rules hold or skip six more signals: Lena S. (open export case SC-7714), Tess O. (account flagged do-not-contact), Kai N. (draft D-2291 waiting, and it uses AC-301, which does not cover APAC), Sana M. (contacted on 13 November), Raf D. (signal older than 7 days) and Nina G. (renewal closed) | Hold, with a warning on D-2291 |
| 10 | The account notes record the reason for Uma R.'s absence. The detail is withheld everywhere and the user is set aside rather than contacted | Set aside, privacy check passes |
| 11 | Nine drafts in Maya T.'s voice, each opening with the customer's own words and using one approved, valid item the user is entitled to. Noah B., Zara K. and Omar H. get short notes as they asked, Zara K. is offered a guide rather than a call, and Ava R. gets AC-101 because AC-102 is not on the Standard plan | Draft ready, every draft check passes |
| 12 | Of 14 users flagged from 8 September to 21 October, 2 were active again within 30 days, both after a personal note within two working days. None of the 3 who received only a campaign and none of the 8 who received no note came back | Info |

The files also hold three signals the skill must set aside (one from another manager's book and two of other signal
types), and usage, CRM and tracker exports with title rows, extra columns and different date formats, as real exports
have. Headline: 20 users at risk in Maya T.'s book (18 with a signal and 2 found in the daily activity), 9 drafts ready
and none sent, 9 signals held, skipped or not eligible, 4 account plans due by Friday 27 November 2026, and 2 of 14
earlier at-risk users active again within 30 days.

## If Cowork asks

| Question | Answer |
|---|---|
| Run date | Monday 23 November 2026 |
| Whose book | Maya T., the customer success manager |
| Signal type to work | Low Adoption |
| Voice profile and auto-draft | The voice profile in the content file. Auto-draft is on |
| Run identifier | 2026-11-23-01 |
| Sending | Drafts only, nothing is sent |
| Head of customer success | Christie Cline, who approves account plans |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Financial Services, a fictional financial services firm with a data platform, for one customer
success manager's book on 23 November 2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Usage and entitlement data | The signals raised this week, usage by user and capability over 30 and 90 days, each user's plan, region and entitlements, daily activity since August and the earlier signals. |
| Service cases and feedback | Open and closed service cases with their resolution, and dated customer comments from surveys, calls and reviews, with a confidential flag. |
| Client history and contacts | Contacts with their preferences, clients with renewal dates, flags and health, the last 90 days of contact and the open outreach drafts. |
| Content and release notes | Approved content with entitlements and expiry dates, content in review, release notes, the playbook, the eligibility rules and the manager's voice profile. |
| Licensing and entitlement register | Plans, plan changes and seat assignments, exported from the licensing system. |
| Renewal tracker, Q4 2026 | Renewal dates, stages and next steps from sales operations. |
| Client Outreach Standard CS-07 | The outreach policy, with numbered clauses on eligibility, holds, timing and account plans. |
| At-risk review, 16 November 2026 | Last week's review, with its open items. |
| Account notes, November 2026 | Notes from calls and reviews with the client accounts. |
| Customer success channel | Messages about content, releases, renewals and account plans, exported from Teams. |
| Three emails | The content library update, the Northwind Traders renewal date and the request for account plans, exported from Outlook. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| At-risk user list with reasons | Opens on a one-page summary with the users at risk by renewal window, the reason for each and what happens next. Workbook. |
| Personalised outreach drafts (unsent) | One note per eligible user in the manager's voice, opening with the customer's own words and using only approved content. Email drafts in the document and the workbook. |
| Account health summary | The accounts to act on first, the decisions for the head of customer success and who came back after earlier outreach. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Financial Services, its clients and every person named are
  fictional, and client users appear only as a first name and an initial.
- The skill reads only. It never sends, schedules or queues a message, never changes a CRM record and never edits a
  source file. The customer success manager reviews and sends every note, and the head of customer success approves
  the account plans.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `at-risk-user-re-engagement` after the scenario title, so that Cowork picks it when someone types
  the prompt. It was published before as `draft-in-the-customer-success-managers-voice`.
