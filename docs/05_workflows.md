# 05 — Workflows (Incident Lifecycle)

## 5.1 Standard flow (recommended)
1. Declare incident (structured)
2. Build timeline (facts only)
3. Define root causes (hypotheses)
4. Identify missing controls
5. Generate corrective actions
6. Commit actions to SCM / ticketing
7. Track status to verification
8. Publish report and pattern signature

## 5.2 State transitions

```mermaid
stateDiagram-v2
  [*] --> open
  open --> mitigated
  mitigated --> resolved
  resolved --> closed
  closed --> [*]
```

Corrective actions:

```mermaid
stateDiagram-v2
  [*] --> proposed
  proposed --> accepted
  accepted --> implemented
  implemented --> verified
  proposed --> rejected
  accepted --> rejected
  implemented --> rejected
  verified --> [*]
  rejected --> [*]
```

## 5.3 Pattern detection (v1 heuristic)
Signature example:
- `(type=security, control_type=CI, component=runner, severity>=high)`

Rules (MVP):
- Group incidents by (type, environment, top missing control type, top root cause category)
- Compute recurrence score by occurrences and time window
