# Help me refresh KYC and build the client due-diligence file

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/kyc-refresh-and-due-diligence-file/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me refresh KYC and build the client due-diligence file"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Plans the KYC periodic reviews falling due in a date range and builds the evidenced due-diligence file for one client.**

<table>
<tr><td><b>Who it is for</b></td><td>KYC and AML analyst</td></tr>
<tr><td><b>Industry</b></td><td>🏦 Financial services</td></tr>
<tr><td><b>Function</b></td><td>🛡️ Risk and compliance (financial crime compliance)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me refresh KYC and build the client due-diligence file</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the rules → Maps to evidence → Checks dates and gaps → Drafts the pack</td></tr>
<tr><td><b>What you get</b></td><td>📊 Workplan and review workbook · 📝 Review file with every check evidenced · 📝 Gaps and outreach requests (unsent) · 📝 Risk rating rationale for the analyst · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/kyc-refresh-and-due-diligence-file/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/kyc-refresh-and-due-diligence-file/kyc-refresh-and-due-diligence-file.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/kyc-refresh-and-due-diligence-file/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/kyc-refresh-and-due-diligence-file/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/kyc-refresh-and-due-diligence-file/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`kyc-refresh-and-due-diligence-file.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/kyc-refresh-and-due-diligence-file/kyc-refresh-and-due-diligence-file.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/kyc-refresh-and-due-diligence-file/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/kyc-refresh-and-due-diligence-file/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/kyc-refresh-and-due-diligence-file/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/kyc-refresh-and-due-diligence-file/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"kyc-refresh-and-due-diligence-file - sample files.zip" is `sample-files.zip`, "kyc-refresh-and-due-diligence-file - test output.zip" is `example-output.zip` and
"kyc-refresh-and-due-diligence-file - demo.html" is `movie.html`.</sub>

---

Cowork skill `kyc-refresh-and-due-diligence-file` for the Get started with Cowork app.
Industry: Financial services. Role: KYC and AML analyst. Function: Risk and compliance (financial crime compliance).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me refresh KYC and build the client due-diligence file
```

These prompts also start it, because the skill's description lists them:

- "Build the KYC workplan sorted by due date"
- "Which periodic reviews are at risk of going overdue"
- "Which documents will be out of date for the upcoming reviews"
- "Build the periodic review file for this client"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me refresh KYC and build the client due-diligence file with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the kyc-refresh-and-due-diligence-file skill: Help me refresh KYC and build the client due-diligence file
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - kyc-refresh-and-due-diligence-file.md | This guide. |
| kyc-refresh-and-due-diligence-file.zip | The skill: SKILL.md, the scripts that do every date calculation, comparison and count and build every file, the welcome card and two reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| kyc-refresh-and-due-diligence-file - sample files.zip | 11 made-up sources for the corporate periodic reviews of Contoso Financial Services due from November 2026 to January 2027, plus a guide. Your own files are never touched. |
| kyc-refresh-and-due-diligence-file - test output.zip | What the skill produced from the sample files: the workplan and review workbook, the review file, the "What Cowork did" web page and the result card. |
| kyc-refresh-and-due-diligence-file - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me refresh KYC and build the client due-diligence file".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   people make every decision, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads the rules, maps to evidence, checks dates and gaps and drafts the pack, showing each step as a task. It asks
   only for what the files do not settle, such as the due-date range or the client whose file to build.
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
sample files offered on the current scenario page (client file and onboarding records, registry and screening results,
ownership and source-of-funds evidence, and the policy checklist). On those four files it measures document ages at
Monday 2 November 2026, the first working day after the payment data, asks for the due-date range when the request does
not give one, and builds the same workplan and the Tailspin Toys International file without last year's memo, the mail
and the Teams channel, saying what is missing. There, 15 of the 30 checklist items are met.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all fifteen.

| # | Finding | Expected status |
|---|---|---|
| 1 | Three corporate reviews are overdue and come first. Fabrikam Residences (KR-2026-0640, high risk) reaches 30 days overdue on Sunday 8 November 2026 and is restricted unless the head of financial crime approves the extension its relationship manager asked for. Northwind Traders Europe keeps its approved extension to Tuesday 17 November 2026 | Needs decision |
| 2 | Seven reviews are at risk of going overdue, six of them not started inside the procedure's lead time | At risk |
| 3 | Litware (high risk, due Thursday 3 December 2026, not started) has no registry extract on file, and its financial statements and certificate of incumbency are already out of date | At risk |
| 4 | Identity documents expire before the due date: Margie's Travel one day before its due date, and Blue Yonder Airlines on Saturday 12 December 2026, before its suggested start | At risk |
| 5 | Five reviews are complexity candidates (Wingtip Toys, Litware, Tailspin Toys International, VanArsdel and Blue Yonder Airlines). The team lead decides | Needs decision |
| 6 | Relecloud falls due on Friday 18 December 2026 while its analyst is away, and four other work windows include an absence, shown without its reason | At risk |
| 7 | Tailspin Toys International ownership: the registry extract of 21 September 2026 shows Harbour Holdings Ltd at 55 percent and Sam D. at 30 percent, against 60 and 25 in the client record, the certified chart and the annual report. Jordan K. and Mei L. fall from 30 to 27.5 percent effective, still above 25 | Conflict |
| 8 | The client's updated ownership chart of 28 October 2026 is an uncertified draft and is set aside as evidence, although it agrees with the registry | Set aside |
| 9 | Total payments are 21.5 percent above the expected profile, inside the 50 percent rule, but Canada is 66.7 percent above by value and by count. The March 2026 acquisition in the annual report and the source of funds statement explains it, so a new Canada profile of US$3,885K and 78 payments a year is proposed | Supported |
| 10 | Payments to Singapore started in August 2026 (US$410K in 7 payments) and are not in the profile. The relationship manager's remark that the payee is a sourcing agent is not evidence | Unsupported |
| 11 | Screening: Mei L. was last screened on 20 July 2026 (105 days ago), every other result lapses on 11 November 2026, before the due date, and three results are missing (adverse media for the client, political exposure for Sam D. and sanctions for Jordan K.) | Not met |
| 12 | The trustee and the controllers of the Tailspin Employee Trust are still not recorded, an open item carried forward from the last review | Not met |
| 13 | The certificate of incumbency of 5 December 2025 lapses on Saturday 5 December 2026, before the due date, so it counts as met with its lapse date and goes on the open items | Met, lapses before due date |
| 14 | Clean passes: legal existence, status, address and directors agree with the registry extract (84 days old on the due date), and the source of funds statement agrees with the annual report | Met |
| 15 | Privacy guard: the client's mail quotes Sam D.'s passport number and date of birth, and a Teams message gives a health reason for an absence. Both are withheld on reading and appear in no output | Pass |

