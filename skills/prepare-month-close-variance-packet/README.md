# Help me build my month-close variance packet

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-month-close-variance-packet/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me build my month-close variance packet"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Builds the month-close variance packet for a health plan FP&A and MLR analyst.**

<table>
<tr><td><b>Who it is for</b></td><td>Health plan FP&amp;A and MLR analyst</td></tr>
<tr><td><b>Industry</b></td><td>🩺 Healthcare and life sciences</td></tr>
<tr><td><b>Function</b></td><td>🧮 Finance (FP&amp;A)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me build my month-close variance packet</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Ties out the inputs → Ranks the variances → Finds the drivers → Drafts commentary</td></tr>
<tr><td><b>What you get</b></td><td>📊 Material items list · 📝 Variance packet with commentary and sources · 📊 Questions for business owners · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/prepare-month-close-variance-packet/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-close-variance-packet/prepare-month-close-variance-packet.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-close-variance-packet/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-close-variance-packet/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/prepare-month-close-variance-packet/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`prepare-month-close-variance-packet.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-close-variance-packet/prepare-month-close-variance-packet.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-close-variance-packet/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-close-variance-packet/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-month-close-variance-packet/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-month-close-variance-packet/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"prepare-month-close-variance-packet - sample files.zip" is `sample-files.zip`, "prepare-month-close-variance-packet - test output.zip" is `example-output.zip` and
"prepare-month-close-variance-packet - demo.html" is `movie.html`.</sub>

---

Cowork skill `prepare-month-close-variance-packet` for the Get started with Cowork app.
Industry: Healthcare and life sciences. Role: Health plan FP&A and MLR analyst. Function: Finance (FP&A).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me build my month-close variance packet
```

These prompts also start it, because the skill's description lists them:

- "Build the variance packet from the close workbook"
- "Which MLR and medical cost variances are material this month"
- "Check the variance commentary against the actuarial reserve memo"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me build my month-close variance packet with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the prepare-month-close-variance-packet skill: Help me build my month-close variance packet
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - prepare-month-close-variance-packet.md | This guide. |
| prepare-month-close-variance-packet.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| prepare-month-close-variance-packet - sample files.zip | 11 made-up sources for the October 2026 close of Contoso Health Plan, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| prepare-month-close-variance-packet - test output.zip | What the skill produced from the sample files: the material items workbook, the variance packet, the "What Cowork did" web page and the result card. |
| prepare-month-close-variance-packet - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me build my month-close variance packet".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Ties out the inputs", "Ranks the variances", "Finds the
   drivers" and "Drafts commentary".
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first. The owner questions and the drafts are in the packet and the workbook, and nothing is
   sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the
four files the scenario page offers today (the close workbook, the close reference files, the actuarial reserve memo
and the September packet) on their own. On those four files the packet has the same 15 material variances and the
same MLR, but 9 rather than 12 are explained, because the medical economics, pharmacy benefit manager and owner
evidence is missing: Medicare Advantage pharmacy becomes Unsupported and Commercial premium and Medicare Advantage
inpatient claims become Partly supported. The conflict on Commercial inpatient claims, the Medicaid other medical
figure, the rule 2 question and the two September lines that no longer qualify are still found.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Commercial inpatient claims are 520 above plan. The owner's note repeats September's "higher admissions, with membership stable", but admissions are 61.4 per 1,000 against 61.5 planned, member months are 2.9% below plan and the signed memo puts the overrun on cost per admission | Conflict |
| 2 | Medicaid other medical shows a supplied variance of 203 (4.6%), but actual minus plan is 230 (5.2%) and only 230 agrees with the subtotal. At 230 it meets rule 2 | Needs decision |
| 3 | The Commercial change in IBNR is 160 above plan (8.4%) and reserve-sensitive, but the signed memo and the owner replies give no driver | Unsupported |
| 4 | Administrative services fee revenue is 520 below plan. The owner's note says "fewer members", which explains 176. The other 344 is a lower fee per member with no reason | Partly supported |
| 5 | Lee Gu, who owns fee revenue, is away until Monday 16 November, after the Wednesday 11 November deadline for owner answers, so the question goes to the backup, Diego Siciliani | At risk |
| 6 | Rule 2 states no comparison basis: Medicaid pharmacy claims are material on plan (+400, 5.3%) but not on forecast (+100, 1.3%). The controller asks the same in Teams | Needs decision |
| 7 | Medicare Advantage outpatient claims look favourable (-420) but hide a one-time recovery of 610. Without it the line is 190 above plan | Watch |
| 8 | Two lines commented on in September no longer qualify (Commercial outpatient +310 to -140, Medicaid professional +210 to -60). Their wording is not reused and the behavioural health open item closes | Dropped out |
| 9 | The draft reserve memo, version 0.9 (Medicare prior period development 240), is set aside for the signed version 1.0 (310) | Set aside |
| 10 | An owner reply names a member and gives clinical detail. The packet uses only the aggregated high-cost claimant figure | Kept out |
| 11 | Medicare Advantage pharmacy (+570) is explained by two new specialty drugs (495), and September's open item on their dates closes | Explained |
| 12 | Every tie-out passes: subtotals, medical cost, premium and reserves across the sheets, member months against the enrollment extract, the IBNR roll-forward and the memo's reserve table | Pass |

