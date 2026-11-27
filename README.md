# KrishiSathi AI — Module Documentation

This package contains 12 module-level Markdown specifications for the KrishiSathi AI crop-health intelligence platform.

## Modules
1. M01 Farmer Interface & PWA
2. M02 Multilingual & Voice Engine
3. M03 Farmer Context, Crop & Location
4. M04 Image Processing & Quality Validation
5. M05 AI Crop Disease Detection
6. M06 Symptom Intelligence
7. M07 Trust, Evidence & Uncertainty Engine
8. M08 GeoAgri Sentinel & Regional Intelligence
9. M09 Recommendation, Knowledge Retrieval & Safety
10. M10 Farmer Records, Progression & Offline Sync
11. M11 Expert Verification & Administration
12. M12 Notifications & Alert Management

## Important implementation boundary
These files are engineering specifications, not evidence that the corresponding features are already implemented. For a 24-hour two-person hackathon, prioritize P0 items in each module and build a working end-to-end workflow before adding optional features.

## Recommended MVP
- One crop and only model-supported disease classes (tomato is a practical starting point).
- Hindi + English.
- Real image inference.
- Image quality checks and symptom questionnaire.
- Uncertainty/abstention.
- Curated, source-backed guidance.
- Farmer reports and basic nearby clustering.
- In-app early-warning alert with simulated data clearly labeled.
- MongoDB report history.

## Stack
React + Vite + TypeScript + Tailwind; FastAPI; MongoDB; MobileNetV3 or another evaluated model; OpenCV; IndexedDB/PWA; optional Firebase Cloud Messaging.

## Safety and privacy
Do not claim an outbreak based on one unverified report. Do not expose exact farmer coordinates. Do not invent pesticide details. Do not claim model accuracy without evaluation. Human medical diagnosis is outside this crop-health product's scope.
