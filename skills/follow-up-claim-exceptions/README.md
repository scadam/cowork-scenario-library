# Help me follow up on claims exceptions

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/follow-up-claim-exceptions/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me follow up on claims exceptions"></a><br>
<sub>Click the picture to play the 1:36 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Works through the pended claims queue for a health insurance claims examiner, oldest claim first.**

<table>
<tr><td><b>Who it is for</b></td><td>Claims examiner</td></tr>
<tr><td><b>Industry</b></td><td>🩺 Healthcare and life sciences</td></tr>
<tr><td><b>Function</b></td><td>📥 Claims operations</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me follow up on claims exceptions</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the case → Finds the documents → Applies the policy → Drafts the reply</td></tr>
<tr><td><b>What you get</b></td><td>📊 Exceptions report · 📝 Case summary and next action · 📊 Correspondence drafts (unsent) · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/follow-up-claim-exceptions/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/follow-up-claim-exceptions/follow-up-claim-exceptions.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/follow-up-claim-exceptions/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/follow-up-claim-exceptions/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/follow-up-claim-exceptions/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`follow-up-claim-exceptions.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/follow-up-claim-exceptions/follow-up-claim-exceptions.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/follow-up-claim-exceptions/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/follow-up-claim-exceptions/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/follow-up-claim-exceptions/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/follow-up-claim-exceptions/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"follow-up-claim-exceptions - sample files.zip" is `sample-files.zip`, "follow-up-claim-exceptions - test output.zip" is `example-output.zip` and
"follow-up-claim-exceptions - demo.html" is `movie.html`.</sub>

---

Cowork skill `follow-up-claim-exceptions` for the Get started with Cowork app.
Industry: Healthcare and life sciences. Role: Claims examiner. Function: Claims operations.

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me follow up on claims exceptions
```

These prompts also start it, because the skill's description lists them:

- "Work through today's pended claims queue"
- "Which pended claims are past the payment period"
- "Draft the provider replies for the pended claims"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me follow up on claims exceptions with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the follow-up-claim-exceptions skill: Help me follow up on claims exceptions
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - follow-up-claim-exceptions.md | This guide. |
| follow-up-claim-exceptions.zip | The skill: SKILL.md, the scripts that do every date, match and check and build every file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| follow-up-claim-exceptions - sample files.zip | 12 made-up sources for the pended claims queue of Contoso Health Insurance on Friday 20 November 2026, plus a guide. They include the three files the scenario page offers today, under the same names. Your own files are never touched. |
| follow-up-claim-exceptions - test output.zip | What the skill produced from the sample files: the exceptions report workbook, the case summaries and next actions, the "What Cowork did" web page and the result card. |
| follow-up-claim-exceptions - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me follow up on claims exceptions".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge, and that everything stays in their Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It reads the case, finds the documents, applies the policy and drafts the reply, showing each step as a task. It
   asks at most one more question card, and only for what the files do not settle (the queue date, a missing claims
   manual, or the names of the team lead and the head of claims operations).
5. It saves three files and shows a result card: the result, the items for review, every check with its result and
   which file to open first. Every letter and note is a draft, and nothing is sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the three
files the scenario page offers today (the pended claims queue, the claims manual extract and the provider
correspondence) on their own. On those three files it finds the same 20 claims and the same 4 claims past the 30-day
payment period, releases the two physiotherapy claims under the 20-visit limit, finds the duplicate, the three overdue
coding queries and the rental month that needs the team lead, and routes every claim by the decision limits. Without
the authorization, document and enrollment records it marks CL-26-4126 as a Conflict to check (the hospital says the
records were sent, the queue says not), marks the three Adventure Works Imaging authorization pends "To confirm", and
proposes to deny CL-26-4231 and CL-26-4371 on the claims member file, saying which sources were not supplied. 9 claims
can be decided today on those files.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve, with these
statuses.

