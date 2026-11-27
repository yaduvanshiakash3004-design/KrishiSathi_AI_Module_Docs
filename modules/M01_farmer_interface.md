# M01 — Farmer Interface & PWA

## 1. Purpose
Provide a simple, accessible interface through which farmers can submit crop observations, receive diagnosis results, read advisories, manage reports and receive local alerts.

## 2. Users
- Farmer
- Agricultural expert (limited review interface)
- Administrator (separate dashboard)

## 3. Functional requirements
1. Language selection (Hindi and English for MVP; architecture supports additional Indian languages).
2. Farmer onboarding with optional profile and preferred crops.
3. Crop, variety (optional), growth-stage and location selection.
4. Capture/upload image from camera or gallery.
5. Image preview, retake and upload progress.
6. Guided symptom questionnaire.
7. Diagnosis result with candidate diseases, uncertainty and evidence.
8. Recommendation view with source references and safety notices.
9. Report history and report detail.
10. Nearby alert feed and alert preferences.
11. Report unfamiliar symptoms.
12. Offline access to cached reports and static guidance.
13. Sync queued reports when connectivity returns.

## 4. Main screens
- Welcome / language selection
- Farmer profile and consent
- Home dashboard
- New crop observation
- Image capture and quality feedback
- Symptom questions
- Diagnosis result
- Management guidance
- Nearby disease alerts / map
- My reports and progression timeline
- Settings / location / notification preferences

## 5. User workflow
1. Farmer chooses language.
2. Farmer chooses crop and growth stage.
3. Farmer selects current location or enters it manually.
4. Farmer captures or uploads a leaf/plant image.
5. UI displays image quality feedback and allows retake.
6. Farmer answers relevant symptom questions.
7. Frontend submits an observation to the API.
8. Frontend displays diagnosis candidates and confidence context.
9. Farmer opens evidence-backed guidance or requests expert review.
10. Report is saved and made available in history.

## 6. API dependencies
- `GET /api/v1/crops`
- `GET /api/v1/languages`
- `POST /api/v1/observations`
- `POST /api/v1/diagnosis/analyze`
- `POST /api/v1/diagnosis/{id}/symptoms`
- `GET /api/v1/diagnosis/{id}`
- `GET /api/v1/reports`
- `GET /api/v1/reports/{id}`
- `GET /api/v1/alerts`
- `PATCH /api/v1/farmer/preferences`

## 7. Frontend technical design
- React + Vite + TypeScript + Tailwind CSS.
- React Router for navigation.
- Fetch/Axios client with centralized error handling.
- PWA service worker for app shell and static assets.
- IndexedDB for queued observations and cached reports.
- Do not store access tokens or sensitive data in insecure browser storage.
- Accessible labels, large touch targets and readable typography.

## 8. Offline behavior
Offline mode can display previously downloaded reports and cached guidance. New cloud diagnosis, live weather and server-side alerts require connectivity unless an on-device model is separately implemented. Queue user-approved submissions with a client-generated idempotency key.

## 9. Acceptance criteria
- Farmer can select Hindi or English.
- Farmer can submit a supported crop image and symptom answers.
- Upload errors are recoverable and do not silently discard the image.
- Diagnosis result clearly distinguishes candidate, unable-to-identify and pending-review states.
- Farmer can reopen a saved report.
- Cached reports remain readable offline.
- Location and notification permissions are optional and explained.

## 10. Hackathon priority
P0: language selection, crop selection, upload, symptom flow, result, guidance, report history.
P1: PWA caching, nearby alerts, map.
P2: advanced accessibility and full offline submission sync.
