# 03 — Data model (ERD + constraints)

## 3.1 ERD (Mermaid)

```mermaid
erDiagram
  INCIDENT ||--o{ TIMELINE_EVENT : has
  INCIDENT ||--o{ ROOT_CAUSE : explains
  ROOT_CAUSE ||--o{ MISSING_CONTROL : identifies
  MISSING_CONTROL ||--o{ CORRECTIVE_ACTION : results_in

  INCIDENT {
    int id PK
    string title
    string type
    string severity
    string environment
    text business_impact
    datetime start_time
    datetime detect_time
    datetime resolve_time
    string status
    datetime created_at
  }

  TIMELINE_EVENT {
    int id PK
    int incident_id FK
    datetime timestamp
    string source
    text description
  }

  ROOT_CAUSE {
    int id PK
    int incident_id FK
    string category
    text description
    int confidence_level
  }

  MISSING_CONTROL {
    int id PK
    int root_cause_id FK
    string control_type
    text description
  }

  CORRECTIVE_ACTION {
    int id PK
    int missing_control_id FK
    string action_type
    text content
    string status
  }
```

## 3.2 Constraints / invariants (recommended)
- `Incident.start_time <= detect_time <= resolve_time` when fields exist
- `confidence_level` in [0..100]
- Only one **default** status flow: open → mitigated → resolved → closed
- CorrectiveAction status flow: proposed → accepted → implemented → verified (or rejected)

## 3.3 Indexing recommendations
- `incidents(type, severity, environment, status)`
- `timeline_events(incident_id, timestamp)`
- `root_causes(incident_id)`
- `missing_controls(root_cause_id)`
- `corrective_actions(missing_control_id, status)`

## 3.4 Multi-tenancy (phase 2+)
Add `tenant_id` on every table; enforce tenant scoping at query layer.
