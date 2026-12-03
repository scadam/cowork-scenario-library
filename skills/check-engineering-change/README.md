# Help me check an engineering change and design review

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/check-engineering-change/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me check an engineering change and design review"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Checks an engineering change package before its design review for a design and product engineer.**

<table>
<tr><td><b>Who it is for</b></td><td>Design and product engineer</td></tr>
<tr><td><b>Industry</b></td><td>🏭 Manufacturing</td></tr>
<tr><td><b>Function</b></td><td>📐 Engineering and projects</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me check an engineering change and design review</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every revision → Traces each comment → Checks the standards → Reports findings</td></tr>
<tr><td><b>What you get</b></td><td>📝 Change check with findings and sources · 📊 Impact list (parts, documents, suppliers) · 💬 Questions for the design owner · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/check-engineering-change/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-engineering-change/check-engineering-change.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-engineering-change/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-engineering-change/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/check-engineering-change/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`check-engineering-change.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-engineering-change/check-engineering-change.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-engineering-change/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-engineering-change/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/check-engineering-change/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/check-engineering-change/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"check-engineering-change - sample files.zip" is `sample-files.zip`, "check-engineering-change - test output.zip" is `example-output.zip` and
"check-engineering-change - demo.html" is `movie.html`.</sub>

---

Cowork skill `check-engineering-change` for the Get started with Cowork app.
Industry: Manufacturing. Role: Design and product engineer. Function: Engineering and projects.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me check an engineering change and design review
```

These prompts also start it, because the skill's description lists them:

- "Check this engineering change before the design review"
- "Trace the review comments on this change request"
- "List the parts, documents and suppliers this change affects"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me check an engineering change and design review with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the check-engineering-change skill: Help me check an engineering change and design review
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - check-engineering-change.md | This guide. |
| check-engineering-change.zip | The skill: SKILL.md, the scripts that do every check and calculation and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| check-engineering-change - sample files.zip | 14 made-up sources for engineering change ECR-2417 on the P-500 motor bracket at Contoso Manufacturing, plus a guide. Your own files are never touched. |
| check-engineering-change - test output.zip | What the skill produced from the sample files: the change check and impact list workbook, the change check document, the "What Cowork did" web page and the result card. |
| check-engineering-change - demo.html | A 98-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me check an engineering change and design review".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads every revision, traces each comment, checks the standards and reports the findings, showing each step as a
   task. It asks only for what the files do not settle, such as the change to check or the date of the review.
5. It saves three files and shows a result card: whether the change is ready for release, the items for review, every
   check with its result and which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the three
sample files offered on the current scenario page (change request, BOM and drawing register, design rules and change
history): it finds 8 findings there (the obsolete bolt, the missing test evidence, the P-500L left without a bracket,
the drawing revision on BOM line 130, the reversal on the P-400, the product and suppliers left out of the request, the
saving priced on an obsolete bolt and the decision) and marks the torque, comment and document checks Not checked,
because the drawings, the comment log and the where-used report are not among those files.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all of them.

| # | Finding | Expected status |
|---|---|---|
| 1 | BOM line 150 adds bolt CM-FS-1030, obsolete since ECN-2026-0066 and replaced by CM-FS-1035, which the assembly drawing lists. Comment C-08 was closed as "BOM and assembly drawing updated" | Fail, Critical |
| 2 | No test or calculation covers the rev B bracket: the fatigue test report is due on Friday 27 November 2026, 10 days after the review, and both calculation CN-2417-01 and test plan TP-2417 use rev A | Gap, Critical |
| 3 | Three torques for the bracket bolts: M8 at 25 N·m on note 7 of DWG-P500-000 rev G (comment C-04 closed as updated), 49 N·m in WI-P500-07 rev 4 and 70 N·m in the torque table for M10 class 10.9 | Conflict, Major |
| 4 | The P-500L loses its cast bracket and M8 bolts and gains nothing: the family BOM looks balanced (2 lines out, 2 in), but the P-500L falls from 18 to 16 lines | Gap, Major |
| 5 | The base plate keeps M8 tapped holes (note 6 of the assembly drawing) for the new M10 bolts and is not in the change | Gap, Major |
| 6 | BOM line 130 points to bracket drawing DWG-P500-215 rev A, while the register and the package hold rev B. The rev A PDF in the folder is set aside as superseded | Fail, Major |
| 7 | The same change was reversed on the P-400 (ECN-2025-0298, reversed by ECN-2025-0388 after cracks at the bolt holes on variable speed drives), while the request says no similar change was found and the test runs on a fixed 50 Hz supply | Unsupported, Major |
| 8 | The request leaves out the P-500L, 7 affected documents and the supplier Proseware, and no notice to Proseware is recorded although the supply agreement asks for 90 days | Gap, Major |
| 9 | The saving is US$2.51 a pump rather than US$4.42: the released class 10.9 bolt costs US$0.81 rather than US$0.62, and the US$1.15 zinc-nickel coating is not in the quotation. The tooling pays back in 3.3 years rather than 1.9 | Partly supported, Major |
| 10 | The test report and the Fabrikam process audit (Thursday 3 December 2026) come after the review, and quotation Q-26-0871 expires on Friday 27 November 2026, before the release on Monday 7 December 2026 | At risk, Major |
| 11 | The head of engineering chooses at the review to defer the change or to approve it with 10 conditions for release | Needs decision |
| 12 | A Teams message names an injured technician. The pack cites complaint Q-2025-031 and the failure mode only | Pass (privacy check) |
| 13 | Clean passes: named coatings on the steel parts, 11 mm clearance holes for the M10 bolts (comment C-02 verified), every BOM line complete, and the quotation's pounds and inches converted | Pass |

