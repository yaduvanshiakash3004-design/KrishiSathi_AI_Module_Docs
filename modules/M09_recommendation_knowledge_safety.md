# M09 — Recommendation, Knowledge Retrieval & Safety

## 1. Purpose
Deliver practical crop-management guidance grounded in curated, traceable agricultural sources.

## 2. Functional requirements
1. Maintain crop/disease-specific knowledge records.
2. Store source name, URL/reference, publication/review date and reviewer.
3. Retrieve guidance matching crop, disease candidate and context.
4. Present symptoms and preventive practices.
5. Separate cultural, sanitation, biological and chemical guidance.
6. Include limitations and when to consult an expert.
7. Show source references to the farmer.
8. Version guidance and support content review/withdrawal.
9. Prevent LLM output from adding unsupported treatment details.
10. Provide language-specific rendering of approved content.

## 3. Safety rules
- Do not invent pesticide brands, active ingredients, dosages, mixtures, intervals or pre-harvest periods.
- Chemical use details must come from current authoritative product labels and applicable official recommendations.
- Preserve structured numbers and units during translation.
- Include protective equipment, re-entry and harvest restrictions only when supported by the authoritative source.
- If reliable guidance is unavailable, say so and refer to an expert.
- Avoid presenting general information as a prescription.

## 4. Retrieval flow
`Diagnosis candidate -> crop/context filters -> retrieve approved knowledge -> safety validation -> language rendering -> source display`

A language model may simplify or explain retrieved material, but it must not create new treatment facts.

## 5. API contracts
- `GET /api/v1/knowledge/{crop}/{disease}`
- `POST /api/v1/recommendations/generate`
- `GET /api/v1/recommendations/{id}`

Example response:
```json
{
  "recommendation_id": "rec_123",
  "status": "available",
  "actions": [
    {
      "type": "monitoring",
      "text": "Inspect additional plants for similar symptoms."
    }
  ],
  "sources": [
    {"title": "Reviewed crop advisory", "source_id": "source_001"}
  ],
  "chemical_guidance_available": false,
  "expert_review_recommended": true
}
```

## 6. Data model
- `disease_knowledge`: crop, disease_code, symptoms, prevention, management, source_ids, review_status, version.
- `knowledge_sources`: source_id, title, publisher, URL, date, reviewer, validity_status.
- `recommendations`: diagnosis_id, actions, source_ids, language, generated_at.

## 7. Acceptance criteria
- Every actionable recommendation has a source or is clearly labeled as general non-chemical guidance.
- Unsupported chemical details are omitted.
- Source and review status are visible.
- Stale or withdrawn content is not served.
- Low-confidence diagnosis does not produce definitive treatment instructions.

## 8. Hackathon priority
P0: curated guidance for selected tomato classes, sources and preventive measures.
P1: retrieval service and language rendering.
P2: expert content management and expanded crop library.
