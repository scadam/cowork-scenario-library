# Help me with my credit memo and underwriting package

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-credit-memo/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me with my credit memo and underwriting package"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the credit memo and underwriting package for a credit analyst when a deal enters credit.**

<table>
<tr><td><b>Who it is for</b></td><td>Credit analyst</td></tr>
<tr><td><b>Industry</b></td><td>🏦 Financial services</td></tr>
<tr><td><b>Function</b></td><td>🛡️ Risk and compliance (credit risk)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me with my credit memo and underwriting package</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the financials → Drafts the memo → Lists policy exceptions → Drafts deal-team questions</td></tr>
<tr><td><b>What you get</b></td><td>📝 Credit memo draft in the bank template · 📊 Policy exceptions list · 💬 Questions for the deal team · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/prepare-credit-memo/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-credit-memo/prepare-credit-memo.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-credit-memo/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-credit-memo/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/prepare-credit-memo/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`prepare-credit-memo.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-credit-memo/prepare-credit-memo.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-credit-memo/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-credit-memo/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-credit-memo/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-credit-memo/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"prepare-credit-memo - sample files.zip" is `sample-files.zip`, "prepare-credit-memo - test output.zip" is `example-output.zip` and
"prepare-credit-memo - demo.html" is `movie.html`.</sub>

---

Cowork skill `prepare-credit-memo` for the Get started with Cowork app.
Industry: Financial services. Role: Credit analyst. Function: Risk and compliance (credit risk).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me with my credit memo and underwriting package
```

These prompts also start it, because the skill's description lists them:

- "Draft the credit memo for this deal"
- "List the policy exceptions for this loan"
- "Check this term sheet against the credit policy"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me with my credit memo and underwriting package with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the prepare-credit-memo skill: Help me with my credit memo and underwriting package
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - prepare-credit-memo.md | This guide. |
| prepare-credit-memo.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and two reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| prepare-credit-memo - sample files.zip | 13 made-up sources for a Contoso Financial Services credit committee in December 2026, plus a guide. Your own files are never touched. |
| prepare-credit-memo - test output.zip | What the skill produced from the sample files: the credit memo workbook, the credit memo, the "What Cowork did" web page and the result card. |
| prepare-credit-memo - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me with my credit memo and underwriting package".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads the financials, drafts the memo, lists the policy exceptions and drafts the deal-team questions, showing
   each step as a task. The questions for the deal team also appear in the chat, one line each with who answers and
   by when.
5. It saves three files and shows a result card: the key figures, the items for review, every check with its result
   and which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
sample files offered on the current scenario page (financials and model, term sheet, prior approvals and exposure,
credit policy). On those four files alone it finds eight items: the three exceptions, leverage at drawing, the
unevidenced equity, the model's base year and two clean passes. It says that the audited accounts, the valuation
report and the mail and Teams messages are not there, so the tie-out to the audited accounts, the timetable and the
privacy checks are marked for information rather than run.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Group exposure after approval is US$62.6M against the US$60.0M limit for grade 4, US$2.6M over. The term sheet shows US$52.6M because it leaves out Wide World Logistics Ltd (US$6.0M) and Wide World Holdings Ltd (US$4.0M), which the policy counts | Exception |
| 2 | The term sheet asks for a 4.5x leverage covenant against the 4.0x policy maximum. The downside case peaks at 4.14x in FY2027 | Exception |
| 3 | The valuation of 8 October 2025 will be 421 days old at the committee, against a 12-month limit. Loan to value is 63.6% against 65%, so a fall in value of 2.1% would breach it | Exception |
| 4 | Leverage straight after drawing is 3.70x (US$87.4M of net debt plus the US$28.0M loan, over US$31.2M of EBITDA), above the 3.5x covenant on the existing lines. The model's year-end view (3.31x) hides it | Needs decision |
| 5 | The US$14.0M equity from Wide World Holdings Ltd funds a third of the cost, but nothing in the file evidences it and it is not a condition precedent | Unsupported |
| 6 | Papers are due by 12:00 on Wednesday 25 November because of the holiday, the Chief Risk Officer is away until Monday 30 November, and the competing offer from Woodgrove Bank ends on Friday 11 December, before the next committee | At risk |
| 7 | The model's base year does not agree to the audited FY2026 accounts (EBITDA US$32.0M against US$31.2M). Rebased, the downside peak is 4.18x | Conflict |
| 8 | The Tailspin Toys group buys 24.0% of revenue through two entities, close to the 25% rule | Near limit |
| 9 | A draft desktop update of US$45.5M, addressed to the borrower and not for reliance, is set aside and cannot cure the valuation age | Set aside |
| 10 | The spread agrees to the audited accounts (52 figures) and the deal team's ratios recompute (net debt US$86.3M, 2.77x, 4.88x) | Pass |
| 11 | The existing covenants were met in each of the last five quarters, with every certificate on time | Pass |
| 12 | A health detail about the borrower's CFO in the Teams export is kept out of every output. Only the business fact is used (who is unavailable until when, and who covers) | Pass (privacy) |

