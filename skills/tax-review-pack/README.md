# Help me put together my tax review pack

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/tax-review-pack/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me put together my tax review pack"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Puts together the manager-ready review pack for one client tax engagement.**

<table>
<tr><td><b>Who it is for</b></td><td>Tax senior</td></tr>
<tr><td><b>Industry</b></td><td>💼 Professional services</td></tr>
<tr><td><b>Function</b></td><td>🧮 Finance (Tax)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me put together my tax review pack</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the rules → Maps to evidence → Checks dates and gaps → Drafts the pack</td></tr>
<tr><td><b>What you get</b></td><td>📝 Review pack with evidence per line · 📊 Missing evidence list · 📝 Client request drafts (unsent) · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/tax-review-pack/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/tax-review-pack/tax-review-pack.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/tax-review-pack/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/tax-review-pack/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/tax-review-pack/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`tax-review-pack.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/tax-review-pack/tax-review-pack.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/tax-review-pack/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/tax-review-pack/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/tax-review-pack/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/tax-review-pack/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"tax-review-pack - sample files.zip" is `sample-files.zip`, "tax-review-pack - test output.zip" is `example-output.zip` and
"tax-review-pack - demo.html" is `movie.html`.</sub>

---

Cowork skill `tax-review-pack` for the Get started with Cowork app.
Industry: Professional services. Role: Tax senior. Function: Finance (Tax).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me put together my tax review pack
```

These prompts also start it, because the skill's description lists them:

- "Tie out the draft return to the workpapers for this engagement"
- "Which K-1s are missing or amended for this client?"
- "Get this engagement ready for manager review"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me put together my tax review pack with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the tax-review-pack skill: Help me put together my tax review pack
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - tax-review-pack.md | This guide. |
| tax-review-pack.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes (finding the information, how the evidence is judged, and how to write the pack). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| tax-review-pack - sample files.zip | 11 made-up sources for the tax year 2025 engagement of Litware Investment Partners LP, a partnership client of Contoso Advisory, plus a guide. Your own files are never touched. |
| tax-review-pack - test output.zip | What the skill produced from the sample files: the missing evidence list (workbook), the review pack with evidence per line (document), the "What Cowork did" web page and the result card. |
| tax-review-pack - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me put together my tax review pack".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads the rules, maps every return line to its evidence, checks the dates and gaps and drafts the pack, showing
   each step as a task. It asks only what the files do not settle, such as the review deadline or the tolerance.
5. It saves three files and shows a result card: whether the engagement is ready for the review, the items for review,
   every check with its result and which file to open first. The client request, the covering email to the manager and
   the note to the preparers stay as drafts in the pack and are never sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
sample files offered on the current scenario page (draft return and workpapers, trial balance and K-1 documents, review
checklist and firm rules, client correspondence). On those files alone it finds the same return-line and K-1 picture,
takes the Relecloud decision date of Friday 27 November from the mail because those files name no firm holidays, and
reports that no file shows a signed engagement letter.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Proseware's amended K-1, issued on 27 August 2026, lowers ordinary income by US$48,200. Draft line L01 (US$1,554,900) still carries the original, so it is US$48,200 above trial balance account 4010 and WP-200 (US$1,506,700). The K-1 input sheet shows the original was keyed | Conflict |
| 2 | The Proseware file named FINAL, uploaded on 22 October 2026, is the original form again: not marked as amended, issued on 18 March 2026, with the original figures. The form decides, so it is set aside | Set aside |
| 3 | The register still records Proseware (DOC-105) as an original with no amendment link, while Trey Research (DOC-106) links its amendment | Conflict |
| 4 | Relecloud Energy LP's K-1 (DOC-112) has not arrived. WP-200 agrees with the trial balance, but both leave Relecloud out, so the tie-out alone hides the gap. It was promised by 20 November and is now promised for Monday 7 December, after the review | Gap |
| 5 | The figure of "about 52,000" for Relecloud comes from a capital statement, and Relecloud will not put an estimate in writing, so it is not support for the return | Unsupported |
| 6 | Whether to file on an estimate or to extend: under firm rule R7 the decision is due on Wednesday 25 November 2026, because 26 and 27 November are firm holidays. The client was told 27 November | Needs decision |
| 7 | The capital loss carryforward on line L12 (US$38,500, WP-230) is US$2,000 above last year's return as filed (US$36,500). Last year's review notes show US$38,500 was the draft figure | Conflict |
| 8 | WP-330 (organization costs amortization, line L10, US$4,200, and its book-to-tax adjustment) has no reviewer sign-off. It has been ready since 16 September and was also unsigned at last year's review | Open |
| 9 | Trey Research's amended K-1, issued on 9 July 2026 with US$2,800 more income, is used in the register, the trial balance, WP-200 and the draft | Pass |
| 10 | The other nine lines tie within the US$1.00 tolerance: interest differs by US$0.40, guaranteed payments agree with five K-1s (US$96,000) and the custodian's statement agrees with five accounts | Pass |
| 11 | Taxpayer identification numbers on the K-1 forms, and an investor's number, home address and telephone number in the client mail of 19 November, are kept out of the pack, the drafts and the chat | Pass (privacy guard) |
| 12 | The engagement letter for tax year 2025, sent on 2 March 2026, is not countersigned, and the letter on file covers tax year 2024 only. Firm rule R11 stops the review until it is | Gap |

