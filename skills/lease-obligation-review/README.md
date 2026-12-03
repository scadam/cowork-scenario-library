# Help me review our lease obligations

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/lease-obligation-review/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me review our lease obligations"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the monthly lease obligation and expiration review for one asset area, for a land and lease analyst.**

<table>
<tr><td><b>Who it is for</b></td><td>Land and lease analyst</td></tr>
<tr><td><b>Industry</b></td><td>⚡ Energy and utilities</td></tr>
<tr><td><b>Function</b></td><td>👥 Land and legal</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me review our lease obligations</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every agreement → Compares with billing → Flags each difference → Drafts corrections</td></tr>
<tr><td><b>What you get</b></td><td>📊 Obligations and expiry register with sources · 📝 Exceptions for review · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/lease-obligation-review/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/lease-obligation-review/lease-obligation-review.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/lease-obligation-review/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/lease-obligation-review/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/lease-obligation-review/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`lease-obligation-review.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/lease-obligation-review/lease-obligation-review.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/lease-obligation-review/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/lease-obligation-review/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/lease-obligation-review/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/lease-obligation-review/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"lease-obligation-review - sample files.zip" is `sample-files.zip`, "lease-obligation-review - test output.zip" is `example-output.zip` and
"lease-obligation-review - demo.html" is `movie.html`.</sub>

---

Cowork skill `lease-obligation-review` for the Get started with Cowork app.
Industry: Energy and utilities. Role: Land and lease analyst. Function: Land and legal.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me review our lease obligations
```

These prompts also start it, because the skill's description lists them:

- "Build the obligation pack for the acreage-preservation meeting"
- "Complete the obligation tracker from the new land-system export"
- "Which leases need action before the acreage meeting?"
- "List the items for counsel"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me review our lease obligations with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the lease-obligation-review skill: Help me review our lease obligations
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - lease-obligation-review.md | This guide. |
| lease-obligation-review.zip | The skill: SKILL.md, the scripts that do every date calculation and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| lease-obligation-review - sample files.zip | 13 made-up sources for the Eastfield asset area of Contoso Energy and the land-system export of 2 November 2026, plus a guide. They include the three files the scenario page offers today, under the same names. Your own files are never touched. |
| lease-obligation-review - test output.zip | What the skill produced from the sample files: the obligations and expiry register, the exceptions for review, the "What Cowork did" web page and the result card. |
| lease-obligation-review - demo.html | A 96-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me review our lease obligations".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads every agreement", "Compares with billing", "Flags
   each difference" and "Drafts corrections". Every status is measured from the land-system export date, only
   executed amendments change a date, and each payment and drilling date is tied to its evidence.
5. It saves three files and shows a result card: the key figures, the items for review, every check with its result
   and which file to open first. The four drafts (a routing note to the land manager with counsel copied, and requests
   to accounts payable, drilling and lease records) stay unsent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the
three files the scenario page offers today (the land-system export, the amendments, schedule and payments workbook
and the lease abstracts) on their own. With no land procedure among them it uses its stated default rules (A within
90 days, W to 180 days, payment requests 10 business days ahead, a 14-day drilling margin) and says so. Run for a
review date of 3 November 2026, those three files give 31 obligations on 24 leases (17 A, 7 W, 5 N, 2 met) and 8
exceptions with 2,160 net acres at stake: the EF-0111 shut-in royalty (At risk), the EF-0107 and EF-0119 rentals
(Unsupported), the EF-0101 and EF-0118 options (Needs decision), EF-0109 #3 planned only 4 days before its
development deadline (At risk), the EF-0114 amendment (Mismatch), the EF-0116 depth clause (For counsel), EF-0123
(At risk) and the EF-0106 net acres (Conflict). The draft amendment AM-2026-05 is shown and not applied. Without a
review date the run uses the day it runs, and the export-age check then gives a warning.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | EF-0111: the shut-in royalty of US$4,000 is due on Thursday 12 November, its request cut-off passed on 29 October and there is no payment. The only well has been shut in since 14 August while the land system still says Held by production | At risk |
| 2 | EF-0107 (US$3,000, due 15 October) and EF-0119 (US$5,000, due 31 October) rentals are marked Paid with no cleared payment. The EF-0119 payment was returned and is void, and the EF-0107 lessor says the rental has not arrived. Goes to counsel as C1 | Unsupported |
| 3 | EF-0101 option of US$48,000 (request by Friday 6 November, before the meeting on 10 November) and EF-0118 option of US$24,000 (request by 1 December). No well is planned on either lease | Needs decision |
| 4 | EF-0109 continuous development deadline is Tuesday 24 November. The rig schedule of 30 October moves EF-0109 #3 to 26 November, 2 days late. Goes to counsel as C2 | At risk |
| 5 | EF-0114: executed amendment AM-2026-03 brought the US$52,000 option payment to Monday 30 November, while the land system still shows 15 March 2027 (A, not W) | Mismatch |
| 6 | EF-0116 depth clause: rights below 9,000 feet, date 15 December 2026, deepest well 8,740 feet. The lessor's attorney asks for a release, and last month's question to counsel has no answer. C3 | For counsel |
| 7 | EF-0121 drilling commitment stays 31 December because draft AM-2026-05 is unsigned (version trap). EF-0121 #1 now spuds on 18 December, 13 days before it | At risk |
| 8 | EF-0123 commitment of 15 January 2027, with EF-0123 #1 planned 36 days later on a rig only requested | At risk |
| 9 | EF-0106 net acres: 240 in the land system, 200 in the lease, so the rental is US$6,000 against US$5,000 | Conflict |
| 10 | EF-0120 drilling commitment of 28 February 2027 in the lease is not in the land system | Missing |
| 11 | Division order DO-2307 still names Relecloud Minerals after a recorded assignment to Woodgrove Royalty Partners | Mismatch |
| 12 | Clean passes: the EF-0104 and EF-0124 rentals match their payments, the EF-0103 extension agrees, every royalty division order agrees, and the EF-0103 and EF-0110 requests are already with accounts payable | Matched |