The latest quarter covers three months and must not be read as a year, the model's base year uses figures from
before the audit, and the Teams export also holds messages about other deals, as real files do. The skill handles them
and says so. Headline: Wide World Importers Ltd asks for a US$28.0M seven-year senior term loan that needs three policy
exceptions, two of them with the Chief Risk Officer's agreement first. Of 15 checks, 11 pass and 4 fail, and eight
questions go to the deal team.

## If Cowork asks

| Question | Answer |
|---|---|
| Borrower and request | Wide World Importers Ltd, senior term loan for a distribution centre |
| Committee date | Thursday 3 December 2026 |
| Date for document age | The committee date |
| Currency and units | US dollars, millions |
| Group for exposure | The borrower, its subsidiary and its parent, as in the exposure register |
| Who decides | The Credit Committee, chaired by the Credit committee chair |
| Policy exceptions | List each with the rule, the amount, a mitigant and who approves |
| Credit committee chair | Patti Fernandez, Chief Credit Officer |
| Preparer | You, as the credit analyst (Nestor Wilke in the demo) |
| Information as at | Tuesday 24 November 2026, the date of the latest message |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Financial Services, a fictional financial services firm, for a credit committee in December
2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Borrower financials and model | Three years of audited statements, the latest quarter's management figures, quarterly results, key ratios, the deal team's base and downside model, its assumptions and the top customers. |
| Term sheet and covenants | The draft term sheet: facility, purpose, sources and uses, pricing, security, covenants, reporting, timetable and the deal team's view of existing exposure. |
| Prior approvals and exposure | Earlier credit approvals, current exposure by entity, covenant test history, an index of the documents in the credit file and the rating history. |
| Credit policy | The corporate lending policy extract: limits by rating grade, covenant, structure and security rules, the file checklist, approval authority, exceptions and the paper deadline. |
| Credit memo template | The bank's memo template, with its twelve sections in order. |
| Annual review, May 2026 | The last credit memo for the group, with the covenant rationale and three open items. |
| Audited financial statements FY2026 | The borrower's audited accounts for the year to 30 June 2026, with the auditor's report and notes. |
| Valuation report, October 2025 | The independent valuation of the Harbour Point distribution centre, addressed to Contoso. |
| Draft desktop valuation update | A draft letter from the valuer to the borrower, not for reliance. |
| Relationship director's request | The request, the timetable, the competing offer and the deal team's view of exposure and equity, exported from Outlook. |
| Desktop valuation forwarded | The relationship director forwards the draft update that the borrower sent, exported from Outlook. |
| Committee papers deadline | The committee secretary moves the paper deadline for the holiday, exported from Outlook. |
| Deals in credit channel | Messages about this and other deals, exported from Teams. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Credit memo draft in the bank template | Every fact cites its source, with the exceptions, conditions, questions to expect and an approval block. Document. |
| Policy exceptions list | Opens on a one-page summary with the leverage picture and the policy check, then each exception with its rule, amount, mitigant and approver. Workbook. |
| Questions for the deal team | Each with who answers it and by when, in the chat, in the workbook and in a draft message. Ask Cowork. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Financial Services, Wide World Importers, Litware, Woodgrove Bank,
  Tailspin Toys and every person named are fictional.
- The skill reads only. It never approves or books credit, changes a limit, covenant or rating, sends a message or
  changes a source file. The memo stays a draft until the Credit Committee decides, and the Chief Risk Officer agrees
  any exception to a limit or covenant rule first.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app's current `kyc-review-pack` skill, because a KYC periodic review is a different task from
  preparing a credit memo and underwriting package for a deal in credit.
