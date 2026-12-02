**SPACEZ**

**FROM FRAGMENTED GUEST FEEDBACK TO ACCOUNTABLE ACTION**

End-to-End Product Management Case Study | Portfolio Project

[Live Caretaker IQ Prototype](https://caretake-hub.lovable.app/)

# Executive Summary

SPACEZ Review Intelligence explores how a multi-property hospitality operator can turn guest reviews into operational decisions. The product moves beyond review aggregation: it extracts distinct issue and positive signals, explains likely causes, recommends the stakeholder with control and supports action tracking.

The product concept serves Operations, Business and Caretakers. The working prototype focuses on Caretaker IQ because the caretaker-reporting assumption carries a meaningful fairness risk: the person who hosted a booking is not necessarily responsible for every problem mentioned in its review.

# 1. The problem

Guest reviews arrive across Airbnb, Booking.com and Google. Without a common interpretation and ownership workflow, teams must manually consolidate feedback, identify patterns, decide who can act and follow up on fixes. The product opportunity is the review-to-action gap.

# 2. Product direction

| Stakeholder | What the product provides | Decision / action |
|---|---|---|
| Operations | Recurring issue clusters, severity, evidence and owner candidate. | Investigate maintenance, housekeeping and service failures; assign and verify fixes. |
| Business | Normalised property performance, rating trends and reputation drivers. | Review listing, pricing, policy, investment and portfolio decisions. |
| Caretakers | Controllable service feedback, positive recognition and coaching. | Improve check-in, communication and responsiveness; challenge incorrect attribution. |

# 3. Why Caretaker IQ is the prototype wedge

The prototype pressure-tests whether caretakers should receive reports based on reviews from bookings they hosted. That rule is risky because reviews can describe Wi-Fi, listing photos, road access, occupancy policy, housekeeping vendors or property maintenance. Caretakers should receive feedback only where their responsibility and ability to influence the issue are verified.

# 4. End-to-end intelligence workflow

1. Review received and source metadata retained.
2. Platform rating normalised to a common five-point scale.
3. Sentiment, themes, issue spans and positive signals extracted.
4. Mixed reviews split into separate issue-level signals.
5. Likely cause, severity, controllability and confidence assessed.
6. Owner recommendation generated with evidence and explanation.
7. Stakeholder confirms or corrects the recommendation.
8. Action, status and resolution evidence recorded.
9. Recurrence and outcome monitored.

# 5. Dataset evidence

The workbook contains 46 synthetic-but-realistic reviews: Airbnb 18, Booking.com 14, Google 14. Mean normalised rating across the sample is 3.47/5.

| Platform | Reviews | Mean /5 |
|---|---:|---:|
| Airbnb | 18 | 3.39 |
| Booking.com | 14 | 3.54 |
| Google | 14 | 3.50 |

| Lowest-rated properties | Reviews | Mean /5 |
|---|---:|---:|
| Hilltop Haven | 7 | 2.68 |
| Vineyard Villa | 7 | 2.79 |
| Misty Estate | 7 | 3.36 |

Hilltop Haven's low average is driven by multiple categories including listing accuracy, Wi-Fi and occupancy policy. Vineyard Villa's low average is more concentrated around arrival cleanliness. This shows why the average rating alone is not a diagnosis.

# 6. Product management work

- Problem framing, opportunity statement and product hypotheses.
- AEIOU desk analysis, proto-empathy maps, proto-personas and JTBD.
- Research plan, Five P's probing guide, interview questions and service blueprint.
- Direct competitor and indirect substitute analysis.
- SWOT, positioning and product principles.
- Opportunity backlog, RICE, pain scoring, impact–effort and MoSCoW.
- PRD, user stories, functional requirements, acceptance criteria and non-functional requirements.
- AI workflow, 4D framework, AI feature classification, confidence policy and responsible AI.
- User flows, information architecture and prototype-to-requirement gap.
- North Star, KPI tree, AARRR, HEART, experiments and evaluation plan.
- Roadmap, release gates, operating model and decision log.

# 7. Prototype scope

The supplied prototype shows Review Feed, Caretaker Dashboard and AI Analysis. It displays review context, sentiment, issue category, severity, assigned owner, explanation, routing reasons and recommended action. Dashboard metrics and re-run backend behaviour require validation before production claims.

[Open the Caretaker IQ prototype](https://caretake-hub.lovable.app/)

# 8. Key product decisions

| Decision | Reason |
|---|---|
| Route by issue and controllability, not booking association. | Prevents unfair attribution and separates multiple causes. |
| Normalise ratings before comparison. | Booking.com /10 differs from Airbnb and Google /5. |
| Treat low confidence as triage. | Avoids false certainty and harmful assignment. |
| Preserve positive feedback. | Recognises service behaviours and prevents negative-only reporting. |
| Measure verified resolution, not summaries generated. | Connects product usage to operational outcomes. |

# 9. Success measurement

North Star candidate: Verified Actionable Issue Resolution Rate. Supporting measures include issue extraction precision/recall, correct owner rate, false caretaker attribution rate, evidence support rate, time to first action, verified resolution rate, repeat issue rate and stakeholder trust.

# 10. Risks and validation priorities

- Validate the responsibility matrix with Operations and caretakers.
- Build a human-labelled benchmark and test issue extraction, splitting and owner routing.
- Verify dashboard metric formulas and reporting windows.
- Test the actual Lovable analysis and re-run behaviour in a live walkthrough.
- Pilot in shadow mode before automated assignments or individual feedback reporting.
- Measure whether actions are completed and whether the same issue recurs.

# 11. Final recommendation

Build the shared intelligence foundation first, with Caretaker IQ as the prototype wedge. Prove that the product can interpret review text, split issues, explain its routing and protect people from out-of-scope attribution. Then extend into Operations action tracking and Business portfolio diagnosis.

# Source and evidence integrity

The product brief and supplied review workbook are the source basis. The workbook is synthetic-but-realistic; no real customer interviews, production deployment, live integrations or measured business outcomes are claimed. Loom content is intentionally excluded.