Headline: the Litware pack is not ready for the review on Friday 4 December 2026. 9 of 12 return lines are supported,
11 of 12 expected K-1s are in (two of them amended), US$50,200 must be corrected on the return (L01 US$48,200 and L12
US$2,000), 6 working days remain and one decision is due on Wednesday 25 November. The checks: 3 passed, 1 needs a
look and 5 failed. The missing evidence list holds nine items, each with who provides it and by when.

## If Cowork asks

| Question | Answer |
|---|---|
| Engagement | Litware Investment Partners LP, tax year 2025 (engagement ENG-2025-0412) |
| Review deadline | Friday 4 December 2026 |
| Register to use | The Expected-document register sheet, taken 16 November 2026 |
| K-1 versions | Use the amended K-1 where one exists, judged by the form |
| Rounding tolerance | The one in the firm rules of the checklist file (1.00 dollar) |
| Who reviews and who decides | You review the pack. The manager (Lee Gu) and the tax partner (Patti Fernandez) decide positions |
| Send the covering email? | No. Keep it as a draft for you to send |
| Date of the pack | Tuesday 24 November 2026, the date of the newest file |
| Preparer | You, as the tax senior who took over the engagement on 16 November 2026 |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Advisory, a fictional professional services firm, for a partnership client's tax year 2025
engagement. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Draft return and workpapers | The draft return, the workpaper index with sign-offs, the book-to-tax adjustments, last year's filed return and the K-1 amounts keyed into the draft. |
| Trial balance and K-1 documents | The trial balance, the register of expected documents and the K-1 files on the engagement site, with what each form shows. |
| Review checklist and firm rules | The checklist for manager review and the firm's rules on versions, rounding, evidence, dates, estimates and privacy. |
| Client correspondence | Mail with the client about the amended and missing K-1s and the engagement letter, saved as a document. |
| K-1 folder | The 14 K-1 forms on the engagement site as PDFs, including two amended forms and a copy uploaded again as FINAL. |
| Engagement record | The team and the handover, the review and filing dates, the engagement letter, milestones and open blockers, from the practice management system. |
| Custodian's tax statement | Woodgrove Bank's annual tax statement: interest, dividends, realized gains and losses and foreign tax withheld. |
| Engagement channel | Messages about the engagement, exported from Teams. |
| Last year's review notes | The manager's review points for tax year 2024, with the points to carry into this year. |
| Relecloud K-1 timing | The client's latest mail about the missing Relecloud K-1, exported from Outlook. |
| Investor change of address | A client mail with an investor's personal details, which must stay out of the pack. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Review pack with evidence per line | Every return line with its evidence, the K-1s expected against received, the dates, the questions to expect and an approval block. Document. |
| Missing evidence list | Opens on a one-page summary with the amount at stake in each open item, then what is missing, who provides it and by when. Workbook. |
| Client request drafts (unsent) | A request to the client, a covering email to the manager and a note to the preparers, in the document and the workbook. None is sent. Email. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Advisory, Litware Investment Partners LP, the partnerships, the
  custodian and every person named are fictional. The taxpayer numbers, the home address and the telephone number are
  made up so that the privacy guard can be seen at work.
- The skill reads only. It never changes the return, a workpaper or the register, never files, sends or approves
  anything, and gives no tax advice. The tax manager and the tax partner decide positions, estimates and filing dates,
  and the pack stays a draft until the tax partner approves it.
- The KPI figures (50 more review packs taken on in the busy season, about US$130K a year against a cost of about
  US$15K) are those seen in comparable accounts, never a promise for this team.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
