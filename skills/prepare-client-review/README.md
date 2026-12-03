# Help me prepare for my client reviews

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-client-review/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me prepare for my client reviews"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Prepares a client review for an insurance agency leader or financial planner.**

<table>
<tr><td><b>Who it is for</b></td><td>Agency leader and financial planner</td></tr>
<tr><td><b>Industry</b></td><td>☂️ Insurance</td></tr>
<tr><td><b>Function</b></td><td>🤝 Distribution and sales</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me prepare for my client reviews</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the account → Finds the context → Drafts the brief → Drafts follow-ups</td></tr>
<tr><td><b>What you get</b></td><td>📝 Client review brief with sources · 📊 Needs and gaps summary · 📊 Follow-up drafts (unsent) · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/prepare-client-review/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-client-review/prepare-client-review.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-client-review/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-client-review/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/prepare-client-review/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`prepare-client-review.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-client-review/prepare-client-review.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-client-review/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-client-review/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-client-review/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/prepare-client-review/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"prepare-client-review - sample files.zip" is `sample-files.zip`, "prepare-client-review - test output.zip" is `example-output.zip` and
"prepare-client-review - demo.html" is `movie.html`.</sub>

---

Cowork skill `prepare-client-review` for the Get started with Cowork app.
Industry: Insurance. Role: Agency leader and financial planner. Function: Distribution and sales.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me prepare for my client reviews
```

These prompts also start it, because the skill's description lists them:

- "Prepare my client review brief"
- "What has changed for this client since the last review"
- "Find the gaps in this household's cover"
- "Draft the follow-ups for my client review"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me prepare for my client reviews with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the prepare-client-review skill: Help me prepare for my client reviews
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - prepare-client-review.md | This guide. |
| prepare-client-review.zip | The skill: SKILL.md, the scripts that do every calculation and build every file, the welcome card and three reference notes (finding the information, writing the brief, and the suitability checks with their fallback rules). To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| prepare-client-review - sample files.zip | 10 made-up sources for a client review at Contoso Insurance on Wednesday 2 December 2026, plus a guide. Your own files are never touched. |
| prepare-client-review - test output.zip | What the skill produced from the sample files: the client review workbook, the client review brief, the "What Cowork did" web page and the result card. |
| prepare-client-review - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me prepare for my client reviews".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route fixes the household first, shows what it found and
   asks the user to confirm before it uses anything.
4. It reads the account, finds the context, drafts the brief and drafts the follow-ups, showing each step as a task.
   Health detail is masked and other clients are left out before Cowork reads the notes. In "Finds the context" Cowork
   confirms each fact that changed since the last review with an exact quote, and the script refuses any quote it
   cannot find in its source.
5. It saves three files and shows a result card: the key figures, the items for review, every check with its result
   and which file to open first. The follow-ups stay drafts. When the user works on their own data, Cowork may offer
   to put them in the user's Outlook drafts folder, never sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
sample files offered on the current scenario page on their own (policy holdings and claims, client notes, product
rules, and the mail and calendar extract): it finds 18 items there, the same first 13 as below, treats both incomes as
estimates because the notes give them as expected figures, and says which other sources were not supplied. Those four
files name the planner Dana K., while the richer set uses the demo persona, Allan Deyoung. The skill reads the
planner's name from the files.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all 19 items, in this order.

| # | Finding | Expected status |
|---|---|---|
| 1 | The home policy P-3001 still insures 14 Alder Street, sold on 17 July 2026, and was renewed there on 15 August. The new home at 9 Cedar Court (bought for US$690K) has no confirmed cover and its rebuild value is not known. A Contoso letter reached the new owners of the old house | Conflict |
| 2 | Term life cover of US$650K (P-1001 on Casey, P-1002 on Riley) ends on Sunday 31 January 2027, 60 days after the review. Conversion without medical evidence needs notice by Friday 1 January 2027, and underwriting asks for it by Wednesday 23 December 2026 | At risk |
| 3 | Life cover is US$830K short of the guidance today (Casey needs about US$960K against US$400K, Riley about US$520K against US$250K) and US$1.48M short from 1 February 2027 | Gap |
| 4 | Casey has had no income protection since the group policy ended on 30 June 2026 and, as a self-employed consultant, can have up to US$4,800 a month. The household record still shows US$5,300 a month because its total counts the ended policy | Gap |
| 5 | Convert both term policies (US$1,580 a year, no medical evidence) or apply for new cover for the full need (US$2,720 a year, full underwriting), or both. The clients decide with the planner | Needs decision |
| 6 | The younger child, born on 12 March 2026, has no education plan | Needs decision |
| 7 | The motor claims team booked a call with Casey for Monday 23 November 2026 at 15:00, against "email only, no calls on Mondays" | Conflict |
| 8 | Five of the six agreed actions are past due, and Riley's message of 12 November about the letter has had no reply for 8 days | Late |
| 9 | Claim CLM-0441 (US$2,200) has been open 91 days at the review, with no update on the claim record since 24 September | Open |
| 10 | The household record and the CRM still show the old address, one dependant, Casey as employed and Riley as full time | Conflict |
| 11 | Approved wording AC-103 (home insurance after a move) expired on 31 October 2026, so the follow-up about the new home uses plain words | Expired |
| 12 | The risk profile dated 14 March 2023 is 44 months old at the review, over the 24-month limit, so the US$20K top-up to the bond waits | Out of date |
| 13 | Beneficiaries were last confirmed on 10 April 2019, before a birth, a move and new work | Not met |
| 14 | Casey's income of US$96K is Casey's own estimate for the first year of consulting. The last evidenced income is US$76K in the signed fact-find, and the life cover need is US$200K lower on that figure | Unsupported |
| 15 | The paraplanner's fact-find update of 6 August is a draft the clients have not confirmed (US$120K income, US$540K mortgage), so it is set aside | Set aside |
| 16 | A paraplanner suggests surrendering the savings plan P-5001 to pay for new cover while a 4 percent surrender charge applies until 1 March 2028 | Conflict |
| 17 | Health detail in the note of 8 April and three entries about other households are kept out of the brief, the summary and the drafts | Pass |
| 18 | The education savings information was sent on 20 April 2026, as agreed | Done |
| 19 | Riley's income protection of US$1,500 a month is within the limit of US$2,600 | Met |

