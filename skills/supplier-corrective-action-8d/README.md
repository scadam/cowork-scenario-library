# Help me drive a supplier corrective action (8D)

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/supplier-corrective-action-8d/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me drive a supplier corrective action (8D)"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Reviews a supplier's 8D corrective action response for a supplier quality engineer.**

<table>
<tr><td><b>Who it is for</b></td><td>Supplier quality engineer</td></tr>
<tr><td><b>Industry</b></td><td>🏭 Manufacturing</td></tr>
<tr><td><b>Function</b></td><td>📐 Quality (engineering and projects)</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me drive a supplier corrective action (8D)</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the history → Builds the evidence pack → Tests each claim → Drafts the reply</td></tr>
<tr><td><b>What you get</b></td><td>📝 8D review with gaps and evidence · 📊 Recurrence risk list · 📝 Supplier follow-up drafts (unsent) · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/supplier-corrective-action-8d/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-corrective-action-8d/supplier-corrective-action-8d.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-corrective-action-8d/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-corrective-action-8d/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/supplier-corrective-action-8d/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`supplier-corrective-action-8d.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-corrective-action-8d/supplier-corrective-action-8d.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-corrective-action-8d/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-corrective-action-8d/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/supplier-corrective-action-8d/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/supplier-corrective-action-8d/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"supplier-corrective-action-8d - sample files.zip" is `sample-files.zip`, "supplier-corrective-action-8d - test output.zip" is `example-output.zip` and
"supplier-corrective-action-8d - demo.html" is `movie.html`.</sub>

---

Cowork skill `supplier-corrective-action-8d` for the Get started with Cowork app.
Industry: Manufacturing. Role: Supplier quality engineer. Function: Quality (engineering and projects).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me drive a supplier corrective action (8D)
```

These prompts also start it, because the skill's description lists them:

- "Review this 8D response"
- "Is the corrective action effective"
- "Which open supplier corrective actions are likely to recur"
- "Draft the reply to the supplier"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me drive a supplier corrective action (8D) with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the supplier-corrective-action-8d skill: Help me drive a supplier corrective action (8D)
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - supplier-corrective-action-8d.md | This guide. |
| supplier-corrective-action-8d.zip | The skill: SKILL.md, the scripts that do every test and calculation and build every file, the welcome card and three reference notes (finding the sources, writing the review, the review rules). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| supplier-corrective-action-8d - sample files.zip | 13 made-up sources for supplier corrective action request SCAR-2026-0147 at Contoso Manufacturing, autumn 2026, plus a guide. Your own files are never touched. |
| supplier-corrective-action-8d - test output.zip | What the skill produced from the sample files: the recurrence risk list and case file, the 8D review with gaps and evidence, the "What Cowork did" web page and the result card. |
| supplier-corrective-action-8d - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me drive a supplier corrective action (8D)".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user decides on the response and the Head of quality decides any escalation, and that everything stays in
   their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm
   before it uses anything, including the supplier's material.
4. It reads the history, builds the evidence pack, tests each claim and drafts the reply, showing each step as a task.
   Scripts compute every date, lot, quantity and status. Cowork writes only the reasons, the findings and the drafts,
   and a check holds every number and source to the evidence.
5. It saves three files and shows a result card: the key figures, the items for review, every check with its result
   and which file to open first. The reply to the supplier and the notes for containment, escalation and purchasing
   stay as drafts. Nothing is sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the
three sample files offered on the current scenario page (inspection records, the 8D revision B and the register with
the manual rules): it then tests what those files allow, marks the rest Unsupported, asks the supplier for the
evidence, and lists what it could not test.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all of them.

