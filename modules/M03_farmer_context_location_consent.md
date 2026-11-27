# M03 — Farmer Context, Crop & Location

## 1. Purpose
Capture the minimum context needed to interpret crop observations and provide relevant local information while respecting farmer privacy.

## 2. Context fields
- Farmer account or anonymous session identifier.
- Preferred language.
- Crop and optional variety.
- Growth stage.
- Sowing/transplanting date (optional).
- Observation date/time.
- District/block/village or approximate coordinates.
- Optional field identifier.
- Consent and location-sharing preferences.

## 3. Functional requirements
1. Allow manual location entry when GPS is unavailable or denied.
2. Ask permission before accessing device location.
3. Explain why location is needed (nearby alerts and local context).
4. Support approximate location for community aggregation.
5. Allow location permission to be revoked.
6. Allow farmer to edit crop and growth-stage information.
7. Avoid collecting exact farm coordinates unless needed and explicitly consented.
8. Support anonymous or pseudonymous reporting where possible.

## 4. Location privacy
- Do not expose farmer identity or exact farm coordinates in public maps.
- Aggregate reports into geographic cells or administrative areas.
- Apply minimum-count thresholds before displaying a cluster.
- Restrict exact coordinates to authorized backend workflows.
- Define retention and deletion rules.
- Do not infer a farmer's location when permission or manual selection is absent.

## 5. API contracts
- `POST /api/v1/farmers/profile`
- `PATCH /api/v1/farmers/preferences`
- `POST /api/v1/observations`
- `GET /api/v1/locations/suggest`
- `GET /api/v1/farmers/me`

## 6. Data model
`farmer_profiles`:
- `_id`
- `auth_subject`
- `preferred_language`
- `preferred_crops[]`
- `location_sharing_enabled`
- `notification_preferences`
- `created_at`, `updated_at`

Observation location:
- `district`, `block`, `village` (optional)
- `geo_cell` (privacy-preserving aggregation key)
- `coordinates` (restricted, optional)
- `location_precision`
- `consent_version`

## 7. Validation
- Validate coordinate ranges.
- Reject impossible crop-stage combinations where a configured rule exists.
- Validate timestamps and timezone handling.
- Do not trust client-provided farmer IDs; derive identity from authenticated session.

## 8. Acceptance criteria
- User can proceed without GPS using manual location.
- Location consent is explicit and revocable.
- Public outputs do not reveal exact farm coordinates or personal identity.
- Observation retains location precision and consent metadata.

## 9. Hackathon priority
P0: crop, growth stage, manual district selection and optional GPS consent.
P1: geo-cell aggregation and preference management.
P2: detailed farm/field management.
