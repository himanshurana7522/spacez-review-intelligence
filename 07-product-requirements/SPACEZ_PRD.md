# SPACEZ Review Intelligence — Product Requirements Document

**Status:** Product concept and prototype specification  
**Prepared by:** Himanshu Rana  
**Prototype:** [Caretaker IQ](https://caretake-hub.lovable.app/)  
**Working document:** [Google Docs PRD](https://docs.google.com/document/d/19C62ecmFeeSKNcjTYmBBh975fP6HcVpuhzMske9p0DM/edit)

## Executive summary

Spacez receives guest feedback across Airbnb, Booking.com and Google. Those reviews are useful, but they are spread across platforms and are not always easy to compare or turn into action. The product brings the feedback together, identifies the issues and strengths in each review, and helps the right team decide what to do next.

SPACEZ Review Intelligence supports three groups with views built around their decisions. Operations focuses on property and service issues; Business / Portfolio looks at property performance and reputation; Caretakers see feedback about the guest-facing work they can influence.

A review can contain several different signals. A guest might praise a caretaker while reporting a dirty pool and poor Wi-Fi. These should be separated and routed to the people able to address them. A booking association alone does not make the caretaker responsible.

Caretaker IQ is the first module explored in the prototype. It tests how review insights can help caretakers understand their strengths and improve guest-facing work, without attributing unrelated property problems to them. The same review-intelligence foundation supports the Operations and Business / Portfolio experiences.

---

## 1. Product context, vision and strategy

### 1.1 Business context
Spacez is described in the assignment as a premium villa-stay operator with guest bookings and reviews distributed across Airbnb, Booking.com and Google. Operations handles recurring fixable issues such as maintenance, housekeeping and check-in. Business / Portfolio owns portfolio performance, pricing, reputation and property strategy. Caretakers are on-ground hosts and primary guest contacts; some may cover multiple nearby properties and coordinate third-party providers.

### 1.2 Vision and mission
**Vision:** Make every guest review operationally useful by connecting each distinct feedback signal to evidence, a likely cause, an accountable owner and a verifiable next action.

**Mission:** Give Spacez teams a consistent, fair and explainable way to learn from guest feedback across properties and platforms—without confusing correlation with responsibility or sentiment with diagnosis.

### 1.3 Strategic objectives
- Consolidate review signals into a consistent property-level view.
- Identify multiple issues and positive behaviours within one review.
- Route each issue to a stakeholder with relevant control and authority.
- Make recurring problems visible across properties and time.
- Preserve evidence, confidence and human correction.
- Connect insight generation to verified action and recurrence monitoring.

### 1.4 Positioning
SPACEZ is not simply a review aggregator, sentiment dashboard or generic AI summariser. It is an operational decision-support product. Its differentiator is the connection between review evidence, issue decomposition, likely root cause, role-based ownership and follow-through.

### 1.5 Goals and non-goals
**Goals:** cross-platform review normalisation; issue-level extraction; positive-signal extraction; evidence-backed ownership recommendations; role-specific views; action and resolution tracking; portfolio-level trend visibility.

**Non-goals for the initial release:** replacing a PMS or OTA; automated guest messaging; autonomous employee performance scoring; automatic disciplinary decisions; guaranteed root-cause diagnosis from review text alone; broad revenue-management functionality.

## 2. Problem discovery and opportunity framing

### 2.1 Problem statement
Guest feedback is fragmented, inconsistently rated and not systematically converted into issue-level action. Recurring property problems may remain unresolved; caretaker strengths may be invisible; portfolio teams may lack comparable signals; and negative reviews may be attributed to the wrong person.

### 2.2 Opportunity statement
If Spacez turns reviews into evidence-linked issue records, routes each issue to the stakeholder who can influence it and tracks follow-through, teams may identify recurring failures earlier and spend less time manually interpreting feedback.

### 2.3 Jobs to be done
- **Operations:** When a guest reports a service or property failure, I need to see the issue, evidence, recurrence and likely owner so I can investigate and verify a fix.
- **Business / Portfolio:** When I compare properties, I need normalised performance and the drivers behind it so I can decide where to intervene or invest.
- **Caretaker:** When feedback concerns my guest-facing work, I need fair, specific and actionable feedback so I can improve without being blamed for issues outside my control.

### 2.4 Opportunity areas
Review consolidation; rating normalisation; issue decomposition; positive feedback recognition; owner recommendation; recurring-issue detection; action tracking; portfolio diagnosis; transparent human correction.

### 2.5 Assumptions to validate
- Reviews are sufficiently accessible and attributable to property/date.
- The organisation can define an issue taxonomy and responsibility matrix.
- Stakeholders will trust evidence-linked recommendations more than opaque scores.
- Caretakers can identify which recommendations are fair and actionable.
- Review volume is sufficient for useful trend analysis; low-volume properties require explicit uncertainty.

## 3. Research plan and evidence base

### 3.1 Known from source materials
The assignment describes three stakeholder groups, three review platforms and a 46-record workbook. The workbook contains synthetic-but-realistic data and a Data Dictionary. The visible prototype contains Review Feed, Caretaker Dashboard and AI Analysis areas.

### 3.2 Unknowns
Actual review ingestion method and API permissions; property/booking identity matching; caretaker-to-booking mapping quality; operational responsibility boundaries; current resolution workflow; baseline resolution time; stakeholder trust; data retention requirements; actual prototype persistence and model behaviour.

### 3.3 Research plan
Conduct contextual interviews and workflow walkthroughs with caretakers, Operations Managers and Business / Portfolio Leads. Observe how a recent review moves from discovery to assignment and closure. Ask participants to reconstruct real examples, including cases where the initial owner was wrong. Use affinity mapping to identify common failure modes, then test the prototype with representative tasks.

### 3.4 Core discovery questions
1. Walk me through the last guest review that required follow-up. How did it reach you?
2. What did you do first, and which tools or people did you involve?
3. What made it difficult to understand what actually went wrong?
4. When a review contains multiple complaints, how do you separate them?
5. How do you decide whether an issue belongs to a caretaker, Operations, a vendor or Business?
6. What evidence would make you confident that an issue was assigned correctly?
7. Tell me about a time someone was blamed for a problem outside their control.
8. How do you know an issue has been fixed, and who verifies it?
9. Which recurring patterns are difficult to see across properties or platforms?
10. What would make an AI-generated recommendation useful, misleading or unfair?

### 3.5 Research integrity
Personas, empathy maps and journey maps are hypotheses until validated. No real stakeholder interviews or field observations are claimed as completed. The workbook is not live customer data.

## 4. Users, segmentation, proto-personas and JTBD

### 4.1 Caretaker
On-ground host and primary guest contact. Needs timely, fair feedback about communication, check-in and other controllable behaviours. Risks being blamed for property, vendor or policy issues outside their authority.

### 4.2 Operations Manager
Coordinates property readiness and service delivery. Needs issue clusters, severity, evidence, recurrence and owner clarity to prioritise and verify work.

### 4.3 Business / Portfolio Lead
Owns portfolio performance, reputation, pricing and strategic property decisions. Needs comparable ratings and explanatory drivers rather than raw review volume or sentiment alone.

### 4.4 JTBD
The product must support each stakeholder's decision, not expose the same undifferentiated dashboard to every role.

## 5. Journey mapping, empathy map, AEIOU and HMW

### 5.1 Current-state journey (hypothesis)
Review arrives on a platform → stakeholder notices it → feedback is interpreted manually → owner is guessed or discussed → action is coordinated through existing channels → closure may not be recorded → recurrence is difficult to measure.

### 5.2 Future-state journey
Review captured → source/rating retained → issue and positive signals extracted → issues split → cause/controllability/confidence assessed → owner recommended with evidence → human confirms or corrects → action tracked → resolution verified → recurrence analysed.

### 5.3 Empathy and AEIOU
Observe the activities, environments, interactions, objects and users involved in review handling. Test how interruptions, multiple properties, vendor coordination and unclear authority affect the workflow. Treat empathy-map statements as hypotheses until interviews validate them.

### 5.4 How Might We
- How might we make each review actionable without oversimplifying it?
- How might we route issues to the people who can control them?
- How might we recognise caretaker strengths while preventing unfair blame?
- How might we help portfolio teams distinguish isolated complaints from systemic problems?

## 6. Market landscape and competitive positioning

### 6.1 Competitive categories
Direct/adjacent review intelligence products include MARA, Shiji ReviewPro, TrustYou, Revinate and GuestRevu. Indirect substitutes include OTA dashboards, Google Business Profile, spreadsheets, PMS reporting, ticketing tools, BI dashboards and general experience-management platforms.

### 6.2 Positioning hypothesis
SPACEZ differentiates through issue-level decomposition, explicit ownership reasoning, stakeholder-specific workflows and resolution follow-through. This is a category-level landscape, not a verified feature-by-feature competitor audit.

## 7. Product strategy, principles and scope

### 7.1 Product principles
- Evidence before assignment.
- Ownership follows controllability.
- One review may create multiple issue records.
- Preserve raw source data and rating scale.
- Positive signals matter as much as negative signals.
- Human review for uncertain or people-impacting decisions.
- Measure verified outcomes, not AI output volume.

### 7.2 Scope
**MVP foundation:** review import/manual upload, source metadata, rating normalisation, issue extraction, multi-issue splitting, evidence spans, owner recommendation, confidence/severity, human correction and basic action status.

**Later:** live platform integrations, trend forecasting, advanced portfolio analytics, vendor workflows and deeper operational integrations.

## 8. Opportunity backlog, prioritisation and trade-offs

Prioritise capabilities by user impact, confidence, reach and effort. RICE is a directional prioritisation aid, not a claim of measured business value.

| Opportunity | Priority | Rationale |
|---|---|---|
| Rating normalisation | P0 | Required for valid cross-platform comparison |
| Issue-level extraction and splitting | P0 | Converts review text into actionable units |
| Evidence-linked owner recommendation | P0 | Core differentiation and fairness safeguard |
| Human correction and audit trail | P0 | Trust and governance requirement |
| Action status and resolution verification | P1 | Closes the review-to-action loop |
| Portfolio trends and comparisons | P1 | Business decision support |
| Predictive risk scoring | Later | Requires sufficient validated history |

Trade-off: start with transparent decision support rather than autonomous assignment. Delay predictive features until data quality and evaluation performance are demonstrated.

## 9. Product architecture and information architecture

### 9.1 Logical architecture
Sources and manual uploads → ingestion/identity matching → canonical review store → normalisation → AI extraction and enrichment → issue/ownership decision layer → role-based experience → action tracking → analytics and audit.

### 9.2 Core information areas
Overview; Review Feed; Issue Detail; Operations Queue; Caretaker IQ; Portfolio Insights; Action Tracker; taxonomy and ownership configuration; administration and audit.

### 9.3 Roles
Caretaker: own eligible feedback and permitted property context. Operations: issues and action queues within assigned properties. Business: portfolio-level aggregated insights. Admin: taxonomy, roles, source configuration and audit access.

## 10. End-to-end product workflow

1. Capture review and retain original text, source, URL/ID, timestamp, property and raw rating.
2. Validate source and property identity; quarantine ambiguous matches.
3. Normalise rating to /5 while preserving raw value and maximum.
4. Extract sentiment, positive signals, issue spans and topic labels.
5. Split each distinct complaint into its own issue record.
6. Infer likely cause and controllability using review evidence plus approved context.
7. Assess severity and confidence separately.
8. Recommend owner and next action with rationale.
9. Apply policy gates: auto-surface high-confidence recommendations; queue uncertain/people-impacting cases for human review.
10. Record confirmation, correction, escalation and audit metadata.
11. Track action owner, due date, status and resolution evidence.
12. Monitor recurrence and stakeholder outcomes.

### 10.1 Multi-issue example
A review says: “The caretaker was helpful, but the pool was dirty and Wi-Fi kept dropping.” Create a positive caretaker signal, a pool-maintenance issue and a connectivity issue. Do not collapse these into one negative caretaker score.

### 10.2 Owner decision hierarchy
1. Identify each distinct issue and supporting text span.
2. Determine whether the issue is within the caretaker's documented authority.
3. Check whether a property operations process, vendor, infrastructure owner or business policy controls it.
4. If evidence or responsibility is unclear, route to Operations triage rather than assign blame.
5. Record the human-confirmed owner and reason.

## 11. Stakeholder experiences and user flows

### 11.1 Caretaker flow
Sign in → view eligible feedback → open a review → inspect positive and controllable signals → view evidence and suggested action → acknowledge or challenge → see status of follow-up.

### 11.2 Operations flow
Open issue queue → filter by property/severity/recurrence → inspect evidence and context → confirm owner → create action → update status → attach resolution evidence → verify closure.

### 11.3 Business flow
Open portfolio overview → compare normalised ratings and review coverage → inspect property drivers → separate operational, listing, policy and market factors → decide intervention → monitor outcome.

### 11.4 Admin / quality flow
Maintain taxonomy and ownership matrix → review low-confidence cases → inspect corrections and audit trail → monitor model quality and data quality → update policy under change control.

## 12. Caretaker IQ — detailed experience specification

### 12.1 Review-level analysis contract
Each analysis should show source, property, date, raw rating and normalised rating; sentiment; positive signals; issue category; evidence span; severity; confidence; likely cause; recommended owner; routing explanation; suggested action; and human correction control.

### 12.2 Visibility policy
Caretakers see feedback relevant to their role and verified responsibility. They must not receive an undifferentiated list of all complaints from bookings they hosted. Sensitive performance comparisons and unsupported individual scoring are excluded.

### 12.3 Prototype mapping
The Lovable prototype demonstrates Review Feed, Caretaker Dashboard and AI Analysis. Its visible UI is a concept demonstration. Displayed dashboard metrics are prototype values and must not be treated as verified operational KPIs.

## 13. Product requirements and acceptance criteria

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-01 | Capture source metadata | P0 | Every review retains source, source ID/URL, timestamp and raw text where available |
| FR-02 | Property matching | P0 | Ambiguous matches are flagged, not silently assigned |
| FR-03 | Rating normalisation | P0 | Raw value/scale retained and /5 value calculated correctly |
| FR-04 | Sentiment extraction | P0 | Output is linked to review evidence and can be corrected |
| FR-05 | Issue extraction | P0 | Distinct complaint topics are separately represented |
| FR-06 | Positive-signal extraction | P1 | Specific positive behaviours are retained |
| FR-07 | Evidence spans | P0 | Each issue includes the source text supporting it |
| FR-08 | Severity | P0 | Severity follows a documented rubric and is distinct from sentiment |
| FR-09 | Confidence | P0 | Low-confidence cases are visibly gated for review |
| FR-10 | Ownership recommendation | P0 | Recommendation includes owner, rationale and evidence |
| FR-11 | Human correction | P0 | Users can confirm, change or escalate owner recommendations |
| FR-12 | Role-based visibility | P0 | Users only see data permitted by role/property scope |
| FR-13 | Action tracking | P1 | Owner, status, due date and resolution evidence are recorded |
| FR-14 | Recurrence detection | P1 | Repeated issues are grouped with time/property context |
| FR-15 | Portfolio comparison | P1 | Comparisons use normalised ratings and display review counts |
| FR-16 | Audit history | P0 | AI output, human changes and timestamps are traceable |

### 13.1 User story quality
Stories should be independent, negotiable, valuable, estimable, small and testable. Split stories when they mix extraction, assignment and action tracking.

### 13.2 Given–When–Then examples
- **Given** a Booking.com review rated 8/10, **when** it is normalised, **then** the stored normalised rating is 4/5 and the original 8/10 remains visible.
- **Given** a review mentions helpful staff, dirty pool and weak Wi-Fi, **when** analysis runs, **then** the output contains a positive signal and two separate issues.
- **Given** an issue has no evidence that the caretaker controls it, **when** owner routing runs, **then** it is not assigned to the caretaker solely because they hosted the booking.
- **Given** owner confidence is below the configured threshold, **when** the issue is processed, **then** it enters human triage.
- **Given** a human corrects an owner, **when** the record is saved, **then** the correction and reason are retained in the audit history.

## 14. Review data model and rating normalisation

### 14.1 Rating normalisation
Formula: **normalised rating (/5) = (raw rating ÷ source maximum) × 5**. For Booking.com 8/10 → 4/5. Preserve raw rating, source maximum, normalised value and normalisation version.

### 14.2 Core entities
Review; Property; Platform; Booking reference (where legitimately available); Stakeholder; Issue; PositiveSignal; EvidenceSpan; OwnershipRecommendation; Action; Resolution; ModelRun; HumanCorrection; AuditEvent.

### 14.3 Data quality
Deduplicate by source ID where available; retain source timestamps; flag missing property identity; distinguish missing ratings from zero; avoid aggregating low-volume properties without review counts and uncertainty indicators.

## 15. AI system design, ownership logic and guardrails

### 15.1 Workflow
Detect → Diagnose → Direct → Drive. Detect feedback signals; diagnose likely issue/cause with evidence; direct to the responsible role; drive human-confirmed action and outcome.

### 15.2 Ownership matrix (initial hypothesis)
| Signal | Default owner candidate | Important caveat |
|---|---|---|
| Check-in communication | Caretaker / Operations | Check roster, process and workload |
| Housekeeping cleanliness | Housekeeping / Operations | Do not infer caretaker fault without authority evidence |
| Pool cleanliness | Operations / pool vendor | Caretaker may only report or escalate |
| Heating / plumbing / electrical | Maintenance / Operations | Vendor and response process matter |
| Wi-Fi / connectivity | IT / infrastructure / Operations | Property coverage and provider context |
| Listing accuracy / photos | Business / listing owner | Not a caretaker-controlled issue |
| Occupancy policy surprise | Business / policy owner | Separate policy clarity from service behaviour |
| Road access / external access | External provider / Operations liaison | Outside direct caretaker control |

### 15.3 Caretaker premise — decision
Reject booking-host association as a sufficient assignment rule. A caretaker may receive an issue only when evidence shows the behaviour is within their documented responsibilities and there is adequate confidence. Otherwise route to the controlling function or human triage.

### 15.4 Confidence policy
Confidence thresholds must be calibrated against a human-labelled benchmark. Until validated, confidence is a triage signal, not a claim of probability. Low-confidence or people-impacting recommendations require human review.

### 15.5 Severity rubric
Severity reflects impact and urgency, not sentiment intensity. High severity may include safety, access failure or major service interruption; medium includes material amenity/service disruption; low includes minor inconvenience or preference. Operational policy must define exact thresholds.

### 15.6 Responsible AI guardrails
No automatic disciplinary decisions; no unsupported employee ranking; evidence spans required; human correction available; uncertainty visible; audit logs retained; prompt-injection content treated as untrusted review data; personal data minimised; model versions and taxonomy changes recorded.

## 16. Prototype assessment and gap analysis

### 16.1 What it demonstrates
Review Feed, Caretaker Dashboard and AI Analysis provide a tangible way to discuss review context, caretaker-level information and issue routing.

### 16.2 What it does not prove
The prototype does not prove live OTA ingestion, production model performance, persistent action tracking, real operational KPI calculations, user permissions or measurable business outcomes.

### 16.3 Validation questions
Can users understand why an issue was assigned? Can caretakers challenge incorrect attribution? Can Operations resolve a multi-issue review without losing context? Are displayed metrics traceable to source records? Does re-running analysis change and persist a result?

## 17. Non-functional requirements, security and governance

- **Security:** role-based access, least privilege, secure authentication, encrypted transport and storage.
- **Privacy:** minimise personal data; define retention, deletion and access policies.
- **Reliability:** ingestion retries, idempotency, duplicate handling and observable failures.
- **Performance:** define service-level targets after baseline measurement and integration design.
- **Explainability:** store evidence spans, model version, taxonomy version and routing rationale.
- **Auditability:** record human changes, action ownership and resolution.
- **Accessibility:** keyboard navigation, readable contrast and responsive layouts.
- **Data governance:** define source terms, permitted ingestion and platform API compliance before launch.

## 18. Metrics: North Star, KPI tree, AARRR and HEART

### 18.1 North Star candidate
**Verified Actionable Issue Resolution Rate** = eligible issue records with human-confirmed ownership and verified resolution within the defined period ÷ all eligible issue records due for resolution in that period.

### 18.2 KPI tree
- **Data quality:** ingestion coverage, property-match rate, duplicate rate, missing metadata.
- **AI quality:** issue precision/recall, issue-splitting accuracy, evidence support rate, owner accuracy, confidence calibration.
- **Workflow:** time to triage, time to first action, action completion rate, verified resolution rate.
- **Outcome:** repeat issue rate, property rating trend, negative issue recurrence, stakeholder trust.
- **Fairness:** false caretaker attribution rate and owner override rate.

### 18.3 AARRR
Acquisition: eligible stakeholder onboarding. Activation: first useful issue reviewed. Retention: repeated use in review operations. Referral: stakeholder-led adoption. Revenue: avoided costs, retention and reputation improvement, validated through a commercial model.

### 18.4 HEART
Happiness: trust and perceived fairness. Engagement: meaningful issue review and action. Adoption: role activation. Retention: repeat workflow use. Task success: correct routing and verified resolution.

### 18.5 Metric guardrails
Always display review counts and time windows. Do not compare properties with materially different coverage without qualification. Do not use raw sentiment as a caretaker performance score.

## 19. Experimentation, usability and AI evaluation

### 19.1 Usability tasks
Find a recent low-rated review; identify each issue; explain why each owner was selected; correct an incorrect owner; locate a recurring property issue; close an action with evidence.

### 19.2 AI benchmark
Create a human-labelled evaluation set with review-level and issue-level labels. Evaluate extraction precision/recall, multi-issue decomposition, evidence-span support, severity agreement, owner accuracy, confidence calibration and subgroup error patterns. Use held-out cases and versioned test sets.

### 19.3 Golden and adversarial cases
Include mixed reviews, sarcasm, vague praise, platform scale differences, low-volume properties, duplicate reviews, missing property identity, policy complaints, infrastructure failures and cross-property workload patterns.

## 20. Business model, operating model and go-to-market

### 20.1 Operating model
Operations owns the issue taxonomy and action workflow; Business owns portfolio definitions and strategic decisions; caretakers provide contextual feedback and perform eligible guest-facing actions; Admin maintains access, integrations, taxonomy and audit controls.

### 20.2 Adoption approach
Start with a shadow-mode pilot on a limited property set. Compare AI recommendations with human triage. Train users on evidence, confidence and correction. Expand only when routing quality, trust and action completion meet agreed gates.

### 20.3 Commercial hypothesis
Potential value comes from reduced manual review handling, faster issue resolution, fewer repeat failures and stronger guest reputation. Quantify only after baseline measurement and a controlled pilot.

## 21. Roadmap, delivery plan and release gates

| Phase | Focus | Exit gate |
|---|---|---|
| 0. Discovery | Validate roles, workflows, data access and ownership | Approved taxonomy and responsibility matrix |
| 1. Foundation | Import, identity, rating normalisation and review store | Data quality checks pass |
| 2. Intelligence | Issue extraction, evidence, splitting, confidence and owner recommendation | Human benchmark meets agreed quality thresholds |
| 3. Pilot | Caretaker IQ and Operations shadow workflow | Trust, fairness and usability gates pass |
| 4. Action loop | Action assignment, status, resolution evidence and recurrence | Verified closure can be measured |
| 5. Portfolio | Business insights and cross-property analysis | Coverage and comparability are adequate |

## 22. Risks, dependencies and decision log

### 22.1 Risks
- Misclassification or incorrect issue splitting.
- False caretaker attribution and loss of trust.
- Low review volume or biased platform coverage.
- Incorrect property/booking matching.
- Confusing correlation with root cause.
- Unverified prototype behaviour presented as production capability.
- Platform API restrictions and privacy obligations.

### 22.2 Dependencies
Review source access; property master data; role and responsibility mapping; action-management process; stakeholder participation; human-labelled benchmark; security/privacy review.

### 22.3 Decision log
| Decision | Status | Rationale |
|---|---|---|
| Build shared review-intelligence foundation | Proposed | Supports all three stakeholder groups |
| Prototype Caretaker IQ first | Selected for concept prototype | Tests the fairness-sensitive caretaker assumption |
| Route by controllability, not booking association | Product principle | Reduces unsupported attribution |
| Normalise ratings to /5 | Required | Platform scales differ |
| Use human review for uncertain cases | Required guardrail | Protects trust and accountability |
| Delay autonomous assignment | Recommended | Requires benchmark evidence first |

### 22.4 Final recommendation
Build the shared intelligence foundation first, with Caretaker IQ as the prototype wedge. Prove that the product can interpret review text, split issues, explain routing and protect people from out-of-scope attribution. Then extend into Operations action tracking and Business portfolio diagnosis.

---

## Appendix A. Supplied dataset analysis

The workbook contains 46 synthetic-but-realistic reviews: Airbnb 18, Booking.com 14 and Google 14. The sample mean normalised rating was previously calculated at approximately 3.47/5. Treat all sample statistics as descriptive of this assessment workbook, not actual Spacez business performance.

| Property | Reviews | Mean normalised rating | Sample signal |
|---|---:|---:|---|
| Hilltop Haven | 7 | 2.68 | Listing accuracy, Wi-Fi and occupancy-policy concerns |
| Vineyard Villa | 7 | 2.79 | Cleanliness / housekeeping recurrence |
| Misty Estate | 7 | 3.36 | Mixed feedback; inspect issue-level drivers |
| Cliffside Retreat | 6 | 3.54 | Heating complaints |
| Coorg Canopy | 5 | 3.55 | Check-in pattern needs workload/process context |
| Serenity Villa | 7 | 4.09 | Pool cleanliness recurrence despite higher mean |
| Backwater Bungalow | 7 | 4.32 | No reviews at or below 3/5 in this sample |

Ratings must be normalised before cross-platform comparison. Small samples should be displayed with counts and uncertainty.

## Appendix B. Research interview guide

Use open questions and ask for a recent concrete example. Avoid leading participants toward an AI solution.

### Caretaker
- Tell me about the last guest complaint you handled.
- Which parts could you personally fix?
- Which issues required Operations, a vendor or management?
- How are you informed when a review mentions your work?
- What would make feedback feel fair or unfair?
- How should you challenge an incorrect assignment?

### Operations
- How are reviews converted into maintenance or service tasks today?
- How do you identify repeat issues across properties?
- What information is required before assigning an owner?
- How do you verify resolution?
- Which issues are commonly misrouted?

### Business / Portfolio
- Which review signals influence pricing, listing or investment decisions?
- How do you compare properties with different review counts and platform scales?
- Which patterns would trigger intervention?
- What would make you trust or distrust an AI-generated portfolio insight?

### Usability debrief
- What did you expect to happen?
- Which recommendation was unclear?
- What evidence was missing?
- Did you feel the owner recommendation was fair?
- What would you change before using this in a live workflow?

## Appendix C. Glossary and assumptions

**Issue:** a distinct complaint or service/property concern extracted from a review.  
**Positive signal:** specific praise or behaviour worth retaining.  
**Evidence span:** source text supporting an extracted signal.  
**Controllability:** degree to which a stakeholder can influence or resolve the issue.  
**Owner recommendation:** explainable suggested accountable role, subject to confirmation.  
**Verified resolution:** an action marked complete with supporting evidence or confirmation.

Assumptions remain hypotheses until validated with Spacez stakeholders and operational data. The supplied workbook is synthetic-but-realistic. No completed interviews, production integrations, deployed AI model or measured business outcomes are claimed.
