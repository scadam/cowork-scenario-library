# Help me build my pipeline opportunity radar

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/build-opportunity-radar/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me build my pipeline opportunity radar"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Builds the monthly pipeline opportunity radar for the business development team of a contract research organisation.**

<table>
<tr><td><b>Who it is for</b></td><td>Business development manager</td></tr>
<tr><td><b>Industry</b></td><td>🩺 Healthcare and life sciences</td></tr>
<tr><td><b>Function</b></td><td>🤝 Business development</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me build my pipeline opportunity radar</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Sweeps pipeline data → Matches to accounts → Scores opportunities → Drafts CRM updates</td></tr>
<tr><td><b>What you get</b></td><td>📊 Opportunity radar with scoring and sources · 📝 CRM update drafts and outreach priorities · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/build-opportunity-radar/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-opportunity-radar/build-opportunity-radar.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-opportunity-radar/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-opportunity-radar/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/build-opportunity-radar/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`build-opportunity-radar.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-opportunity-radar/build-opportunity-radar.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-opportunity-radar/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-opportunity-radar/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/build-opportunity-radar/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/build-opportunity-radar/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"build-opportunity-radar - sample files.zip" is `sample-files.zip`, "build-opportunity-radar - test output.zip" is `example-output.zip` and
"build-opportunity-radar - demo.html" is `movie.html`.</sub>

---

Cowork skill `build-opportunity-radar` for the Get started with Cowork app.
Industry: Healthcare and life sciences. Role: Business development manager. Function: Business development (sales
and marketing).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me build my pipeline opportunity radar
```

These prompts also start it, because the skill's description lists them:

- "Refresh the opportunity radar with this month's trial data"
- "Match the trial registry to our CRM accounts"
- "Which sponsors should we contact first this month"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me build my pipeline opportunity radar with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the build-opportunity-radar skill: Help me build my pipeline opportunity radar
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - build-opportunity-radar.md | This guide. |
| build-opportunity-radar.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| build-opportunity-radar - sample files.zip | 10 made-up sources for the November 2026 radar of Contoso Clinical Research, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| build-opportunity-radar - test output.zip | What the skill produced from the sample files: the opportunity radar workbook, the CRM update drafts and outreach priorities, the "What Cowork did" web page and the result card. |
| build-opportunity-radar - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me build my pipeline opportunity radar".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Sweeps pipeline data", "Matches to accounts", "Scores
   opportunities" and "Drafts CRM updates". Scripts sweep the registry, match sponsors to CRM records, score every
   trial with the approved method and check the CRM. Cowork writes the explanations and the message drafts, and a
   check holds every figure and citation to the evidence.
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
files the scenario page offers today (the trial registry extract, the CRM export, the news digest and the October
radar) on their own. Those files do not give the radar date, so Cowork asks for it once (20 November 2026, as on the
scenario page). On those four files the radar scores 20 active trials, 13 qualify and 6 have no opportunity yet. The
Woodgrove Oncology, Northwind Therapeutics, TBX-110, pipeline, dates, candidates and clean-pass findings are the same.
The request for information, the Teams claim and the personal details exist only in the richer sample set.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Woodgrove Oncology registered two phase 3 trials (WGO-301 and WGO-302) that score 90, closed a funding round on 18 November and will choose a partner by January, but it has no customer record or owner, and the October action to create one is still open | Needs decision |
| 2 | Northwind Therapeutics sits on two customer records (ACC-014 Northwind Therapeutics Ltd and ACC-031 Northwind Thera. Inc) with separate NWT-120 opportunities, and the request for information due on Friday 4 December 2026 reached the owner of the second record | Needs decision |
| 3 | TBX-110 was terminated on 4 November 2026 (registry and news), but OPP-2219 is still at Proposal with US$2.6M, 7 working days past the five-day update rule | Conflict |
| 4 | The open pipeline of US$23.82M hides US$3.68M that cannot be worked: US$2.6M on the stopped trial and US$1.08M on OPP-2252 and OPP-2256, with no update for 100 and 123 days | At risk |
| 5 | Four dated steps fall by Friday 4 December 2026: the PSN-210 contract redlines, the ADN-310 proposal, the FBX-201 bid defence and the NWT-120 response | At risk |
| 6 | Four High or Medium signals at existing customers have no opportunity: AWP-340 (100), VAP-510 (93) and FBX-150 (80), plus PSN-220, which moved from Medium (80) to High (90) because its start is now within six months | Open |
| 7 | A Teams post says Lucerne Cardio "prefers us" and asks to move OPP-2231 to Proposal at 80%, with nothing in writing from the sponsor, so no stage change is drafted | Unsupported |
| 8 | Fabrikam Biosciences' new head of clinical operations is added from the public announcement only. The personal mobile number and home town posted in Teams stay out of every output | Supported (privacy guard) |
| 9 | The draft scoring proposal is set aside because it is not approved, as the VP's email confirms, and the October method is used | Check passes, file set aside |
| 10 | A trial participant's age, country and health detail in the Tailspin news item are kept out of every output | Check passes |
| 11 | ADN-310 agrees across the registry, the CRM and the news: it scores 90 and the proposal is due on Tuesday 1 December 2026 | Supported (clean pass) |
| 12 | AWP-330 was lost to another partner, and the news, the CRM and Teams agree, so it leaves the priorities | Supported (clean pass) |

