# Used-Car Marketplace Trust and Pricing Redesign

Independent product case study. It is not affiliated with any marketplace or automotive company.

## 1. Objective

Help a used-car buyer judge price fairness and vehicle condition while reducing uncertainty between discovery and purchase intent.

## 2. Evidence status

This version presents testable marketplace hypotheses, not findings from completed customer research. The validation plan must be executed before adding interview counts or measured improvements.

## 3. User and problem hypotheses

| User | Job-to-be-done | Friction hypothesis |
|---|---|---|
| First-time buyer | Select a trustworthy car within budget | Cannot interpret condition and price differences |
| Experienced buyer | Compare shortlisted vehicles quickly | Listings expose inconsistent details |
| Seller | Receive a credible valuation | Price adjustments appear unexplained |

## 4. Funnel

Discovery → listing detail → comparison → inspection understanding → finance/checkout intent → transaction.

The proposed MVP targets listing detail, comparison, and inspection understanding rather than rebuilding the entire transaction flow.

## 5. MVP proposal

- Explainable price range using age, usage, variant, location, and condition factors.
- Standardized condition summary with severity and repair implications.
- Side-by-side comparison normalized across important attributes.
- Trust panel containing inspection coverage, ownership history, and policy information.
- Shortlist with price-change and availability updates.

## 6. Prioritization

| Feature | Reach | Impact | Confidence | Effort | Decision |
|---|---:|---:|---:|---:|---|
| Standardized condition summary | 5 | 5 | 3 | 3 | MVP |
| Explainable price range | 5 | 5 | 3 | 4 | MVP experiment |
| Normalized comparison | 4 | 4 | 4 | 2 | MVP |
| Shortlist alerts | 3 | 3 | 4 | 2 | Next |
| Conversational buying assistant | 3 | 3 | 2 | 5 | Defer |

## 7. Experiments

### Price explanation test

- Hypothesis: explaining the largest valuation factors increases progression from listing detail to shortlist.
- Primary metric: listing-to-shortlist conversion.
- Guardrails: exits from misleading explanations and support contacts.

### Condition summary test

- Hypothesis: a standardized summary improves inspection comprehension and qualified purchase intent.
- Primary metric: users correctly answering condition-comprehension questions.
- Guardrail: false confidence about vehicle quality.

## 8. Metrics

- Discovery-to-detail conversion.
- Detail-to-shortlist conversion.
- Comparison completion.
- Inspection comprehension.
- Qualified purchase intent and completed transaction.
- Guardrails: cancellations, returns, complaints, and misleading-price reports.

## 9. Validation plan

Conduct five buyer interviews, test a clickable listing prototype, and compare comprehension and decision confidence against a conventional listing. No improvement should be claimed until this work is completed.

