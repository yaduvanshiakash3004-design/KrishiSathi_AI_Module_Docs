# M12 — Notifications & Alert Management

## 1. Purpose
Deliver timely, relevant and understandable alerts to farmers based on local evidence, preferences and verified risk rules.

## 2. Alert types
- Emerging local symptom signal.
- Elevated disease-risk conditions.
- Expert-verified outbreak/advisory.
- Follow-up inspection reminder.
- Expert response available.
- Important correction or withdrawal of prior advisory.

## 3. Functional requirements
1. Store farmer's notification preferences.
2. Target alerts by crop and approximate area.
3. Use risk and evidence thresholds.
4. Separate unverified signal from confirmed advisory.
5. Include reason, affected crop/area, time window and recommended action.
6. Support Hindi/English templates.
7. Support push notifications where permission is granted.
8. Provide in-app alert history.
9. Allow acknowledgement and dismissal.
10. Deduplicate and rate-limit alerts.
11. Expire stale alerts.
12. Support alert correction/withdrawal.

## 4. Alert decision policy
A notification must not be triggered by a single unverified image alone. Use a configurable evidence policy incorporating report volume, cluster behavior, baseline deviation, report quality and review status. The exact thresholds must be validated and monitored.

## 5. Example notification
```json
{
  "alert_id": "alert_001",
  "type": "emerging_signal",
  "severity": "elevated",
  "verification_status": "unverified",
  "crop": "tomato",
  "area_label": "Example block",
  "title": "Similar leaf symptoms reported nearby",
  "message": "Multiple similar observations were submitted in the selected area.",
  "recommended_action": "Inspect your plants and seek expert guidance if symptoms appear.",
  "expires_at": "2026-12-01T00:00:00Z",
  "simulated": true
}
```

## 6. Delivery architecture
`Risk/cluster event -> alert policy -> farmer preference and area matching -> localization -> push provider + in-app inbox -> delivery status`

Possible push provider: Firebase Cloud Messaging. In-app inbox remains the fallback when push permission is denied.

## 7. Privacy and user control
- Obtain notification permission explicitly.
- Let farmers choose crops and monitoring areas.
- Do not reveal reporter identity.
- Avoid exposing exact farm locations.
- Provide mute/quiet preferences and unsubscribe controls.

## 8. Acceptance criteria
- Alerts explain why they were sent.
- Unverified and confirmed states are visually distinct.
- Duplicate alerts are suppressed.
- Stale alerts expire or are withdrawn.
- User preferences are respected.
- Push failure does not erase the in-app alert.

## 9. Hackathon priority
P0: in-app alert feed and rule-triggered demo alert.
P1: Firebase push and localized templates.
P2: adaptive alert frequency and validated forecasting integration.
