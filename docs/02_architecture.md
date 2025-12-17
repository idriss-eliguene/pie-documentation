# 02 — Architecture (with schemas)

This document provides **system architecture** and **schemas** for PIE.

## 2.1 C4 — System Context

```mermaid
flowchart LR
  U["Users: SRE / DevSecOps / Incident Manager"] -->|Browser| FE["PIE Web UI"]
  U -->|API clients| API["PIE API"]

  FE --> API
  API --> DB[("PostgreSQL")]
  API --> OBJ[("Object Storage: Reports/Attachments")]
  API --> IDP["SSO / OIDC Provider"]

  API --> TICKET["Jira / GitLab Issues / Linear"]
  API --> SCM["GitHub / GitLab"]
  API --> OBS["Observability: Logs/Metrics/Traces"]
  API --> EVID["Evidence Sources: SIEM, Monitoring, Cloud Logs"]

```

### Notes
- PIE integrates with ticketing and SCM to **push corrective actions** as PRs/issues.
- Evidence is referenced (links) and optionally stored as attachments.

---

## 2.2 Container / Service Architecture

```mermaid
flowchart TB
  subgraph Client
    FE["Next.js Web UI"]
  end

  subgraph Platform
    API["FastAPI Service"]
    WQ["Worker / Background Jobs - optional in MVP"]
    DB[("PostgreSQL")]
    OBJ[("S3 / Blob Storage")]
    CACHE[("Redis - optional")]
  end

  subgraph Integrations
    IDP["OIDC / SSO"]
    SCM["GitHub / GitLab"]
    TICKET["Jira / Linear"]
    OTEL["OpenTelemetry Collector"]
  end

  FE -->|HTTPS| API
  API --> DB
  API --> OBJ
  API -->|async tasks| WQ
  WQ --> DB
  API --> IDP
  API --> SCM
  API --> TICKET
  API --> OTEL

```

### MVP deployment simplification
For MVP, **WQ** and **CACHE** are optional. You can ship with just FE+API+DB.

---

## 2.3 Data-flow schema (Incident → Control)

```mermaid
sequenceDiagram
  autonumber
  participant User as SRE/DevSecOps
  participant FE as Web UI
  participant API as PIE API
  participant DB as PostgreSQL
  participant SCM as GitHub/GitLab
  participant Ticket as Jira/Issues

  User->>FE: Create incident (structured)
  FE->>API: POST /incidents
  API->>DB: Insert Incident
  API-->>FE: incident_id

  User->>FE: Add timeline events
  FE->>API: POST /incidents/{id}/timeline
  API->>DB: Insert TimelineEvent

  User->>FE: Add root causes + missing controls
  FE->>API: POST /incidents/{id}/root-causes
  API->>DB: Insert RootCause
  FE->>API: POST /root-causes/{id}/missing-controls
  API->>DB: Insert MissingControl

  User->>FE: Generate corrective actions
  FE->>API: POST /missing-controls/{id}/actions/generate
  API->>DB: Insert CorrectiveAction(s)

  User->>FE: Create PR/Issue for action
  FE->>API: POST /integrations/scm/pr (future)
  API->>SCM: Open PR with snippet
  API->>Ticket: Create/Link ticket
```

---

## 2.4 Deployment schema (Cloud)

```mermaid
flowchart LR
  subgraph VPC/VNET
    LB[Ingress / Load Balancer] --> API[API Pods]
    LB --> FE[Web UI Pods]
    API --> DB[(Managed PostgreSQL)]
    API --> OBJ[(S3/Blob)]
    API --> OTEL[OTEL Collector]
  end

  API --> IDP[OIDC Provider]
  API --> SCM[GitHub/GitLab]
  API --> Ticket[Jira/Issues]
```

---

## 2.5 Recommended non-functional requirements
- **Availability**: MVP target 99.5% (later 99.9%)
- **RPO/RTO**: RPO <= 15 min, RTO <= 2 h
- **Auditability**: immutable audit trail for action/status changes
- **Security**: SSO, least privilege, encryption at rest + in transit
- **Data residency**: optional per tenant