The checks also set aside the export of 1 October 2026 and the draft amendment document, keep the payment
register's bank column and a lessor's phone number out of the pack, compute every status again rather than copy last
month's, and flag the four leases without an abstract. Headline: 32 obligations on 24 leases (17 A, 8 W, 5 N, 2 met),
11 exceptions, five of them to act on within two weeks, 2,320 net acres on the 10 leases with an A exception, 8
records to correct, 3 items for counsel, 12 actions and 15 checks (6 failed, 2 warnings).

## If Cowork asks

| Question | Answer |
|---|---|
| Asset area | Eastfield |
| Export date | 2 November 2026 |
| Review period | October 2026 |
| Review date | Tuesday 3 November 2026 |
| Amendments to apply | Executed ones only. Show draft ones, do not apply them |
| Items for counsel | Facts, dates and one question each, no legal conclusion |
| Routing note | Draft to the land manager, counsel copied, not sent |
| Land manager | Henry Brill |
| Counsel | Christie Cline, Senior counsel, land and title |
| Preparer | You, as the land and lease analyst |

These are the answers in the guide inside the sample files. With only the three files the scenario page offers today,
the answers on that page apply.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Energy, a fictional oil and gas producer, for the Eastfield asset area and the land-system
export of 2 November 2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Land system export, 2 November 2026 | The Eastfield leases, obligations and recorded assignments as exported from the land system, with the export date. |
| Amendments, schedule and payments | The amendment register (executed or draft), the drilling schedule, the payment register, well production and division orders. |
| Lease abstracts, Eastfield | Key terms, clauses and pages from the lease documents on file, with the net acres each document states. |
| Land procedure LP-07 | Status codes, amendments, payment evidence and cut-offs, drilling margins, items for counsel, the review template and roles. |
| Lease obligation review, September 2026 | Last month's approved review, with its open items and its question for counsel. |
| Rig schedule update, 30 October 2026 | The newest rig schedule from drilling operations. |
| Amendment AM-2026-03, executed | The signed amendment that moved the EF-0114 extension payment date. |
| Amendment AM-2026-05, draft | An unsigned draft for EF-0121, sent to the lessor, which the review must not apply. |
| Accounts payable email, 30 October 2026 | November payment requests and two October rentals, exported from Outlook. |
| Senior landman email, 28 October 2026 | Two lessor contacts, on EF-0107 and EF-0116, exported from Outlook. |
| Division orders email, 22 October 2026 | A recorded assignment of an overriding royalty in EF-0109 #2, exported from Outlook. |
| Eastfield land and drilling channel | Messages about title, rigs, a shut-in well and the meeting date, exported from Teams. |
| Land system export, 1 October 2026 | Last month's export, which the review must set aside. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Obligations and expiry register with sources | Opens on a one-page summary with the obligations by month due, the items for review and the checks, then every obligation with its source, the action list, items for counsel and records to correct. Workbook. |
| Exceptions for review | Act this month, the tracker, items for counsel, records to correct and routed requests, with unsent drafts and an approval block. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Energy, the other companies, the leases, the wells and every
  person named are fictional, and individual lessors appear only by first name and initial.
- The skill reads only. It never sends a message, pays or requests a payment, contacts a lessor or changes the land
  system, and the review stays a draft until the land manager approves it. Counsel answers the C items.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill keeps the name of the skill the app shows today, `lease-obligation-review`, and adds the scripts, the
  checks and the three outputs.
