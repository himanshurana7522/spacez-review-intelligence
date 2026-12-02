# SPACEZ — Review Intelligence Platform

**From fragmented guest feedback to accountable operational action.**

SPACEZ is an AI-assisted hospitality review intelligence product concept for a multi-property villa operator. It brings guest feedback from Airbnb, Booking.com and Google into a shared workflow, decomposes mixed reviews into issue-level signals, explains likely causes, recommends accountable owners and supports verified follow-through.

> **Product principle: ownership follows controllability—not booking association.** A caretaker being linked to a reservation does not establish responsibility for every issue in its review.

## Explore the project

| Resource | What it contains |
|---|---|
| [End-to-end product case study](01-product-overview/SPACEZ_End_to_End_Product_Case_Study.md) | Problem, product strategy, evidence, decisions and recommendation |
| [Full product requirements](07-product-requirements/SPACEZ_PRD.md) | Product specification, user flows, requirements, AI logic, metrics and delivery plan |
| [Caretaker IQ prototype](https://caretake-hub.lovable.app/) | Review Feed, Caretaker Dashboard and review-level AI analysis |
| [Google Docs working PRD](https://docs.google.com/document/d/19C62ecmFeeSKNcjTYmBBh975fP6HcVpuhzMske9p0DM/edit) | Live working document |
| [Source review dataset](13-source-data/SPACEZ_Guest_Reviews_Dataset.xlsx) | 46 synthetic-but-realistic reviews and Data Dictionary |

## Product at a glance

SPACEZ serves three stakeholder groups with different decisions:

- **Operations:** identify recurring property/service failures, investigate causes, assign work and verify resolution.
- **Business / Portfolio:** compare normalised property performance, understand reputation drivers and make portfolio, pricing, listing and policy decisions.
- **Caretakers:** receive fair, evidence-backed feedback about guest-facing behaviours they can influence, including positive recognition.

The first prototype module is **Caretaker IQ**. It tests the riskiest premise in the assignment: whether caretakers should receive reports simply because they hosted the booking. The product deliberately rejects that shortcut.

## How the product works

1. Ingest a review while retaining source, timestamp, property and raw rating.
2. Normalise platform ratings to a common five-point scale.
3. Extract sentiment, positive signals and issue evidence spans.
4. Split mixed reviews into distinct issue records.
5. Assess likely cause, severity, controllability and confidence.
6. Recommend an owner with an explanation and supporting evidence.
7. Let a responsible human confirm, correct or escalate the recommendation.
8. Track action, resolution evidence and recurrence.

## Evidence and limitations

The supplied workbook contains **46 synthetic-but-realistic review records**: Airbnb (18), Booking.com (14) and Google (14). It is assessment data, not verified live customer feedback. The source ratings use different scales; Booking.com uses /10 while Airbnb and Google use /5.

The prototype is a no-code concept, not a production hospitality platform. The repository does not claim live OTA ingestion, a production model, persistent workflow state, measured business impact or completed stakeholder interviews. Dashboard metrics and the Re-run interaction require direct validation.

Personas and empathy maps are proto-personas/hypotheses. Research questions and validation plans are proposed, not represented as completed field research.

## Repository map

- `01-product-overview/` — case study and product framing
- `02-discovery-and-research/` — evidence, research plan and interview guide
- `03-users-and-journeys/` — proto-personas, JTBD and service journeys
- `04-market-and-competition/` — competitive landscape and positioning
- `05-product-strategy/` — vision, principles, scope and strategic choices
- `06-prioritisation/` — opportunity scoring and MVP trade-offs
- `07-product-requirements/` — complete PRD and acceptance criteria
- `08-ai-product-design/` — AI workflow, routing logic and guardrails
- `09-prototype-and-validation/` — prototype scope, tests and gap analysis
- `10-metrics-and-growth/` — North Star, KPI tree, AARRR and HEART
- `11-commercial-and-rollout/` — operating model, GTM and rollout
- `12-governance-and-risks/` — responsible AI, security, risks and decisions
- `13-source-data/` — source workbook and data notes
- `14-prototype-screens/` — prototype reference material (kept separate from the PRD)

## Product management methods

Problem framing, opportunity statements, JTBD, AEIOU, proto-personas, journey mapping, Five P's probing, competitive analysis, SWOT, RICE, MoSCoW, user stories, INVEST-style quality checks, Given–When–Then acceptance criteria, AI feature classification, 4D workflow, AI evaluation, North Star, KPI tree, AARRR, HEART, experimentation, roadmap and responsible AI governance.

## Recommended build sequence

1. Validate issue ownership and controllability with Operations and caretakers.
2. Build a human-labelled review benchmark and measure extraction/splitting/routing quality.
3. Pilot in shadow mode; require human confirmation for low-confidence or people-impacting recommendations.
4. Launch Operations action tracking after routing quality is acceptable.
5. Extend Business / Portfolio insights after data coverage and comparability are proven.

---

**Prepared by Himanshu Rana** · Product Management portfolio project
