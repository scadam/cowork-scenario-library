<p align="center">
  <a href="https://scadam.github.io/cowork-scenario-library/"><img src="assets/banner.png" alt="Copilot Cowork scenario library: 77 skills across 13 industries, each with a movie" width="100%"></a>
</p>

# Copilot Cowork scenario library

77 ready-made skills for **Microsoft 365 Copilot Cowork**, across 13 industries and the business
functions that run them: finance, sales, risk, operations, engineering, procurement, the executive office and more.
Each skill comes with a short **movie** of Cowork doing the work, **made-up sample files** to try it on and an
**example of what it produces**. They were built from real field work and made anonymous: every company, person and
figure in them is fictional. Download a skill, add it to Cowork and run it on your own data.

<p align="center"><img alt="77 skills" src="https://img.shields.io/badge/skills-77-0F6CBD?style=for-the-badge"> <img alt="13 industries" src="https://img.shields.io/badge/industries-13-5B5FC7?style=for-the-badge"> <img alt="8 business functions" src="https://img.shields.io/badge/functions-8-0E7A6E?style=for-the-badge"> <img alt="77 movies" src="https://img.shields.io/badge/movies-77-C239B3?style=for-the-badge"> <img alt="Sample data: made up" src="https://img.shields.io/badge/sample%20data-made%20up-8A5300?style=for-the-badge"></p>

<p align="center">
  <b><a href="https://scadam.github.io/cowork-scenario-library/">🎬 Open the gallery</a></b> ·
  <a href="#how-to-use-a-skill-in-cowork">How to use a skill</a> ·
  <a href="#browse-by-industry">Browse by industry</a> ·
  <a href="#browse-by-function">Browse by function</a> ·
  <a href="#whats-new-in-version-2">What's new</a> ·
  <a href="catalog.json">catalog.json</a>
</p>

## How to use a skill in Cowork

1. **Download the skill.** Pick a skill below and choose **⬇ Download the skill**. You get one zip, such as
   `prepare-monthly-pnl-variance.zip`. Keep it zipped.
2. **Add it to Cowork.** In Microsoft 365 Copilot Cowork, select **Plugins** in the left menu, then **Add > Upload**,
   and choose the zip. If you added an earlier version of the skill, remove it first, whatever its name.
3. **Start a new conversation.** Skills load when a conversation starts, so a chat that was already open will not see
   the new skill.
4. **Say the skill's prompt**, for example *"Help me write my monthly P&L variance commentary"*. Each skill lists its prompt and the other phrases
   that start it.
5. **Choose the information.** Use the made-up **🗂 Sample files**, or simply say *"use the sample files"* (every skill
   here can create them itself), or point Cowork at your own files.

The run starts with a **welcome card** that says what Cowork will do and what you will get back, works through
**four tasks** you can follow as they progress, and saves its files to the **output folder**. It ends with a
**result card** and a **"What Cowork did"** page that you can share. Cowork holds up to **50 custom skills**, so add
the ones you need and remove the ones you no longer use.

## What's new in version 2

Version 2 (3 December 2026) corrects every skill after field testing.

- **Names that match the prompt.** 28 skills have new names built from the words of their prompt, so that Cowork
  picks the right one. The [changelog](CHANGELOG.md) lists each earlier name with its new name, and the gallery still
  opens a skill from a link with its earlier name.
- **Six clearer titles.** Six prompts have new wording; the [changelog](CHANGELOG.md) lists them.
- **Every check by name.** The result card names each check with its result, and if a card does not draw, Cowork
  shows the same content as text.
- **Added from Plugins.** Each skill is added from **Plugins**, then **Add > Upload**, and holds `SKILL.md` at the top
  of its zip. Every skill was installed in a clean account and run again on its sample files, and every movie was
  made again from the new cards and files.

## Browse by industry

