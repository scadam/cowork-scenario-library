# Help me run supplier onboarding and assurance checks

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/supplier-onboarding-and-assurance-checks/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me run supplier onboarding and assurance checks"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares the supplier onboarding pack for a third-party risk analyst.**

<table>
<tr><td><b>Who it is for</b></td><td>Third-party risk analyst</td></tr>
<tr><td><b>Industry</b></td><td>🏦 Financial services</td></tr>
<tr><td><b>Function</b></td><td>📦 Procurement and third-party risk</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me run supplier onboarding and assurance checks</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the history → Builds the evidence pack → Tests each claim → Drafts the reply</td></tr>
<tr><td><b>What you get</b></td><td>📝 Onboarding pack with evidence status · 📝 Gaps and follow-up drafts (unsent) · 📊 Evidence workbook · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/supplier-onboarding-and-assurance-checks/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-onboarding-and-assurance-checks/supplier-onboarding-and-assurance-checks.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-onboarding-and-assurance-checks/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-onboarding-and-assurance-checks/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/supplier-onboarding-and-assurance-checks/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`supplier-onboarding-and-assurance-checks.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-onboarding-and-assurance-checks/supplier-onboarding-and-assurance-checks.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-onboarding-and-assurance-checks/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-onboarding-and-assurance-checks/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/supplier-onboarding-and-assurance-checks/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/supplier-onboarding-and-assurance-checks/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"supplier-onboarding-and-assurance-checks - sample files.zip" is `sample-files.zip`, "supplier-onboarding-and-assurance-checks - test output.zip" is `example-output.zip` and
"supplier-onboarding-and-assurance-checks - demo.html" is `movie.html`.</sub>

---

Cowork skill `supplier-onboarding-and-assurance-checks` for the Get started with Cowork app.
Industry: Financial services. Role: Third-party risk analyst. Function: Procurement and third-party risk.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me run supplier onboarding and assurance checks
```

These prompts also start it, because the skill's description lists them:

- "Test this supplier's evidence against our requirements"
- "What is missing for this supplier's onboarding"
- "Prepare the ABC and ATEF assessment for this supplier"
- "Draft the evidence requests for this supplier"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me run supplier onboarding and assurance checks with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the supplier-onboarding-and-assurance-checks skill: Help me run supplier onboarding and assurance checks
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - supplier-onboarding-and-assurance-checks.md | This guide. |
| supplier-onboarding-and-assurance-checks.zip | The skill: SKILL.md, the scripts that do every test and build every file, the welcome card and three reference notes (finding the information, writing the pack and the rules the scripts apply). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| supplier-onboarding-and-assurance-checks - sample files.zip | 13 made-up sources for a new contact centre supplier of Contoso Financial Services, autumn 2026, plus a guide. Your own files are never touched. |
| supplier-onboarding-and-assurance-checks - test output.zip | What the skill produced from the sample files: the evidence workbook, the onboarding pack, the "What Cowork did" web page and the result card. |
| supplier-onboarding-and-assurance-checks - demo.html | A 96-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me run supplier onboarding and assurance checks".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads the history, builds the evidence pack, tests each claim and drafts the reply, showing each step as a task.
   It asks only what the files do not settle, such as the assessment date. A sanctions match or adverse media about
   bribery, fraud or tax stops the run and goes to the ABC/ATE specialist.
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first. The drafts stay drafts.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the
four sample files offered on the current scenario page (request and questionnaire, contract, assurance evidence, and
policy and risk taxonomy). Those files do not give an assessment date, so Cowork asks for it. With Monday 23 November
2026 it finds 8 of 23 checks met, the same three exceptions and the same proposed rating, and it leaves out the
committee timeline because those files hold no committee calendar.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | The bank letter names Tailspin Contact Solutions Ltd, an inactive group company (supplier S-10477), while the certificate, the questionnaire and the contract name Tailspin Contact Services Ltd, and the contract pays "the account in the bank letter" | Conflict, exception for the ABC/ATE specialist |
| 2 | Litware places the outbound calls from Manila (contract clause 1.1), but questionnaire answer Q11 and the request say there are no subcontractors | Conflict, exception |
| 3 | Ownership stops at Tailspin Group Holdings Ltd with 60 percent. The April 2025 assessment of the sister company recorded Morgan L. with 45 percent of the holding company, about 27 percent of the supplier, which is a lead to confirm | Partly met, exception |
| 4 | Clause 5.2 of the draft contract allows 72 hours for incident notice, while the policy and the supplier's own answer say 24 hours | Conflict |
| 5 | A tax evasion facilitation policy and a bribery and tax evasion risk assessment are claimed (Q13, Q14) but not supplied. The supplier's mail says only that its code of conduct covers tax | Missing |
| 6 | The registry extract is 132 days old (limit 90) and the training records 444 days old (limit 365), although the supplier says training is refreshed every year | Expired |
| 7 | Screening reports no matches, but Sam T. and the holding company had no adverse media check, and the bank letter's company, Litware and the owners behind the holding company were not screened | Partly met |
| 8 | The information security certificate is issued to Tailspin Group Services Ltd and covers the United Kingdom only | Partly met |
| 9 | The Leeds failover passed (3 hours 20 minutes against 4 hours), but the Manila test report is a draft and is set aside | Partly met, draft set aside |
| 10 | The direct award counts US$3,960,000 over the full term with extensions, in the full tender band, so it needs a single-source justification from the Chief Procurement Officer. The reason given is a software contract in another lot | Needs decision |
| 11 | Evidence due under the policy on Monday 7 December misses the papers for the committee on 3 December, so the decision is at risk of moving to 17 December (10 business days), after the signature date of 11 December | At risk |
| 12 | Dates of birth, passport numbers and bank account details are withheld from every output, while incorporation, the attestation, the anti-bribery policy, the gifts register, whistleblowing, the contract's bribery terms and financial standing are in order | Pass (privacy check) and Met |