| # | Finding | Expected status |
|---|---|---|
| 1 | Lot L-26-0771 (400 pieces, made 23 September 2026) is inside the containment window but not in D3. 180 flanges are still in main stores, 220 went to line 3 and two pumps were set aside on 27 October. The 8D total of 2,700 pieces equals Contoso's holds, so a check of totals alone hides it | Gap (D3.1 Conflict) |
| 2 | The failure repeats SCAR-2025-0233 (same part, failure mode and stated cause), closed 20 November 2025, 298 days before the new request. Its fix, an insert change every 200 parts, was taken out of the control plan in revision 3, and SCAR-2026-0061 (CM-FL-270) also closed within 12 months | Needs decision (Head of quality) |
| 3 | Effectiveness: 2 of 3 conforming lots produced after the change of 5 October 2026. Three lots received after the change passed, but L-26-0790 was made on 1 October and does not count. The request for closure is premature | Not yet shown (D8.2 Unsupported) |
| 4 | D8 says no nonconforming lot shipped since the change, but L-26-0784 was dispatched on 5 October and rejected | Conflict |
| 5 | The control plan stays at revision 3 of 2 March 2026 and the failure mode analysis is unchanged. The air gauge check of D5 conflicts with the control plan, and audit finding AF-26-013 is overdue | Not met |
| 6 | D4 does not explain why the defect escaped. The certificates of conformance report conforming bores for all five rejected lots, 6 to 16 micrometres below Contoso's readings | Conflict |
| 7 | The supplier's sort of 16 September covered that day's stock only. Four lots made after it (1,800 pieces) were never sorted, two failed, and the interim mail said that every flange would be checked | Gap (D3.3 Partly supported) |
| 8 | The full 8D was due 28 September and arrived 6 October, 8 days late, with the extension agreed only by phone | Late |
| 9 | Harder castings and "all affected lots on cell 2" have no record behind them | Unsupported |
| 10 | The capability study (Cpk 1.56) is dated 10 March 2026, before the change | Out of date |
| 11 | Shift B was trained on 19 October, after it machined the part on 8 October | Partly supported |
| 12 | US$8,901.60 booked: a duplicate sorting posting (US$464.00) is excluded and the line stoppage (US$2,240.00) is held for the buyer, so US$6,197.60 is claimable | Needs decision (buyer) |
| 13 | Revision A of the 8D is superseded and set aside | Set aside |
| 14 | The training record names operators and a Teams message holds a health detail: the outputs count operators by shift and leave the detail out | Check passes |
| 15 | Clean passes: the interim response arrived on time, D2 agrees with inspection, the 340 readings agree with the lot results, and the 150-part insert change and coated grade are in use on cell 2 | Pass and Supported |

Headline: 9 of the 21 claims in the 8D are supported, 6 partly supported, 3 unsupported and 3 in conflict with the
records. Of the nine parts of the 8D (root cause counted twice: why it occurred and why it escaped), 2 are adequate,
6 incomplete and 1 not addressed. 13 checks ran: 10 passed, 1 needs a look and 2 failed. The recurrence risk list
rates SCAR-2026-0147, SCAR-2026-0133 and SCAR-2026-0150 High, SCAR-2026-0153 Medium and SCAR-2026-0140 and
SCAR-2026-0156 Low.

On the three files of the current scenario page alone, the review finds 7 supported claims out of 21, with 11
unsupported for lack of the supplier's evidence, and still finds findings 1, 2, 3, 5, 8 and the missing escape
explanation.

## If Cowork asks

| Question | Answer |
|---|---|
| Request to review | SCAR-2026-0147, bore diameter on motor flange CM-FL-260 |
| Supplier response | The Adventure Works 8D, revision B |
| Review cutoff | Friday 30 October 2026 |
| Supplier material for this review | Yes, for this review only |
| Rules to apply | The Manual rules sheet of the register workbook |
| Output folder | A new folder for the case file |
| Who decides | You, with the Head of quality for escalation |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Manufacturing, a fictional maker of industrial pumps, for a supplier corrective action in
autumn 2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Incoming inspection records | The incoming inspection lots of the motor flange with bore measurements, the individual readings and the nonconformance reports raised against them. |
| Supplier 8D report, revision B | The supplier's eight-discipline response to the corrective action request, with its revision history. |
| SCAR register and audit findings | Earlier requests from three plants with the action recorded at closure, written deadline extensions, the supplier directory, audit findings and the manual rules. |
| Supplier 8D report, revision A | The supplier's first full response, superseded by revision B. |
| Supplier evidence for revision B | Sort results, tool change log, training record, capability study and control plan, as the supplier sent them. |
| Supplier portal deliveries | Shipping notices and certificates of conformance for each lot of the flange. |
| ERP stock by lot | Where each lot of the flange is: in stores, on hold, issued to production, returned or scrapped. |
| Quality cost log | The quality costs booked to the request: freight, sorting, scrap, administration and a line stoppage. |
| Mail: request to the supplier | The corrective action request as sent, with its deadlines. |
| Mail: interim response | The supplier's containment and first three disciplines. |
| Mail: timing of the full 8D | The supplier's message about a later date after a phone call. |
| Mail: revision B | The supplier's message with revision B and its evidence attached. |
| Supplier quality channel | Messages from the supplier quality channel of the Alder plant, exported from Teams. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| 8D review with gaps and evidence | Each discipline and claim of the 8D tested against your records and manual, with the evidence to request. Document. |
| Recurrence risk list | Opens on a one-page summary with the bore of every lot and the recurrence risk of every open request, then the full case file. Workbook. |
| Supplier follow-up drafts (unsent) | The reply to the supplier and the notes for containment, escalation and purchasing, in the review and the workbook. Email drafts. |
| What Cowork did | A one-page summary of the run and the KPI it moves, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Manufacturing, Adventure Works, the other suppliers and every
  person named are fictional, and the supplier quality manual is a made-up example.
- The skill reads only. It never sends the reply, contacts the supplier, accepts, rejects or closes a request, raises
  a debit note or changes any record, and the review stays a draft until the supplier quality engineer accepts it.
  The Head of quality decides any escalation.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `supplier-corrective-action-8d` after the scenario title, so that Cowork picks it when someone
  types the prompt. It was published before as `eight-d-response-review`.
