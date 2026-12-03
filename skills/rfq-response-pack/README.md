# Help me build my RFQ response pack

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/rfq-response-pack/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me build my RFQ response pack"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Builds the RFQ response pack for a manufacturer's quotation and application engineer.**

<table>
<tr><td><b>Who it is for</b></td><td>Quotation and application engineer</td></tr>
<tr><td><b>Industry</b></td><td>🏭 Manufacturing</td></tr>
<tr><td><b>Function</b></td><td>🤝 Sales and application engineering</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me build my RFQ response pack</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads every page → Builds the matrix → Drafts from approved content → Routes the gaps</td></tr>
<tr><td><b>What you get</b></td><td>📊 Requirements and deviations matrix · 📝 Quote pack draft with sources · 💬 Open questions for engineering · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/rfq-response-pack/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/rfq-response-pack/rfq-response-pack.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/rfq-response-pack/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/rfq-response-pack/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/rfq-response-pack/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`rfq-response-pack.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/rfq-response-pack/rfq-response-pack.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/rfq-response-pack/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/rfq-response-pack/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/rfq-response-pack/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/rfq-response-pack/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"rfq-response-pack - sample files.zip" is `sample-files.zip`, "rfq-response-pack - test output.zip" is `example-output.zip` and
"rfq-response-pack - demo.html" is `movie.html`.</sub>

---

Cowork skill `rfq-response-pack` for the Get started with Cowork app.
Industry: Manufacturing. Role: Quotation and application engineer. Function: Sales and application engineering.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me build my RFQ response pack
```

These prompts also start it, because the skill's description lists them:

- "Build the requirements and deviations matrix for this RFQ"
- "Which requirements of this RFQ are not met yet"
- "Draft the quote pack from approved content"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me build my RFQ response pack with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the rfq-response-pack skill: Help me build my RFQ response pack
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - rfq-response-pack.md | This guide. |
| rfq-response-pack.zip | The skill: SKILL.md, the scripts that do every check and calculation and build every file, the welcome card and three reference notes (writing guide, review rules, finding the sources). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| rfq-response-pack - sample files.zip | 13 made-up sources for RFQ FM-8841 from Fabrikam Motors to Contoso Manufacturing, plus a guide. Your own files are never touched. |
| rfq-response-pack - test output.zip | What the skill produced from the sample files: the requirements and deviations matrix, the quote pack draft, the "What Cowork did" web page and the result card. |
| rfq-response-pack - demo.html | A 96-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me build my RFQ response pack".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads every page, builds the matrix, drafts from approved content and routes the gaps, showing each step as a
   task. It asks only what the files do not settle.
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first. The drafted messages stay as drafts.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
sample files offered on the current scenario page (requirements register, cost workbook, technical proposal draft 2
and capability library): no RFQ pages can be read, so it takes the register as the full list, uses the fallback review
rules and finds 8 issues, among them the 16-week lead time, the leak test resting on variant H1 evidence, the ISO 9001
certificate, DEV-02, the 36-month warranty, DEV-01, the plastic crates and a price list that ends before nomination.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all of them.

| # | Finding | Expected status |
|---|---|---|
| 1 | Draft 2 offers a 16-week delivery lead time against a mandatory maximum of 12 weeks (sourcing request 6.2) with no deviation listed. The library gives 12 weeks only for a variant in series, and quote Q-2025-0120 at 16 weeks was lost on lead time | Conflict, high |
| 2 | The 6.0 bar leak test claim cites CAP-008, which covers variant H1 on Line 3, and copies quote Q-2025-0412. H2 on Line 4 passed only 4.5 bar (VR-2026-084) | Unsupported, high |
| 3 | Specification 5.3 on page 7 requires a helium leak test at 0.001 mbar l/s, which is missing from the register and the draft | Gap, high |
| 4 | Addendum 1 of 16 November adds a product carbon footprint after the register was confirmed on 2 November. The figure needs about ten working days, to Wednesday 9 December, after the internal review | Gap, high |
| 5 | The Plant 2 ISO 9001 certificate ends on 31 March 2027, before start of production on 1 September 2027, and no recertification audit is booked | At risk, high |
| 6 | Sealing-face roughness Ra 0.8 µm is not achieved (Ra 1.6 µm in series), so DEV-02 stays against a mandatory requirement | Needs decision, high |
| 7 | Machining cycle time is 42 seconds in the library, the cost model and draft 2, but 45 seconds since ECN-2026-118 | Conflict, medium |
| 8 | The cost per housing of US$7.09 leaves out US$0.44 that the RFQ needs (machining +0.08, FKM-A seal +0.14, helium test +0.22), so US$7.53 meets the RFQ. The price list ends on 31 December 2026, 70 days before the quote validity ends on 11 March 2027 | At risk, medium |
| 9 | Supplier questions close on Friday 27 November 2026, two working days after the review date, and the lead time needs a question | At risk, medium |
| 10 | Fabrikam Motors asks for a 36-month warranty against the 24-month standard in the quotation procedure | Needs decision, medium |
| 11 | The FKM-A seal is approved at 150 °C for H2 on Line 4 since September (CAP-010), so DEV-01 is no longer needed and statement S-08 cites a superseded entry | No longer needed, medium |
| 12 | Returnable plastic crates can be offered at US$0.09 a housing, so DEV-03 is a choice for the VP sales | Needs decision, low |
| 13 | Version trap: technical proposal draft 1 of 6 November is older than draft 2 and is set aside | Set aside |
| 14 | Privacy guard: a channel message gives a health reason for an absence. Only "away until Wednesday 2 December 2026" is used, and the process questions go to the head of process engineering | Pass |
| 15 | Clean passes: Line 4 has the capacity (88.1% utilisation, 94.4% at 45 seconds), flatness Cpk 1.40 meets Cpk 1.33, every library entry was reviewed within 12 months, the customer documents do not contradict each other and the cost model adds up | Pass |