The comment trace finds 3 of the 12 review comments closed without the fix (C-04, C-08 and C-12) and 4 still open.
Headline: ECR-2417 is not ready for release. There are 11 findings, 2 Critical and 8 Major, and 5 of them would reach
the shop floor. 5 of the 12 design rules are met, and the saving is US$2.51 a pump rather than US$4.42.

## If Cowork asks

| Question | Answer |
|---|---|
| Change to check | ECR-2417, the motor bracket change on the P-500 pump |
| Design review date | Tuesday 17 November 2026 |
| Date of the check | Monday 16 November 2026, the day before the review |
| Rules to apply | The Design rules sheet, with its severity levels |
| Library release | The release shown on the Part library sheet |
| Units | Millimetres, kilograms and US dollars |
| Earlier changes to consider | All of the Change history sheet |
| Who decides | The Head of engineering, Enrico Cattaneo |
| Design owner | Avery R., design engineer |
| You | Johanna Lorenz, design and product engineer |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Manufacturing, a fictional maker of industrial pumps, for a change request raised in October
2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Engineering change request | The change request for the P-500 motor bracket: reason, proposed change, affected product, drawings, cost, test plan, risk and approvals. |
| BOM and drawing register, Rev D | The proposed bill of materials, the drawing register, the part library and the register of the review package, exported from the PLM system. |
| Design rules and change history | The design rules with their severity levels, the log of earlier engineering changes with their outcomes, and the fastener torque table. |
| Design review comments | The comments on the package, with the responses and their status, exported from the PLM review workflow. |
| Assembly drawing, rev G | The pump assembly drawing with its parts list and notes, as a PDF from the CAD vault. |
| Bracket drawing, rev B | The new stamped motor bracket, at the revision in the package. |
| Bracket drawing, rev A | An earlier revision of the same bracket drawing, still in the vault. |
| Work instruction, rev 4 | The motor mounting instruction for the assembly line, updated for the change. |
| Where-used report | Where the changed parts are used: bills of materials, drawings, service kits, quality documents and suppliers. |
| Supplier quotation | The supplier's quotation for the stamped bracket, received by mail. |
| Fatigue test plan | The test plan for the stamped bracket, with the evidence so far and the schedule. |
| Mail from purchasing | The purchasing lead on suppliers, notice and cost, exported from Outlook. |
| Mail from quality | The quality manager on supplier approval, exported from Outlook. |
| Engineering changes channel | Messages about the change, exported from Teams. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Change check with findings and sources | Every finding with the file, line, note or step behind it, the decision for the head of engineering and an approval block. Document. |
| Impact list (parts, documents, suppliers) | Opens on a one-page summary of what the change touches and every point checked, with status colours. Workbook. |
| Questions for the design owner | The questions the files do not settle, with why each matters, ready to go through with Cowork and as a draft message that is never sent. Ask Cowork. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Manufacturing, its suppliers and every person named are
  fictional, and the private individual in the Teams message appears only as initials.
- The skill reads only. It never changes a source file, closes a comment, approves or releases a change, or sends a
  message, and the check stays a draft until the head of engineering decides at the design review.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app's `estimating-input-quality-check`, which checks estimating input workbooks for a tender
  rather than an engineering change against its drawings, bill of materials and design rules.
