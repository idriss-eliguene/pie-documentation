# 06 — Security model

## 6.1 Authentication
- Production: OIDC SSO (Auth Code + PKCE)
- Service-to-service: mTLS optional; otherwise network policy + JWT

## 6.2 Authorization (RBAC)
Roles (baseline):
- **Viewer**: read incidents and reports
- **Contributor**: create incidents, add timeline/RCA
- **Responder**: generate actions, change statuses
- **Manager**: approve actions, close incidents, manage templates
- **Admin**: tenant configuration, integrations, retention

## 6.3 Audit trail (mandatory for enterprise)
Audit events:
- incident created/updated
- status transitions
- root cause edits
- missing control edits
- action generation and status changes
- integration actions (PR creation, ticket creation)

## 6.4 Data handling & retention
- Default: store structured data; keep evidence links (not raw logs)
- Optional: attachments stored in object storage with encryption + TTL
- Retention policy per tenant (e.g., 12–36 months)
- Export controls + deletion workflows (GDPR-friendly)

## 6.5 Threat model highlights
- Protect against unauthorized access (SSO + RBAC)
- Avoid data exfiltration (tenant isolation + encryption)
- Prevent tampering (audit immutability)
- Secure integrations (scoped tokens, rotation)
