# M06 — Symptom Intelligence & Differential Checks

## 1. Purpose
Use farmer answers to complement image-based candidates, identify contradictory evidence and reduce overconfident predictions.

## 2. Functional requirements
1. Ask crop- and candidate-relevant questions.
2. Use simple language and illustrations where useful.
3. Support yes/no/unknown and optional free-text responses.
4. Ask about lesion color, shape, location, spread and plant part.
5. Ask about recent progression and affected plants.
6. Record answers with timestamp.
7. Compare answers against curated symptom profiles.
8. Re-rank candidates only using documented rules or a validated model.
9. Return contradictions and missing information.
10. Escalate uncertain or serious cases.

## 3. Question design
Questions must be reviewed by an agricultural subject-matter expert. Avoid asking leading questions that force a desired diagnosis. Include “not sure” and “not observed”.

## 4. Example API
`POST /api/v1/diagnosis/{diagnosis_id}/symptoms`

Request:
```json
{
  "answers": [
    {"question_id": "leaf_spots_rings", "answer": "yes"},
    {"question_id": "yellow_halo", "answer": "unknown"}
  ]
}
```

Response:
```json
{
  "diagnosis_id": "diag_123",
  "symptom_match": "partial",
  "supporting_findings": ["concentric_rings"],
  "contradictions": [],
  "next_action": "show_candidate_with_uncertainty"
}
```

## 5. Data
- `symptom_questions`: crop, disease_code, question, options, language, expert_review_status.
- `symptom_profiles`: disease_code, required/typical symptoms, exclusions, source.
- `symptom_answers`: diagnosis_id, question_id, answer, created_at.

## 6. Acceptance criteria
- Farmer can answer “not sure”.
- Symptom results are traceable to question IDs and knowledge version.
- Conflicting symptoms lower certainty or trigger review; they do not silently disappear.
- Rules have source and version metadata.

## 7. Hackathon priority
P0: 3–5 reviewed questions for selected crop/classes.
P1: adaptive question selection.
P2: learned symptom-disease model.