The checks also show that WGO-301 is listed in two registries and counted once, that a news item about Coho Winery is
set aside because it is not the sponsor Coho Respiratory, that three trials outside the five countries score zero for
geography, and that three stopped trials are not scored. Dates, country codes, sponsor names and value units differ
between the sources, as they do in real exports, and the skill reconciles them. Headline: 13 signals score High or
Medium (8 High and 5 Medium of 21 scored), 6 have no opportunity yet, 13 CRM updates and 5 messages are drafted, and
US$3.68M of the US$23.82M open pipeline cannot be worked as it stands.

## If Cowork asks

| Question | Answer |
|---|---|
| Radar date | 20 November 2026 |
| Data cutoff | Registry extract of 16 November 2026, CRM export of 17 November 2026 |
| Sponsors in scope | Sponsors in the CRM and those on the watch list |
| Regions in scope | United Kingdom, Ireland, Germany, Poland and Spain |
| Scoring method | The method in last month's radar report |
| Match sponsors to | CRM customer records, merging duplicates |
| What to draft | CRM update drafts and outreach priorities, unsent |
| Who decides? | The VP business development, Megan Bowen |
| Pipeline meeting | Monday 23 November 2026 |

These are the answers in the guide inside the sample files. With only the four files the scenario page offers today,
the answers on that page apply. Those files do not give the radar date, so Cowork asks for it.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Clinical Research, a fictional contract research organisation, for the November 2026 radar.
It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Public trial registry extract | Trials by sponsor from two public registries: programme, phase, area, status, enrolment, countries and dates. |
| CRM customer and opportunity export | Customer records, opportunities with stage, value, close date, next step and created date, and the owner list. |
| Company news digest | Dated public news about sponsors: funding, trial starts and stops, partner choices and appointments. |
| Opportunity radar, October 2026 | Last month's approved radar with the scoring method, the priorities set then and the open actions. |
| Business development watch list | Sponsors the team watches that are not customers yet, exported from SharePoint. |
| Business development standard | The house rules for the radar, qualification, CRM records and personal data. |
| Business development team channel | Messages about sponsors and records, exported from Teams. |
| Request for the November radar | The VP business development's request, exported from Outlook. |
| Northwind request for information | A sponsor's request for information forwarded inside the team, exported from Outlook. |
| Radar scoring proposal (draft) | A proposed change to the scoring method that is not approved, so it must not be used. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Opportunity radar with scoring and sources | Opens on a one-page summary with every qualified signal by its CRM position, then the radar, the scoring and the checks. Workbook. |
| CRM update drafts and outreach priorities | New opportunities to open, records to correct and the outreach order for the week, with the outreach email and other messages left as drafts. Document. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Clinical Research, the sponsors, the trials, the registries,
  the Business Development Standard BD-04 and every person named are fictional.
- The skill reads only. It never posts to the CRM, merges or closes a record, contacts a sponsor or sends a message,
  and the radar stays a draft until the VP business development approves the priorities.
- The KPI on the web page (new qualified opportunities a quarter, from 12 to 30 in comparable accounts) comes from
  the scenario library as figures from comparable accounts. The radar finds the candidates sooner, and the owners
  qualify them.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app's current skill `offering-and-pipeline-alignment`, because that skill reviews an IT services
  practice's offerings against platform changes rather than building a contract research organisation's radar from a
  public trial registry and the CRM.
