# SPACEZ — End-to-End Product Management Case Study

**From fragmented guest feedback to accountable operational action**  
Portfolio case study · Prepared by Himanshu Rana

- [Full Product Requirements Document](../07-product-requirements/SPACEZ_PRD.md)
- [Google Docs working PRD](https://docs.google.com/document/d/19C62ecmFeeSKNcjTYmBBh975fP6HcVpuhzMske9p0DM/edit)
- [Caretaker IQ prototype](https://caretake-hub.lovable.app/)

## Executive summary
SPACEZ Review Intelligence is an AI-assisted hospitality product concept for turning guest reviews into accountable operational action. It combines review signals from Airbnb, Booking.com and Google, separates mixed feedback into distinct issues and positive signals, explains likely causes, recommends an owner and supports follow-through.

The product is designed for Operations, Business / Portfolio and Caretakers. The prototype focuses on Caretaker IQ because the caretaker-reporting premise creates a significant fairness risk. Hosting a booking does not make a caretaker responsible for every problem mentioned in its review.

## 1. Problem and opportunity
Guest feedback is fragmented across platforms, ratings use different scales, and teams may have to manually interpret reviews, identify recurring issues, decide who can act and follow up on fixes. A review may contain multiple unrelated signals, yet a single sentiment score cannot tell teams what happened or who can influence it.

**Opportunity:** turn each review into evidence-linked issue and positive-signal records, route each issue to a stakeholder with relevant control, and measure whether the resulting action is completed and verified.

## 2. Stakeholder value proposition

| Stakeholder | Product output | Decision / action |
|---|---|---|
| Operations | Issue queue, evidence, severity, recurrence and owner recommendation | Investigate, assign, fix and verify service/property issues |
| Business / Portfolio | Normalised property performance and reputation drivers | Decide on pricing, listing, policy, investment and portfolio interventions |
| Caretakers | Eligible guest-facing feedback, positive recognition and fair coaching | Improve controllable hosting behaviours and challenge incorrect attribution |

## 3. Core workflow
Review capture → source and property validation → rating normalisation → issue/positive-signal extraction → multi-issue splitting → cause, controllability, severity and confidence assessment → explainable owner recommendation → human confirmation/correction → action tracking → verified resolution → recurrence analysis.

## 4. Why Caretaker IQ first?
The prototype pressure-tests whether caretakers should receive reports based on reviews for bookings they hosted. A booking link is not evidence of responsibility. Pool maintenance, heating, Wi-Fi, housekeeping vendors, listing accuracy, occupancy policy and road access may sit with Operations, infrastructure, Business, vendors or external parties.

The recommended rule is to route by evidence and controllability. Unclear cases go to Operations triage or human review; they should not default to an individual caretaker.

## 5. Dataset evidence
The supplied assessment workbook contains 46 synthetic-but-realistic reviews: Airbnb (18), Booking.com (14) and Google (14). The approximate overall mean after normalising ratings to /5 is 3.47/5. This is a small assessment sample, not verified live business performance.

| Property | Reviews | Mean normalised rating | Observed sample signal |
|---|---:|---:|---|
| Hilltop Haven | 7 | 2.68 | Listing accuracy, Wi-Fi and occupancy-policy concerns |
| Vineyard Villa | 7 | 2.79 | Cleanliness / housekeeping recurrence |
| Misty Estate | 7 | 3.36 | Mixed feedback; investigate issue-level drivers |
| Cliffside Retreat | 6 | 3.54 | Heating complaints |
| Coorg Canopy | 5 | 3.55 | Check-in pattern needs workload/process context |
| Serenity Villa | 7 | 4.09 | Pool cleanliness recurrence despite higher mean |
| Backwater Bungalow | 7 | 4.32 | No reviews at or below 3/5 in this sample |

Booking.com uses a /10 scale while Airbnb and Google use /5. Normalisation formula: (raw rating ÷ source maximum) × 5. Preserve the raw value and scale.

## 6. Product management methods applied
Problem framing; opportunity statements; JTBD; AEIOU; proto-personas; empathy maps; journey mapping; Five P's probing; competitive landscape; SWOT; RICE; MoSCoW; product requirements; user stories; Given–When–Then acceptance criteria; information architecture; AI workflow and classification; confidence and severity policy; responsible AI; North Star; KPI tree; AARRR; HEART; experimentation; roadmap and release gates.

## 7. Prototype scope and limits
The Lovable prototype demonstrates:
- **Review Feed:** recent reviews with source, property, rating and text.
- **Caretaker Dashboard:** assigned properties, displayed metrics, positive feedback and recurring complaints.
- **AI Analysis:** sentiment, issue category, severity, assigned owner, explanation and suggested actions.

The visible dashboard values are prototype values, not verified operating KPIs. The prototype does not establish live OTA ingestion, model quality, persistent workflow state, production permissions or measured impact. The Re-run interaction requires a live walkthrough.

## 8. Product decisions
1. Ownership follows controllability, not booking association.
2. Mixed reviews are split into distinct issue records.
3. Raw ratings and source scales are retained alongside normalised ratings.
4. Evidence spans are required for extracted issues and routing.
5. Low-confidence and people-impacting recommendations require human review.
6. Positive feedback is retained; the system is not a negative-only tracker.
7. Verified issue resolution is more meaningful than summaries generated.

## 9. Success measurement
North Star candidate: **Verified Actionable Issue Resolution Rate**.

Supporting measures: issue extraction precision/recall; multi-issue splitting accuracy; evidence support rate; correct owner rate; false caretaker attribution rate; owner override rate; time to first action; verified resolution rate; repeat issue rate; stakeholder trust.

## 10. Validation and delivery recommendation
1. Validate the responsibility matrix with Operations and caretakers.
2. Create a human-labelled benchmark for issue extraction, splitting, evidence and owner routing.
3. Run the system in shadow mode before automated assignments.
4. Test whether users understand and can challenge recommendations.
5. Verify the action workflow and resolution evidence.
6. Expand from Caretaker IQ to Operations and Business only after quality and trust gates pass.

## Source and evidence integrity
The assignment brief, supplied workbook and visible prototype form the evidence base. The workbook is synthetic-but-realistic. Personas and research findings are hypotheses unless validated. No real stakeholder interviews, production deployment, live integrations or measured business outcomes are claimed.
