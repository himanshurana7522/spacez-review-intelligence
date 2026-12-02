# Prototype Validation and AI Evaluation Plan

## Prototype
[Caretaker IQ prototype](https://caretake-hub.lovable.app/)

Visible areas: Review Feed, Caretaker Dashboard and AI Analysis. Treat displayed metrics as prototype values until their source and calculation are verified.

## Usability tasks
1. Find a review with a low rating and identify the property and platform.
2. Identify every separate issue in a mixed review.
3. Explain why the system recommended a particular owner.
4. Correct an owner recommendation that is outside the caretaker's authority.
5. Find a recurring issue across a property or time period.
6. Explain what evidence would be needed to close an action.
7. Locate a positive signal and explain why it should be retained.

## Measures
- Task completion and time on task.
- Misinterpretation rate for owner recommendation.
- Ability to locate supporting evidence.
- Correct issue decomposition.
- Confidence in challenging or correcting an output.
- Perceived fairness for caretaker-facing feedback.

## AI benchmark design
Build a versioned human-labelled set with labels for sentiment, positive signals, issue spans, issue categories, multi-issue boundaries, severity, likely owner, controllability and uncertainty.

Evaluate:
- Issue extraction precision and recall.
- Multi-issue decomposition accuracy.
- Evidence-span support.
- Severity agreement.
- Owner recommendation accuracy.
- Confidence calibration.
- False caretaker attribution rate.
- Error patterns by platform, property and issue type.

## Golden and adversarial cases
Mixed positive/negative reviews; sarcasm; vague praise; policy complaints; low-volume properties; duplicate records; missing property identity; platform rating scale differences; infrastructure outages; cross-property workload patterns; ambiguous caretaker authority.

## Release gates
- No live auto-assignment until routing meets agreed benchmark thresholds.
- Human review for uncertain or people-impacting cases.
- No individual performance score from raw review sentiment.
- Property identity and rating normalisation checks pass.
- Corrections and audit events are retained.
- Pilot participants understand the system's limitations.
