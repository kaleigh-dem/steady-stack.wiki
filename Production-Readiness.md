# Production Readiness

This page is a practical launch checklist. It distinguishes automated repository checks from human, organizational, and platform decisions.

## Prerequisites

- A generated repository with intended profiles recorded.
- Named product, engineering, security, data, infrastructure, and incident owners.
- A target production platform and identity provider.

## Core warning

Passing local development, `pnpm check`, and preview smoke does not make the service production-ready. Automation validates repository and configuration properties; it cannot assign ownership, approve risk, create provider integrations, test a real restore, or operate an incident.

## Automated checks

Run:

```bash
pnpm install --frozen-lockfile
pnpm template:identity:check
pnpm check
pnpm production:check -- <EXACT_PRODUCTION_ENVIRONMENT_FILE>
pnpm containers:build
pnpm preview:up
pnpm preview:smoke
pnpm performance:load
pnpm preview:down
git status --short
```

The production gate verifies:

- production environment and Node runtime
- OIDC verifier and production-safe browser auth
- absence of development tokens, placeholders, and local hosts
- HTTPS web/API/OIDC/telemetry endpoints
- PostgreSQL credentials, non-local host, and TLS mode
- PostgreSQL rate-limit adapter
- telemetry service version alignment
- named backup owner

It does not contact external services.

## Repository access and governance

- [ ] Repository identity, visibility, description, topics, and default branch are correct.
- [ ] `workspace.template.json` records intended choices and origin.
- [ ] CODEOWNERS names active users/teams with access.
- [ ] Least-privilege repository roles are configured.
- [ ] At least two maintainers can recover administration and release access.
- [ ] Merge strategy, branch deletion, signing policy, and retention are documented.

## Branch protection and required checks

- [ ] Pull requests required.
- [ ] Direct and force pushes blocked.
- [ ] Approval count and stale-review dismissal match risk.
- [ ] CODEOWNERS review required where appropriate.
- [ ] Blocking CI, Security, and Delivery checks are required.
- [ ] Node 26 compatibility lane remains non-blocking.
- [ ] Conversations resolved before merge.
- [ ] Bypass rules are minimal and auditable.

## GitHub Environments and release permissions

- [ ] Preview and production environments exist where used.
- [ ] Production requires reviewers and restricts branches/tags.
- [ ] Non-secret variables and secrets are correctly separated.
- [ ] `PRODUCTION_ENVIRONMENT` stores the exact masked multiline production environment contract for the release workflow.
- [ ] Workflow permissions remain least privilege.
- [ ] Cloud access uses short-lived workload identity where possible.
- [ ] Image publication, tags, deployment, and rollback have named owners.

## Secrets and configuration

- [ ] `.env` and production files are ignored and untracked.
- [ ] No development token, subject, tenant, or sample identity exists in production.
- [ ] Credentials are unique per environment and rotated.
- [ ] Browser public variables are reviewed as non-secrets.
- [ ] CORS, callbacks, cookies, domains, and trusted proxies match topology.
- [ ] Workflow logs do not print environment files or secret values.
- [ ] A secret manager and emergency rotation process exist.

## Authentication

- [ ] Provider login, callback, logout, and session endpoint are implemented.
- [ ] Issuer, audience, algorithms, and claims are validated.
- [ ] Session and refresh material remains server-side or in secure cookies.
- [ ] Valid, expired, wrong-issuer, wrong-audience, unknown-key, rotated-key, and permission-denied cases are exercised.
- [ ] Discovery/JWKS outage behavior and alerting are tested.
- [ ] Threat model covers application-specific identities and tenants.

## Data services

- [ ] Managed PostgreSQL uses TLS and least privilege.
- [ ] Pool limits account for replica and job concurrency.
- [ ] Backups, retention, restore tests, and RPO/RTO are documented.
- [ ] `BACKUP_OWNER` is an accountable person/team.
- [ ] Migration approval and data-repair ownership exist.
- [ ] Development seeds and reset access are removed.

## Worker and rate limiting

- [ ] PostgreSQL outbox capacity, retries, failures, replay, and drain have owners.
- [ ] Handlers are idempotent and external effects have timeouts.
- [ ] Worker metrics and readiness are monitored.
- [ ] Rate-limit store is PostgreSQL.
- [ ] Anonymous, authenticated, route, and tenant thresholds are load-tested.
- [ ] Trusted proxy hops match the shortest trusted ingress path.
- [ ] `429` and fail-closed `503 rate_limit_unavailable` have dashboards and incident response.

## Telemetry

- [ ] Production OTLP endpoint and credentials configured.
- [ ] Logs and spans redact secrets and sensitive payloads.
- [ ] Sampling, retention, dashboards, alerts, SLOs, and escalation are defined.
- [ ] Service version matches release version.
- [ ] Telemetry outage behavior is understood.

## Deployment infrastructure

- [ ] Immutable images built once from reviewed source.
- [ ] Registry, signing/attestation, and retention policy defined.
- [ ] DNS, TLS, ingress, network policy, and domains owned.
- [ ] Health/readiness probes wired to the platform.
- [ ] Scaling and disruption behavior tested.
- [ ] Migration runs once before incompatible code.
- [ ] Rollout, rollback, and traffic-shift procedures exercised.
- [ ] `kubernetes` profile is not mistaken for generated manifests.

## Rollback and disaster recovery

- [ ] Previous immutable images remain available.
- [ ] Schema compatibility determines rollback versus roll-forward.
- [ ] Database rollback is never automatic.
- [ ] Restore is tested in isolation.
- [ ] RPO/RTO are approved and measured.
- [ ] Release rollback and disaster recovery runbooks match the actual platform.
- [ ] Incident commander, contacts, and access paths are current.

## Evidence required before launch

Record links or artifacts for:

- production readiness output
- approved environment values
- identity integration tests
- preview smoke and performance results
- migration review
- backup identifier and restore exercise
- threat-model review
- branch/environment settings
- release plan and immutable image digests
- rollback rehearsal
- operational dashboards and alert routing
- named owners and launch approval

## Release workflow limitation

The checked-in `release.yml` validates configuration, generates a plan, builds images, and optionally pushes them to GHCR. It does not deploy the service. Add an owned deployment stage or external release system.

## Related pages

- [Authentication and Authorization](Authentication-and-Authorization)
- [Containers and Preview Environments](Containers-and-Preview-Environments)
- [Releases and Upgrades](Releases-and-Upgrades)

## Next steps

1. [Releases and Upgrades](Releases-and-Upgrades)
2. [Troubleshooting](Troubleshooting)

[Back to Home](Home)
