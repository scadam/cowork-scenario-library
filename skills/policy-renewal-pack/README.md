# Help me put together my policy renewal pack

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/policy-renewal-pack/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me put together my policy renewal pack"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the renewal pack for a commercial insurance renewal, for a renewals specialist.**

<table>
<tr><td><b>Who it is for</b></td><td>Renewals specialist</td></tr>
<tr><td><b>Industry</b></td><td>☂️ Insurance</td></tr>
<tr><td><b>Function</b></td><td>🛡️ Risk and compliance (Underwriting)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me put together my policy renewal pack</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the policy and claims → Highlights what changed → Lists underwriter questions → Drafts the renewal letter</td></tr>
<tr><td><b>What you get</b></td><td>📊 Renewal workbook · 📝 Renewal pack with changes highlighted · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/policy-renewal-pack/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/policy-renewal-pack/policy-renewal-pack.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/policy-renewal-pack/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/policy-renewal-pack/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/policy-renewal-pack/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`policy-renewal-pack.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/policy-renewal-pack/policy-renewal-pack.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/policy-renewal-pack/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/policy-renewal-pack/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/policy-renewal-pack/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/policy-renewal-pack/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"policy-renewal-pack - sample files.zip" is `sample-files.zip`, "policy-renewal-pack - test output.zip" is `example-output.zip` and
"policy-renewal-pack - demo.html" is `movie.html`.</sub>

---

Cowork skill `policy-renewal-pack` for the Get started with Cowork app.
Industry: Insurance. Role: Renewals specialist. Function: Risk and compliance (Underwriting).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me put together my policy renewal pack
```

These prompts also start it, because the skill's description lists them:

- "Draft the underwriting narrative for this renewal"
- "Prepare the renewal pack for the Head of Underwriting"
- "What changed on this policy since the last renewal"
- "List the underwriter questions for this renewal"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me put together my policy renewal pack with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the policy-renewal-pack skill: Help me put together my policy renewal pack
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - policy-renewal-pack.md | This guide. |
| policy-renewal-pack.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes (how to write the pack, the renewal rules and where to find the information). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| policy-renewal-pack - sample files.zip | 12 made-up sources for the 1 January 2027 renewal of the Fourth Coffee property and liability policy at Contoso Insurance, plus a guide. Your own files are never touched. |
| policy-renewal-pack - test output.zip | What the skill produced from the sample files: the renewal workbook, the renewal pack, the "What Cowork did" web page and the result card. |
| policy-renewal-pack - demo.html | A 98-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me put together my policy renewal pack".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads the policy and claims, highlights what changed, lists the underwriter questions and drafts the renewal
   letter, showing each step as a task. Scripts do every calculation, Cowork writes the narrative, and a check holds
   every number, citation and status to the evidence before any file is built.
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first. The renewal letter, the note to the Head of Underwriting and the requests to colleagues
   stay as drafts.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
sample files offered on the current scenario page (policy schedule and endorsements, claims experience, underwriting
guidelines, and broker and client correspondence): it names the advised sources that are missing (last year's
application and pack, and the risk improvement tracker), compares with the policy at inception from the cover summary,
and finds 13 findings, among them the conflict over the Northfield fire, the 82.9% loss ratio, the closed cafe still in
the schedule and the two missing building values.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve with the expected
status. Amounts are in US dollars, thousands, as in the source systems.

| # | Finding | Expected status |
|---|---|---|
| 1 | The broker's mail of 3 November says the Northfield fire "settled at USD 190k and is closed", but the loss run shows CL-2026-038 open at 410 incurred (120 paid, 290 reserved). The claims handler says 190 is the agreed building repair only, and raised the reserve to 340 on 17 November | Conflict |
| 2 | The three-year loss ratio is 82.9% (905 incurred on 1,092 earned premium, policy years 2024 to 2026), against the broker's "about 63 percent", which counts the fire at 190. It is above the 65% referral trigger and in the plus 5 to plus 10 percent band, and 87.5% (refer for terms) after the reserve change, while the broker asks for a flat renewal | Needs decision |
| 3 | The closed Marketside cafe (S-12, removed by END-2605 from 30 September) is still marked as included, so the schedule adds up to 66,550 rather than the declared 65,690 | Conflict |
| 4 | The Riverside warehouse (S-06) and the cold store annex (S-18) have no building value, which is a referral trigger. The 6.0% movement stays under the 10% trigger only on the values given: building values above 2,455 between them would take it past. Last year's pack carried the same open item | Gap |
| 5 | The Eastside roastery (S-03) is unsprinklered at 6,000 (a referral trigger), its survey of 12 March 2024 will be 33 months old at renewal against a limit of 24, and the sprinklers committed to for 30 September 2026 in last year's application are not fitted | Gap |
| 6 | The Northfield sprinkler upgrade rests on the client's word that a fire consultant "was happy with the new sprinklers". END-2606 updates the warranty, but the completion certificate asked for on 5 November has not arrived | Unsupported |
| 7 | The statement of values is not signed, although the guidelines need it signed within 60 days of renewal (from Monday 2 November) | Gap |
| 8 | Requests and plans for 2027 need a decision: a flat premium, a higher stock limit at Westgate, two new cafes in the first quarter and a roasting line at Lakeport, which is already at 10,400 of the 12,500 single-site limit | Needs decision |
| 9 | Two storm claims hit the same roof section at the Lakeport roastery (CL-2024-006 and CL-2026-004, 70 in total), hidden in a record that is 45.3% without the fire, and the roof fixings recommendation RI-2024-03, due 31 March 2026, is still open | At risk |
| 10 | Terms by the broker's date of Thursday 10 December are at risk: the Head of Underwriting is away from 2 to 4 December, the referral meeting is on Tuesday 8 December and the Eastside survey report would follow about Monday 14 December | At risk |
| 11 | The 2027 guidelines (version 8) are a draft for consultation and are set aside, so version 7 applies. The draft would move the loss ratio trigger to 60% and fail two more surveys | Set aside |
| 12 | Claimant initials and injury notes in the loss run and the claims handler's mail, and the other insureds in the renewals calendar, stay out of every output | Pass |

