# Changelog

## 15 December 2026

- **Added** [`draft-first-look-investment-committee-paper`](skills/draft-first-look-investment-committee-paper): Help me draft a first-look investment committee paper. For the investment associate in financial services.
- **Added** [`triage-high-cost-claimants`](skills/triage-high-cost-claimants): Help me triage an employer's high-cost claimants. For the clinical consultant in healthcare and life sciences.
- **Added** [`screen-inbound-investment-opportunities`](skills/screen-inbound-investment-opportunities): Help me screen inbound investment opportunities against our criteria. For the investment associate in trading houses and conglomerates.
- **Added** [`log-customer-emails-and-meetings-to-the-right-opportunity`](skills/log-customer-emails-and-meetings-to-the-right-opportunity): Help me log my customer emails and meetings to the right opportunity. For the account manager in technology and IT services.
- **Added** [`prepare-tax-appeal-statement-of-case`](skills/prepare-tax-appeal-statement-of-case): Help me prepare the statement of case for a tax appeal. For the tax appeal lawyer in public sector.
- **Added** [`weekly-maintenance-spares-exception-brief`](skills/weekly-maintenance-spares-exception-brief): Help me build my weekly maintenance spares exception brief. For the maintenance planner in manufacturing.
- **Added** [`map-launch-conflicts-after-a-release-date-moves`](skills/map-launch-conflicts-after-a-release-date-moves): Help me map launch conflicts after a release date moves. For the product launch manager in telecom, media and advertising.
- **Added** [`prepare-launch-council-pre-read`](skills/prepare-launch-council-pre-read): Help me prepare the launch council pre-read for a date change. For the range launch manager in retail, consumer and hospitality.
- **Added** [`check-interactions-and-draft-complaint-records`](skills/check-interactions-and-draft-complaint-records): Help me check my interactions and draft complaint records. For the contact centre adviser in financial services.
- **Added** [`build-escalated-complaint-case-file`](skills/build-escalated-complaint-case-file): Help me build the case file for an escalated complaint. For the complaint specialist in energy and utilities.
- **Added** [`draft-reply-to-escalated-customer-complaint`](skills/draft-reply-to-escalated-customer-complaint): Help me draft the reply to an escalated customer complaint. For the complaint specialist in energy and utilities.
- **Added** [`check-spares-readiness-before-schedule-lock`](skills/check-spares-readiness-before-schedule-lock): Help me check spares readiness before the schedule lock. For the maintenance scheduler in manufacturing.
- **Added** [`check-complaint-reply-against-evidence`](skills/check-complaint-reply-against-evidence): Help me check a complaint reply against the evidence before team-lead review. For the complaint specialist in energy and utilities.

## 14 December 2026

- **Added** [`prepare-site-incident-escalation`](skills/prepare-site-incident-escalation): Help me prepare the escalation for a confirmed site incident. For the site safety manager in engineering, construction and real estate.
- **Added** [`draft-borrower-section-credit-rationale`](skills/draft-borrower-section-credit-rationale): Help me draft the borrower section of my credit rationale. For the credit analyst in financial services.
- **Added** [`asset-based-lending-screening-memo-and-credit-pack`](skills/asset-based-lending-screening-memo-and-credit-pack): Help me prepare an asset-based lending screening memo and credit pack. For the asset-based lending analyst in financial services.
- **Added** [`draft-client-term-sheet-from-agreed-terms`](skills/draft-client-term-sheet-from-agreed-terms): Help me draft a client term sheet from the agreed terms. For the asset-based lending deal associate in financial services.
- **Added** [`incident-reports-into-register-entries`](skills/incident-reports-into-register-entries): Help me turn this week's incident reports into register entries. For the site safety coordinator in engineering, construction and real estate.

## Version 2, 3 December 2026

Every skill was corrected after field testing, packaged again, installed in a clean account and run on its sample files.

- **Names that match the prompt.** 28 skills have new names built from the words of their prompt, so that Cowork picks the
  right skill. A skill name may use only lowercase letters, numbers and hyphens.
- **Six clearer titles.** The new title is also the prompt that starts the skill.
- **Descriptions within the limit.** Every description is 1,024 characters or fewer and starts with the exact prompt.
  Where two skills do similar work, each description names the other one to use instead.
- **No "first time" line.** The welcome card no longer says "This may be your first time with Cowork".
- **Every check by name.** Under the count of checks that passed, the result card names each check with its result
  (passed, failed, needs a look or for information) and points to the Checks sheet.
- **A fallback for the cards.** If a card does not draw, Cowork tries once more and then shows the same content as
  formatted text, so a run still ends with its summary.
- **Added from Plugins.** Each skill is added from Plugins, then Add > Upload, and each zip holds `SKILL.md` at its top
  level with the scripts and references beside it.
- **Credited to Microsoft.** Every skill carries the author Microsoft and the version 1.1.0 in its metadata.
- **New movies.** Every movie was made again from the new cards and files.

### New skill names

If you added a skill under its earlier name, remove it before you add the new one.

