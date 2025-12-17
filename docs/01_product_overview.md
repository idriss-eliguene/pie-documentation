# 01 — Product overview

## What PIE is
PIE is an **engineering-first post-incident platform**. Its goal is to stop recurring incidents by turning each incident into:
- high-quality structured RCA,
- explicit missing controls,
- concrete corrective actions (IaC / CI rules / runbooks),
- tracking to completion and verification,
- organizational learning through pattern detection.

## What PIE is not
- Not a SIEM, not a SOC platform
- Not a ticketing system (it integrates with one)
- Not a monitoring system (it consumes evidence from monitoring tools)

## Key concepts
- **Incident**: a production/security event with business impact.
- **Timeline event**: a time-stamped fact (human/system/tool).
- **Root cause**: candidate causal explanation, categorized (tech/human/process).
- **Missing control**: what should have prevented/limited the incident.
- **Corrective action**: a concrete change (Terraform/CI/Docs) with status.
- **Pattern**: a recurring signature across incidents (v1 heuristic).

## Primary users
- SRE / Platform engineers
- DevSecOps / Security engineering
- Incident managers / On-call leads
- Engineering managers (for governance and prioritization)

## Core value outcomes (KPI candidates)
- Reduction in repeat incidents (same signature)
- Improved time-to-mitigation via better playbooks
- Improved MTTR via better engineering controls
- Reduction in “unknown root cause” rate
- % of corrective actions verified
