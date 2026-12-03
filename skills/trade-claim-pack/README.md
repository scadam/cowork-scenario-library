# Help me with trade claims notification and recovery

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/trade-claim-pack/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me with trade claims notification and recovery"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Builds the claim pack for a trade operations and claims officer when goods arrive damaged, short or not to specification, and watches every open claim in the register.**

<table>
<tr><td><b>Who it is for</b></td><td>Trade operations and claims officer</td></tr>
<tr><td><b>Industry</b></td><td>🚢 Trading houses and conglomerates</td></tr>
<tr><td><b>Function</b></td><td>📥 Trade operations</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me with trade claims notification and recovery</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the case → Finds the documents → Applies the policy → Drafts the reply</td></tr>
<tr><td><b>What you get</b></td><td>📊 Evidence checklist and claim workbook · 📝 Claim pack and notices · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/trade-claim-pack/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/trade-claim-pack/trade-claim-pack.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/trade-claim-pack/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/trade-claim-pack/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/trade-claim-pack/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`trade-claim-pack.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/trade-claim-pack/trade-claim-pack.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/trade-claim-pack/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/trade-claim-pack/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/trade-claim-pack/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/trade-claim-pack/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"trade-claim-pack - sample files.zip" is `sample-files.zip`, "trade-claim-pack - test output.zip" is `example-output.zip` and
"trade-claim-pack - demo.html" is `movie.html`.</sub>

---

Cowork skill `trade-claim-pack` for the Get started with Cowork app.
Industry: Trading houses and conglomerates. Role: Trade operations and claims officer. Function: Trade operations.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me with trade claims notification and recovery
```

These prompts also start it, because the skill's description lists them:

- "Start a claim for this damage report"
- "Build the claim pack for this shipment"
- "Which open claims have deadlines coming up"
- "Draft the notice of claim to the carrier"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me with trade claims notification and recovery with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the trade-claim-pack skill: Help me with trade claims notification and recovery
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - trade-claim-pack.md | This guide. |
| trade-claim-pack.zip | The skill: SKILL.md, the scripts that do every date, count, amount and check and build every file, the welcome card and three reference notes (finding the sources, writing the notices, the claims rules). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| trade-claim-pack - sample files.zip | 13 made-up sources for a damaged coffee shipment of Contoso Trading Group on B/L FMR-PD-26-0912, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| trade-claim-pack - test output.zip | What the skill produced from the sample files: the evidence checklist and claim workbook, the claim pack and notices, the "What Cowork did" web page and the result card. |
| trade-claim-pack - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me with trade claims notification and recovery".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads the case", "Finds the documents", "Applies the
   policy" and "Drafts the reply". It says a passed date first, as the playbook asks.
5. It saves three files and shows a result card: the dates that cannot wait, the claims by party, the items for
   review, every check with its result and which file to open first. Every notice, reply and note stays a draft.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
files the scenario page offers today (shipment documents, loss report and survey report, insurance and carrier terms
with the claims playbook, claims register) on their own. On those four files it finds the same dates and amounts and
10 of the findings below (there is no claims channel, so the sales desk's estimate does not arise, and the offer on
CLM-26-027 has no amount or expiry). It also says that the playbook has no follow-up rules, so the skill's defaults
(chase after 21 days, answer requests within 5 business days, ask for extensions 30 days before a time bar, pursue
claims of US$1,000 or more) are marked for the Head of trade operations to confirm.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all fourteen.

| # | Finding | Expected status |
|---|---|---|
| 1 | The carrier's 3-day notice period ended on Saturday 21 November 2026 counted from the terminal release of Wednesday 18 November, which the B/L conditions call delivery, while the warehouse delivery of Friday 20 November gives today. The earliest applies, so the notice goes today, dated today, never backdated | Late |
| 2 | The invoice, the packing list and the supplier's shipping advice show 1,920 bags against 1,900 on the bill of lading, its container list and the survey count. Container CTSU 4410076 holds 320 on the packing list against 300 on the B/L with its seal intact, so 20 bags were never loaded: US$4,620 from Adventure Works Foods, with notice due today (playbook 14 days from discharge, contract 21 days, earliest applies) | Conflict |
| 3 | The notice of loss to Coho Claims Agents for Litware Marine Insurance is due on Tuesday 24 November 2026, 2 business days from the loss report | Urgent |
| 4 | The amounts need approval: 118 bags counted (rather than "about 120"), carrier US$15,641.90 claimed and capped at US$14,160.00 by its US$2.00 per kg limit, insurer US$15,641.09 after the US$1,500 deductible, supplier US$4,620.00, and the damage is recovered once | Needs decision |
| 5 | CLM-26-024 (US$28,400) is time-barred on Friday 18 December 2026, 25 days away, with no extension and no reply since 18 September | At risk |
| 6 | The delivery receipt (Northwind Traders), the eight photographs (Wingtip Cargo Surveyors) and the loading tally (Adventure Works Foods) are missing, and the survey was not joint | Gap |
| 7 | The sales desk's estimate of US$29,160 in the claims channel uses the sale price of US$4,050 per mt, about 120 bags and no depreciation | Unsupported |
| 8 | CLM-26-027: Adventure Works Foods offers a credit note of US$4,400 against US$7,380 claimed, in full and final settlement, open until Monday 30 November 2026, while the register marks it "Not needed" | Needs decision |
| 9 | CLM-26-031: the notice to Blue Yonder Airlines is due on Monday 30 November 2026, and the playbook says to pursue every claim of US$1,000 or more although the channel asks whether US$2,980 is worth chasing | Due soon |
| 10 | Fabrikam Marine is liable for the wet bags: clean bill of lading, seals intact, water through the roof seams during the voyage, roof defects on the two containers at gate-out | Supported |
| 11 | Certificate IC-26-5521 covers the voyage, and Contoso Trading Group held the risk from loading (CIF purchase) to the warehouse (DAP sale) | Supported |
| 12 | The surveyor's site notes (about 124 bags, about 60%) are unsigned estimates and are set aside, and the signed report is used | Check, set aside |
| 13 | The claims playbook issued March 2025 (5 business days for the insurer) is set aside, and the October 2026 playbook is used | Check, set aside |
| 14 | A message about a warehouse worker's injury is withheld from the pack and every draft | Check, withheld |

