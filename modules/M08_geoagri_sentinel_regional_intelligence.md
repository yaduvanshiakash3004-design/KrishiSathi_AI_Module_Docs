# M08 — GeoAgri Sentinel & Regional Intelligence

## 1. Purpose
Aggregate privacy-protected crop observations to identify unusual local patterns and provide evidence-based early-warning signals to nearby farmers and experts.

## 2. Core concepts
- Individual report: one farmer observation.
- Cluster: multiple similar reports in a geographic/time window.
- Emerging signal: unusual pattern requiring review.
- Confirmed outbreak: only after the authorized verification process.
These states must never be conflated.

## 3. Functional requirements
1. Ingest crop observations with consented approximate location.
2. Group reports by crop, symptom/disease candidate, area and time.
3. Deduplicate repeated submissions.
4. Detect unusual increases against a local baseline.
5. Consider report reliability and expert verification.
6. Add disease-specific weather suitability as contextual evidence.
7. Track cluster growth and decay.
8. Display privacy-preserving map cells.
9. Create emerging-signal cases for expert review.
10. Generate targeted alerts only when configured evidence criteria are met.
11. Suppress duplicate or stale alerts.
12. Keep unverified and confirmed states visually distinct.

## 4. Risk factors
- Recent report count and rate of change.
- Geographic proximity and cluster density.
- Crop and growth stage.
- Historical local baseline.
- Image/model quality and symptom agreement.
- Reporter/report reliability controls.
- Expert verification.
- Disease-specific environmental suitability.

Do not treat weather as proof of disease. Do not label an outbreak from one report. Thresholds must be evaluated against historical or simulated data and clearly labeled in demos.

## 5. Suggested first implementation
For a hackathon, use a simple grid/geohash or administrative-area grouping, a rolling time window and a baseline comparison. Seeded demo data must be labeled “simulated”.

## 6. API contracts
- `GET /api/v1/regional/risk?crop=tomato`
- `GET /api/v1/regional/clusters`
- `GET /api/v1/regional/map`
- `POST /api/v1/regional/reports`
- `GET /api/v1/regional/clusters/{id}`

Example cluster:
```json
{
  "cluster_id": "cluster_001",
  "crop": "tomato",
  "signal_status": "emerging_signal_unverified",
  "area_label": "Example block",
  "time_window": "last_7_days",
  "report_count": 8,
  "risk_level": "elevated",
  "evidence_summary": ["report_count_above_local_baseline"],
  "simulated": true
}
```

## 7. Privacy and abuse prevention
- Use approximate geographic cells for public maps.
- Enforce minimum report counts.
- Rate-limit submissions.
- Detect duplicates and suspicious bursts.
- Avoid exposing farmer identity or exact farm coordinates.
- Provide correction and appeal paths.
- Restrict cluster verification to authorized experts/admins.

## 8. Acceptance criteria
- Similar reports can be grouped by crop, area and time.
- A cluster is labeled unverified until reviewed.
- Alert explanation lists the signals that triggered it.
- Public map hides precise locations.
- Simulated data is visibly marked.
- A single unverified report cannot create a confirmed outbreak.

## 9. Hackathon priority
P0: nearby report list, basic clustering, elevated-risk signal and demo alert.
P1: map, historical baseline and weather context.
P2: validated forecasting and authority integrations.
