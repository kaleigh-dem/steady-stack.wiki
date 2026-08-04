# Validation and Testing

This page explains what repository validation proves, what it does not prove, and which focused commands to use while iterating.

## Prerequisites

- Dependencies installed.
- Docker available for integration and preview work.
- A valid browser authentication profile when building web production artifacts.

## Full repository contract

```bash
pnpm check
```

`pnpm check` runs, in order:

1. `pnpm sync:check`
2. `pnpm contracts:check`
3. `pnpm contracts:compat`
4. `pnpm format:check`
5. `pnpm security:secrets`
6. `pnpm security:audit`
7. `pnpm security:licenses`
8. `pnpm delivery:check`
9. `pnpm lint`
10. `pnpm typecheck`
11. `pnpm test`
12. `pnpm build`

The command stops at the first failing stage.

## What each stage validates

### Workspace synchronization

```bash
pnpm sync:check
```

Verifies Nx synchronization tasks do not need to change tracked workspace files.

### Generated contracts

```bash
pnpm contracts:generate
pnpm contracts:check
pnpm contracts:compat
```

- `generate` writes current generated artifacts.
- `check` fails when committed generated artifacts drift from source.
- `compat` checks the maintained compatibility baseline.

Never edit generated contract files directly.

### Formatting

```bash
pnpm format:check
```

Use `pnpm format` to apply fixes.

### Security policy

```bash
pnpm security:secrets
pnpm security:audit
pnpm security:licenses
```

These enforce tracked secret patterns, dependency vulnerability policy, and production dependency license policy. They are baseline controls, not a complete penetration test or legal review.

### Delivery configuration

```bash
pnpm delivery:check
```

Runs deployment configuration checks and verifies performance budget configuration.

### Lint and boundaries

```bash
pnpm lint
```

Includes architectural dependency rules and additional contract duplication restrictions.

### Type checking

```bash
pnpm typecheck
```

Runs project typecheck targets through Nx.

### Unit and integration tests

```bash
pnpm test
```

Includes project tests. Database integration tests own PostgreSQL container lifecycle and may be slower.

### Production builds

```bash
pnpm build
```

Builds all projects. CI supplies `NEXT_PUBLIC_AUTHENTICATION_PROFILE=none` for generic production compilation. Real release images must use the selected production-safe profile.

## Validation outside `pnpm check`

The following are important but separate:

```bash
pnpm template:identity:check
pnpm telemetry:check
pnpm containers:build
pnpm preview:up
pnpm preview:smoke
pnpm performance:load
pnpm production:check -- <ENVIRONMENT_FILE>
```

Do not assume `pnpm check` proves the preview lifecycle, production configuration, identity replacement, external provider reachability, backup readiness, or organizational governance.

## Focused developer commands

```bash
pnpm nx run <PROJECT>:lint
pnpm nx run <PROJECT>:typecheck
pnpm nx run <PROJECT>:test
pnpm nx run <PROJECT>:build
```

Affected validation:

```bash
pnpm affected
```

Security integration without cache:

```bash
pnpm nx run api:test --skip-nx-cache
```

Database:

```bash
pnpm nx run database:test
pnpm db:migrate
pnpm db:status
```

Worker:

```bash
pnpm nx run worker:test
pnpm nx run worker:typecheck
pnpm nx run worker:build
```

## E2E and preview validation

CI installs Chromium and runs affected `e2e` targets. The production-shaped preview separately runs deployed image smoke tests and performance scenarios.

The release smoke profile checks:

- web home returns 200
- API liveness returns 200
- API readiness returns 200
- API metrics requires authentication

The local `live-agent-task` profile additionally checks worker liveness/readiness/metrics and creates an Agent Task that must reach `succeeded`.

## Performance budgets

Default load settings:

- 30 requests
- concurrency 5
- 5-second request timeout

Budgets:

| Scenario | Maximum P95 | Maximum error rate |
| --- | ---: | ---: |
| API liveness | 250 ms | 1% |
| Worker liveness | 250 ms | 1% |
| Worker readiness | 500 ms | 1% |
| Web home | 750 ms | 1% |

These are release gates for the reference environment, not universal production SLOs.

## Git cleanliness

After generation, validation, and production build:

```bash
git status --short
git diff --exit-code
```

A dirty tree means generated or synchronized content changed, formatting was not committed, or a build wrote tracked output. Inspect before discarding.

## Pull-request sequence

```bash
pnpm format
pnpm affected
pnpm check
pnpm template:identity:check
git status --short
```

For delivery-related changes, add:

```bash
pnpm preview:up
pnpm performance:load
pnpm preview:down
```

## Related pages

- [Everyday Development](Everyday-Development)
- [Containers and Preview Environments](Containers-and-Preview-Environments)
- [Troubleshooting](Troubleshooting)

## Next steps

1. [Containers and Preview Environments](Containers-and-Preview-Environments)
2. [Production Readiness](Production-Readiness)

[Back to Home](Home)
