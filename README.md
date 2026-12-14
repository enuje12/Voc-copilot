
# VoC Copilot | Voice of Customer Intelligence Platform

**Turning unstructured customer feedback into evidence-backed product decisions.**

VoC Copilot is an AI-powered customer intelligence platform that helps Product Managers and Customer Experience teams identify recurring customer friction, detect churn-risk signals, prioritise product improvements and turn customer feedback into actionable roadmap initiatives.

<p align="center">
  <a href="https://voc-copilot-navy.vercel.app/">
    🚀 <strong>Live Demo</strong>
  </a>
  &nbsp; | &nbsp;
  <a href="docs/voc-case-study.pdf">
    Product Case Study
  </a>
</p>

---

## 01. The Problem

Product teams collect large volumes of customer feedback across app reviews, support tickets and user interviews. However, converting this unstructured feedback into reliable product insights is challenging.

Three key problems:

- **Fragmented feedback:** Recurring customer pain points are difficult to identify and quantify manually.
- **Unreliable AI summaries:** Generic AI tools can fabricate customer quotes, inflate theme counts and generate unsupported insights.
- **Lack of traceability:** Product decisions need to be backed by original customer feedback, not unverified summaries.

## 02. Product Solution

VoC Copilot transforms raw customer feedback into structured, evidence-backed product intelligence.

### Product Experience

#### Executive Dashboard

Provides an overview of customer feedback volume, sentiment distribution, recurring friction themes and high-risk signals.

![VoC Dashboard](screenshots/voc-dashboard.png)

#### Feedback Explorer

Enables teams to search, filter and inspect individual customer reviews using original feedback IDs, sentiment, themes and risk levels.

![Feedback Explorer](screenshots/feedback-exp.png)

#### Themes & Insights

Groups customer feedback into recurring friction themes, connecting each insight to supporting customer quotes and original review records.

![Themes and Insights](screenshots/themes-insights.png)

#### Roadmap Prioritisation

Translates customer feedback into prioritised product initiatives using frequency, severity and churn impact.

![Roadmap Prioritisation](screenshots/roadmap.png)

## 03. Key Product Capabilities

| Capability | Product Value |
|---|---|
| Feedback Intelligence | Classifies reviews into recurring product friction themes. |
| Theme Analysis | Connects insights to verified customer quotes and source IDs. |
| Churn-Risk Detection | Flags high-risk 1–2★ reviews containing explicit churn and escalation signals. |
| Triage Workflow | Supports Pending, Reviewed and Escalated complaint statuses. |
| Roadmap Prioritisation | Scores product initiatives using feedback frequency, severity and churn impact. |
| AI Evaluation | Audits citation validity, quote accuracy, PII and prompt-injection risks. |

## 04. Product Decisions & Prioritisation

The product was designed around three priorities:

1. **Evidence over assumptions:** Every insight should be traceable to original customer feedback.
2. **Customer risk over review volume:** Urgent negative feedback should receive focused attention.
3. **Data quality over inflated insights:** Low-information feedback and rating–text mismatches should be isolated without silently deleting meaningful complaints.

The roadmap prioritisation model uses:

- Feedback frequency: 35%
- Issue severity: 35%
- Churn impact: 30%

## 05. Results & Evaluation

Analysed 200 real Swiggy Google Play Store reviews.

| Indicator | Result |
|---|---:|
| Reviews analysed | 200 |
| Substantive friction themes | 5 |
| High-risk churn signals | 37 |
| High-risk signals as share of dataset | 19% |
| Citation ID verification | 21/21 matched |
| Exact quote verification | 21/21 matched |
| Invalid citations | 0 |

The system also isolated 120 low-information or rating–text mismatch records for data-quality triage while preserving 22 short negative complaints.

*Classification coverage and heuristic confidence are tracked separately from human-labelled accuracy.*

## 06. Responsible AI & Data Quality

Implemented deterministic evaluation checks to improve the reliability of AI-generated insights.

- Exact quote verification against original review text.
- Validation of customer feedback IDs.
- Detection of fabricated citations.
- PII masking before summary export.
- Prompt-injection detection and quarantine.
- Duplicate review identification without silently deleting source records.

## 07. Future Roadmap

- Human validation of theme classification quality.
- Longitudinal customer feedback and friction tracking.
- Improved customer segmentation.
- Measurement of roadmap intervention impact on customer experience and retention.

## 08. Technology Stack

- **Frontend:** React, TypeScript
- **AI Integration:** Google Gemini API
- **Data Processing:** Deterministic classification and evaluation pipeline
- **Visualisation:** Interactive analytics dashboards
- **Deployment:** Vercel

## 09. Product Documentation

**[Read the Product Case Study](docs/voc-case-study.pdf)**

The case study covers problem discovery, customer insights, product hypothesis, prioritisation strategy, solution design, validation and learnings.

---

## About the Project

| Detail | Information |
|---|---|
| Project | VoC Copilot |
| Role | Product Management, Design & Frontend Development |
| Dataset | 200 Swiggy Google Play Store reviews |
| Status | Implemented & Audited |
| Date | December 2026 |

**Product principle:** Customer feedback should not just be summarised. It should be traceable, prioritised and actionable.