| # | Finding | Expected status |
|---|---|---|
| 1 | CL-26-4126 (Relecloud Hospital, US$24,860) must be decided today, because its payment period ends on Saturday 21 November 2026. The discharge summary and operative report arrived on 9 November but were indexed to the member's May claim CL-26-2481, and AUTH-55102 covers the stay, although the queue shows neither. It goes to the team lead before noon | Due today |
| 2 | Four claims (CL-26-3988, CL-26-4012, CL-26-4055, CL-26-4101, US$14,130 billed) are past the 30-day payment period of coverage rule CR-8, with about US$36.38 of interest so far and US$4.71 more each day. Procedure step 4 still says 45 days, and yesterday's report showed an average of 18.4 days and no claim past its target | Late |
| 3 | CL-26-4231: the claims member file shows member M-30302's coverage ending on 30 September 2026, but the enrollment record shows a reinstatement on 12 November with coverage continuous from 1 October, so the claim must not be denied | Conflict |
| 4 | Two of the five authorization pends (CL-26-4188, CL-26-4318) have approved authorizations, AUTH-55211 and AUTH-55388, recorded under Adventure Works Imaging's Riverside site number P-231-2 | Conflict |
| 5 | CL-26-4203: the queue marks the authorization as on file, but AUTH-54877 expired on 30 September 2026, before the surgery on 15 October at an out-of-network centre. The team lead decides under CR-5 | Needs decision |
| 6 | Three coding queries (CL-26-3988, CL-26-4247, CL-26-4352) have no provider contact within 5 business days, and the call to Coho Family Clinic listed for 19 November is not logged | Overdue |
| 7 | CL-26-4101 is month 4 of an equipment rental (CR-3 covers 3), and the purchase request AUTH-55290 is in clinical review until 24 November. The rules do not say whether to hold or deny, so the team lead decides | Needs decision |
| 8 | CL-26-4371: a colleague's remark in Teams that member M-30398 was covered from 1 November is not supported. The enrollment record shows 5 November and the service was on 4 November | Unsupported |
| 9 | CL-26-4290 and CL-26-4301 are visits 14 and 15 this plan year and within the 20-visit limit of CR-1, which overrides the 12 visits in procedure step 3. Yesterday's report planned to hold them | Supported |
| 10 | CL-26-4358 repeats paid claim CL-26-3902 exactly (member, provider, service, date and US$412), so it is denied as a duplicate and the provider is told which claim was paid | Supported |
| 11 | The draft procedure 3.2 is set aside because it is not approved. It would raise the examiner's limit to US$10,000 and move CL-26-4012 (US$9,850) away from the team lead | Set aside |
| 12 | The benefits office of Tailspin Toys asks about an employee's infusion claim. The draft reply confirms nothing about any claim, and a hospital's clinical remark about CL-26-4335 is kept out of the pack | Withheld |

The run also finds two pricing reviews (CL-26-4263, US$38,400, and CL-26-4390, US$31,650) due with the head of
claims operations by Tuesday 24 November 2026 without the fee schedule comparison (Needs decision), and no coverage
rule for the prescription infusion on CL-26-4406 (Gap). CL-26-4335 is on track and CL-26-4162 is ready because the
laboratory sent the corrected code on 18 November. Headline: of the 20 pended claims (US$148,696 billed), 12 can be
decided today (7 by the examiner, 3 by the team lead, 2 by the head of claims operations), 4 are past the payment
period and 7 queue flags are corrected by other sources. 14 checks run (6 passed, 5 need a look, 3 failed), and 10
provider letters, 1 privacy reply and 5 internal notes are drafted, none sent.

## If Cowork asks

| Question | Answer |
|---|---|
| Queue date | 20 November 2026 |
| Scope | Every pended claim in the queue, oldest first |
| What may drafts state | Facts in the file only, with no promise of payment |
| Rules to apply | The coverage rules with the latest effective date |
| Who approves above my limit? | The team lead (Kristin Patterson), then the Head of claims operations (Henrietta Mueller) |
| Late-payment interest | Flag every claim that is past the payment period |
| Drafts | Draft the provider replies and leave them unsent |
| Draft procedure 3.2 | Not approved. Do not use it. |
| Preparer | You, as the claims examiner (Celeste Burton in the demo) |

These are the answers in the guide inside the sample files. With only the three files the scenario page offers today,
the answers on that page apply, and the team lead and the head of claims operations are named by role.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Health Insurance, a fictional health insurer, for the pended claims queue on 20 November 2026.
It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Pended claims queue and history | The pended claims with pend reasons and flags, each member's claim history and coverage dates, and the provider list, as exported from the claims system. |
| Claims manual extract | The coverage rules with their effective date, the procedure for pended claims and who decides. |
| Provider correspondence | Mail from providers about pended claims and a note from the team lead, written out as a document. |
| Authorizations | Authorizations for the members in the queue, with the provider or site, the valid dates and the decision. |
| Claim documents index | Records received through the provider portal, with the claim each one is indexed to. |
| Member coverage | Coverage dates and the last change for each member, from the enrollment system. |
| Pended claims team channel | Messages about providers, procedures and members, exported from Teams. |
| Draft procedure 3.2 | The next version of the procedure, out for comment and not approved. |
| Exceptions report, 19 November 2026 | Yesterday's ageing summary and the actions promised for each claim. |
| Provider letter templates | The approved wording for provider letters and the rules on what a letter may say and to whom. |
| Pricing reviews above US$25,000 | Mail from the head of claims operations with a deadline. |
| Claim status for our employee | A request from an employer's benefits office, exported from Outlook. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Exceptions report | Opens on a one-page summary with what each claim needs next, the payment period and the checks. Workbook. |
| Case summary and next action | One summary per claim, oldest first: what the file shows, the rule applied, the next action and who decides. Document. |
| Correspondence drafts (unsent) | Provider letters from the approved wording, a privacy-safe reply and notes to the team lead and colleagues, none sent. In the document and the workbook. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Health Insurance, the providers, the employers and every person
  named are fictional, and members appear as member IDs only.
- The skill reads only. It never records a decision, pays, denies or changes a claim, changes a member, provider or
  authorization record, sends a letter or changes a source file. The examiner decides within the US$5,000 limit, the
  team lead reviews the pack and decides above it, and the head of claims operations decides above US$25,000.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces the app's current skill, service-policy-guidance, because that skill answers luxury retail
  service questions for boutique staff, while this scenario needs pended health insurance claims worked against
  coverage rules, payment periods and decision limits.
