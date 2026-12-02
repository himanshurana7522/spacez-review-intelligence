# Metrics Framework

## North Star candidate
**Verified Actionable Issue Resolution Rate**

Numerator: eligible issue records due in the measurement period that have a human-confirmed owner and verified resolution.  
Denominator: all eligible issue records due for resolution in the same period.

Define eligibility, due date, resolution evidence and reporting window before launch.

## KPI tree

| Layer | Metric | Why it matters |
|---|---|---|
| Data quality | Ingestion coverage | How much eligible feedback is captured |
| Data quality | Property match rate | Whether feedback is attributed to the right property |
| Data quality | Duplicate rate | Prevents inflated trends |
| AI quality | Issue precision / recall | Whether relevant issues are extracted |
| AI quality | Multi-issue splitting accuracy | Whether distinct problems remain separate |
| AI quality | Evidence support rate | Whether outputs are grounded in text |
| AI quality | Owner accuracy | Whether routing is correct |
| Fairness | False caretaker attribution rate | Detects harmful responsibility errors |
| Workflow | Time to first action | Measures speed from insight to action |
| Workflow | Verified resolution rate | Measures completed fixes |
| Outcome | Repeat issue rate | Measures whether fixes prevent recurrence |
| Trust | Human override rate and trust survey | Detects poor recommendations or low adoption |

## AARRR
- Acquisition: eligible stakeholders invited and onboarded.
- Activation: first review successfully triaged and understood.
- Retention: stakeholders repeatedly use the review-to-action workflow.
- Referral: users recommend the workflow to adjacent teams.
- Revenue: commercial value from reduced handling effort, fewer repeat failures and improved reputation; quantify after baseline measurement.

## HEART
Happiness: perceived usefulness, trust and fairness.  
Engagement: meaningful issue review and action.  
Adoption: stakeholder activation by role.  
Retention: repeat workflow use.  
Task success: correct routing and verified resolution.

## Guardrails
Display review counts and date windows. Do not compare properties with materially different coverage without qualification. Do not use raw sentiment or low-volume averages as caretaker performance scores. Targets must be set after baselines and pilot data exist.
