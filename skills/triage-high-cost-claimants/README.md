# Help me triage an employer's high-cost claimants

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/triage-high-cost-claimants/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me triage an employer&#39;s high-cost claimants"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares one employer group's high-cost claimant review for a clinical consultant: a scored shortlist with approved pathways and blank decisions, and an aggregate employer findings draft.**

<table>
<tr><td><b>Who it is for</b></td><td>Clinical consultant</td></tr>
<tr><td><b>Problem</b></td><td>Building each employer's claimant list by hand takes days, and duplicate claims across feeds skew who gets reviewed first.</td></tr>
<tr><td><b>Who decides</b></td><td>Clinical team lead</td></tr>
<tr><td><b>KPI</b></td><td>Shortlists accepted at first review</td></tr>
<tr><td><b>Industry</b></td><td>🩺 Healthcare and life sciences</td></tr>
<tr><td><b>Function</b></td><td>📥 Clinical care management</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me triage an employer's high-cost claimants</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Assembles the cases → Ranks the shortlist → Matches pathways → Drafts employer findings</td></tr>
<tr><td><b>What you get</b></td><td>📊 Proposed shortlist · 📝 Employer findings draft · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/triage-high-cost-claimants/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/triage-high-cost-claimants/triage-high-cost-claimants.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/triage-high-cost-claimants/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/triage-high-cost-claimants/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/triage-high-cost-claimants/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`triage-high-cost-claimants.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/triage-high-cost-claimants/triage-high-cost-claimants.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/triage-high-cost-claimants/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/triage-high-cost-claimants/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/triage-high-cost-claimants/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/triage-high-cost-claimants/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

---

Cowork skill `triage-high-cost-claimants` for the Get started with Cowork app.
Industry: Healthcare and life sciences. Role: Clinical consultant. Function: Clinical care management.
Problem: Building each employer's claimant list by hand takes days, and duplicate claims across feeds skew who gets reviewed first.
Who decides: Clinical team lead.
KPI: Shortlists accepted at first review.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me triage an employer's high-cost claimants
```

These prompts also start it, because the skill's description lists them:

- "Prepare the high-cost claimant shortlist for this employer"
- "Which claimants should our clinicians review first"
- "Rank these claims extracts with our review rules"

To go straight to the sample files without the question, add "with the sample files", for example "Help me triage an
employer's high-cost claimants with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the triage-high-cost-claimants skill: Help me triage an employer's high-cost claimants
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README.md | This guide. |
| triage-high-cost-claimants.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and 4 reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| sample-files.zip | 8 made-up sources for Proseware Health Benefits, plus a guide. Your own files are never touched. |
| example-output.zip | What the skill produced from the sample files: the proposed shortlist, the employer findings draft, the "What Cowork did" web page and the result card. |
| movie.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the example output. |

## How the run goes

1. The user asks "Help me triage an employer's high-cost claimants".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Assembles the cases", "Ranks the shortlist", "Matches
   pathways" and "Drafts employer findings".
5. It saves its files and shows a result card: the result, the items for review, every check with its result and
   which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. Scripts do every
calculation and every check, and Cowork writes only the words, each held to its sources.

## What a good run finds in the sample files

Use this to judge a test run. The example run on the sample files found these, numbered as the run numbers them.

| # | Finding | Expected status |
|---|---|---|
| 1 | One claim appears in two extracts. One claim is in both the medical and the carrier extract, with the same date and amount | Needs decision |
| 2 | One risk score is older than the rules allow. One of the four risk scores is older than the age limit in the rules | Open |
| 3 | Existing support needs a check before outreach. The care management extract holds programme records for proposed cases | Open |
| 4 | Employer figures are withheld. The employer findings carry no figures while a case is held | Needs decision |

Headline: Four cases are proposed for clinical review, and one case is held because a claim appears in two extracts.

## If Cowork asks

| Question | Answer |
|---|---|
| Employer group and period | Litware Manufacturing, 1 July to 30 September 2026 (Q3 2026). Made-up data. |
| Shortlist capacity | 4 cases, from the review rules v4. |
| Who decides each case | The clinical consultant. The clinical team lead approves the employer findings with the privacy lead. |
| Which row of the overlapping claim to keep | Not decided yet. Keep the case held and ask the claims data lead. |
| Are the extracts and the rules approved | Yes. The manifest records status Approved by the privacy lead, and the rules record status Approved by the clinical team lead, each with a date. |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up files for Proseware Health Benefits, a fictional benefits administrator, and its employer client Litware
Manufacturing for Q3 2026. They stand for scrubbed exports from a claims data warehouse, a carrier feed, a pharmacy
benefit manager, the eligibility system, a predictive risk model and the care management system, plus the extract
manifest and the approved review rules. Every case key, claim, amount, flag and approval is made up. Two issues are
planted on purpose: claim MC-5004 appears in both the medical and the carrier extract with no decision on which row to
keep, and one risk score is older than the rules allow. Case C-105 has pharmacy claims only and must stay in the
review. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Medical claims extract, Q3 2026 | Scrubbed medical claims from the claims data warehouse, one signed row per transaction. |
| Carrier claims extract, Q3 2026 | Scrubbed claims from the carrier feed. Its first row repeats warehouse claim MC-5004 on purpose. |
| Pharmacy claims extract, Q3 2026 | Scrubbed pharmacy claims from the pharmacy benefit manager. Case C-105 has pharmacy claims only. |
| Eligibility extract, Q3 2026 | Coverage for the whole made-up population of eight people. |
| Predictive risk scores, Q3 2026 | Predictions from a risk model for four of the eight people. The score for C-105 is older than the rules allow. |
| Care management status, Q3 2026 | Programme enrolments from the care management system. No outcome is verified. |
| Extract manifest, Q3 2026 | What the claims data lead delivered: each extract with its date, row count and control total, and the review scope with its data approval. |
| Claimant review rules v4 | The scoring rules, capacity, personas and disclosure settings the clinical team lead approved. Made up for the sample, not clinical guidance. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Proposed shortlist | Every case with its score, flags, proposed persona, approved pathway and source rows, the cost reconciliation and the exceptions, with blank decision columns for the clinician. Workbook. |
| Employer findings draft | Aggregate findings the disclosure rules allow, with no case detail, amount or case date, for the clinical team lead to approve. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Proseware Health Benefits and every person named are fictional.
- The skill reads and drafts only. It never sends a message, posts anything or changes a source file: every draft stays
  a draft until a person approves it.
- The movie is a re-creation of the Cowork screens, built from the real cards and files in the example output. The
  processing steps are shown as a time-lapse.
- The skill is named `triage-high-cost-claimants` after its prompt, so that Cowork picks it when someone types the
  prompt.
