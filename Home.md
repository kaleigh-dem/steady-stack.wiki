# Nx Fullstack Platform

Nx Fullstack Platform is a production-minded TypeScript workspace template for application teams that want a Next.js web application, a NestJS API, a PostgreSQL-backed worker, shared contracts, validated configuration, structured generation, and production-shaped delivery checks in one Nx monorepo.

It is intended for developers creating a new product workspace, application teams making product changes, platform engineers integrating infrastructure, repository administrators configuring GitHub, and operators preparing or supporting a production service.

> **Important:** A generated workspace that starts locally or passes the preview workflow is **not automatically production-ready**. The adopting team must still own identity-provider integration, production data services, secrets, telemetry, deployment infrastructure, rollback, disaster recovery, and operational support.

## What the platform includes

- A Next.js App Router web application.
- A NestJS HTTP API with generated runtime contract enforcement.
- A Node.js worker that consumes a PostgreSQL transactional outbox.
- Framework-free Agent Task and rate-limit libraries.
- Shared contracts, generated browser/server types, PostgreSQL migrations, environment validation, and observability.
- Nx project graph, caching, affected commands, architectural boundary checks, and local generators.
- Production OCI image builds, a local preview stack, smoke tests, performance budgets, release plans, and production configuration validation.
- Versioned template releases and downstream upgrade tooling.

## What it does not include

The template does not provide an organization-specific cloud deployment, Kubernetes manifests, identity-provider login/callback/logout implementation, a production session store, a Redis worker adapter, a model-provider integration, production backups, DNS/TLS, dashboards, alert routing, or incident ownership. Supported profile selections can record some of those directions without implementing them.

## Start here

1. [Choose workspace profiles](Choosing-Workspace-Profiles) to understand the application, authentication, worker, telemetry, deployment, and optional AI choices.
2. [Complete the Quick Start](Quick-Start) to create, initialize, run, validate, and stop a local workspace.
3. [Tour the repository](Repository-Tour) and inspect its Nx project graph.
4. [Learn everyday development](Everyday-Development) and [code generation](Code-Generation).
5. Review [Production Readiness](Production-Readiness) before connecting shared or production environments.

## Common tasks

| Task | Page |
| --- | --- |
| Create and run a workspace | [Quick Start](Quick-Start) |
| Select initialization profiles | [Choosing Workspace Profiles](Choosing-Workspace-Profiles) |
| Understand apps and packages | [Repository Tour](Repository-Tour) |
| Run lint, tests, builds, and affected checks | [Everyday Development](Everyday-Development) |
| Generate domains, features, jobs, and contracts | [Code Generation](Code-Generation) |
| Configure identity | [Authentication and Authorization](Authentication-and-Authorization) |
| Manage PostgreSQL and migrations | [Database and Data Management](Database-and-Data-Management) |
| Operate background jobs | [Worker and Background Jobs](Worker-and-Background-Jobs) |
| Understand `pnpm check` | [Validation and Testing](Validation-and-Testing) |
| Build and test production-shaped images | [Containers and Preview Environments](Containers-and-Preview-Environments) |
| Prepare for launch | [Production Readiness](Production-Readiness) |
| Upgrade a generated repository | [Releases and Upgrades](Releases-and-Upgrades) |
| Diagnose a failure | [Troubleshooting](Troubleshooting) |

## By role

### Evaluating the template

Read [Architecture](Architecture), [Repository Tour](Repository-Tour), and [Choosing Workspace Profiles](Choosing-Workspace-Profiles).

### Creating a workspace

Follow [Quick Start](Quick-Start), then complete the repository setup portion of [Production Readiness](Production-Readiness).

### Developing applications

Use [Everyday Development](Everyday-Development), [Code Generation](Code-Generation), [Validation and Testing](Validation-and-Testing), and the closest `AGENTS.md` file in the repository.

### Configuring infrastructure

Use [Authentication and Authorization](Authentication-and-Authorization), [Database and Data Management](Database-and-Data-Management), [Containers and Preview Environments](Containers-and-Preview-Environments), and [Production Readiness](Production-Readiness).

### Operating production

Use [Worker and Background Jobs](Worker-and-Background-Jobs), [Production Readiness](Production-Readiness), [Releases and Upgrades](Releases-and-Upgrades), and [Troubleshooting](Troubleshooting).

## System overview

```mermaid
flowchart LR
  Browser[Browser] --> Web[Next.js web]
  Web -->|Bearer access token| API[NestJS API]
  API --> Contracts[Generated runtime contracts]
  API --> Domain[Framework-free domain]
  Domain --> DB[(PostgreSQL)]
  DB --> Outbox[Transactional outbox]
  Outbox --> Worker[Node.js worker]
  Worker --> Domain
  API --> RateLimit[PostgreSQL rate limits]
  Web --> Telemetry[OTLP telemetry]
  API --> Telemetry
  Worker --> Telemetry
```

The web application obtains an access token through the configured browser authentication adapter and calls the API through generated client code. The API validates transport contracts, authenticates and authorizes the request, executes framework-free application behavior, and writes application data plus outbox events transactionally. The worker leases outbox records, executes handlers at least once, and uses fencing and idempotency to make duplicate or stale delivery safe.

## Source of truth

The wiki reorganizes end-user guidance from the repository implementation and maintained documentation. When a wiki statement conflicts with code, use the implementation and open a documentation correction. The [Documentation Audit](Documentation-Audit) records command verification, source mapping, discrepancies, and known gaps.

## Next steps

1. [Choose Workspace Profiles](Choosing-Workspace-Profiles)
2. [Quick Start](Quick-Start)
3. [Repository Tour](Repository-Tour)
