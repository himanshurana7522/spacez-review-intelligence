# Opportunity Prioritisation

## Scoring approach
Use RICE as a directional framework: Reach × Impact × Confidence ÷ Effort. Scores are hypotheses until validated with stakeholder research and delivery estimates. Use MoSCoW to distinguish MVP requirements from later enhancements.

## Prioritised opportunities

| Opportunity | MoSCoW | Why now | Dependency / risk |
|---|---|---|---|
| Source metadata and property identity | Must | Without trustworthy context, all downstream analysis is unreliable | Property master data and source permissions |
| Rating normalisation | Must | Cross-platform comparison is invalid without it | Correct source scale mapping |
| Issue extraction and decomposition | Must | Converts reviews into actionable units | Taxonomy and labelled examples |
| Evidence spans | Must | Makes AI output inspectable | Span-level evaluation |
| Ownership recommendation with rationale | Must | Core review-to-action differentiator | Validated responsibility matrix |
| Confidence gating and human correction | Must | Reduces false assignment and protects trust | Human review workflow |
| Positive signal extraction | Should | Retains service strengths and avoids negative-only reporting | Positive behaviour taxonomy |
| Operations action tracking | Should | Closes the loop from insight to resolution | Action owner, due date and evidence |
| Portfolio trend views | Should | Enables business-level prioritisation | Sufficient coverage and normalisation |
| Predictive issue risk | Could / later | Potentially useful once history is reliable | Longitudinal data and model validation |
| Automated employee scoring | Won't | High fairness risk and weak causal basis | Explicitly out of scope |

## Key trade-offs
- Explainability and safe routing before automation.
- Issue-level precision before predictive analytics.
- Human-confirmed ownership before automatic assignment.
- Verified resolution before engagement/summary volume.
- Show review counts and coverage rather than overstate small-sample averages.