The run also confirms what is right, so not everything fails: seven of the broker's statements match the records
(Supported), the loss run is valued 62 days before renewal (limit 90), the insured value bridge from 61,950 at inception
through three endorsements reaches the declared 65,690, and no site is above 12,500 (Pass). A second refrigeration
failure at the Southpoint distribution centre after the alarms were fitted is Open, and of last year's four open items
three are carried forward and one is closed.

Headline: the three-year loss ratio is 82.9% (87.5% after the reserve change of 17 November) against the broker's 63%,
declared insured value is 65,690 (US$65.7M), up 6.0% on last year's 61,950, 4 of 5 referral triggers are met and 10
items must be resolved before terms. The run gives 15 findings, 19 checks (9 passed, 3 need a look, 6 failed and 1 for
information), 7 questions for the Head of Underwriting and four drafts, none sent: the renewal letter to Litware
Brokers without a price, a note to the Head of Underwriting and requests to risk engineering and claims.

## If Cowork asks

| Question | Answer |
|---|---|
| Insured | Fourth Coffee, commercial property and liability package |
| Renewal date | 1 January 2027 |
| Pack due | Tuesday 1 December 2026 |
| Broker's deadline for terms | 10 December 2026 |
| Loss run valuation | 31 October 2026 |
| Currency and units | US dollars, thousands |
| Comparator | The policy at inception and last year's application |
| Approvals | The renewal letter stays an unsent draft until the Head of Underwriting approves |
| Head of Underwriting | Christie Cline |
| Renewals specialist | You. Bailey T. handed the account over on Monday 16 November 2026 |
| Date the files are set on | Tuesday 24 November 2026 |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Insurance, a fictional insurer, for the 1 January 2027 renewal of a commercial property and
liability policy. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Policy schedule and endorsements | The cover summary, the schedule of sites with values as the broker sent it, and every endorsement for the policy year. |
| Claims experience | The loss run valued on 31 October 2026, with paid and outstanding amounts, and the premium for each policy year. |
| Underwriting guidelines | Appetite, referral triggers, evidence rules, pricing guidance, timetable and the renewal pack standard, version 7. |
| Broker and client correspondence | The mail thread between the broker, the client and the renewals specialist, 3 to 12 November 2026. |
| Draft underwriting guidelines, 2027 | Version 8, a draft for consultation that is not in force. |
| Renewal application, 2026 | Last year's application, signed by the insured, with its commitments for the year. |
| Renewal pack, 2026 | Last year's pack, with the loss ratio and the open items. |
| Risk improvement tracker | Risk engineering recommendations and the survey log, exported in November 2026. |
| Risk survey report, Eastside roastery | The last survey of the unsprinklered roastery, March 2024. |
| Claims handler's update | A mail on the open claims, sent after the loss run was valued. |
| Commercial renewals channel | Messages about the handover, the referral meeting, the survey date and the guidelines, exported from Teams. |
| Renewals calendar, 1 January 2027 | The renewals diary with the pack, meeting and terms dates. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Renewal workbook | Opens on a one-page summary with claims against premium by year, what changed and the items to resolve before terms. Workbook. |
| Renewal pack with changes highlighted | The pack in the order of the pack standard, with the underwriter questions, terms without a price and the unsent renewal letter draft. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Insurance, Fourth Coffee, Litware Brokers and every person named
  are fictional, and the broker, the client and claimants appear only as initials.
- The skill reads only. It never sends the letter or any message, never quotes or binds a price, and never changes a
  policy, a claim, a reserve or a source file. The pack stays a draft until the Head of Underwriting approves the terms.
- The skill produces the whole renewal pack the scenario page describes (what changed, the underwriting narrative in
  the sections of the pack standard, the underwriter questions and an unsent renewal letter) rather than a narrative
  and a loss summary alone.
- The KPI figures on the web page (renewals approved and decision-ready from 80% to 90%, US$64K a year against a cost
  of US$10K) come from comparable accounts. They are not a forecast for any team.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `policy-renewal-pack` after the scenario title, so that Cowork picks it when someone types the
  prompt. It was published before as `underwriting-narrative`.
