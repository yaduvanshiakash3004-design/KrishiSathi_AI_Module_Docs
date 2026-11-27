# M05 — AI Crop Disease Detection

## 1. Purpose
Identify supported crop disease candidates from leaf/plant images and return a structured, uncertainty-aware result.

## 2. Scope
The first demonstrator should focus on one crop (recommended: tomato) and only classes supported by the chosen dataset/model. Expand to potato and wheat after evaluation.

## 3. Functional requirements
1. Load a versioned model.
2. Validate crop and supported class list.
3. Run inference using the documented preprocessing pipeline.
4. Return ranked candidate labels and raw model scores.
5. Support healthy class where trained.
6. Detect unsupported crop/class requests.
7. Apply validated abstention thresholds.
8. Store model version and inference metadata.
9. Provide reproducible evaluation results.
10. Never present model score as calibrated probability unless calibration has been tested.

## 4. Model strategy
- Use transfer learning (e.g., MobileNetV3) for a compact baseline.
- EfficientNet may be evaluated as an alternative.
- Avoid a multi-model cascade in the 24-hour MVP.
- Keep training, validation and test sets separated.
- Avoid near-duplicate leakage between splits.
- Evaluate field-like images separately from controlled-background images.
- Do not combine datasets until class mappings and licenses are checked.

## 5. Output states
- `candidate`: one or more supported candidate classes.
- `healthy_candidate`: healthy class has strongest supported evidence.
- `unable_to_identify`: low confidence, poor image or ambiguous prediction.
- `unsupported_crop`: crop not supported.
- `model_unavailable`: inference service unavailable.

## 6. API contract
`POST /api/v1/diagnosis/analyze`

Request: image, crop, growth_stage, language, optional observation_id.

Example response:
```json
{
  "diagnosis_id": "diag_123",
  "status": "candidate",
  "crop": "tomato",
  "model_version": "tomato-mnv3-v1",
  "candidates": [
    {"disease_code": "early_blight", "model_score": 0.82},
    {"disease_code": "late_blight", "model_score": 0.11}
  ],
  "requires_symptom_check": true,
  "requires_expert_review": false
}
```

Scores above are illustrative only.

## 7. Evaluation
Report:
- Per-class precision and recall.
- Macro F1.
- Confusion matrix.
- Held-out field-image performance.
- Calibration metrics if probabilities are claimed.
- Abstention coverage and error rate.
- Inference latency and model size.

## 8. Acceptance criteria
- Model version is returned and stored.
- Unsupported/uncertain inputs can be rejected.
- Candidate labels map to curated knowledge records.
- No unsupported disease is fabricated.
- Evaluation metrics are reproducible and honestly reported.

## 9. Hackathon priority
P0: one real supported model and robust inference endpoint.
P1: calibrated abstention and second crop.
P2: edge deployment and additional crops.