| Prompt | Earlier name | New name |
|---|---|---|
| Help me align our offerings with the demand in our account pipeline | `offering-investment-pack` | [`offering-and-pipeline-alignment`](skills/offering-and-pipeline-alignment) |
| Help me analyze a corporate contract | `renewal-brief-drafter` | [`corporate-contract-analysis`](skills/corporate-contract-analysis) |
| Help me assess the impact of a regulatory change | `impact-assessment-pack` | [`regulatory-change-impact-assessment`](skills/regulatory-change-impact-assessment) |
| Help me check that a change's design matches its specification | `review-specification-alignment` | [`design-to-specification-check`](skills/design-to-specification-check) |
| Help me drive a supplier corrective action (8D) | `eight-d-response-review` | [`supplier-corrective-action-8d`](skills/supplier-corrective-action-8d) |
| Help me evaluate commercial bids | `commercial-bid-evaluation-draft` | [`commercial-bid-evaluation`](skills/commercial-bid-evaluation) |
| Help me get bills of quantities ready for pricing | `boq-intake-read-build` | [`bills-of-quantities-pricing-readiness`](skills/bills-of-quantities-pricing-readiness) |
| Help me get my board and committee papers right the first time | `draft-paper` | [`board-and-committee-papers`](skills/board-and-committee-papers) |
| Help me handle complex cases and escalations | `escalation-fact-pack` | [`complex-case-and-escalation-handling`](skills/complex-case-and-escalation-handling) |
| Help me make sure contracts are billed correctly | `revenue-contract-review` | [`contract-to-billing-assurance`](skills/contract-to-billing-assurance) |
| Help me prepare for client calls and handle the follow-up | `client-call-preparation-and-report` | [`client-call-preparation-and-follow-up`](skills/client-call-preparation-and-follow-up) |
| Help me prepare my monthly business review briefing | `forecast-challenge-pack` | [`monthly-business-review-briefing`](skills/monthly-business-review-briefing) |
| Help me put together my policy renewal pack | `underwriting-narrative` | [`policy-renewal-pack`](skills/policy-renewal-pack) |
| Help me re-engage at-risk users on our data platform | `draft-in-the-customer-success-managers-voice` | [`at-risk-user-re-engagement`](skills/at-risk-user-re-engagement) |
| Help me reconcile contracts to billing | `billed-vs-entitled-reconciliation` | [`contract-to-billing-reconciliation`](skills/contract-to-billing-reconciliation) |
| Help me refresh KYC and build the client due-diligence file | `kyc-review-workplan` | [`kyc-refresh-and-due-diligence-file`](skills/kyc-refresh-and-due-diligence-file) |
| Help me respond to an enterprise tender | `tender-intake-register` | [`enterprise-tender-response`](skills/enterprise-tender-response) |
| Help me run supplier onboarding and assurance checks | `supplier-due-diligence` | [`supplier-onboarding-and-assurance-checks`](skills/supplier-onboarding-and-assurance-checks) |
| Help me spot schedule and milestone risks early | `schedule-assessment-pack` | [`schedule-and-milestone-early-warning`](skills/schedule-and-milestone-early-warning) |
| Help me turn today's exceptions into a decision brief | `daily-executive-brief` | [`daily-exception-to-decision-brief`](skills/daily-exception-to-decision-brief) |
| Help me with my approval conditions compliance report | `conditions-evidence-map` | [`approval-conditions-compliance-report`](skills/approval-conditions-compliance-report) |
| Help me with my monthly group finance and planning review pack | `review-pack-draft` | [`monthly-group-finance-and-planning-review-pack`](skills/monthly-group-finance-and-planning-review-pack) |
| Help me with my quarterly balance sheet and P&L flux review | `flux-statement-builder` | [`quarterly-balance-sheet-and-pnl-flux-review`](skills/quarterly-balance-sheet-and-pnl-flux-review) |
| Help me with my treasury tenders and due-diligence questionnaires | `tender-first-draft` | [`treasury-tenders-and-due-diligence-questionnaires`](skills/treasury-tenders-and-due-diligence-questionnaires) |
| Help me with my weekly property performance review | `weekly-hotel-report` | [`weekly-property-performance-review`](skills/weekly-property-performance-review) |
| Help me with tender clarifications and bid leveling | `level-subcontract-bids` | [`tender-clarifications-and-bid-leveling`](skills/tender-clarifications-and-bid-leveling) |
| Help me work through today's payment investigations queue | `assemble-case-briefs` | [`payment-investigations-queue`](skills/payment-investigations-queue) |
| Help me write a competitor and market intelligence brief | `competitor-report-drafting` | [`competitor-and-market-intelligence-brief`](skills/competitor-and-market-intelligence-brief) |

### New titles

| Earlier title | New title (the prompt) | Skill |
|---|---|---|
| Help me back-check drawings and P&IDs | Help me check a new drawing and P&ID revision against the last review | [`back-check-pid-drawings`](skills/back-check-pid-drawings) |
| Help me with my scenarios and cash forecast | Help me build my cash forecast with base, low and high price scenarios | [`prepare-cash-forecast-scenarios`](skills/prepare-cash-forecast-scenarios) |
| Help me review a supplier cost increase and my category | Help me review a supplier cost increase against our contract and category margins | [`review-supplier-cost-increase`](skills/review-supplier-cost-increase) |
| Help me align my practice pipeline with our accounts | Help me align our offerings with the demand in our account pipeline | [`offering-and-pipeline-alignment`](skills/offering-and-pipeline-alignment) |
| Help me check that delivery matches the specification | Help me check that a change's design matches its specification | [`design-to-specification-check`](skills/design-to-specification-check) |
| Help me respond to an enterprise pursuit and tender | Help me respond to an enterprise tender | [`enterprise-tender-response`](skills/enterprise-tender-response) |

## Version 1, 27 November 2026

59 skills across 13 industries, each with a movie, made-up sample files and an example of what it produces.
