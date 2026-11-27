# M10 — Farmer Records, Progression & Offline Sync

## 1. Purpose
Maintain a useful history of crop observations and allow farmers to access saved information in low-connectivity environments.

## 2. Functional requirements
1. Save diagnosis reports and farmer symptom answers.
2. Associate reports with crop/field labels where provided.
3. Display chronological history.
4. Support repeat observations for the same plant/field.
5. Compare prior and current reports.
6. Track farmer-recorded management actions.
7. Schedule follow-up reminders.
8. Cache selected reports and approved guidance.
9. Queue offline submissions.
10. Reconcile queued submissions when online.
11. Ensure idempotent sync and conflict handling.
12. Allow farmer to delete records subject to retention/legal requirements.

## 3. Offline boundaries
- Cached reports and downloaded static guidance can be read offline.
- Cloud model inference, live weather and current regional alerts require connectivity unless separate offline services are implemented.
- UI must clearly label stale cached data and its last-updated time.

## 4. Sync design
Each offline item includes:
- `device_id`
- `client_record_id`
- `created_at_client`
- `payload`
- `schema_version`
- `idempotency_key`

Server enforces unique `(device_id, client_record_id)` or equivalent idempotency key. Use server timestamps for authoritative ordering and retain client timestamp for context.

## 5. API contracts
- `GET /api/v1/reports`
- `GET /api/v1/reports/{id}`
- `POST /api/v1/offline-sync/reconcile`
- `POST /api/v1/reports/{id}/observations`
- `DELETE /api/v1/reports/{id}`

## 6. Data model
`diagnosis_reports`:
- farmer_id
- crop
- field_label (optional)
- diagnosis_id
- image_reference
- symptom_answers
- model_version
- knowledge_version
- created_at
- status

`sync_records`:
- device_id
- client_record_id
- idempotency_key
- server_record_id
- sync_status
- synced_at

## 7. Acceptance criteria
- Farmer can view saved reports offline after they have been cached.
- Queued records sync when connectivity returns.
- Retried submissions do not create duplicate reports.
- Conflicts are reported rather than silently overwriting newer server data.
- Cached alerts display their last-updated time.

## 8. Hackathon priority
P0: server-side report history and local caching.
P1: offline submission queue and idempotent sync.
P2: multi-device conflict resolution and full field timeline.
