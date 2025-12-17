# 08 — Observability & Ops

## Logs
- Structured logs (JSON)
- Correlation IDs per request
- Sensitive fields redaction

## Metrics (suggested)
- incident_created_total
- corrective_actions_generated_total
- corrective_actions_verified_ratio
- incidents_repeat_ratio
- api_request_duration_seconds

## Traces
- OpenTelemetry spans per request
- Integration calls traced (SCM, ticketing)

## Ops runbooks (minimal)
- DB backup/restore
- Migration rollback strategy
- Incident: API down
- Incident: DB saturation
- Token rotation for integrations
