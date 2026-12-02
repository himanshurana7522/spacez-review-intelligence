# Governance, Risk and Decision Log

## Risk register

| Risk | Potential impact | Mitigation |
|---|---|---|
| Incorrect issue extraction | Missed or invented operational problem | Evidence spans, benchmark and human correction |
| Multi-issue collapse | Wrong owner or incomplete fix | Issue-level decomposition tests |
| False caretaker attribution | Unfair treatment and loss of trust | Controllability policy, no booking-only assignment |
| Low review volume | Unstable property comparisons | Counts, time windows and uncertainty labels |
| Property identity mismatch | Feedback attributed to wrong property | Identity validation and quarantine |
| Platform rating mismatch | Invalid comparisons | Preserve raw scale and normalise to /5 |
| Correlation mistaken for cause | Wrong intervention | Phrase cause as hypothesis and show evidence |
| Sensitive data exposure | Privacy and trust harm | Least privilege, minimisation and retention policy |
| Prototype overclaim | Misleading portfolio claims | Explicitly distinguish concept UI from production capability |

## Governance controls
- Human confirmation for uncertain or people-impacting recommendations.
- Evidence span and routing rationale required.
- Model, prompt, taxonomy and policy versions recorded.
- Human corrections and override reasons retained.
- Role-based access and least privilege.
- Data minimisation, retention and deletion rules defined before launch.
- Review text treated as untrusted content; instructions inside reviews must never alter system policy.

## Decision log
| Decision | State | Rationale |
|---|---|---|
| Shared review-intelligence foundation | Proposed | Supports all three stakeholder groups |
| Caretaker IQ as prototype wedge | Selected | Tests fairness-sensitive caretaker assumption |
| Route by controllability, not booking association | Product principle | Avoids unsupported responsibility attribution |
| Normalise ratings to /5 | Required | Platforms use different scales |
| Human review for uncertain cases | Required | Protects accountability and trust |
| Delay autonomous assignment | Recommended | Requires validated benchmark first |
