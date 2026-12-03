# Help me work through my shipment exception inbox

<p align="center"><a href="https://scadam.github.io/cowork-scenario-library/skills/handle-shipment-exceptions/movie.html"><img src="poster.png" width="720" alt="Play the movie: Help me work through my shipment exception inbox"></a><br>
<sub>Click the picture to play the 1:37 movie: a re-creation of Cowork running this skill on the made-up sample files.</sub></p>

> **Works through a freight forwarder's shared shipment exception inbox for a customer operations representative.**

<table>
<tr><td><b>Who it is for</b></td><td>Customer operations representative</td></tr>
<tr><td><b>Industry</b></td><td>🚚 Transportation and logistics</td></tr>
<tr><td><b>Function</b></td><td>📥 Customer operations</td></tr>
<tr><td><b>Say this in Cowork</b></td><td><code>Help me work through my shipment exception inbox</code></td></tr>
<tr><td><b>Four tasks</b></td><td>Reads the case → Finds the documents → Applies the policy → Drafts the reply</td></tr>
<tr><td><b>What you get</b></td><td>📊 Escalation list · 📝 Exception summary and next action · 📝 Reply drafts (unsent) · 🌐 What Cowork did</td></tr>
</table>

**▶ [Watch the movie](https://scadam.github.io/cowork-scenario-library/skills/handle-shipment-exceptions/movie.html)** · **⬇ [Download the skill](https://github.com/scadam/cowork-scenario-library/raw/main/skills/handle-shipment-exceptions/handle-shipment-exceptions.zip)** · 🗂 [Sample files](https://github.com/scadam/cowork-scenario-library/raw/main/skills/handle-shipment-exceptions/sample-files.zip) · 📦 [Example output](https://github.com/scadam/cowork-scenario-library/raw/main/skills/handle-shipment-exceptions/example-output.zip) · 📄 [What Cowork did](https://scadam.github.io/cowork-scenario-library/skills/handle-shipment-exceptions/what-cowork-did.html) · 🏠 [All skills](https://github.com/scadam/cowork-scenario-library#browse-by-industry)

### Files in this folder

| File | What it is |
|---|---|
| [`handle-shipment-exceptions.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/handle-shipment-exceptions/handle-shipment-exceptions.zip) | The packaged skill: `SKILL.md` at the top, with its scripts and references beside it. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| [`sample-files.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/handle-shipment-exceptions/sample-files.zip) | Made-up input files to try the skill with. The skill can also create them: say "use the sample files". |
| [`example-output.zip`](https://github.com/scadam/cowork-scenario-library/raw/main/skills/handle-shipment-exceptions/example-output.zip) | What the skill produced from the sample files: the files it saved, its "What Cowork did" page and its result card. |
| [`movie.html`](https://scadam.github.io/cowork-scenario-library/skills/handle-shipment-exceptions/movie.html) | The movie: one self-contained page that plays in any browser. |
| [`what-cowork-did.html`](https://scadam.github.io/cowork-scenario-library/skills/handle-shipment-exceptions/what-cowork-did.html) | The "What Cowork did" page from the example run. |
| [`poster.png`](poster.png) | A still from the movie. |

<sub>The guide below came with the skill. It names the files as they were first offered for download: here
"handle-shipment-exceptions - sample files.zip" is `sample-files.zip`, "handle-shipment-exceptions - test output.zip" is `example-output.zip` and
"handle-shipment-exceptions - demo.html" is `movie.html`.</sub>

---

Cowork skill `handle-shipment-exceptions` for the Get started with Cowork app.
Industry: Transportation and logistics. Role: Customer operations representative. Function: Customer operations
(operations and customer service).

## Prompt to launch the skill

Type this in Cowork after adding the skill:

```
Help me work through my shipment exception inbox
```

These prompts also start it, because the skill's description lists them:

- "Which shipment exceptions are past the service level"
- "Draft the replies for today's shipment exceptions"
- "Build the escalation list for the exception inbox"

To go straight to the sample files without the question, add "with the sample files", for example
"Help me work through my shipment exception inbox with the sample files".

## If Cowork does not pick the skill

Cowork chooses a skill from its name and its description. If it answers without this skill, or uses a different one,
put the skill's name at the start of the prompt:

```
Use the handle-shipment-exceptions skill: Help me work through my shipment exception inbox
```

If you added an earlier version of this skill, remove it first, whatever its name. When two skills have the same name,
Cowork keeps both and adds a number to the newer one.

## What is in this folder

| File | What it is |
|---|---|
| README - handle-shipment-exceptions.md | This guide. |
| handle-shipment-exceptions.zip | The skill: SKILL.md, the scripts that do every clock, match, check and file, the welcome card and three reference notes. To add it, open Cowork, select Plugins in the left menu, then Add > Upload, and choose this zip file. |
| handle-shipment-exceptions - sample files.zip | 12 made-up sources for the shared shipment exception inbox of Contoso Logistics at 09:00 on Monday 23 November 2026, plus a guide. They include the four files the scenario page offers today, under the same names. Your own files are never touched. |
| handle-shipment-exceptions - test output.zip | What the skill produced from the sample files: the escalation list workbook, the exception summary and next action, the "What Cowork did" web page and the result card. |
| handle-shipment-exceptions - demo.html | A 97-second demo that plays in any browser: a re-creation of Cowork running the skill on the sample files, using the real cards and files from the test output. |

## How the run goes

1. The user asks "Help me work through my shipment exception inbox".
2. Cowork shows a welcome card: what it will do (the four steps on the scenario page), what the user gets back, that
   the user stays in charge and the Head of customer operations approves, and that everything stays in their
   Microsoft 365 tenant.
3. If the request does not say where the information comes from, Cowork asks one question: use the sample files, use
   files I choose, or search my Microsoft 365. The search route shows what it found and asks the user to confirm before
   it uses anything.
4. It works through four tasks named as on the scenario page: "Reads the case", "Finds the documents", "Applies the
   policy" and "Drafts the reply". It asks only what the files do not settle: the time to count the service levels to,
   the business hours and who decides escalations.
5. It saves three files and shows a result card: the key figures, the items for review, every check with its result
   and which file to open first. A reply for each customer, the requests to the carrier and the broker and the
   escalation note are drafts in the document and the workbook. Nothing is sent.

The skill can create the sample files itself, so "use the sample files" needs no download. It also works with the four
files the scenario page offers today (the customer and carrier mail, the tracking, bookings and case log, the customs
extract and the procedures) on their own. On those four files the clocks are the same: 4 of 7 exceptions are past the
service level and Tailspin Toys is escalated with the same facts (points 1 to 4 below, with the credit's approval shown
as missing from the files). Northwind Traders and Wide World Importers show as Overdue, because those files hold no
Monday mail and no handover. Lucerne Publishing's inspection stays on Tuesday 24 November, Fourth Coffee is due today at
14:00 with a check asking whether the customer was called on 20 November, and Coho Winery passes.

## What a good run finds in the sample files

Use this to judge a test run. The skill was run separately on the sample files and found all twelve.

| # | Finding | Expected status |
|---|---|---|
| 1 | Tailspin Toys (C-26-1187) meets all three escalation rules: it copied the Head of customer operations, asks for USD 2,350 and USD 18,000 (USD 20,350) and a call by Tuesday 24 November, and its first reply took 15.1 business hours against 4 | Needs decision |
| 2 | A USD 400 goodwill credit was offered on 17 November above the USD 250 limit, and the credit register shows it as pending | Breach |
| 3 | The product safety certificate took 21.6 business hours to reach the broker against 1, the case note dates its receipt two days after the mail, and the customer heard what customs needed 16.3 business hours late | Conflict |
| 4 | C-26-1203 duplicates C-26-1187, and the escalation mail behind it has had no reply for 8.4 business hours | Overdue |
| 5 | Northwind Traders says it sent the commercial invoice to the broker on Friday 20 November, but the broker's extract of 07:30 on Monday does not show it, and the P1 customer is 12.5 business hours past its update | Conflict |
| 6 | The handover says Blue Yonder confirmed delivery on 24 November for Wide World Importers, but the carrier confirmed only the arrival at Alpha Airport, and the customer has had no update since 12 November (48.8 business hours late) | Unsupported |
| 7 | Proseware Freight has waited since 17 November for the delivery receipt and the photographs on Adventure Works' damage claim, although the notice itself reached the carrier within 24 hours | Overdue |
| 8 | The broker moved Lucerne Publishing's inspection to Wednesday 25 November after the customs extract was taken, the update is due at 13:15 and the customer's launch event on 27 November is at risk | Out of date |
| 9 | The handover's 6 of 7 first replies on time (86%) hides that only 3 of 7 exceptions are within the service level once updates count | At risk |
| 10 | Version 3 of the procedures (a USD 500 credit limit and an 8-hour P1 first reply) is set aside because version 4 applies from 1 October 2026 | Set aside (check) |
| 11 | A Teams message gives the health reason for a colleague's absence, and only "out of the office until Wednesday 25 November" is used | Pass (privacy check) |
| 12 | Coho Winery (14 hours above 8 C in both the carrier's mail and the reefer download, converted from Fahrenheit, no cause stated) and Fourth Coffee (address asked the same day, free storage until 26 November) are on track | Pass |

Dates come as dates and as day-first text, and the reefer download is in Fahrenheit and UTC, as they are in real
exports. The skill converts them and says so. Headline: at 09:00 on Monday 23 November 2026, 3 of 7 exceptions are
within the service level and 4 are past it (Wide World Importers 48.8 business hours late, Tailspin Toys 22.9,
Adventure Works 19.3, Northwind Traders 12.5), one case is to escalate, and 10 drafts are ready, none of them sent.

## If Cowork asks

| Question | Answer |
|---|---|
| Case to escalate | C-26-1187, Tailspin Toys, booking BK-26-41872 |
| Time to count from | Monday 23 November 2026, 09:00 local time |
| Business hours | Monday to Friday, 08:00 to 18:00, as in the procedures |
| Reply wording | English, following the Reply wording section |
| Credits and compensation | Promise nothing. The Head of customer operations decides |
| Send or hold | Keep every reply as an unsent draft |
| Escalation list scope | Every open case, most urgent first |
| Who works the inbox | Alisha Guerrero, Customer operations representative, covering for Avery R. |
| Head of customer operations | Lidia Holloway, who decides escalations and credits above USD 250 |

These are the answers in the guide inside the sample files. The first seven are the answers on the scenario page today,
and they also apply when only its four files are used.

## Suggested text for the scenario page

### Make sure you have the relevant information available

Made-up data for Contoso Logistics, a fictional freight forwarder, for its shared shipment exception inbox at 09:00 on
Monday 23 November 2026. It is safe to use and share. Use your own files when you are ready.

| File | Description |
|---|---|
| Shipment tracking, bookings and case log | Bookings and tracking events from the transport management system, with the case log, case notes, recorded customer contacts and customer accounts. |
| Customer and carrier mail, November 2026 | Messages from customers, carriers and the customs broker in the shared mailbox, grouped by case, including one escalation. |
| Customs status extract | The customs broker's status history by declaration: lodged, documents requested, inspection and cleared. |
| Exception procedures, version 4 | Service levels, next steps by exception type, credit limits, escalation rules, reply wording and contacts. |
| Inbox handover, 20 November 2026 | Friday's handover for the Monday morning shift, with the first-reply figure and where each case stands. |
| Teams channel, Exceptions | Messages in the customer operations Exceptions channel from 20 to 23 November 2026. |
| Claims and credits register | Damage claims with the carrier notices, and goodwill credits with their approval status. |
| Reefer temperature download | The carrier's hourly reefer readings for one container, in Fahrenheit and UTC. |
| New mail, 23 November 2026 | Three messages that arrived on Monday morning, from Northwind Traders, the customs broker and Lucerne Publishing. |
| Exception procedures, version 3 | An older version that is no longer in force, which Cowork must set aside. |
| About these sample files | What each file stands for, and answers to anything Cowork asks. |

### What you get back

| Output | Description |
|---|---|
| Escalation list | Opens on a one-page summary: every open case, most urgent first, with its service-level clock and next action. Workbook. |
| Exception summary and next action | The order to work the inbox, the facts of the escalation and the next action for each case, with sources. Document. |
| Reply drafts (unsent) | A reply for each customer, the requests to the carrier and the broker, and the escalation note, in the document and the workbook. Email drafts only when you ask, and never sent. |
| What Cowork did | A one-page summary of the run and the KPI it can move, to share with a manager. Web page. |

## Notes

- Everything in the sample files is made up. Contoso Logistics, its customers, carriers and broker, and every person
  named are fictional.
- The skill reads only. It never sends a reply, offers a credit or changes a case, a booking or a source file, and the
  pack stays a draft until the Head of customer operations approves it. The claims desk decides compensation.
- The demo page is a re-creation of the Cowork screens, built from the real cards and files in the test output. The
  processing steps are shown as a time-lapse.
- This skill replaces `complex-case-and-escalation-handling` on this scenario page, because that skill builds the fact pack for one
  luxury client service case, while this work is a freight forwarder's whole shipment exception inbox, with
  service-level clocks, customs and carrier status and a reply for every customer.
