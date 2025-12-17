# 04 — API specification (MVP)

Base URL: `/api/v1`

## Authentication
- MVP: optional (local). Production: **OIDC** (Auth Code + PKCE) with RBAC.

## Endpoints

### Create incident
`POST /incidents`
```json
{
  "title": "CI pipeline leaked AWS keys",
  "type": "security",
  "severity": "high",
  "environment": "prod",
  "business_impact": "Credential exposure; risk of account compromise.",
  "start_time": "2025-12-17T08:00:00Z",
  "detect_time": "2025-12-17T08:05:00Z",
  "resolve_time": null
}
```

### List incidents
`GET /incidents`

### Add timeline event
`POST /incidents/{incident_id}/timeline`
```json
{
  "timestamp": "2025-12-17T08:06:00Z",
  "source": "system",
  "description": "GitHub Secret Scanning alert triggered"
}
```

### Add root cause
`POST /incidents/{incident_id}/root-causes`
```json
{
  "category": "tech",
  "description": "Pipeline step echoed credentials into build logs",
  "confidence_level": 80
}
```

### Add missing control
`POST /root-causes/{root_cause_id}/missing-controls`
```json
{
  "control_type": "CI",
  "description": "No secret-masking; no log redaction; lack of pre-merge checks"
}
```

### Generate corrective actions (rule-based v1)
`POST /missing-controls/{missing_control_id}/actions/generate`

### Export incident (JSON)
`GET /incidents/{incident_id}/export`

## Error model (recommended)
- 400 validation
- 401/403 authz
- 404 not found
- 409 conflicts (state transitions)
- 500 unexpected

## Versioning
- Path-based versioning `/api/v1`
- Backward-compatible changes within major version only