| | Industry | Skills | What we see in the field |
|---|---|:---:|---|
| 🏦 | [Financial services](#financial-services) | 14 | Regulated, document-heavy work moves first, and people stay accountable for every decision. |
| 🏭 | [Manufacturing](#manufacturing) | 11 | The largest teams are planners, program managers and engineers. Quotes, supplier quality and shortages carry the value. |
| ⚡ | [Energy and utilities](#energy) | 9 | Engineering and project controls carry the value: drawing checks, early warnings and lease obligations. |
| 🏗️ | [Engineering, construction and real estate](#construction-and-real-estate) | 7 | Tendering and commercial control lead, where one issue caught early matters most. |
| 🩺 | [Healthcare and life sciences](#healthcare) | 6 | Finance, claims and proposals lead, inside strict rules for protected data. |
| 🛍️ | [Retail, consumer and hospitality](#retail-and-consumer) | 6 | Business reviews and customer care lead, from monthly reviews to complex cases. |
| ☂️ | [Insurance](#insurance) | 5 | Regulatory change, renewals and client reviews lead, with executive briefs close behind. |
| 💻 | [Technology and IT services](#technology) | 5 | Revenue and billing assurance carry the largest value, followed by account alignment. |
| 📡 | [Telecom, media and advertising](#telecom-and-media) | 4 | Contract and billing leakage is the largest value line. Tenders follow. |
| 💼 | [Professional services](#professional-services) | 3 | Busy-season capacity is the constraint. Complete review packs release it. |
| 🚢 | [Trading houses and conglomerates](#trading-and-conglomerates) | 3 | Claims deadlines and the CEO’s commitments span many businesses. |
| 🏛️ | [Public sector](#public-sector) | 3 | Briefings and bill analyses run to fixed calendars, with every statement sourced. |
| 🚚 | [Transportation and logistics](#transport-and-logistics) | 1 | Exception handling runs on mail at very large scale. |

<a name="financial-services"></a>

### 🏦 Financial services

<sub>14 skills · Regulated, document-heavy work moves first, and people stay accountable for every decision.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/board-and-committee-papers/movie.html"><img src="skills/board-and-committee-papers/poster.png" width="400" alt="Play the movie: Help me get my board and committee papers right the first time"></a><br>
<b>Help me get my board and committee papers right the first time</b><br>
<sub>👤 Board and committee paper author · Corporate secretary and governance</sub><br>
Drafts a board or committee paper in the house template from the author's own evidence, front sheet first, and checks it against the house paper standard.<br>
<sub>You get: 📊 Standards check workbook · 📝 Draft paper in the house template</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/board-and-committee-papers/movie.html"><b>Watch the movie</b></a> <sub>1:39</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/board-and-committee-papers/board-and-committee-papers.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/board-and-committee-papers/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/board-and-committee-papers/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/board-and-committee-papers">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/client-call-preparation-and-follow-up/movie.html"><img src="skills/client-call-preparation-and-follow-up/poster.png" width="400" alt="Play the movie: Help me prepare for client calls and handle the follow-up"></a><br>
<b>Help me prepare for client calls and handle the follow-up</b><br>
<sub>👤 Relationship manager · Commercial banking (sales and marketing)</sub><br>
Prepares a bank relationship manager for one client call and handles the follow-up.<br>
<sub>You get: 📝 One-page call brief with sources · 📝 Call report and follow-up drafts (unsent) · 📊 Next-step tracker</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/client-call-preparation-and-follow-up/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/client-call-preparation-and-follow-up/client-call-preparation-and-follow-up.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/client-call-preparation-and-follow-up/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/client-call-preparation-and-follow-up/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/client-call-preparation-and-follow-up">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/at-risk-user-re-engagement/movie.html"><img src="skills/at-risk-user-re-engagement/poster.png" width="400" alt="Play the movie: Help me re-engage at-risk users on our data platform"></a><br>
<b>Help me re-engage at-risk users on our data platform</b><br>
<sub>👤 Customer success manager · Sales and marketing (customer success)</sub><br>
Re-engages at-risk users on a data platform for a customer success manager.<br>
<sub>You get: 📊 At-risk user list with reasons · 📊 Personalised outreach drafts (unsent) · 📝 Account health summary</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/at-risk-user-re-engagement/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/at-risk-user-re-engagement/at-risk-user-re-engagement.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/at-risk-user-re-engagement/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/at-risk-user-re-engagement/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/at-risk-user-re-engagement">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/kyc-refresh-and-due-diligence-file/movie.html"><img src="skills/kyc-refresh-and-due-diligence-file/poster.png" width="400" alt="Play the movie: Help me refresh KYC and build the client due-diligence file"></a><br>
<b>Help me refresh KYC and build the client due-diligence file</b><br>
<sub>👤 KYC and AML analyst · Risk and compliance (financial crime compliance)</sub><br>
Plans the KYC periodic reviews falling due in a date range and builds the evidenced due-diligence file for one client.<br>
<sub>You get: 📊 Workplan and review workbook · 📝 Review file with every check evidenced · 📝 Gaps and outreach requests (unsent) · 📝 Risk rating rationale for the analyst</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/kyc-refresh-and-due-diligence-file/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/kyc-refresh-and-due-diligence-file/kyc-refresh-and-due-diligence-file.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/kyc-refresh-and-due-diligence-file/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/kyc-refresh-and-due-diligence-file/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/kyc-refresh-and-due-diligence-file">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/supplier-onboarding-and-assurance-checks/movie.html"><img src="skills/supplier-onboarding-and-assurance-checks/poster.png" width="400" alt="Play the movie: Help me run supplier onboarding and assurance checks"></a><br>
<b>Help me run supplier onboarding and assurance checks</b><br>
<sub>👤 Third-party risk analyst · Procurement and third-party risk</sub><br>
Prepares the supplier onboarding pack for a third-party risk analyst.<br>
<sub>You get: 📝 Onboarding pack with evidence status · 📝 Gaps and follow-up drafts (unsent) · 📊 Evidence workbook</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/supplier-onboarding-and-assurance-checks/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-onboarding-and-assurance-checks/supplier-onboarding-and-assurance-checks.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-onboarding-and-assurance-checks/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/supplier-onboarding-and-assurance-checks/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/supplier-onboarding-and-assurance-checks">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-credit-memo/movie.html"><img src="skills/prepare-credit-memo/poster.png" width="400" alt="Play the movie: Help me with my credit memo and underwriting package"></a><br>
<b>Help me with my credit memo and underwriting package</b><br>
<sub>👤 Credit analyst · Risk and compliance (credit risk)</sub><br>
Prepares the credit memo and underwriting package for a credit analyst when a deal enters credit.<br>
<sub>You get: 📝 Credit memo draft in the bank template · 📊 Policy exceptions list · 💬 Questions for the deal team</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-credit-memo/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-credit-memo/prepare-credit-memo.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-credit-memo/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-credit-memo/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-credit-memo">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/treasury-tenders-and-due-diligence-questionnaires/movie.html"><img src="skills/treasury-tenders-and-due-diligence-questionnaires/poster.png" width="400" alt="Play the movie: Help me with my treasury tenders and due-diligence questionnaires"></a><br>
<b>Help me with my treasury tenders and due-diligence questionnaires</b><br>
<sub>👤 RFP and due-diligence specialist · Institutional sales and bids</sub><br>
Prepares the first draft of a response to a treasury tender or a client due-diligence questionnaire for a bank's RFP and due-diligence specialist.<br>
<sub>You get: 📝 First-draft response with sources for every answer · 📊 Gaps and owner list · 📊 Compliance matrix · 📊 The client's questionnaire with the draft answers</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/treasury-tenders-and-due-diligence-questionnaires/movie.html"><b>Watch the movie</b></a> <sub>1:38</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/treasury-tenders-and-due-diligence-questionnaires/treasury-tenders-and-due-diligence-questionnaires.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/treasury-tenders-and-due-diligence-questionnaires/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/treasury-tenders-and-due-diligence-questionnaires/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/treasury-tenders-and-due-diligence-questionnaires">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/payment-investigations-queue/movie.html"><img src="skills/payment-investigations-queue/poster.png" width="400" alt="Play the movie: Help me work through today&#39;s payment investigations queue"></a><br>
<b>Help me work through today's payment investigations queue</b><br>
<sub>👤 Payments operations specialist · Payment operations</sub><br>
Works through the morning's payment investigations queue for a payments operations specialist.<br>
<sub>You get: 📊 SLA risk list for the team lead · 📝 Case summary and next action per item · 📊 Reply drafts (unsent)</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/payment-investigations-queue/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/payment-investigations-queue/payment-investigations-queue.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/payment-investigations-queue/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/payment-investigations-queue/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/payment-investigations-queue">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-monthly-pnl-variance/movie.html"><img src="skills/prepare-monthly-pnl-variance/poster.png" width="400" alt="Play the movie: Help me write my monthly P&amp;L variance commentary"></a><br>
<b>Help me write my monthly P&amp;L variance commentary</b><br>
<sub>👤 FP&amp;A analyst · Finance (FP&amp;A)</sub><br>
Prepares the monthly P&amp;L variance pack for an FP&amp;A analyst.<br>
<sub>You get: 📊 Variance workbook · 📝 Commentary with sources</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-monthly-pnl-variance/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-monthly-pnl-variance/prepare-monthly-pnl-variance.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-monthly-pnl-variance/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-monthly-pnl-variance/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-monthly-pnl-variance">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/draft-borrower-section-credit-rationale/movie.html"><img src="skills/draft-borrower-section-credit-rationale/poster.png" width="400" alt="Play the movie: Help me draft the borrower section of my credit rationale"></a><br>
<b>Help me draft the borrower section of my credit rationale</b><br>
<sub>👤 Credit analyst · Risk and compliance (credit risk)</sub><br>
Drafts the cited borrower section of a corporate credit rationale for a credit analyst, in the organisation's own writing standard, from files the analyst permits and permitted public checks.<br>
<sub>You get: 📊 Borrower evidence workbook · 📝 Borrower section</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/draft-borrower-section-credit-rationale/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/draft-borrower-section-credit-rationale/draft-borrower-section-credit-rationale.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/draft-borrower-section-credit-rationale/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/draft-borrower-section-credit-rationale/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/draft-borrower-section-credit-rationale">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/asset-based-lending-screening-memo-and-credit-pack/movie.html"><img src="skills/asset-based-lending-screening-memo-and-credit-pack/poster.png" width="400" alt="Play the movie: Help me prepare an asset-based lending screening memo and credit pack"></a><br>
<b>Help me prepare an asset-based lending screening memo and credit pack</b><br>
<sub>👤 Asset-based lending analyst · Risk and compliance (asset-based lending)</sub><br>
Prepares the screening model and screening memo for one asset-based lending deal for an asset-based lending analyst, before the screening committee.<br>
<sub>You get: 📊 Screening model · 📽️ Screening memo and credit pack</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/asset-based-lending-screening-memo-and-credit-pack/movie.html"><b>Watch the movie</b></a> <sub>1:38</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/asset-based-lending-screening-memo-and-credit-pack/asset-based-lending-screening-memo-and-credit-pack.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/asset-based-lending-screening-memo-and-credit-pack/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/asset-based-lending-screening-memo-and-credit-pack/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/asset-based-lending-screening-memo-and-credit-pack">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/draft-client-term-sheet-from-agreed-terms/movie.html"><img src="skills/draft-client-term-sheet-from-agreed-terms/poster.png" width="400" alt="Play the movie: Help me draft a client term sheet from the agreed terms"></a><br>
<b>Help me draft a client term sheet from the agreed terms</b><br>
<sub>👤 Asset-based lending deal associate · Sales and marketing (asset-based lending)</sub><br>
Drafts the client term sheet from the approved agreed terms for an asset-based lending deal associate, with a field-by-field change log and a re-read that proves every filled term matches the approval.<br>
<sub>You get: 📝 Client term sheet draft · 📊 Term sheet change log</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/draft-client-term-sheet-from-agreed-terms/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/draft-client-term-sheet-from-agreed-terms/draft-client-term-sheet-from-agreed-terms.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/draft-client-term-sheet-from-agreed-terms/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/draft-client-term-sheet-from-agreed-terms/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/draft-client-term-sheet-from-agreed-terms">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/draft-first-look-investment-committee-paper/movie.html"><img src="skills/draft-first-look-investment-committee-paper/poster.png" width="400" alt="Play the movie: Help me draft a first-look investment committee paper"></a><br>
<b>Help me draft a first-look investment committee paper</b><br>
<sub>👤 Investment associate · Finance (investments)</sub><br>
Drafts the first-look investment committee paper on one requested opportunity for an investment associate, with every figure and fact checked against the approved pack and its originals.<br>
<sub>You get: 📝 First-look paper</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/draft-first-look-investment-committee-paper/movie.html"><b>Watch the movie</b></a> <sub>1:32</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/draft-first-look-investment-committee-paper/draft-first-look-investment-committee-paper.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/draft-first-look-investment-committee-paper/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/draft-first-look-investment-committee-paper/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/draft-first-look-investment-committee-paper">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/check-interactions-and-draft-complaint-records/movie.html"><img src="skills/check-interactions-and-draft-complaint-records/poster.png" width="400" alt="Play the movie: Help me check my interactions and draft complaint records"></a><br>
<b>Help me check my interactions and draft complaint records</b><br>
<sub>👤 Contact centre adviser · Customer service (complaints handling)</sub><br>
Checks a contact centre adviser's recent calls, chats and messages for complaints, including ones fixed on the call, and drafts source-linked complaint records for team manager review.<br>
<sub>You get: 📝 Complaint review pack</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/check-interactions-and-draft-complaint-records/movie.html"><b>Watch the movie</b></a> <sub>1:32</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-interactions-and-draft-complaint-records/check-interactions-and-draft-complaint-records.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-interactions-and-draft-complaint-records/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/check-interactions-and-draft-complaint-records/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/check-interactions-and-draft-complaint-records">Details</a>
</td>
</tr>
</table>

<p align="right"><sub><a href="#browse-by-industry">↑ All industries</a></sub></p>

<a name="manufacturing"></a>

### 🏭 Manufacturing

<sub>11 skills · The largest teams are planners, program managers and engineers. Quotes, supplier quality and shortages carry the value.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/rfq-response-pack/movie.html"><img src="skills/rfq-response-pack/poster.png" width="400" alt="Play the movie: Help me build my RFQ response pack"></a><br>
<b>Help me build my RFQ response pack</b><br>
<sub>👤 Quotation and application engineer · Sales and application engineering</sub><br>
Builds the RFQ response pack for a manufacturer's quotation and application engineer.<br>
<sub>You get: 📊 Requirements and deviations matrix · 📝 Quote pack draft with sources · 💬 Open questions for engineering</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/rfq-response-pack/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/rfq-response-pack/rfq-response-pack.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/rfq-response-pack/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/rfq-response-pack/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/rfq-response-pack">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/check-engineering-change/movie.html"><img src="skills/check-engineering-change/poster.png" width="400" alt="Play the movie: Help me check an engineering change and design review"></a><br>
<b>Help me check an engineering change and design review</b><br>
<sub>👤 Design and product engineer · Engineering and projects</sub><br>
Checks an engineering change package before its design review for a design and product engineer.<br>
<sub>You get: 📝 Change check with findings and sources · 📊 Impact list (parts, documents, suppliers) · 💬 Questions for the design owner</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/check-engineering-change/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-engineering-change/check-engineering-change.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-engineering-change/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/check-engineering-change/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/check-engineering-change">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/supplier-corrective-action-8d/movie.html"><img src="skills/supplier-corrective-action-8d/poster.png" width="400" alt="Play the movie: Help me drive a supplier corrective action (8D)"></a><br>
<b>Help me drive a supplier corrective action (8D)</b><br>
<sub>👤 Supplier quality engineer · Quality (engineering and projects)</sub><br>
Reviews a supplier's 8D corrective action response for a supplier quality engineer.<br>
<sub>You get: 📝 8D review with gaps and evidence · 📊 Recurrence risk list · 📝 Supplier follow-up drafts (unsent)</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/supplier-corrective-action-8d/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-corrective-action-8d/supplier-corrective-action-8d.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-corrective-action-8d/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/supplier-corrective-action-8d/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/supplier-corrective-action-8d">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/quarterly-business-review-pack/movie.html"><img src="skills/quarterly-business-review-pack/poster.png" width="400" alt="Play the movie: Help me prepare my quarterly business review pack"></a><br>
<b>Help me prepare my quarterly business review pack</b><br>
<sub>👤 Key account manager · Sales and account management</sub><br>
Prepares the quarterly business review (QBR) pack for one key retail account.<br>
<sub>You get: 📽️ QBR deck draft with sources · 📊 Reconciliation workbook · 📝 Growth actions and commitments list</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/quarterly-business-review-pack/movie.html"><b>Watch the movie</b></a> <sub>1:39</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/quarterly-business-review-pack/quarterly-business-review-pack.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/quarterly-business-review-pack/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/quarterly-business-review-pack/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/quarterly-business-review-pack">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/review-supplier-price-change/movie.html"><img src="skills/review-supplier-price-change/poster.png" width="400" alt="Play the movie: Help me review a supplier price change"></a><br>
<b>Help me review a supplier price change</b><br>
<sub>👤 Buyer · Procurement</sub><br>
Reviews a supplier's price change claim for a manufacturing buyer.<br>
<sub>You get: 📊 Claim check workbook · 📝 Claim check and approval note</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/review-supplier-price-change/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/review-supplier-price-change/review-supplier-price-change.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/review-supplier-price-change/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/review-supplier-price-change/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/review-supplier-price-change">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/approval-conditions-compliance-report/movie.html"><img src="skills/approval-conditions-compliance-report/poster.png" width="400" alt="Play the movie: Help me with my approval conditions compliance report"></a><br>
<b>Help me with my approval conditions compliance report</b><br>
<sub>👤 Environmental approvals specialist (mining) · Environment and approvals</sub><br>
Prepares the evidence-mapped compliance assessment for one environmental approval and one reporting year, for an environmental approvals specialist.<br>
<sub>You get: 📊 Conditions evidence workbook · 📝 Compliance report draft</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/approval-conditions-compliance-report/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/approval-conditions-compliance-report/approval-conditions-compliance-report.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/approval-conditions-compliance-report/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/approval-conditions-compliance-report/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/approval-conditions-compliance-report">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/monthly-group-finance-and-planning-review-pack/movie.html"><img src="skills/monthly-group-finance-and-planning-review-pack/poster.png" width="400" alt="Play the movie: Help me with my monthly group finance and planning review pack"></a><br>
<b>Help me with my monthly group finance and planning review pack</b><br>
<sub>👤 FP&amp;A manager · Finance (FP&amp;A)</sub><br>
Prepares the monthly group finance and planning review pack for an FP&amp;A manager.<br>
<sub>You get: 📝 Review pack with commentary and sources · 📊 Reconciliation workbook · 📝 Challenge questions for division heads</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/monthly-group-finance-and-planning-review-pack/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/monthly-group-finance-and-planning-review-pack/monthly-group-finance-and-planning-review-pack.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/monthly-group-finance-and-planning-review-pack/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/monthly-group-finance-and-planning-review-pack/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/monthly-group-finance-and-planning-review-pack">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-shortage-exception-brief/movie.html"><img src="skills/prepare-shortage-exception-brief/poster.png" width="400" alt="Play the movie: Help me with my shortage and S&amp;OP exception brief"></a><br>
<b>Help me with my shortage and S&amp;OP exception brief</b><br>
<sub>👤 Production and materials planner · Supply chain planning</sub><br>
Prepares the daily shortage brief and the S&amp;OP exceptions for a production and materials planner.<br>
<sub>You get: 📊 Shortage list with impact and options · 📊 Expedite request drafts (unsent) · 📝 S&amp;OP exceptions summary</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-shortage-exception-brief/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-shortage-exception-brief/prepare-shortage-exception-brief.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-shortage-exception-brief/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-shortage-exception-brief/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-shortage-exception-brief">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-program-status-report/movie.html"><img src="skills/prepare-program-status-report/poster.png" width="400" alt="Play the movie: Help me write my weekly program status report"></a><br>
<b>Help me write my weekly program status report</b><br>
<sub>👤 Program and project manager · Program and project management</sub><br>
Prepares the weekly program status report and the escalation list for a program or project manager.<br>
<sub>You get: 📝 Weekly status report with RAG and sources · 📊 Escalation list · 💬 Actions and owners</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-program-status-report/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-program-status-report/prepare-program-status-report.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-program-status-report/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-program-status-report/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-program-status-report">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/weekly-maintenance-spares-exception-brief/movie.html"><img src="skills/weekly-maintenance-spares-exception-brief/poster.png" width="400" alt="Play the movie: Help me build my weekly maintenance spares exception brief"></a><br>
<b>Help me build my weekly maintenance spares exception brief</b><br>
<sub>👤 Maintenance planner · Maintenance planning (operations)</sub><br>
Prepares the weekly maintenance spares exception brief and register for a maintenance planner, with draft follow-ups that are never sent.<br>
<sub>You get: 📊 Spares exception register · 📝 Spares exception brief</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/weekly-maintenance-spares-exception-brief/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/weekly-maintenance-spares-exception-brief/weekly-maintenance-spares-exception-brief.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/weekly-maintenance-spares-exception-brief/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/weekly-maintenance-spares-exception-brief/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/weekly-maintenance-spares-exception-brief">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/check-spares-readiness-before-schedule-lock/movie.html"><img src="skills/check-spares-readiness-before-schedule-lock/poster.png" width="400" alt="Play the movie: Help me check spares readiness before the schedule lock"></a><br>
<b>Help me check spares readiness before the schedule lock</b><br>
<sub>👤 Maintenance scheduler · Operations (maintenance planning)</sub><br>
Checks that every spare for the next maintenance window is inspected, allocated and usable before the schedule locks, for a maintenance scheduler.<br>
<sub>You get: 📊 Spares readiness workbook</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/check-spares-readiness-before-schedule-lock/movie.html"><b>Watch the movie</b></a> <sub>1:34</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-spares-readiness-before-schedule-lock/check-spares-readiness-before-schedule-lock.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-spares-readiness-before-schedule-lock/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/check-spares-readiness-before-schedule-lock/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/check-spares-readiness-before-schedule-lock">Details</a>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

<p align="right"><sub><a href="#browse-by-industry">↑ All industries</a></sub></p>

<a name="energy"></a>

### ⚡ Energy and utilities

<sub>9 skills · Engineering and project controls carry the value: drawing checks, early warnings and lease obligations.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-cash-forecast-scenarios/movie.html"><img src="skills/prepare-cash-forecast-scenarios/poster.png" width="400" alt="Play the movie: Help me build my cash forecast with base, low and high price scenarios"></a><br>
<b>Help me build my cash forecast with base, low and high price scenarios</b><br>
<sub>👤 FP&amp;A and treasury analyst · Finance and treasury</sub><br>
Prepares the Treasury cash forecast view for an FP&amp;A and treasury analyst.<br>
<sub>You get: 📝 Function forecast view with drivers · 📊 Exceptions and corrections list · 📝 Commentary for the treasurer</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-cash-forecast-scenarios/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-cash-forecast-scenarios/prepare-cash-forecast-scenarios.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-cash-forecast-scenarios/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-cash-forecast-scenarios/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-cash-forecast-scenarios">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/back-check-pid-drawings/movie.html"><img src="skills/back-check-pid-drawings/poster.png" width="400" alt="Play the movie: Help me check a new drawing and P&amp;ID revision against the last review"></a><br>
<b>Help me check a new drawing and P&amp;ID revision against the last review</b><br>
<sub>👤 Discipline engineer and document controller · Engineering</sub><br>
Back-checks a new revision of P&amp;IDs and drawings for a discipline engineer and document controller.<br>
<sub>You get: 📊 Discrepancy list with locations · 📝 Back-check report · 💬 Comments for the originator</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/back-check-pid-drawings/movie.html"><b>Watch the movie</b></a> <sub>1:38</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/back-check-pid-drawings/back-check-pid-drawings.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/back-check-pid-drawings/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/back-check-pid-drawings/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/back-check-pid-drawings">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/commercial-bid-evaluation/movie.html"><img src="skills/commercial-bid-evaluation/poster.png" width="400" alt="Play the movie: Help me evaluate commercial bids"></a><br>
<b>Help me evaluate commercial bids</b><br>
<sub>👤 Tender and commercial evaluator · Procurement and commercial</sub><br>
Prepares the draft commercial bid evaluation for one tender package for a tender and commercial evaluator.<br>
<sub>You get: 📊 Commercial bid evaluation table with sources · 📝 Clarification questions (unsent) · 📝 Exclusion risks for review</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/commercial-bid-evaluation/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/commercial-bid-evaluation/commercial-bid-evaluation.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/commercial-bid-evaluation/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/commercial-bid-evaluation/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/commercial-bid-evaluation">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/lease-obligation-review/movie.html"><img src="skills/lease-obligation-review/poster.png" width="400" alt="Play the movie: Help me review our lease obligations"></a><br>
<b>Help me review our lease obligations</b><br>
<sub>👤 Land and lease analyst · Land and legal</sub><br>
Prepares the monthly lease obligation and expiration review for one asset area, for a land and lease analyst.<br>
<sub>You get: 📊 Obligations and expiry register with sources · 📝 Exceptions for review</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/lease-obligation-review/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/lease-obligation-review/lease-obligation-review.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/lease-obligation-review/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/lease-obligation-review/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/lease-obligation-review">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/schedule-and-milestone-early-warning/movie.html"><img src="skills/schedule-and-milestone-early-warning/poster.png" width="400" alt="Play the movie: Help me spot schedule and milestone risks early"></a><br>
<b>Help me spot schedule and milestone risks early</b><br>
<sub>👤 Project controls planner · Project controls</sub><br>
Assesses one project's monthly schedule update for a project controls planner and raises early warnings while there is time to recover.<br>
<sub>You get: 📊 Early-warning list with impact · 📝 Recovery options for the project team · 💬 Weekly controls report</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/schedule-and-milestone-early-warning/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/schedule-and-milestone-early-warning/schedule-and-milestone-early-warning.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/schedule-and-milestone-early-warning/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/schedule-and-milestone-early-warning/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/schedule-and-milestone-early-warning">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/competitor-and-market-intelligence-brief/movie.html"><img src="skills/competitor-and-market-intelligence-brief/poster.png" width="400" alt="Play the movie: Help me write a competitor and market intelligence brief"></a><br>
<b>Help me write a competitor and market intelligence brief</b><br>
<sub>👤 Strategy and market analyst · Strategy (sales and marketing)</sub><br>
Prepares the weekly competitor and market intelligence brief for a strategy and market analyst.<br>
<sub>You get: 📊 Change log of competitor moves · 📝 Competitor brief with sources</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/competitor-and-market-intelligence-brief/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/competitor-and-market-intelligence-brief/competitor-and-market-intelligence-brief.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/competitor-and-market-intelligence-brief/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/competitor-and-market-intelligence-brief/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/competitor-and-market-intelligence-brief">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/build-escalated-complaint-case-file/movie.html"><img src="skills/build-escalated-complaint-case-file/poster.png" width="400" alt="Play the movie: Help me build the case file for an escalated complaint"></a><br>
<b>Help me build the case file for an escalated complaint</b><br>
<sub>👤 Complaint specialist · Operations and customer service (complaints)</sub><br>
Builds the sourced factual case file for one escalated complaint for a complaint specialist at an energy supplier, with every event, date and deadline tied to its source.<br>
<sub>You get: 📝 Escalated complaint case file</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/build-escalated-complaint-case-file/movie.html"><b>Watch the movie</b></a> <sub>1:31</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-escalated-complaint-case-file/build-escalated-complaint-case-file.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-escalated-complaint-case-file/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/build-escalated-complaint-case-file/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/build-escalated-complaint-case-file">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/draft-reply-to-escalated-customer-complaint/movie.html"><img src="skills/draft-reply-to-escalated-customer-complaint/poster.png" width="400" alt="Play the movie: Help me draft the reply to an escalated customer complaint"></a><br>
<b>Help me draft the reply to an escalated customer complaint</b><br>
<sub>👤 Complaint specialist · Customer service (complaints)</sub><br>
Drafts the reply to an escalated customer complaint, and the statement to the dispute scheme, from the complaint, the case export, the accepted facts and the team lead's decision, for a complaint specialist.<br>
<sub>You get: 📝 Reply and statement drafts</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/draft-reply-to-escalated-customer-complaint/movie.html"><b>Watch the movie</b></a> <sub>1:31</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/draft-reply-to-escalated-customer-complaint/draft-reply-to-escalated-customer-complaint.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/draft-reply-to-escalated-customer-complaint/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/draft-reply-to-escalated-customer-complaint/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/draft-reply-to-escalated-customer-complaint">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/check-complaint-reply-against-evidence/movie.html"><img src="skills/check-complaint-reply-against-evidence/poster.png" width="400" alt="Play the movie: Help me check a complaint reply against the evidence before team-lead review"></a><br>
<b>Help me check a complaint reply against the evidence before team-lead review</b><br>
<sub>👤 Complaint specialist · Customer service (complaints)</sub><br>
Checks an escalated complaint reply and dispute scheme response against the evidence for a complaint specialist, before team-lead review, and drafts a sourced quality note.<br>
<sub>You get: 📝 Quality note</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/check-complaint-reply-against-evidence/movie.html"><b>Watch the movie</b></a> <sub>1:33</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-complaint-reply-against-evidence/check-complaint-reply-against-evidence.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-complaint-reply-against-evidence/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/check-complaint-reply-against-evidence/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/check-complaint-reply-against-evidence">Details</a>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

<p align="right"><sub><a href="#browse-by-industry">↑ All industries</a></sub></p>

<a name="construction-and-real-estate"></a>

### 🏗️ Engineering, construction and real estate

<sub>7 skills · Tendering and commercial control lead, where one issue caught early matters most.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-profit-early-warning/movie.html"><img src="skills/prepare-profit-early-warning/poster.png" width="400" alt="Play the movie: Help me catch profit risks early on my projects"></a><br>
<b>Help me catch profit risks early on my projects</b><br>
<sub>👤 Project commercial manager · Project commercial management</sub><br>
Prepares the monthly profit early-warning report for a project commercial manager.<br>
<sub>You get: 📊 Early-warning workbook · 📝 Profit early-warning report</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-profit-early-warning/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-profit-early-warning/prepare-profit-early-warning.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-profit-early-warning/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-profit-early-warning/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-profit-early-warning">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/bills-of-quantities-pricing-readiness/movie.html"><img src="skills/bills-of-quantities-pricing-readiness/poster.png" width="400" alt="Play the movie: Help me get bills of quantities ready for pricing"></a><br>
<b>Help me get bills of quantities ready for pricing</b><br>
<sub>👤 Quantity surveyor · Commercial and estimating</sub><br>
Gets a client's bill of quantities ready for pricing for a quantity surveyor.<br>
<sub>You get: 📊 Structured BoQ ready for pricing · 📝 Arithmetic and source defects list · 📝 Queries for the client (unsent) · 💬 Email</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/bills-of-quantities-pricing-readiness/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/bills-of-quantities-pricing-readiness/bills-of-quantities-pricing-readiness.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/bills-of-quantities-pricing-readiness/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/bills-of-quantities-pricing-readiness/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/bills-of-quantities-pricing-readiness">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/daily-exception-to-decision-brief/movie.html"><img src="skills/daily-exception-to-decision-brief/poster.png" width="400" alt="Play the movie: Help me turn today&#39;s exceptions into a decision brief"></a><br>
<b>Help me turn today's exceptions into a decision brief</b><br>
<sub>👤 Business unit leader and chief of staff · Executive office</sub><br>
Turns this morning's exceptions into a decision brief for a chief executive or business unit leader.<br>
<sub>You get: 📝 Daily brief with decisions needed · 📊 Action tracker · 📝 Follow-up drafts (unsent)</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/daily-exception-to-decision-brief/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/daily-exception-to-decision-brief/daily-exception-to-decision-brief.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/daily-exception-to-decision-brief/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/daily-exception-to-decision-brief/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/daily-exception-to-decision-brief">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-month-end-chargebacks/movie.html"><img src="skills/prepare-month-end-chargebacks/poster.png" width="400" alt="Play the movie: Help me with my month-end chargebacks and close"></a><br>
<b>Help me with my month-end chargebacks and close</b><br>
<sub>👤 Property and project accountant · Finance (accounting)</sub><br>
Prepares the month-end chargebacks and close for a property and project accountant.<br>
<sub>You get: 📊 Chargeback journals draft · 📝 Errors and exceptions list · 📝 Close commentary</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-month-end-chargebacks/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-end-chargebacks/prepare-month-end-chargebacks.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-end-chargebacks/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-month-end-chargebacks/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-month-end-chargebacks">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/tender-clarifications-and-bid-leveling/movie.html"><img src="skills/tender-clarifications-and-bid-leveling/poster.png" width="400" alt="Play the movie: Help me with tender clarifications and bid leveling"></a><br>
<b>Help me with tender clarifications and bid leveling</b><br>
<sub>👤 Estimator and bid manager · Preconstruction and bids</sub><br>
Levels the subcontract bids for one tender package for an estimator and bid manager at a main contractor.<br>
<sub>You get: 📝 RFI and clarification drafts (unsent) · 📊 Bid leveling table with sources · 📝 Compliance gaps</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/tender-clarifications-and-bid-leveling/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/tender-clarifications-and-bid-leveling/tender-clarifications-and-bid-leveling.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/tender-clarifications-and-bid-leveling/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/tender-clarifications-and-bid-leveling/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/tender-clarifications-and-bid-leveling">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-site-incident-escalation/movie.html"><img src="skills/prepare-site-incident-escalation/poster.png" width="400" alt="Play the movie: Help me prepare the escalation for a confirmed site incident"></a><br>
<b>Help me prepare the escalation for a confirmed site incident</b><br>
<sub>👤 Site safety manager · Risk and compliance (health and safety)</sub><br>
Prepares the escalation brief for a site safety manager once an incident is confirmed: who must be told at each level, by when, and a message for each, from the approved matrix and role directory.<br>
<sub>You get: 📝 Escalation brief</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-site-incident-escalation/movie.html"><b>Watch the movie</b></a> <sub>1:32</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-site-incident-escalation/prepare-site-incident-escalation.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-site-incident-escalation/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-site-incident-escalation/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-site-incident-escalation">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/incident-reports-into-register-entries/movie.html"><img src="skills/incident-reports-into-register-entries/poster.png" width="400" alt="Play the movie: Help me turn this week&#39;s incident reports into register entries"></a><br>
<b>Help me turn this week's incident reports into register entries</b><br>
<sub>👤 Site safety coordinator · Health and safety (risk and compliance)</sub><br>
Turns the week's captured site incident reports into draft register entries, with severity, clocks and questions for site teams, for a site safety coordinator.<br>
<sub>You get: 📊 Draft incident register · 💬 Email to the safety manager</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/incident-reports-into-register-entries/movie.html"><b>Watch the movie</b></a> <sub>1:35</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/incident-reports-into-register-entries/incident-reports-into-register-entries.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/incident-reports-into-register-entries/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/incident-reports-into-register-entries/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/incident-reports-into-register-entries">Details</a>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

<p align="right"><sub><a href="#browse-by-industry">↑ All industries</a></sub></p>

<a name="healthcare"></a>

### 🩺 Healthcare and life sciences

<sub>6 skills · Finance, claims and proposals lead, inside strict rules for protected data.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-month-close-variance-packet/movie.html"><img src="skills/prepare-month-close-variance-packet/poster.png" width="400" alt="Play the movie: Help me build my month-close variance packet"></a><br>
<b>Help me build my month-close variance packet</b><br>
<sub>👤 Health plan FP&amp;A and MLR analyst · Finance (FP&amp;A)</sub><br>
Builds the month-close variance packet for a health plan FP&amp;A and MLR analyst.<br>
<sub>You get: 📊 Material items list · 📝 Variance packet with commentary and sources · 📊 Questions for business owners</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-month-close-variance-packet/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-close-variance-packet/prepare-month-close-variance-packet.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-close-variance-packet/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-month-close-variance-packet/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-month-close-variance-packet">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/build-opportunity-radar/movie.html"><img src="skills/build-opportunity-radar/poster.png" width="400" alt="Play the movie: Help me build my pipeline opportunity radar"></a><br>
<b>Help me build my pipeline opportunity radar</b><br>
<sub>👤 Business development manager · Business development</sub><br>
Builds the monthly pipeline opportunity radar for the business development team of a contract research organisation.<br>
<sub>You get: 📊 Opportunity radar with scoring and sources · 📝 CRM update drafts and outreach priorities</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/build-opportunity-radar/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-opportunity-radar/build-opportunity-radar.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-opportunity-radar/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/build-opportunity-radar/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/build-opportunity-radar">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/follow-up-claim-exceptions/movie.html"><img src="skills/follow-up-claim-exceptions/poster.png" width="400" alt="Play the movie: Help me follow up on claims exceptions"></a><br>
<b>Help me follow up on claims exceptions</b><br>
<sub>👤 Claims examiner · Claims operations</sub><br>
Works through the pended claims queue for a health insurance claims examiner, oldest claim first.<br>
<sub>You get: 📊 Exceptions report · 📝 Case summary and next action · 📊 Correspondence drafts (unsent)</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/follow-up-claim-exceptions/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/follow-up-claim-exceptions/follow-up-claim-exceptions.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/follow-up-claim-exceptions/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/follow-up-claim-exceptions/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/follow-up-claim-exceptions">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-tech-transfer-proposal/movie.html"><img src="skills/prepare-tech-transfer-proposal/poster.png" width="400" alt="Play the movie: Help me put together a technology-transfer proposal pack"></a><br>
<b>Help me put together a technology-transfer proposal pack</b><br>
<sub>👤 CDMO business development scientist · Business development</sub><br>
Prepares the technology-transfer proposal pack for a CDMO business development scientist answering a client's request for proposal.<br>
<sub>You get: 📝 Proposal pack draft with sources · 📊 Risk and omission checklist · 📝 Questions for the client (unsent)</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-tech-transfer-proposal/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-tech-transfer-proposal/prepare-tech-transfer-proposal.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-tech-transfer-proposal/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-tech-transfer-proposal/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-tech-transfer-proposal">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/hr-system-change-impact-and-design-pack/movie.html"><img src="skills/hr-system-change-impact-and-design-pack/poster.png" width="400" alt="Play the movie: Help me with HR system change intake and release checks"></a><br>
<b>Help me with HR system change intake and release checks</b><br>
<sub>👤 HR systems analyst · HR systems (People, legal and IT)</sub><br>
Prepares the design review pack for one HR system change request for an in-house HR systems analyst.<br>
<sub>You get: 📝 Change impact assessment · 📊 Test checklist and evidence log · 📊 Release note draft</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/hr-system-change-impact-and-design-pack/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/hr-system-change-impact-and-design-pack/hr-system-change-impact-and-design-pack.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/hr-system-change-impact-and-design-pack/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/hr-system-change-impact-and-design-pack/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/hr-system-change-impact-and-design-pack">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/triage-high-cost-claimants/movie.html"><img src="skills/triage-high-cost-claimants/poster.png" width="400" alt="Play the movie: Help me triage an employer&#39;s high-cost claimants"></a><br>
<b>Help me triage an employer's high-cost claimants</b><br>
<sub>👤 Clinical consultant · Clinical care management</sub><br>
Prepares one employer group's high-cost claimant review for a clinical consultant: a scored shortlist with approved pathways and blank decisions, and an aggregate employer findings draft.<br>
<sub>You get: 📊 Proposed shortlist · 📝 Employer findings draft</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/triage-high-cost-claimants/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/triage-high-cost-claimants/triage-high-cost-claimants.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/triage-high-cost-claimants/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/triage-high-cost-claimants/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/triage-high-cost-claimants">Details</a>
</td>
</tr>
</table>

<p align="right"><sub><a href="#browse-by-industry">↑ All industries</a></sub></p>

<a name="retail-and-consumer"></a>

### 🛍️ Retail, consumer and hospitality

<sub>6 skills · Business reviews and customer care lead, from monthly reviews to complex cases.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-campaign-insight-pack/movie.html"><img src="skills/prepare-campaign-insight-pack/poster.png" width="400" alt="Play the movie: Help me build my weekly campaign and loyalty insight pack"></a><br>
<b>Help me build my weekly campaign and loyalty insight pack</b><br>
<sub>👤 Loyalty and marketing insight analyst · Marketing and loyalty</sub><br>
Prepares the weekly campaign and loyalty insight pack for a loyalty and marketing insight analyst.<br>
<sub>You get: 📊 Insight pack workbook · 📝 Weekly insight pack</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-campaign-insight-pack/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-campaign-insight-pack/prepare-campaign-insight-pack.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-campaign-insight-pack/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-campaign-insight-pack/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-campaign-insight-pack">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/complex-case-and-escalation-handling/movie.html"><img src="skills/complex-case-and-escalation-handling/poster.png" width="400" alt="Play the movie: Help me handle complex cases and escalations"></a><br>
<b>Help me handle complex cases and escalations</b><br>
<sub>👤 Client service advisor (luxury) · Client service</sub><br>
Prepares the fact pack for one complex or escalated client case for a client service advisor at a luxury house.<br>
<sub>You get: 📊 Escalation fact pack workbook · 📝 Case summary and resolution options</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/complex-case-and-escalation-handling/movie.html"><b>Watch the movie</b></a> <sub>1:35</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/complex-case-and-escalation-handling/complex-case-and-escalation-handling.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/complex-case-and-escalation-handling/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/complex-case-and-escalation-handling/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/complex-case-and-escalation-handling">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/monthly-business-review-briefing/movie.html"><img src="skills/monthly-business-review-briefing/poster.png" width="400" alt="Play the movie: Help me prepare my monthly business review briefing"></a><br>
<b>Help me prepare my monthly business review briefing</b><br>
<sub>👤 Regional CFO and finance chief of staff · Finance (FP&amp;A)</sub><br>
Prepares the monthly business review (MBR) briefing for a regional CFO's finance chief of staff.<br>
<sub>You get: 📝 One-page MBR briefing · 📊 Material driver and exception summary · 📊 Challenge questions and decision points</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/monthly-business-review-briefing/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/monthly-business-review-briefing/monthly-business-review-briefing.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/monthly-business-review-briefing/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/monthly-business-review-briefing/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/monthly-business-review-briefing">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/review-supplier-cost-increase/movie.html"><img src="skills/review-supplier-cost-increase/poster.png" width="400" alt="Play the movie: Help me review a supplier cost increase against our contract and category margins"></a><br>
<b>Help me review a supplier cost increase against our contract and category margins</b><br>
<sub>👤 Category manager and buyer · Merchandising and buying</sub><br>
Reviews a supplier's cost increase request for a retail category manager and buyer.<br>
<sub>You get: 📊 Cost increase check · 📝 Cost increase check and negotiation brief</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/review-supplier-cost-increase/movie.html"><b>Watch the movie</b></a> <sub>1:39</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/review-supplier-cost-increase/review-supplier-cost-increase.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/review-supplier-cost-increase/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/review-supplier-cost-increase/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/review-supplier-cost-increase">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/weekly-property-performance-review/movie.html"><img src="skills/weekly-property-performance-review/poster.png" width="400" alt="Play the movie: Help me with my weekly property performance review"></a><br>
<b>Help me with my weekly property performance review</b><br>
<sub>👤 Hotel general manager · Hotel operations</sub><br>
Prepares the weekly property performance review for a hotel general manager.<br>
<sub>You get: 📝 Weekly property review · 📊 Cost exceptions at constant activity</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/weekly-property-performance-review/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/weekly-property-performance-review/weekly-property-performance-review.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/weekly-property-performance-review/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/weekly-property-performance-review/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/weekly-property-performance-review">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-launch-council-pre-read/movie.html"><img src="skills/prepare-launch-council-pre-read/poster.png" width="400" alt="Play the movie: Help me prepare the launch council pre-read for a date change"></a><br>
<b>Help me prepare the launch council pre-read for a date change</b><br>
<sub>👤 Range launch manager · Marketing (range launch planning)</sub><br>
Prepares the launch council pre-read and the follow-up email for a range launch manager when an approved launch date moves.<br>
<sub>You get: 📝 Council pre-read · 💬 Follow-up email</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-launch-council-pre-read/movie.html"><b>Watch the movie</b></a> <sub>1:33</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-launch-council-pre-read/prepare-launch-council-pre-read.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-launch-council-pre-read/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-launch-council-pre-read/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-launch-council-pre-read">Details</a>
</td>
</tr>
</table>

<p align="right"><sub><a href="#browse-by-industry">↑ All industries</a></sub></p>

<a name="insurance"></a>

### ☂️ Insurance

<sub>5 skills · Regulatory change, renewals and client reviews lead, with executive briefs close behind.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/regulatory-change-impact-assessment/movie.html"><img src="skills/regulatory-change-impact-assessment/poster.png" width="400" alt="Play the movie: Help me assess the impact of a regulatory change"></a><br>
<b>Help me assess the impact of a regulatory change</b><br>
<sub>👤 Regulatory change lead · Risk and compliance (Compliance)</sub><br>
Prepares the source-traced impact assessment of a new or changed regulation for a regulatory change lead.<br>
<sub>You get: 📊 Impact assessment workbook · 📝 Committee paper</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/regulatory-change-impact-assessment/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/regulatory-change-impact-assessment/regulatory-change-impact-assessment.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/regulatory-change-impact-assessment/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/regulatory-change-impact-assessment/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/regulatory-change-impact-assessment">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-people-insight-pack/movie.html"><img src="skills/prepare-people-insight-pack/poster.png" width="400" alt="Play the movie: Help me build my monthly people insight pack for business leaders"></a><br>
<b>Help me build my monthly people insight pack for business leaders</b><br>
<sub>👤 HR business partner · Human resources (People, legal and IT)</sub><br>
Prepares the monthly people insight pack for an HR business partner.<br>
<sub>You get: 📊 Regretted-attrition risk list · 📝 Monthly people pack per business unit · 📊 Actions for the leader</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-people-insight-pack/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-people-insight-pack/prepare-people-insight-pack.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-people-insight-pack/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-people-insight-pack/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-people-insight-pack">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-client-review/movie.html"><img src="skills/prepare-client-review/poster.png" width="400" alt="Play the movie: Help me prepare for my client reviews"></a><br>
<b>Help me prepare for my client reviews</b><br>
<sub>👤 Agency leader and financial planner · Distribution and sales</sub><br>
Prepares a client review for an insurance agency leader or financial planner.<br>
<sub>You get: 📝 Client review brief with sources · 📊 Needs and gaps summary · 📊 Follow-up drafts (unsent)</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-client-review/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-client-review/prepare-client-review.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-client-review/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-client-review/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-client-review">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/policy-renewal-pack/movie.html"><img src="skills/policy-renewal-pack/poster.png" width="400" alt="Play the movie: Help me put together my policy renewal pack"></a><br>
<b>Help me put together my policy renewal pack</b><br>
<sub>👤 Renewals specialist · Risk and compliance (Underwriting)</sub><br>
Prepares the renewal pack for a commercial insurance renewal, for a renewals specialist.<br>
<sub>You get: 📊 Renewal workbook · 📝 Renewal pack with changes highlighted</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/policy-renewal-pack/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/policy-renewal-pack/policy-renewal-pack.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/policy-renewal-pack/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/policy-renewal-pack/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/policy-renewal-pack">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-weekly-executive-brief/movie.html"><img src="skills/prepare-weekly-executive-brief/poster.png" width="400" alt="Play the movie: Help me with my weekly executive brief and decision log"></a><br>
<b>Help me with my weekly executive brief and decision log</b><br>
<sub>👤 Executive and chief of staff · Executive office and governance</sub><br>
Prepares the one-page weekly executive brief and updates the decision log for an executive or chief of staff.<br>
<sub>You get: 📝 One-page weekly brief · 📊 Decision log with owners and dates · 💬 Questions to challenge</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-weekly-executive-brief/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-weekly-executive-brief/prepare-weekly-executive-brief.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-weekly-executive-brief/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-weekly-executive-brief/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-weekly-executive-brief">Details</a>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

<p align="right"><sub><a href="#browse-by-industry">↑ All industries</a></sub></p>

<a name="technology"></a>

### 💻 Technology and IT services

<sub>5 skills · Revenue and billing assurance carry the largest value, followed by account alignment.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/offering-and-pipeline-alignment/movie.html"><img src="skills/offering-and-pipeline-alignment/poster.png" width="400" alt="Play the movie: Help me align our offerings with the demand in our account pipeline"></a><br>
<b>Help me align our offerings with the demand in our account pipeline</b><br>
<sub>👤 Client account lead and practice lead · Sales and practice management</sub><br>
Prepares the quarterly practice-to-pipeline alignment review for a client account lead and practice lead.<br>
<sub>You get: 📊 Alignment workbook · 📝 Practice-to-pipeline alignment report</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/offering-and-pipeline-alignment/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/offering-and-pipeline-alignment/offering-and-pipeline-alignment.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/offering-and-pipeline-alignment/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/offering-and-pipeline-alignment/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/offering-and-pipeline-alignment">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/design-to-specification-check/movie.html"><img src="skills/design-to-specification-check/poster.png" width="400" alt="Play the movie: Help me check that a change&#39;s design matches its specification"></a><br>
<b>Help me check that a change's design matches its specification</b><br>
<sub>👤 Delivery and solution architect · Delivery</sub><br>
Reviews whether a change's design and configuration match its specification and the rules it must follow, for a delivery and solution architect at a client's design stage gate.<br>
<sub>You get: 📝 Alignment review with gaps and sources · 📊 Questions for the client (unsent) · 📊 Change impact list</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/design-to-specification-check/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/design-to-specification-check/design-to-specification-check.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/design-to-specification-check/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/design-to-specification-check/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/design-to-specification-check">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-assurance/movie.html"><img src="skills/contract-to-billing-assurance/poster.png" width="400" alt="Play the movie: Help me make sure contracts are billed correctly"></a><br>
<b>Help me make sure contracts are billed correctly</b><br>
<sub>👤 Billing operations analyst · Finance (revenue operations)</sub><br>
Checks that new contracts will be billed as signed, for a billing operations analyst at a technology company.<br>
<sub>You get: 📊 Billing gaps and adjustments workbook · 📝 Contract-to-billing exceptions with sources</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-assurance/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-assurance/contract-to-billing-assurance.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-assurance/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-assurance/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/contract-to-billing-assurance">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/quarterly-balance-sheet-and-pnl-flux-review/movie.html"><img src="skills/quarterly-balance-sheet-and-pnl-flux-review/poster.png" width="400" alt="Play the movie: Help me with my quarterly balance sheet and P&amp;L flux review"></a><br>
<b>Help me with my quarterly balance sheet and P&amp;L flux review</b><br>
<sub>👤 Revenue and general ledger accountant · Finance (accounting)</sub><br>
Builds the quarterly balance sheet and income statement flux for a revenue and general ledger accountant.<br>
<sub>You get: 📝 Flux analysis with explanations and sources · 📊 Significant items list · 📝 Audit request responses</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/quarterly-balance-sheet-and-pnl-flux-review/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/quarterly-balance-sheet-and-pnl-flux-review/quarterly-balance-sheet-and-pnl-flux-review.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/quarterly-balance-sheet-and-pnl-flux-review/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/quarterly-balance-sheet-and-pnl-flux-review/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/quarterly-balance-sheet-and-pnl-flux-review">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/log-customer-emails-and-meetings-to-the-right-opportunity/movie.html"><img src="skills/log-customer-emails-and-meetings-to-the-right-opportunity/poster.png" width="400" alt="Play the movie: Help me log my customer emails and meetings to the right opportunity"></a><br>
<b>Help me log my customer emails and meetings to the right opportunity</b><br>
<sub>👤 Account manager · Sales (account management)</sub><br>
Prepares the CRM to-log list for an account manager: customer email, chats and meetings screened for restricted topics, matched to open opportunities and drafted with the customer's own words.<br>
<sub>You get: 📊 To-log list</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/log-customer-emails-and-meetings-to-the-right-opportunity/movie.html"><b>Watch the movie</b></a> <sub>1:34</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/log-customer-emails-and-meetings-to-the-right-opportunity/log-customer-emails-and-meetings-to-the-right-opportunity.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/log-customer-emails-and-meetings-to-the-right-opportunity/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/log-customer-emails-and-meetings-to-the-right-opportunity/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/log-customer-emails-and-meetings-to-the-right-opportunity">Details</a>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

<p align="right"><sub><a href="#browse-by-industry">↑ All industries</a></sub></p>

<a name="telecom-and-media"></a>

### 📡 Telecom, media and advertising

<sub>4 skills · Contract and billing leakage is the largest value line. Tenders follow.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/corporate-contract-analysis/movie.html"><img src="skills/corporate-contract-analysis/poster.png" width="400" alt="Play the movie: Help me analyze a corporate contract"></a><br>
<b>Help me analyze a corporate contract</b><br>
<sub>👤 Contract manager · Legal and commercial</sub><br>
Prepares one corporate contract's renewal pack for a contract manager.<br>
<sub>You get: 📝 Contract analysis with risks and sources · 📊 Revenue recovery list · 💬 Renewal brief</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/corporate-contract-analysis/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/corporate-contract-analysis/corporate-contract-analysis.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/corporate-contract-analysis/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/corporate-contract-analysis/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/corporate-contract-analysis">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-reconciliation/movie.html"><img src="skills/contract-to-billing-reconciliation/poster.png" width="400" alt="Play the movie: Help me reconcile contracts to billing"></a><br>
<b>Help me reconcile contracts to billing</b><br>
<sub>👤 Agency billing and finance analyst · Finance (billing)</sub><br>
Reconciles a month's client billing to the signed agreements for an agency billing and finance analyst.<br>
<sub>You get: 📊 Reconciliation workbook · 📝 Billing corrections for approval</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-reconciliation/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-reconciliation/contract-to-billing-reconciliation.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-reconciliation/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-reconciliation/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/contract-to-billing-reconciliation">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/enterprise-tender-response/movie.html"><img src="skills/enterprise-tender-response/poster.png" width="400" alt="Play the movie: Help me respond to an enterprise tender"></a><br>
<b>Help me respond to an enterprise tender</b><br>
<sub>👤 Enterprise bid manager · Enterprise sales and bids</sub><br>
Builds the requirements register and compliance matrix for an enterprise tender for an enterprise bid manager, then drafts the response from the approved bid library with a source under every answer and routes every gap to a named owner with a needed-by date.<br>
<sub>You get: 📊 Compliance matrix · 📝 Response draft with sources · 💬 Gaps and owners</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/enterprise-tender-response/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/enterprise-tender-response/enterprise-tender-response.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/enterprise-tender-response/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/enterprise-tender-response/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/enterprise-tender-response">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/map-launch-conflicts-after-a-release-date-moves/movie.html"><img src="skills/map-launch-conflicts-after-a-release-date-moves/poster.png" width="400" alt="Play the movie: Help me map launch conflicts after a release date moves"></a><br>
<b>Help me map launch conflicts after a release date moves</b><br>
<sub>👤 Product launch manager · Marketing (product launch)</sub><br>
Checks every team's launch milestones against an approved new launch date for a product launch manager, using only current evidence, and drafts a re-plan list and a request to the team owners.<br>
<sub>You get: 📊 Launch re-plan list · 💬 Request to team owners</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/map-launch-conflicts-after-a-release-date-moves/movie.html"><b>Watch the movie</b></a> <sub>1:34</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/map-launch-conflicts-after-a-release-date-moves/map-launch-conflicts-after-a-release-date-moves.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/map-launch-conflicts-after-a-release-date-moves/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/map-launch-conflicts-after-a-release-date-moves/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/map-launch-conflicts-after-a-release-date-moves">Details</a>
</td>
</tr>
</table>

<p align="right"><sub><a href="#browse-by-industry">↑ All industries</a></sub></p>

<a name="professional-services"></a>

### 💼 Professional services

<sub>3 skills · Busy-season capacity is the constraint. Complete review packs release it.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/tax-review-pack/movie.html"><img src="skills/tax-review-pack/poster.png" width="400" alt="Play the movie: Help me put together my tax review pack"></a><br>
<b>Help me put together my tax review pack</b><br>
<sub>👤 Tax senior · Finance (Tax)</sub><br>
Puts together the manager-ready review pack for one client tax engagement.<br>
<sub>You get: 📝 Review pack with evidence per line · 📊 Missing evidence list · 📝 Client request drafts (unsent)</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/tax-review-pack/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/tax-review-pack/tax-review-pack.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/tax-review-pack/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/tax-review-pack/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/tax-review-pack">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/sectoral-report-response-pack/movie.html"><img src="skills/sectoral-report-response-pack/poster.png" width="400" alt="Play the movie: Help me respond to a sectoral report"></a><br>
<b>Help me respond to a sectoral report</b><br>
<sub>👤 Engineering consultancy technical lead · Technical delivery</sub><br>
Prepares the response pack for a batch of authorities' sectoral reports on one planning procedure, for an engineering consultancy's technical lead.<br>
<sub>You get: 📊 Requirements compliance matrix with sources · 📝 Response draft · 💬 Gaps for the project team</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/sectoral-report-response-pack/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/sectoral-report-response-pack/sectoral-report-response-pack.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/sectoral-report-response-pack/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/sectoral-report-response-pack/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/sectoral-report-response-pack">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-audit-committee-pack/movie.html"><img src="skills/prepare-audit-committee-pack/poster.png" width="400" alt="Play the movie: Help me with my audit committee deliverables"></a><br>
<b>Help me with my audit committee deliverables</b><br>
<sub>👤 Audit senior · Finance (Audit)</sub><br>
Prepares the audit committee deliverables for an audit senior on a client's annual compliance review.<br>
<sub>You get: 📝 Audit committee pack draft with sources · 📊 Review notes list · 💬 Open items for the client</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-audit-committee-pack/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-audit-committee-pack/prepare-audit-committee-pack.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-audit-committee-pack/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-audit-committee-pack/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-audit-committee-pack">Details</a>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

<p align="right"><sub><a href="#browse-by-industry">↑ All industries</a></sub></p>

<a name="trading-and-conglomerates"></a>

### 🚢 Trading houses and conglomerates

<sub>3 skills · Claims deadlines and the CEO’s commitments span many businesses.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/decision-commitment-register/movie.html"><img src="skills/decision-commitment-register/poster.png" width="400" alt="Play the movie: Help me track CEO commitments and our operating rhythm"></a><br>
<b>Help me track CEO commitments and our operating rhythm</b><br>
<sub>👤 Chief of staff · Executive office and governance</sub><br>
Keeps the register of the Group CEO's decisions and commitments for a chief of staff.<br>
<sub>You get: 📝 Weekly commitments brief · 📊 Decisions due and owners · 📝 Follow-up drafts (unsent)</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/decision-commitment-register/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/decision-commitment-register/decision-commitment-register.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/decision-commitment-register/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/decision-commitment-register/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/decision-commitment-register">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/trade-claim-pack/movie.html"><img src="skills/trade-claim-pack/poster.png" width="400" alt="Play the movie: Help me with trade claims notification and recovery"></a><br>
<b>Help me with trade claims notification and recovery</b><br>
<sub>👤 Trade operations and claims officer · Trade operations</sub><br>
Builds the claim pack for a trade operations and claims officer when goods arrive damaged, short or not to specification, and watches every open claim in the register.<br>
<sub>You get: 📊 Evidence checklist and claim workbook · 📝 Claim pack and notices</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/trade-claim-pack/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/trade-claim-pack/trade-claim-pack.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/trade-claim-pack/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/trade-claim-pack/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/trade-claim-pack">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/screen-inbound-investment-opportunities/movie.html"><img src="skills/screen-inbound-investment-opportunities/poster.png" width="400" alt="Play the movie: Help me screen inbound investment opportunities against our criteria"></a><br>
<b>Help me screen inbound investment opportunities against our criteria</b><br>
<sub>👤 Investment associate · Finance (corporate investments)</sub><br>
Screens a batch of inbound investment opportunities against the approved criteria, exclusions and country ownership rules for an investment associate, and drafts the adviser and counsel questions.<br>
<sub>You get: 📊 Screening workbook · 📝 Adviser and counsel questions</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/screen-inbound-investment-opportunities/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/screen-inbound-investment-opportunities/screen-inbound-investment-opportunities.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/screen-inbound-investment-opportunities/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/screen-inbound-investment-opportunities/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/screen-inbound-investment-opportunities">Details</a>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

<p align="right"><sub><a href="#browse-by-industry">↑ All industries</a></sub></p>

<a name="public-sector"></a>

### 🏛️ Public sector

<sub>3 skills · Briefings and bill analyses run to fixed calendars, with every statement sourced.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-decision-briefing-pack/movie.html"><img src="skills/prepare-decision-briefing-pack/poster.png" width="400" alt="Play the movie: Help me build a decision briefing pack"></a><br>
<b>Help me build a decision briefing pack</b><br>
<sub>👤 Ministerial and board briefing officer · Ministerial and board office</sub><br>
Prepares a decision briefing pack in the house template for a ministerial or board briefing officer.<br>
<sub>You get: 📝 Briefing pack in the house template · 📊 Decision options and open questions</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-decision-briefing-pack/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-decision-briefing-pack/prepare-decision-briefing-pack.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-decision-briefing-pack/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-decision-briefing-pack/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-decision-briefing-pack">Details</a>
</td>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-bill-fiscal-impact-brief/movie.html"><img src="skills/prepare-bill-fiscal-impact-brief/poster.png" width="400" alt="Play the movie: Help me write a bill and fiscal impact brief"></a><br>
<b>Help me write a bill and fiscal impact brief</b><br>
<sub>👤 Legislative and fiscal analyst · Policy and government relations</sub><br>
Prepares the impact brief and fiscal estimate on a bill for a legislative and fiscal analyst at a council or public body, when the bill is filed or amended.<br>
<sub>You get: 📝 Impact brief with sources · 📊 Fiscal estimate workings · 📊 Questions for the policy team</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-bill-fiscal-impact-brief/movie.html"><b>Watch the movie</b></a> <sub>1:36</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-bill-fiscal-impact-brief/prepare-bill-fiscal-impact-brief.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-bill-fiscal-impact-brief/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-bill-fiscal-impact-brief/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-bill-fiscal-impact-brief">Details</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-tax-appeal-statement-of-case/movie.html"><img src="skills/prepare-tax-appeal-statement-of-case/poster.png" width="400" alt="Play the movie: Help me prepare the statement of case for a tax appeal"></a><br>
<b>Help me prepare the statement of case for a tax appeal</b><br>
<sub>👤 Tax appeal lawyer · Legal (in-house legal team)</sub><br>
Prepares the draft statement of case for a tax appeal for a tax appeal lawyer at a tax authority, with the deadline checked, a sourced timeline, every appeal point mapped to evidence and every paragraph cited.<br>
<sub>You get: 📝 Draft statement of case · 📊 Case working file</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-tax-appeal-statement-of-case/movie.html"><b>Watch the movie</b></a> <sub>1:38</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-tax-appeal-statement-of-case/prepare-tax-appeal-statement-of-case.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-tax-appeal-statement-of-case/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-tax-appeal-statement-of-case/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-tax-appeal-statement-of-case">Details</a>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

<p align="right"><sub><a href="#browse-by-industry">↑ All industries</a></sub></p>

<a name="transport-and-logistics"></a>

### 🚚 Transportation and logistics

<sub>1 skill · Exception handling runs on mail at very large scale.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://scadam.github.io/cowork-scenario-library/skills/handle-shipment-exceptions/movie.html"><img src="skills/handle-shipment-exceptions/poster.png" width="400" alt="Play the movie: Help me work through my shipment exception inbox"></a><br>
<b>Help me work through my shipment exception inbox</b><br>
<sub>👤 Customer operations representative · Customer operations</sub><br>
Works through a freight forwarder's shared shipment exception inbox for a customer operations representative.<br>
<sub>You get: 📊 Escalation list · 📝 Exception summary and next action · 📝 Reply drafts (unsent)</sub><br>
▶ <a href="https://scadam.github.io/cowork-scenario-library/skills/handle-shipment-exceptions/movie.html"><b>Watch the movie</b></a> <sub>1:37</sub> · ⬇ <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/handle-shipment-exceptions/handle-shipment-exceptions.zip">Download the skill</a> · 🗂 <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/handle-shipment-exceptions/sample-files.zip">Sample files</a> · 📄 <a href="https://scadam.github.io/cowork-scenario-library/skills/handle-shipment-exceptions/what-cowork-did.html">What Cowork did</a> · 📘 <a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/handle-shipment-exceptions">Details</a>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

<p align="right"><sub><a href="#browse-by-industry">↑ All industries</a></sub></p>

## Browse by function

Every skill also belongs to one of 8 business functions. Choose a title for its details, or ▶ to play its movie.

<table>
<tr><th>Function</th><th>Skill</th><th>Industry</th><th>Who it is for</th><th>Links</th></tr>
<tr><td rowspan="13" valign="top">🧮&nbsp;<b>Finance</b><br><sub>13 skills</sub></td><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-cash-forecast-scenarios">Help me build my cash forecast with base, low and high price scenarios</a></td><td>⚡&nbsp;Energy and utilities</td><td>FP&amp;A and treasury analyst</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-cash-forecast-scenarios/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-cash-forecast-scenarios/prepare-cash-forecast-scenarios.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-month-close-variance-packet">Help me build my month-close variance packet</a></td><td>🩺&nbsp;Healthcare and life sciences</td><td>Health plan FP&amp;A and MLR analyst</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-month-close-variance-packet/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-close-variance-packet/prepare-month-close-variance-packet.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/draft-first-look-investment-committee-paper">Help me draft a first-look investment committee paper</a></td><td>🏦&nbsp;Financial services</td><td>Investment associate</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/draft-first-look-investment-committee-paper/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/draft-first-look-investment-committee-paper/draft-first-look-investment-committee-paper.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/contract-to-billing-assurance">Help me make sure contracts are billed correctly</a></td><td>💻&nbsp;Technology and IT services</td><td>Billing operations analyst</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-assurance/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-assurance/contract-to-billing-assurance.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/monthly-business-review-briefing">Help me prepare my monthly business review briefing</a></td><td>🛍️&nbsp;Retail, consumer and hospitality</td><td>Regional CFO and finance chief of staff</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/monthly-business-review-briefing/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/monthly-business-review-briefing/monthly-business-review-briefing.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/tax-review-pack">Help me put together my tax review pack</a></td><td>💼&nbsp;Professional services</td><td>Tax senior</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/tax-review-pack/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/tax-review-pack/tax-review-pack.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/contract-to-billing-reconciliation">Help me reconcile contracts to billing</a></td><td>📡&nbsp;Telecom, media and advertising</td><td>Agency billing and finance analyst</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/contract-to-billing-reconciliation/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/contract-to-billing-reconciliation/contract-to-billing-reconciliation.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/screen-inbound-investment-opportunities">Help me screen inbound investment opportunities against our criteria</a></td><td>🚢&nbsp;Trading houses and conglomerates</td><td>Investment associate</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/screen-inbound-investment-opportunities/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/screen-inbound-investment-opportunities/screen-inbound-investment-opportunities.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-audit-committee-pack">Help me with my audit committee deliverables</a></td><td>💼&nbsp;Professional services</td><td>Audit senior</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-audit-committee-pack/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-audit-committee-pack/prepare-audit-committee-pack.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-month-end-chargebacks">Help me with my month-end chargebacks and close</a></td><td>🏗️&nbsp;Engineering, construction and real estate</td><td>Property and project accountant</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-month-end-chargebacks/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-month-end-chargebacks/prepare-month-end-chargebacks.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/monthly-group-finance-and-planning-review-pack">Help me with my monthly group finance and planning review pack</a></td><td>🏭&nbsp;Manufacturing</td><td>FP&amp;A manager</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/monthly-group-finance-and-planning-review-pack/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/monthly-group-finance-and-planning-review-pack/monthly-group-finance-and-planning-review-pack.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/quarterly-balance-sheet-and-pnl-flux-review">Help me with my quarterly balance sheet and P&amp;L flux review</a></td><td>💻&nbsp;Technology and IT services</td><td>Revenue and general ledger accountant</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/quarterly-balance-sheet-and-pnl-flux-review/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/quarterly-balance-sheet-and-pnl-flux-review/quarterly-balance-sheet-and-pnl-flux-review.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-monthly-pnl-variance">Help me write my monthly P&amp;L variance commentary</a></td><td>🏦&nbsp;Financial services</td><td>FP&amp;A analyst</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-monthly-pnl-variance/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-monthly-pnl-variance/prepare-monthly-pnl-variance.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td rowspan="18" valign="top">🤝&nbsp;<b>Sales and marketing</b><br><sub>18 skills</sub></td><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/offering-and-pipeline-alignment">Help me align our offerings with the demand in our account pipeline</a></td><td>💻&nbsp;Technology and IT services</td><td>Client account lead and practice lead</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/offering-and-pipeline-alignment/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/offering-and-pipeline-alignment/offering-and-pipeline-alignment.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/build-opportunity-radar">Help me build my pipeline opportunity radar</a></td><td>🩺&nbsp;Healthcare and life sciences</td><td>Business development manager</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/build-opportunity-radar/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-opportunity-radar/build-opportunity-radar.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/rfq-response-pack">Help me build my RFQ response pack</a></td><td>🏭&nbsp;Manufacturing</td><td>Quotation and application engineer</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/rfq-response-pack/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/rfq-response-pack/rfq-response-pack.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-campaign-insight-pack">Help me build my weekly campaign and loyalty insight pack</a></td><td>🛍️&nbsp;Retail, consumer and hospitality</td><td>Loyalty and marketing insight analyst</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-campaign-insight-pack/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-campaign-insight-pack/prepare-campaign-insight-pack.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/draft-client-term-sheet-from-agreed-terms">Help me draft a client term sheet from the agreed terms</a></td><td>🏦&nbsp;Financial services</td><td>Asset-based lending deal associate</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/draft-client-term-sheet-from-agreed-terms/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/draft-client-term-sheet-from-agreed-terms/draft-client-term-sheet-from-agreed-terms.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/bills-of-quantities-pricing-readiness">Help me get bills of quantities ready for pricing</a></td><td>🏗️&nbsp;Engineering, construction and real estate</td><td>Quantity surveyor</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/bills-of-quantities-pricing-readiness/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/bills-of-quantities-pricing-readiness/bills-of-quantities-pricing-readiness.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/log-customer-emails-and-meetings-to-the-right-opportunity">Help me log my customer emails and meetings to the right opportunity</a></td><td>💻&nbsp;Technology and IT services</td><td>Account manager</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/log-customer-emails-and-meetings-to-the-right-opportunity/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/log-customer-emails-and-meetings-to-the-right-opportunity/log-customer-emails-and-meetings-to-the-right-opportunity.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/map-launch-conflicts-after-a-release-date-moves">Help me map launch conflicts after a release date moves</a></td><td>📡&nbsp;Telecom, media and advertising</td><td>Product launch manager</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/map-launch-conflicts-after-a-release-date-moves/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/map-launch-conflicts-after-a-release-date-moves/map-launch-conflicts-after-a-release-date-moves.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/client-call-preparation-and-follow-up">Help me prepare for client calls and handle the follow-up</a></td><td>🏦&nbsp;Financial services</td><td>Relationship manager</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/client-call-preparation-and-follow-up/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/client-call-preparation-and-follow-up/client-call-preparation-and-follow-up.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-client-review">Help me prepare for my client reviews</a></td><td>☂️&nbsp;Insurance</td><td>Agency leader and financial planner</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-client-review/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-client-review/prepare-client-review.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/quarterly-business-review-pack">Help me prepare my quarterly business review pack</a></td><td>🏭&nbsp;Manufacturing</td><td>Key account manager</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/quarterly-business-review-pack/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/quarterly-business-review-pack/quarterly-business-review-pack.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-launch-council-pre-read">Help me prepare the launch council pre-read for a date change</a></td><td>🛍️&nbsp;Retail, consumer and hospitality</td><td>Range launch manager</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-launch-council-pre-read/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-launch-council-pre-read/prepare-launch-council-pre-read.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-tech-transfer-proposal">Help me put together a technology-transfer proposal pack</a></td><td>🩺&nbsp;Healthcare and life sciences</td><td>CDMO business development scientist</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-tech-transfer-proposal/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-tech-transfer-proposal/prepare-tech-transfer-proposal.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/at-risk-user-re-engagement">Help me re-engage at-risk users on our data platform</a></td><td>🏦&nbsp;Financial services</td><td>Customer success manager</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/at-risk-user-re-engagement/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/at-risk-user-re-engagement/at-risk-user-re-engagement.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/enterprise-tender-response">Help me respond to an enterprise tender</a></td><td>📡&nbsp;Telecom, media and advertising</td><td>Enterprise bid manager</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/enterprise-tender-response/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/enterprise-tender-response/enterprise-tender-response.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/treasury-tenders-and-due-diligence-questionnaires">Help me with my treasury tenders and due-diligence questionnaires</a></td><td>🏦&nbsp;Financial services</td><td>RFP and due-diligence specialist</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/treasury-tenders-and-due-diligence-questionnaires/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/treasury-tenders-and-due-diligence-questionnaires/treasury-tenders-and-due-diligence-questionnaires.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/tender-clarifications-and-bid-leveling">Help me with tender clarifications and bid leveling</a></td><td>🏗️&nbsp;Engineering, construction and real estate</td><td>Estimator and bid manager</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/tender-clarifications-and-bid-leveling/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/tender-clarifications-and-bid-leveling/tender-clarifications-and-bid-leveling.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/competitor-and-market-intelligence-brief">Help me write a competitor and market intelligence brief</a></td><td>⚡&nbsp;Energy and utilities</td><td>Strategy and market analyst</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/competitor-and-market-intelligence-brief/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/competitor-and-market-intelligence-brief/competitor-and-market-intelligence-brief.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td rowspan="9" valign="top">🛡️&nbsp;<b>Risk and compliance</b><br><sub>9 skills</sub></td><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/regulatory-change-impact-assessment">Help me assess the impact of a regulatory change</a></td><td>☂️&nbsp;Insurance</td><td>Regulatory change lead</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/regulatory-change-impact-assessment/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/regulatory-change-impact-assessment/regulatory-change-impact-assessment.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/draft-borrower-section-credit-rationale">Help me draft the borrower section of my credit rationale</a></td><td>🏦&nbsp;Financial services</td><td>Credit analyst</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/draft-borrower-section-credit-rationale/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/draft-borrower-section-credit-rationale/draft-borrower-section-credit-rationale.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/asset-based-lending-screening-memo-and-credit-pack">Help me prepare an asset-based lending screening memo and credit pack</a></td><td>🏦&nbsp;Financial services</td><td>Asset-based lending analyst</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/asset-based-lending-screening-memo-and-credit-pack/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/asset-based-lending-screening-memo-and-credit-pack/asset-based-lending-screening-memo-and-credit-pack.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-site-incident-escalation">Help me prepare the escalation for a confirmed site incident</a></td><td>🏗️&nbsp;Engineering, construction and real estate</td><td>Site safety manager</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-site-incident-escalation/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-site-incident-escalation/prepare-site-incident-escalation.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/policy-renewal-pack">Help me put together my policy renewal pack</a></td><td>☂️&nbsp;Insurance</td><td>Renewals specialist</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/policy-renewal-pack/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/policy-renewal-pack/policy-renewal-pack.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/kyc-refresh-and-due-diligence-file">Help me refresh KYC and build the client due-diligence file</a></td><td>🏦&nbsp;Financial services</td><td>KYC and AML analyst</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/kyc-refresh-and-due-diligence-file/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/kyc-refresh-and-due-diligence-file/kyc-refresh-and-due-diligence-file.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/incident-reports-into-register-entries">Help me turn this week's incident reports into register entries</a></td><td>🏗️&nbsp;Engineering, construction and real estate</td><td>Site safety coordinator</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/incident-reports-into-register-entries/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/incident-reports-into-register-entries/incident-reports-into-register-entries.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/approval-conditions-compliance-report">Help me with my approval conditions compliance report</a></td><td>🏭&nbsp;Manufacturing</td><td>Environmental approvals specialist (mining)</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/approval-conditions-compliance-report/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/approval-conditions-compliance-report/approval-conditions-compliance-report.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-credit-memo">Help me with my credit memo and underwriting package</a></td><td>🏦&nbsp;Financial services</td><td>Credit analyst</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-credit-memo/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-credit-memo/prepare-credit-memo.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td rowspan="15" valign="top">📥&nbsp;<b>Operations and customer service</b><br><sub>15 skills</sub></td><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/weekly-maintenance-spares-exception-brief">Help me build my weekly maintenance spares exception brief</a></td><td>🏭&nbsp;Manufacturing</td><td>Maintenance planner</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/weekly-maintenance-spares-exception-brief/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/weekly-maintenance-spares-exception-brief/weekly-maintenance-spares-exception-brief.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/build-escalated-complaint-case-file">Help me build the case file for an escalated complaint</a></td><td>⚡&nbsp;Energy and utilities</td><td>Complaint specialist</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/build-escalated-complaint-case-file/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/build-escalated-complaint-case-file/build-escalated-complaint-case-file.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/check-complaint-reply-against-evidence">Help me check a complaint reply against the evidence before team-lead review</a></td><td>⚡&nbsp;Energy and utilities</td><td>Complaint specialist</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/check-complaint-reply-against-evidence/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-complaint-reply-against-evidence/check-complaint-reply-against-evidence.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/check-interactions-and-draft-complaint-records">Help me check my interactions and draft complaint records</a></td><td>🏦&nbsp;Financial services</td><td>Contact centre adviser</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/check-interactions-and-draft-complaint-records/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-interactions-and-draft-complaint-records/check-interactions-and-draft-complaint-records.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/check-spares-readiness-before-schedule-lock">Help me check spares readiness before the schedule lock</a></td><td>🏭&nbsp;Manufacturing</td><td>Maintenance scheduler</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/check-spares-readiness-before-schedule-lock/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-spares-readiness-before-schedule-lock/check-spares-readiness-before-schedule-lock.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/design-to-specification-check">Help me check that a change's design matches its specification</a></td><td>💻&nbsp;Technology and IT services</td><td>Delivery and solution architect</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/design-to-specification-check/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/design-to-specification-check/design-to-specification-check.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/draft-reply-to-escalated-customer-complaint">Help me draft the reply to an escalated customer complaint</a></td><td>⚡&nbsp;Energy and utilities</td><td>Complaint specialist</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/draft-reply-to-escalated-customer-complaint/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/draft-reply-to-escalated-customer-complaint/draft-reply-to-escalated-customer-complaint.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/follow-up-claim-exceptions">Help me follow up on claims exceptions</a></td><td>🩺&nbsp;Healthcare and life sciences</td><td>Claims examiner</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/follow-up-claim-exceptions/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/follow-up-claim-exceptions/follow-up-claim-exceptions.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/complex-case-and-escalation-handling">Help me handle complex cases and escalations</a></td><td>🛍️&nbsp;Retail, consumer and hospitality</td><td>Client service advisor (luxury)</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/complex-case-and-escalation-handling/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/complex-case-and-escalation-handling/complex-case-and-escalation-handling.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/sectoral-report-response-pack">Help me respond to a sectoral report</a></td><td>💼&nbsp;Professional services</td><td>Engineering consultancy technical lead</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/sectoral-report-response-pack/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/sectoral-report-response-pack/sectoral-report-response-pack.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/triage-high-cost-claimants">Help me triage an employer's high-cost claimants</a></td><td>🩺&nbsp;Healthcare and life sciences</td><td>Clinical consultant</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/triage-high-cost-claimants/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/triage-high-cost-claimants/triage-high-cost-claimants.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/weekly-property-performance-review">Help me with my weekly property performance review</a></td><td>🛍️&nbsp;Retail, consumer and hospitality</td><td>Hotel general manager</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/weekly-property-performance-review/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/weekly-property-performance-review/weekly-property-performance-review.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/trade-claim-pack">Help me with trade claims notification and recovery</a></td><td>🚢&nbsp;Trading houses and conglomerates</td><td>Trade operations and claims officer</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/trade-claim-pack/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/trade-claim-pack/trade-claim-pack.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/handle-shipment-exceptions">Help me work through my shipment exception inbox</a></td><td>🚚&nbsp;Transportation and logistics</td><td>Customer operations representative</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/handle-shipment-exceptions/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/handle-shipment-exceptions/handle-shipment-exceptions.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/payment-investigations-queue">Help me work through today's payment investigations queue</a></td><td>🏦&nbsp;Financial services</td><td>Payments operations specialist</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/payment-investigations-queue/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/payment-investigations-queue/payment-investigations-queue.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td rowspan="6" valign="top">📐&nbsp;<b>Engineering and projects</b><br><sub>6 skills</sub></td><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-profit-early-warning">Help me catch profit risks early on my projects</a></td><td>🏗️&nbsp;Engineering, construction and real estate</td><td>Project commercial manager</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-profit-early-warning/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-profit-early-warning/prepare-profit-early-warning.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/back-check-pid-drawings">Help me check a new drawing and P&amp;ID revision against the last review</a></td><td>⚡&nbsp;Energy and utilities</td><td>Discipline engineer and document controller</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/back-check-pid-drawings/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/back-check-pid-drawings/back-check-pid-drawings.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/check-engineering-change">Help me check an engineering change and design review</a></td><td>🏭&nbsp;Manufacturing</td><td>Design and product engineer</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/check-engineering-change/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/check-engineering-change/check-engineering-change.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/supplier-corrective-action-8d">Help me drive a supplier corrective action (8D)</a></td><td>🏭&nbsp;Manufacturing</td><td>Supplier quality engineer</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/supplier-corrective-action-8d/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-corrective-action-8d/supplier-corrective-action-8d.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/schedule-and-milestone-early-warning">Help me spot schedule and milestone risks early</a></td><td>⚡&nbsp;Energy and utilities</td><td>Project controls planner</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/schedule-and-milestone-early-warning/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/schedule-and-milestone-early-warning/schedule-and-milestone-early-warning.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-program-status-report">Help me write my weekly program status report</a></td><td>🏭&nbsp;Manufacturing</td><td>Program and project manager</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-program-status-report/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-program-status-report/prepare-program-status-report.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td rowspan="5" valign="top">📦&nbsp;<b>Procurement and supply chain</b><br><sub>5 skills</sub></td><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/commercial-bid-evaluation">Help me evaluate commercial bids</a></td><td>⚡&nbsp;Energy and utilities</td><td>Tender and commercial evaluator</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/commercial-bid-evaluation/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/commercial-bid-evaluation/commercial-bid-evaluation.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/review-supplier-cost-increase">Help me review a supplier cost increase against our contract and category margins</a></td><td>🛍️&nbsp;Retail, consumer and hospitality</td><td>Category manager and buyer</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/review-supplier-cost-increase/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/review-supplier-cost-increase/review-supplier-cost-increase.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/review-supplier-price-change">Help me review a supplier price change</a></td><td>🏭&nbsp;Manufacturing</td><td>Buyer</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/review-supplier-price-change/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/review-supplier-price-change/review-supplier-price-change.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/supplier-onboarding-and-assurance-checks">Help me run supplier onboarding and assurance checks</a></td><td>🏦&nbsp;Financial services</td><td>Third-party risk analyst</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/supplier-onboarding-and-assurance-checks/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/supplier-onboarding-and-assurance-checks/supplier-onboarding-and-assurance-checks.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-shortage-exception-brief">Help me with my shortage and S&amp;OP exception brief</a></td><td>🏭&nbsp;Manufacturing</td><td>Production and materials planner</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-shortage-exception-brief/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-shortage-exception-brief/prepare-shortage-exception-brief.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td rowspan="6" valign="top">📊&nbsp;<b>Executive office and governance</b><br><sub>6 skills</sub></td><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-decision-briefing-pack">Help me build a decision briefing pack</a></td><td>🏛️&nbsp;Public sector</td><td>Ministerial and board briefing officer</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-decision-briefing-pack/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-decision-briefing-pack/prepare-decision-briefing-pack.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/board-and-committee-papers">Help me get my board and committee papers right the first time</a></td><td>🏦&nbsp;Financial services</td><td>Board and committee paper author</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/board-and-committee-papers/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/board-and-committee-papers/board-and-committee-papers.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/decision-commitment-register">Help me track CEO commitments and our operating rhythm</a></td><td>🚢&nbsp;Trading houses and conglomerates</td><td>Chief of staff</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/decision-commitment-register/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/decision-commitment-register/decision-commitment-register.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/daily-exception-to-decision-brief">Help me turn today's exceptions into a decision brief</a></td><td>🏗️&nbsp;Engineering, construction and real estate</td><td>Business unit leader and chief of staff</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/daily-exception-to-decision-brief/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/daily-exception-to-decision-brief/daily-exception-to-decision-brief.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-weekly-executive-brief">Help me with my weekly executive brief and decision log</a></td><td>☂️&nbsp;Insurance</td><td>Executive and chief of staff</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-weekly-executive-brief/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-weekly-executive-brief/prepare-weekly-executive-brief.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-bill-fiscal-impact-brief">Help me write a bill and fiscal impact brief</a></td><td>🏛️&nbsp;Public sector</td><td>Legislative and fiscal analyst</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-bill-fiscal-impact-brief/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-bill-fiscal-impact-brief/prepare-bill-fiscal-impact-brief.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td rowspan="5" valign="top">👥&nbsp;<b>People, legal and IT</b><br><sub>5 skills</sub></td><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/corporate-contract-analysis">Help me analyze a corporate contract</a></td><td>📡&nbsp;Telecom, media and advertising</td><td>Contract manager</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/corporate-contract-analysis/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/corporate-contract-analysis/corporate-contract-analysis.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-people-insight-pack">Help me build my monthly people insight pack for business leaders</a></td><td>☂️&nbsp;Insurance</td><td>HR business partner</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-people-insight-pack/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-people-insight-pack/prepare-people-insight-pack.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/prepare-tax-appeal-statement-of-case">Help me prepare the statement of case for a tax appeal</a></td><td>🏛️&nbsp;Public sector</td><td>Tax appeal lawyer</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/prepare-tax-appeal-statement-of-case/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/prepare-tax-appeal-statement-of-case/prepare-tax-appeal-statement-of-case.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/lease-obligation-review">Help me review our lease obligations</a></td><td>⚡&nbsp;Energy and utilities</td><td>Land and lease analyst</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/lease-obligation-review/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/lease-obligation-review/lease-obligation-review.zip">⬇&nbsp;Skill</a></td></tr>
<tr><td><a href="https://github.com/scadam/cowork-scenario-library/tree/main/skills/hr-system-change-impact-and-design-pack">Help me with HR system change intake and release checks</a></td><td>🩺&nbsp;Healthcare and life sciences</td><td>HR systems analyst</td><td><a href="https://scadam.github.io/cowork-scenario-library/skills/hr-system-change-impact-and-design-pack/movie.html">▶&nbsp;Watch</a> · <a href="https://github.com/scadam/cowork-scenario-library/raw/main/skills/hr-system-change-impact-and-design-pack/hr-system-change-impact-and-design-pack.zip">⬇&nbsp;Skill</a></td></tr>
</table>

## What makes these skills good

- **A welcome card first.** Cowork says what it will do, what you will get back and that you stay in charge, before
  it reads anything.
- **Four tasks you can follow.** The work is split into four named progress tasks, so you can see where it is.
- **Summary-first outputs.** Branded Excel workbooks, Word documents and PowerPoint decks open on a one-page summary,
  with the KPIs and a chart on the first sheet or slide and the detail behind it.
- **A result card and a "What Cowork did" page.** The run ends with the result, the items to review and each check
  by name with its result, plus a one-page summary to share with a manager.
- **Every figure comes from scripts.** The skill's own scripts do every calculation and build every file, so no number
  is typed by hand and every finding cites its source.
- **Nothing is sent without approval.** The skills read and draft. Messages, replies and changes stay as drafts until
  a person approves them.

## Notes

- **All sample data is made up.** Contoso, Fabrikam, Northwind and the other companies, and every person named, are
  fictional. Any resemblance to real organisations or people is coincidental.
- **Review the outputs before you use them.** Cowork and these skills can make mistakes. Check the figures and the
  drafts, especially when you run a skill on your own data.
- **The movies are re-creations** of the Cowork screens, built from the real cards and files of the example runs, with
  the processing shown as a time-lapse.
- **Provided as is**, under the [MIT licence](LICENSE) of this repository, with no warranty or support.
- A machine-readable index of every skill and its links is in [`catalog.json`](catalog.json).
- Microsoft, Microsoft 365 and Copilot are trademarks of the Microsoft group of companies.
