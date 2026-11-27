# M07 — Trust, Evidence & Uncertainty Engine

## 1. Purpose
Make system outputs transparent, cautious and traceable. This module decides when to show candidates, when to abstain and when to request expert review.

## 2. Evidence inputs
- Image quality status.
- Model candidate scores and validation state.
- Symptom agreement/contradictions.
- Supported crop and class status.
- Knowledge-base coverage.
- Expert verification status.
- Model and knowledge versions.

## 3. Functional requirements
1. Apply validated thresholds for candidate display and abstention.
2. Distinguish model score from calibrated probability.
3. Explain supporting image/symptom evidence in plain language.
4. Show alternative candidates when appropriate.
5. Show missing or contradictory evidence.
6. Abstain on unsupported crops/classes or poor images.
7. Flag high-impact or uncertain cases for expert review.
8. Maintain an audit record of decision inputs.
9. Never invent visual evidence or source citations.
10. Separate diagnosis confidence from geographic outbreak risk.

## 4. Output states
- `supported_candidate`
- `uncertain_candidate`
- `unable_to_identify`
- `unsupported_input`
- `pending_expert_review`
- `expert_verified`

## 5. Example response
```json
{
  "trust_status": "uncertain_candidate",
  "explanation": [
    "Image quality is acceptable.",
    "Some reported symptoms match the leading candidate.",
    "One important symptom has not been confirmed."
  ],
  "limitations": ["Image-only assessment cannot confirm the cause."],
  "requires_expert_review": true
}
```

## 6. Important distinction
Do not create an arbitrary “TrustScore” by adding unrelated values. If a numeric score is displayed, define its statistical meaning, validate calibration and document the test population. Otherwise use evidence labels and transparent status categories.

## 7. Acceptance criteria
- Every diagnosis can be traced to model, symptom and knowledge versions.
- System can abstain.
- Uncertainty is visible to the farmer.
- No claim of confirmed diagnosis without the defined verification process.
- Risk alerts and individual diagnosis confidence are displayed separately.

## 8. Hackathon priority
P0: explicit result states, evidence list, abstention and expert-review flag.
P1: calibration and audit dashboard.
P2: formal explainability methods.
