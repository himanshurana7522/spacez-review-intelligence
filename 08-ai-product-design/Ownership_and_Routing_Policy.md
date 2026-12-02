# Ownership and Routing Policy

## Principle
**Ownership follows controllability—not booking association.** A caretaker's association with a reservation is not sufficient evidence that they caused or can resolve every issue in its review.

## Routing decision sequence
1. Split the review into distinct issue and positive-signal records.
2. Attach the exact text span supporting each record.
3. Identify the likely issue domain and required context.
4. Check the documented authority of each potential owner.
5. Assess evidence quality and confidence.
6. Recommend the role with the strongest control over the issue.
7. If authority or cause is unclear, route to Operations triage.
8. Require human confirmation for low-confidence or people-impacting cases.
9. Record the final owner, rationale and any override.

## Initial responsibility hypotheses

| Issue domain | Default owner candidate | Required checks |
|---|---|---|
| Check-in communication | Caretaker / Operations | Roster, handover, arrival process and workload |
| Housekeeping | Housekeeping / Operations | Vendor scope, inspection and escalation authority |
| Pool cleanliness | Operations / pool vendor | Maintenance schedule, vendor responsibility and caretaker escalation path |
| Heating, plumbing, electrical | Maintenance / Operations | Fault evidence, vendor SLA and access |
| Wi-Fi / connectivity | IT / infrastructure / Operations | Provider status, property equipment and outage context |
| Listing accuracy / photos | Business / listing owner | Listing version and content ownership |
| Occupancy policy surprise | Business / policy owner | Policy wording, booking terms and disclosure |
| Road / external access | External provider / Operations liaison | External dependency and guest communication |

These are starting hypotheses and must be validated against Spacez's actual operating model.

## Multi-issue example
Review: “The caretaker was helpful, but the pool was dirty and Wi-Fi kept dropping.”

Expected output:
- Positive signal: helpful caretaker interaction.
- Issue 1: pool cleanliness → Operations / pool vendor candidate.
- Issue 2: Wi-Fi reliability → infrastructure / Operations candidate.

Do not assign all three signals to the caretaker.

## Confidence and escalation
Confidence must be calibrated on a human-labelled benchmark. Until calibration is complete, confidence is a triage label rather than a probability. Unknown owner, ambiguous property, missing evidence or conflicting signals should trigger review—not forced assignment.

## Audit requirements
Store source text span, model/taxonomy version, candidate owner, confidence, final owner, human correction, correction reason and timestamps.
