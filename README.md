# SPACEZ — Review Intelligence Platform

**From fragmented guest feedback to accountable operational action.**

[**Open Caretaker IQ Prototype**](https://caretake-hub.lovable.app/) · [**Review Dataset Folder**](13-source-data/) · [**Product Requirements Document**](07-product-requirements/SPACEZ_Review_Intelligence_PRD_v1.docx) · [**End-to-End Product Case Study**](01-product-overview/SPACEZ_End_to_End_Product_Case_Study.docx)

---

## Product overview

SPACEZ Review Intelligence is an AI-assisted hospitality feedback-to-action concept for a multi-property villa operator. It brings reviews from Airbnb, Booking.com and Google into a common workflow, extracts issue-level and positive signals, explains likely causes, recommends the stakeholder best placed to act and supports follow-through.

**The product is not just a sentiment dashboard.** Its core capability is explainable issue analysis and ownership routing, with Operations, Business and Caretakers receiving different outputs aligned to their responsibilities.

## Explore the prototype

[**Launch Caretaker IQ**](https://caretake-hub.lovable.app/)

The current prototype demonstrates three experiences:
- **Review Feed:** recent reviews with platform, property, rating, review text and date.
- **Caretaker Dashboard:** caretaker metrics, assigned properties, positive feedback and recurring complaints.
- **AI Analysis:** sentiment, issue category, severity, assigned owner, explanation, routing rationale and recommended actions.

Prototype screenshots are maintained separately in [14-prototype-screens](14-prototype-screens/). They are not embedded in the PRD.

## Source review dataset

The source workbook contains **46 synthetic-but-realistic review records** across Airbnb, Booking.com and Google, with a Reviews sheet and Data Dictionary.

**Data source:** Supplied SPACEZ guest-review Excel workbook. The dataset is used for rating normalisation, review-level analysis and product logic testing; it is not verified live customer feedback.

[**Open the original Excel workbook**](13-source-data/SPACEZ_Guest_Reviews_Dataset.xlsx)

## Product management approach

The work applies problem framing, opportunity statements, JTBD, AEIOU, proto-empathy maps, personas, customer journey mapping, service blueprinting, Five P's probing, competitive teardown, SWOT, RICE, pain scoring, MoSCoW, PRD, user stories, INVEST-style story quality, Given–When–Then acceptance criteria, AI feature classification, 4D workflow, AI evaluation, North Star, KPI tree, AARRR, HEART, experimentation, roadmap and responsible AI governance.

Research integrity is explicit: personas and empathy maps are hypotheses; interviews are planned, not claimed as completed. RICE scores, roadmap estimates and target metrics are directional until validated.

## Key product principle

**Ownership follows controllability—not booking association.**

A caretaker being linked to a booking does not prove that they caused every issue in its review. Pool maintenance, heating, Wi-Fi, housekeeping, listing accuracy, occupancy policy and road access may sit with Operations, vendors, infrastructure, Business or policy owners. The product therefore analyses each issue separately, shows supporting evidence and sends uncertain cases to human review.

## Current status and limitations

This is a product concept and prototype, not a production hospitality platform. The supplied screenshots show visible UI behaviour but do not prove live OTA ingestion, model architecture, persistence, production accuracy or measured operational impact. Dashboard numbers and the Re-run interaction require a live walkthrough and data-source verification.

## Repository structure

```text
SPACEZ/
├── 01-product-overview/
├── 02-discovery-and-research/
├── 03-users-and-journeys/
├── 04-market-and-competition/
├── 05-product-strategy/
├── 06-prioritisation/
├── 07-product-requirements/
├── 08-ai-product-design/
├── 09-prototype-and-validation/
├── 10-metrics-and-growth/
├── 11-commercial-and-rollout/
├── 12-governance-and-risks/
├── 13-source-data/
└── 14-prototype-screens/
```
