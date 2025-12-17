# 07 — Deployment & Environments

## Environments
- local (docker compose)
- dev
- staging
- prod

## Recommended production topology
- Web UI: CDN + static hosting (or k8s)
- API: k8s deployment behind Ingress
- DB: managed PostgreSQL (HA)
- Object storage: S3/Blob

## Config
- 12-factor env config
- secrets via Secret Manager / Vault / SOPS
- database migrations in CI (gated) or as a release step

## CI/CD pipeline (recommended)
Stages:
1. lint/test
2. build image
3. scan image (SCA/SAST)
4. deploy dev
5. smoke tests
6. deploy staging
7. deploy prod (manual approval)