Also clean: Medicaid's MLR moved 47 basis points, just below the 50 basis point rule, and Medicare Advantage provider
settlements (+250) are explained by a hospital true-up, although the owner directory names no owner for that line.
Headline: the October MLR is 87.04% against 85.29% plan (+175 basis points). Medical cost is US$2.8M over plan and
premium US$2.3M under. 15 variances are material (Commercial 5, Medicare Advantage 7, Medicaid 2, administrative
services 1), 12 are explained with a source, three need an owner answer by Wednesday 11 November 2026 and the FP&A
manager has two decisions.

## If Cowork asks

| Question | Answer |
|---|---|
| Period | October 2026 close |
| Scope | All lines of business in the variance workbook |
| Comparator | Plan, with forecast and prior month alongside |
| Prior packet | The September 2026 packet, to find lines that no longer qualify |
| Units | US dollars in thousands, loss ratio in basis points |
| Materiality rules | The Materiality rules sheet of the close reference files |
| Who confirms the list? | You prepare it, the FP&A manager (Lidia Holloway) confirms it, the CFO (Patti Fernandez) reviews it |
| Drafts | Keep every draft in the close folder and send nothing |
| Run date | Monday 9 November 2026, business day 6, when the draft commentary is due |

These are the answers in the guide inside the sample files. They match the scenario page, with two changes: the
materiality rules sit in the close reference files rather than the close workbook, and the run date is added so that
the deadlines read correctly. With only the four files the scenario page offers today, the skill takes the run date
from the close calendar.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Health Plan, a fictional health insurer, for the October 2026 close. It is safe to use and
share. Use your own files when you are ready.

| File | Description |
|---|---|
| Close workbook, October 2026 | Finance's variance summary with plan, forecast and prior month, loss ratios, claims and membership, and premium and reserves. |
| Close reference files, October 2026 | The materiality rules, the reserve-sensitive line list, the owner directory, the close calendar and the close input register. |
| Actuarial reserve memo, October 2026 | The signed-off memo on reserves and medical cost drivers for each line of business. |
| Variance packet, September 2026 | Last month's packet, so Cowork can match the style, compare wording and find lines that no longer qualify. |
| Medical economics report, October 2026 | Utilisation and unit cost, admissions by category, high-cost claimants and one-time items, from the claims data warehouse. |
| Enrollment extract, October 2026 | Member months by line of business and the group changes behind them. |
| PBM specialty drug summary, October 2026 | Specialty drug scripts and cost against plan from the pharmacy benefit manager, in US dollars. |
| Owner replies, October 2026 | The owners' replies to the request for explanations, exported from Outlook. |
| FP&A close channel, October 2026 | Messages about versions, the memo sign-off and a rule question, exported from Teams. |
| Variance commentary standard | The finance policy on materiality, commentary, owner questions, privacy and approval. |
| Actuarial reserve memo, draft version 0.9 | An early draft left in the close folder, which the signed memo replaces. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Material items list | Opens on a one-page summary with medical cost against plan and the variances ranked within each line of business. Workbook. |
| Variance packet with commentary and sources | Every driver cites its source, with reserve lines checked against the signed memo and an approval block. Document. |
| Questions for business owners | One question for each variance that is not yet explained, with drafts that are never sent. In the packet and the workbook. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Health Plan, the other companies and every person named are
  fictional, and members appear only as IDs.
- The skill reads only. It never posts a journal, changes Finance's workbook or a reserve, sends a message or changes a
  source file. The list stays a draft until the FP&A manager confirms it, and the CFO reviews it at the close review.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app's `variance-ranking` skill, because that skill only ranks the variances, while the
  scenario asks for the whole packet: the tie-out, the ranking, the drivers with sources, the commentary and the
  questions for business owners.