The insurance certificate is also an unreadable scan (Missing), and the Data Protection Officer and the Head of
Outsourcing Governance must decide on access from the Philippines and the outsourcing classification (Needs
decision). Headline: 13 of 30 checks met, 15 of 24 questionnaire answers supported, three exceptions for the ABC/ATE
specialist, a proposed inherent rating of Medium, and the decision at risk of slipping 10 business days.

## If Cowork asks

| Question | Answer |
|---|---|
| Supplier and service | Tailspin Contact Services Ltd, customer contact centre |
| Assessment date | Monday 23 November 2026 |
| Contracting entity | Tailspin Contact Services Ltd, as in the request |
| Route the requester proposes | Direct award |
| Who reviews the assessment | The ABC/ATE specialist (Lidia Holloway), before the Chief Procurement Officer (Patti Fernandez) decides |
| Decision date | Supplier Risk Committee, Thursday 3 December 2026 |
| Evidence requests | Drafts only, never sent |
| Preparer | You, as the third-party risk analyst |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Financial Services, a fictional financial services firm, for a supplier onboarding request of
autumn 2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Supplier request and questionnaire | The engagement request, the supplier's questionnaire with its director's attestation, the assurance questionnaire, and extracts of the supplier master and contract register. |
| Contract and service description | The draft services agreement: the service and where it is run, data, fees, term, payment, security, continuity, audit, insurance and compliance terms. |
| Assurance evidence | The supplier folder: an inventory of documents, screening results, ownership and a summary of the security, resilience, financial and insurance evidence. |
| Policy and risk taxonomy | The requirements and evidence checklist, rating criteria, country bands, exception routing, value rules, risk standards and the committee calendar. |
| Third-party risk management policy | The policy with numbered clauses: evidence, ownership, screening, exceptions, subcontractors, value, contract terms, timelines, privacy and approval. |
| Earlier assessment of the group, April 2025 | The assessment of the supplier's sister company, with the ownership it recorded and its open conditions. |
| Bank letter | The supplier's bank letter, as a PDF. |
| Information security certificate | The supplier's certificate and its scope, as a PDF. |
| Manila failover test report (draft) | The supplier's continuity test report for Manila, received as a draft. |
| Supplier and requester mail | Three messages from Outlook: the supplier's evidence pack, the requester's start date and route, and the supplier's reply on Manila and testing. |
| Onboarding channel | Messages from the third-party risk onboarding channel, exported from Teams. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Onboarding pack with evidence status | Opens with the risk summary for approval, then every finding with its source, the exceptions for the ABC/ATE specialist, the rating, the route, the timeline and an approval block. Document. |
| Gaps and follow-up drafts (unsent) | One request to the supplier for every missing or out-of-date document, and notes to the specialist, the requester and Legal. Email drafts, never sent. |
| Evidence workbook | Opens on a one-page summary with the evidence status by risk area and the items for review, then every requirement, answer, document and date tested. Workbook. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Financial Services, Tailspin Contact Services Ltd, Litware and
  every person named are fictional, and private individuals appear only as initials.
- The skill reads only. It never contacts the supplier, sends a message, approves a supplier or changes a source file,
  and the pack stays a draft until the ABC/ATE specialist has reviewed it and the Chief Procurement Officer has
  decided. It reports evidence against requirements and never states that a supplier complies with the law.
- The skill keeps the anti-bribery and tax evasion assessment of the earlier skill and adds the assurance checks,
  contract terms, sourcing route and decision timeline that the scenario page describes.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- The skill is named `supplier-onboarding-and-assurance-checks` after the scenario title, so that Cowork picks it when
  someone types the prompt. It was published before as `supplier-due-diligence`.