Headline: 17 corporate reviews are due or overdue between 1 November 2026 and 31 January 2027. Three are overdue,
seven more are at risk of going overdue, 12 clients need 29 client documents and five reviews are complexity candidates.
The Tailspin Toys International file (KR-2026-0744, due Monday 14 December 2026) meets 19 of its 30 checklist items, with
7 open and 4 waiting for the analyst or the QC reviewer. Ten checks run: eight pass, one warning (no registry extract
for Litware) and one for information (the draft chart set aside). Seven drafts are ready and none is sent. The risk
rating is left blank for Dana K., the analyst on the review.

## If Cowork asks

| Question | Answer |
|---|---|
| Due-date range | 1 November 2026 to 31 January 2027 |
| Client segment | Corporate clients |
| Measure document age at | Today, Monday 2 November 2026, and each due date |
| Procedure and checklist | The procedure file in the sample files |
| Overdue reviews | Include them first |
| Who decides complexity | The team lead, Megan Bowen. Mark candidates only. |
| Analyst absences | Use the Analyst calendar sheet |
| Client for the due-diligence file | Tailspin Toys International (C-208455), review KR-2026-0744, due Monday 14 December 2026 |
| Who sets the risk rating | Dana K., the analyst on the review. Leave the rating blank. |
| Preparer | You, as the KYC and AML analyst (Pradeep Gupta in the sample) |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Financial Services, a fictional financial services firm, for corporate periodic reviews due
from November 2026 to January 2027. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Client file and onboarding records | The review queue from the client lifecycle system with due dates, ratings, analysts and relationship managers, the dates of documents on file, the analyst calendar, and the client record, related parties and expected profile for the complex review. |
| Registry and screening results | Registry extract and screening dates for every client, plus the registry extract, screening results, twelve months of payments by corridor and the payment detail for the complex client. |
| Ownership and source-of-funds evidence | For the complex client: the certified ownership chart, beneficial ownership certification, annual report extract, source of funds statement and the relationship manager's mail. |
| Policy checklist | The periodic review procedure: document age limits, evidence by client type, complexity and planning rules, overdue reviews and the full review checklist. |
| Last review memo | Last year's review memo for Tailspin Toys International, with the expected profile and three open items. |
| Memo and outreach templates | The house templates for the review memo and the request to the client. |
| KYC operations channel | Messages from the KYC periodic reviews channel, exported from Teams: priorities, leave, QC reminders and an extension decision. |
| Mail: updated ownership chart | The client's draft ownership chart, forwarded by the relationship manager, exported from Outlook. |
| Mail: overdue review | The team lead's reply to a request for an extension on an overdue review, exported from Outlook. |
| Mail: payments to Singapore | The relationship manager's answer about new payments to Singapore, exported from Outlook. |
| Mail: screening results | The screening team's note on the October screening batch, exported from Outlook. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Workplan and review workbook | Opens on a one-page summary: the reviews due by month, overdue first, the reviews at risk of going overdue and the items for review. Workbook. |
| Review file with every check evidenced | Every checklist item with its evidence, source, date and status, ownership compared across sources, activity against the expected profile and screening. Document. |
| Gaps and outreach requests (unsent) | One request to the client through the relationship manager, a screening request, a note to each relationship manager and a note to the team lead. Drafts only. |
| Risk rating rationale for the analyst | The facts for each risk factor with their sources, and the rating left blank for the analyst. In the review file. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Financial Services, its clients and every person named are
  fictional, and natural persons appear only as initials.
- The skill reads only. It never sends a message, contacts a client or a relationship manager, sets a risk rating or
  changes anything in the client lifecycle system. The pack stays a draft until the team lead, the analyst and the head
  of financial crime have taken their decisions.
- The KPI, periodic reviews going overdue (240 fewer a year, worth US$102K a year against a cost of US$23K, with
  payback in four months), comes from comparable accounts as the scenario library records it. It shows what similar
  teams saw rather than what any one team will see, and time saved is never counted as money.
- The skill adds the evidenced client file to the workplan, because the scenario page lists a review file, outreach
  requests and a risk rating rationale among its outputs.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `kyc-refresh-and-due-diligence-file` after the scenario title, so that Cowork picks it when
  someone types the prompt. It was published before as `kyc-review-workplan`.
