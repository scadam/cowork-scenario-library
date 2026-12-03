# Help me review a supplier price change

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/review-supplier-price-change/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me review a supplier price change"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Reviews a supplier's price change claim for a manufacturing buyer.**

<table>
<tr><td><b>Who it is for</b></td><td>Buyer</td></tr>
<tr><td><b>Industry</b></td><td>🏭 Manufacturing</td></tr>
<tr><td><b>Function</b></td><td>📦 Procurement</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me review a supplier price change</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the history → Builds the evidence pack → Tests each claim → Drafts the reply</td></tr>
<tr><td><b>What you get</b></td><td>📊 Claim check workbook · 📝 Claim check and approval note · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/review-supplier-price-change/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/review-supplier-price-change/review-supplier-price-change.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/review-supplier-price-change/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/review-supplier-price-change/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/review-supplier-price-change/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`review-supplier-price-change.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/review-supplier-price-change/review-supplier-price-change.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/review-supplier-price-change/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/review-supplier-price-change/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/review-supplier-price-change/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/review-supplier-price-change/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"review-supplier-price-change - sample files.zip" is `sample-files.zip`, "review-supplier-price-change - test output.zip" is `example-output.zip` and
"review-supplier-price-change - demo.html" is `movie.html`.</sub>

---

Cowork skill `review-supplier-price-change` for the Get started with Cowork app.
Industry: Manufacturing. Role: Buyer. Function: Procurement.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me review a supplier price change
```

These prompts also start it, because the skill's description lists them:

- "Check this supplier price increase against the contract"
- "How much of this price claim does the contract support"
- "Prepare an approval note for a supplier price change"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me review a supplier price change with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the review-supplier-price-change skill: Help me review a supplier price change
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - review-supplier-price-change.md | This guide. |
| review-supplier-price-change.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes (writing the review, finding the sources, how the price clauses are tested). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| review-supplier-price-change - sample files.zip | 12 made-up sources for a Fabrikam price claim received by Contoso Manufacturing in November 2026, plus a guide. Your own files are never touched. |
| review-supplier-price-change - test output.zip | What the skill produced from the sample files: the claim check workbook, the claim check and approval note, the "What Cowork did" web page and the result card. |
| review-supplier-price-change - demo.html | A 98-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me review a supplier price change".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads the history, builds the evidence pack, tests each claim and drafts the reply, showing each step as a task.
   It asks only for what the files do not settle, such as which notice to review when there are several.
5. It saves three files and shows a result card: the amount claimed and the amount supported, the items for review,
   every check with its result and which file to open first. The reply to the supplier stays a draft.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the three