Headline: 14 of 24 requirements are met on current evidence (12 as drafted, 2 once the draft is corrected), 12 issues
are found before submission (6 high), and 10 questions go to 8 people in engineering with dates, plus one
clarification for Fabrikam Motors, with the quote due in 12 working days.

## If Cowork asks

| Question | Answer |
|---|---|
| RFQ and part | Fabrikam Motors RFQ FM-8841, coolant pump housing H2 |
| Draft to check | Draft 2 of the technical proposal, dated 20 November 2026 |
| Evidence snapshot | Capability library snapshot of 18 November 2026 |
| Key dates | Nomination 15 February 2027, start of production 1 September 2027 |
| Accountable reviewer | The engineering lead, Grady Archie |
| Who approves the quotation | The VP sales, Patti Fernandez |
| Data allowed | Only the files in the opportunity folder |
| Source priority | The Source priority sheet of the capability workbook |
| Review date | Wednesday 25 November 2026 |
| Preparer | You, as the quotation and application engineer |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Manufacturing, a fictional maker of die-cast and machined parts, and its customer Fabrikam
Motors, for an RFQ received in October 2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| RFQ requirements register | The customer's requirements with source clause, type, limit and page, the RFQ key dates and the bid team. |
| Sourcing request (PDF) | The customer's request for quotation: volumes, timing, bidding rules, the deviation sheet and commercial requirements. |
| Specification, Revision D (PDF) | The customer's technical specification for the housing, including a page the register missed. |
| Customer-specific requirements, Revision 4 (PDF) | The customer's rules on quality system, process control, packaging, traceability, warranty and cleanliness. |
| Addendum 1 | The buyer's mail adding a requirement after the register was confirmed, exported from Outlook. |
| Technical proposal, draft 2 | The draft proposal with each statement tied to a requirement and a library entry, and the list of proposed deviations. |
| Capability library and certificates | The approved capability library with review dates, the validation report index, the certificate register and the source priority rules. |
| Cost model, price list and past quotes | The cost model for one housing, option and tooling prices, the line capacity plan and the earlier quotes to this customer. |
| Earlier quote Q-2025-0412 | The 2025 quote to the same customer for variant H1, from the quote archive. |
| Quotation procedure QP-05 | Roles, evidence rules, deviations, commercial terms, certificates and timing for every quotation. |
| Cycle time mail | The process engineer's reply about the machining cycle time on Line 4, exported from Outlook. |
| Bid team channel | Messages from the RFQ channel in Teams. |
| Technical proposal, draft 1 | An older draft kept in the folder. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Requirements and deviations matrix | Opens on a one-page summary: every requirement against current evidence, the items for review, the deviations and the checks. Workbook. |
| Quote pack draft with sources | The response from approved wording, the deviations, the price basis and its validity, and an approval block. Document. |
| Open questions for engineering | Each gap with the person who can answer it and the date, with drafted messages that are never sent. Ask Cowork. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Manufacturing, Fabrikam Motors, Trey Research Certification and
  every person named are fictional, and the standards and methods named are made up.
- The skill reads only. It never sends a message, submits a quote or changes the draft, the library, the cost model
  or a source file. The engineering lead decides deviations against mandatory requirements and the VP sales approves
  the quote, so the pack stays a draft until then.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app's current skill `capability-currency-check`, because the scenario asks for the whole RFQ
  response pack (reading every page, building the matrix, drafting from approved content and routing the gaps), and
  the currency check of a draft is one part of that work, which this skill keeps in full.
