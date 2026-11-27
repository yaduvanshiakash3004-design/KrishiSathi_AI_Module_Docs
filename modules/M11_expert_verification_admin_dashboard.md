# M11 — Expert Verification & Administration

## 1. Purpose
Provide an accountable human-review process for uncertain diagnoses, emerging symptom clusters and agricultural advisories.

## 2. Roles
- Agricultural expert: review assigned cases and provide domain guidance.
- Administrator: manage accounts, content, permissions and system operations.
- Research/analyst role: access aggregated, privacy-protected statistics only.

## 3. Functional requirements
1. Secure role-based access.
2. Expert case queue.
3. Case dossier containing crop, approximate location, images, symptoms and AI output.
4. Review status: pending, in_review, verified, rejected, needs_more_information.
5. Expert comments and corrected disease identification.
6. Evidence/source attachment.
7. Escalation of unknown symptom clusters.
8. Review history and audit log.
9. Advisory knowledge approval workflow.
10. Admin controls for alert thresholds and content status.
11. Aggregated district/crop analytics.
12. Export only privacy-safe data.

## 4. Review workflow
`AI uncertainty or emerging cluster -> case created -> expert assignment -> review -> decision -> farmer notification / cluster status update`

Only authorized reviewers may mark a case as expert-verified. Verification must record reviewer identity, timestamp and supporting rationale.

## 5. API contracts
- `GET /api/v1/expert/cases`
- `GET /api/v1/expert/cases/{id}`
- `POST /api/v1/expert/cases/{id}/review`
- `GET /api/v1/admin/analytics`
- `PATCH /api/v1/admin/knowledge/{id}`

## 6. Security
- Enforce RBAC server-side.
- Do not rely on hidden frontend controls as authorization.
- Log sensitive administrative actions.
- Limit image access to assigned/authorized cases.
- Protect farmer identity and precise location.
- Require secure authentication and session management.

## 7. Acceptance criteria
- Farmer cannot access expert/admin endpoints.
- Expert can review only authorized cases.
- Every verification decision is auditable.
- Unverified clusters remain clearly labeled.
- Analytics do not expose individual farmer identities or exact coordinates.

## 8. Hackathon priority
P0: simple expert review queue with simulated expert account.
P1: review actions and cluster verification.
P2: full admin content management and analytics.