sample files offered on the current scenario page (the notice, the agreement's price clauses and the indices workbook):
it takes the approval limits from the note held with the agreement and finds the claim worth US$113,994 a year, of
which US$60,462 is supported.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | The notice prices October 2026 alone (117.5, 17.5% above the base) and asks for 9.6% over Annex A, which also breaks the 8.0% cap. Clauses 6.3 and 6.4 use the August to October average (113.0, 13.0% above the base), which gives 7.15% over Annex A and 3.9% on current prices for the six index-linked parts | Partly supported |
| 2 | Fabrikam's email of 16 November adds a 1.2% energy surcharge on every invoice, worth US$23,065 a year. Clauses 5.1 and 5.2 allow no surcharge, and two surcharge claims from other suppliers were rejected for the same reason | Unsupported |
| 3 | Two fixed-price parts (CM-FR-700 and CM-TR-220, fixed until 30 June 2027) sit inside the US$113,994 stated in the notice, worth US$16,296 a year | Unsupported |
| 4 | The start date of 1 December gives 22 days of notice. Clause 6.6 needs 60, so the earliest start is Friday 8 January 2027. Ten open order lines worth US$209,196 are due before then | Unsupported |
| 5 | The supported change (up to 3.94% on a part, US$60,462 a year) is above the buyer's limits of 3.0% and US$50,000, so the chief procurement officer decides. The 5.0% limit quoted in Teams comes from a withdrawn policy version | Needs decision |
| 6 | Fabrikam's acceptance date of 20 November passed before the review and it says it will invoice the new prices from 1 December. Silence is not acceptance (clause 12.2). The chief procurement officer wants the check by Wednesday 25 November, before the call on Thursday 26 November | At risk |
| 7 | Fabrikam confirmed PO 4500018821 item 20 (1,000 base plates) at 42.19 against the purchase order price of 39.69, which is US$2,500 more | Conflict |
| 8 | The August to October EUR/USD average of 1.1350 is 5.1% above the base rate of 1.0800, below the 8.0% trigger, so no currency adjustment is due | Pass |
| 9 | The April 2026 increase of 3.1% (October to December 2025 average of 105.6) was applied correctly to the six index-linked parts and counts toward the cap | Pass |
| 10 | Procurement policy PP-07 version 2.0 (buyer limit 5.0% and US$100,000) was withdrawn on 30 June 2026 and is set aside | Set aside (check passes) |
| 11 | The index publisher's download of 16 October 2026 ends at September 2026. It agrees with the series for all 24 months it holds and is used only as a cross-check | Warning |
| 12 | A remark in Teams about a Fabrikam employee's health is kept out of every output and draft | Pass (privacy guard) |

The supplier's index values, the base value, the steel share and the notice's own arithmetic also pass, and the
purchase history is split by plant, as real exports are. Headline: Fabrikam claims US$137,059 a year, the agreement
supports US$60,462 a year (3.9% on six index-linked parts from Friday 8 January 2027) and US$76,597 (56%) is not
supported. 12 of 14 checks pass.

## If Cowork asks

| Question | Answer |
|---|---|
| Claim to review | The Fabrikam notice of 9 November 2026 on stamped and formed parts, with its email of 16 November 2026 |
| Contract | Supply agreement SA-2025-031, clauses 6 and 7 (clauses 5 and 12 for anything else) |
| Review date | Monday 23 November 2026 |
| Index basis | The steel and EUR/USD series in the Indices sheet |
| Volumes for the effect | The four quarters in the Purchase history sheet |
| Who approves | The Chief procurement officer (Patti Fernandez) |
| Buyer | Miriam Graham |
| Reply | Draft a reply to the supplier and send nothing |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Manufacturing, a fictional maker of industrial pumps, for a supplier price claim received in
November 2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Supplier price increase notice | The supplier's notice with its calculation, index values, requested prices and stated effect. |
| Supply agreement price clauses | The price, steel, currency and variation clauses of the supply agreement, and the approval limits at Contoso. |
| Indices, price list and purchases | Monthly steel and exchange-rate indices, the contract price list and four quarters of purchases by plant and part. |
| Supplier's email with the notice | The covering email, with an acceptance date and a warning that the new prices will be invoiced. |
| Supplier's surcharge email | A follow-up email that adds an energy surcharge to every invoice. |
| Procurement policy, version 3.1 | The policy in force on supplier price changes, with the approval limits. |
| Procurement policy, version 2.0 | An earlier version of the same policy, withdrawn in June 2026 and kept for reference. |
| Approval note, April 2026 | The approval note for the supplier's last price change. |
| Supplier price change register | Every supplier price claim in 2025 and 2026 with its decision, exported from SharePoint. |
| Open purchase orders | Open order lines with the supplier's order confirmations, from the ERP. |
| Metal parts category channel | Messages about the claim, exported from Teams. |
| Steel index download | The steel index series as downloaded from the publisher in October. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Claim check workbook | Opens on a one-page summary with a waterfall from the amount claimed to the amount supported, and every claim line tested against its clause. Workbook. |
| Claim check and approval note | The decision for the chief procurement officer, every finding with its sources, and the reply to the supplier as a draft that is never sent. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Manufacturing, Fabrikam, the Woodgrove Steel Index, the other
  suppliers in the register and every person named are fictional.
- The skill reads only. It never sends a message, replies to the supplier, accepts or enters a price or changes a
  purchase order, and the check stays a draft until the chief procurement officer decides.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app's `audit-evidence-map`, which maps audit evidence for a quality audit and does not fit a
  buyer testing a supplier's price claim against the contract and the indices.