The checks also flag the household total that still counts ended cover (Fail), an income protection quote from August
that expired without being sent (Warning), the expired wording (Fail) and the Monday call (Fail), so 10 of 15 checks
pass. Headline: life cover is US$830K short of the guidance today and US$1.48M short from 1 February 2027, the term
cover ends 60 days after the review, 16 of 19 items need attention, and six follow-ups are drafted for approval, none
sent.

## If Cowork asks

| Question | Answer |
|---|---|
| Clients | Casey M. and Riley M. (household HH-30418) |
| Review meeting | Wednesday 2 December 2026, 10:00, video call |
| Brief due | Monday 30 November 2026, 12:00 |
| Purpose | Annual review, term cover ending, the move and Casey's new work |
| Readers | You, the planner (Allan Deyoung in these files). The Head of Distribution, Christie Cline, sees the summary |
| Contact rules | Email only, no calls on Mondays |
| Rules to apply | The product rules and suitability guidance document |
| Follow-ups | Unsent drafts for you to approve, in your own style |
| Information up to | Friday 20 November 2026 |

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Insurance, a fictional insurer, for a client review on 2 December 2026. It is safe to use and
share. Use your own files when you are ready.

| File | Description |
|---|---|
| Policy holdings and claims history | The household record, the policies with cover, dates, options and status, and the claims history from the policy system. |
| Client notes and prior reviews | The planner's notes from the last review and two calls, with what the clients said and the agreed actions. |
| Product rules and suitability guidance | What a review brief holds, the suitability rules, the contact rules, and approved wording with valid-until dates. |
| Mail and calendar extract | The planner's calendar and mail with the clients, and the recent contact history. |
| CRM client record | Contact rules, consents, household members, open tasks and the activity history, as exported from the CRM. |
| Signed fact-find, November 2025 | The fact-find and needs analysis both clients signed at the last review, with evidenced incomes. |
| Protection quotes, November 2026 | Indicative quotes and conversion illustrations from the quote engine, with valid-until dates. |
| Agency Teams channel | Messages from the agency's client reviews channel, from underwriting, claims, compliance, a paraplanner and the Head of Distribution. |
| Review letter, November 2025 | Last year's review letter to the clients, with what was agreed. |
| Fact-find update, August 2026 (draft) | A paraplanner's draft update that the clients have not confirmed. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Client review brief with sources | The brief for the meeting: the client picture, what changed, needs and gaps against the guidance, options within the rules, key dates, points to discuss and questions to ask, with the source of every line and an approval block. Document. |
| Needs and gaps summary | Opens on a one-page summary with the life cover gap and the items for review, and keeps every calculation. Workbook. |
| Follow-up drafts (unsent) | Replies to the clients, requests to colleagues and the summary for the Head of Distribution, in your own style, for you to approve. In the brief and the workbook. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Insurance, the household and every person named are fictional,
  and the clients appear as initials only.
- The skill reads only. It never sends a message, books or cancels a call, or changes a policy, a record, a claim or a
  source file. The planner approves the brief and every draft, the Head of Distribution approves the summary, and the
  clients decide on their cover at the review.
- The KPI, client reviews leading to an additional policy, is shown with figures from comparable accounts (72 more a
  year across 40 planners), as an indication rather than a commitment.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces `offering-and-pipeline-alignment`, which the scenario page shows today, because that skill prepares an
  IT services practice's investment pack from CRM opportunities and Microsoft platform changes rather than a planner's
  client review.