The recovery tracker also shows CLM-26-030 (Fabrikam Marine's request for documents unanswered after a reminder,
Overdue), CLM-26-026 (extension asked for but not confirmed, Awaiting), CLM-26-029 (no delivery date, Gap) and
CLM-26-022 (no reply for 28 days, Chase), and a protective quality notice to the supplier possible until Wednesday 9
December 2026 (Needs decision). Headline: new claim CLM-26-032 with one date passed and two more due by Tuesday 24
November 2026, 7 of 14 documents on file, 16 checks (2 failed, 3 need a look), 11 drafts and none sent. Across the
register, 11 of 14 claims were notified in time (78.6%).

## If Cowork asks

| Question | Answer |
|---|---|
| Shipment for the claim | B/L FMR-PD-26-0912, MV Fabrikam Aurora, Port Delta to Port Beta |
| Date to count deadlines from | Monday 23 November 2026 |
| Parties to notify | The carrier, the cargo insurer and the supplier |
| Currency and units | US dollars, kilograms and metric tons |
| Time limits and terms | The Time limits and Counterparty terms sheets of the claims playbook issued October 2026 |
| Delivery date for the carrier's notice | Show every date. The playbook applies: the earliest date, flagged |
| Weekly watch scope | Every open claim in the claims register |
| Who sends, who approves | You send the drafts. The Head of trade operations, Lidia Holloway, approves any amount |
| Preparer | You, as the trade operations and claims officer (Charlotte Waltson in the demo) |

These are the answers in the guide inside the sample files. With only the four files the scenario page offers today,
the answers on that page apply, and the Head of trade operations is not named.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Trading Group, a fictional trading house, for a coffee shipment delivered in November 2026.
It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Shipment documents, B/L FMR-PD-26-0912 | The sales and purchase contract terms, the bill of lading, the containers, the arrival notice, the invoice and the packing list, exported from the trade system. |
| Loss report and survey report | The customer's mail reporting wet bags, the sales desk's forward and the signed survey report with the count, the probable cause and the depreciation. |
| Insurance, carrier terms and claims playbook | The insurance certificate, the carrier terms, the time limits, the document checklist, the standard wording and the follow-up rules. |
| Claims register and counterparty mail | Open and closed claims with dates, notices, amounts and status, and recent replies from carriers, insurers and suppliers. |
| Carrier's bill of lading conditions | The definition of delivery, notice and time bar, inspection, the limit of liability and the claims address. |
| Terminal gate-out record | Discharge, release and gate-out times for the six containers, with the equipment interchange remarks. |
| Claims channel | Messages in the trade operations claims channel, exported from Teams. |
| Four mails | The surveyor's final report, the supplier's shipping advice, a credit note offer and a carrier's reminder for documents, from Outlook. |
| Surveyor's site notes | Rough figures noted on site before the count was completed. |
| Claims playbook, March 2025 | Time limits, checklist and wording from a playbook in the same library. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Evidence checklist and claim workbook | Opens on a one-page summary with every date, the claim by party, the evidence checklist and a recovery tracker for every open claim. Workbook. |
| Claim pack and notices | What happened, who is liable, every notice and time-bar date, the claim calculation and every draft notice, unsent. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Trading Group, the other companies and every person named are
  fictional. A warehouse worker appears by initials only.
- The skill reads only. It never sends a notice or a message, accepts an offer or changes the claims register, and the
  pack stays a draft until the Head of trade operations approves it.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
