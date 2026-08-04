# Releases and Upgrades

This page explains template releases, generated-workspace provenance, dry-run and applied upgrades, ownership classes, conflict handling, validation, and recovery.

## Prerequisites

- A generated workspace containing `workspace.template.json`.
- A clean branch or committed/stashed product work.
- The workspace-plugin tarball attached to the target `template-v<VERSION>` GitHub Release.

## Template release model

Template versions follow semantic versioning and use tags:

```text
template-v<VERSION>
```

Each release includes an installable workspace-plugin tarball containing the public preset, upgrade binary, migrations, and ownership assets.

Generated repositories record the originating release under `workspace.template.json` → `upstream.version`.

## Upgrade ownership classes

| Class | Behavior |
| --- | --- |
| Template-managed | Upgrade infrastructure; may be replaced by a verified artifact. |
| Generated-once | Created when absent or changed through explicit structured edits; customization is not silently replaced. |
| Application-owned | Never overwritten automatically; migration reports manual follow-up. |

The machine-readable policy is `tools/template/ownership.json`.

## Complete upgrade walkthrough

### 1. Prepare a dedicated branch

```bash
git status --short
git switch -c chore/template-upgrade-<TARGET_VERSION>
```

Commit or stash unrelated work before continuing.

### 2. Download the target release artifact

From the target GitHub Release, place:

```text
agentic-webapp-workspace-plugin-<TARGET_VERSION>.tgz
```

in the workspace root or another known local path.

### 3. Install temporarily

```bash
TARGET_VERSION=<TARGET_VERSION>
pnpm add --save-dev "./agentic-webapp-workspace-plugin-${TARGET_VERSION}.tgz"
```

Example:

```bash
TARGET_VERSION=0.2.0
pnpm add --save-dev "./agentic-webapp-workspace-plugin-${TARGET_VERSION}.tgz"
```

### 4. Dry run

```bash
pnpm exec agentic-webapp-upgrade \
  --to "$TARGET_VERSION" \
  --dry-run
```

The command defaults to dry-run mode. Review:

- ordered migrations
- file operation
- ownership class
- conflict details
- manual follow-up

Save the report when required by change control.

### 5. Resolve conflicts before apply

For application-owned or customized generated-once files:

1. Read target release notes and migration guidance.
2. Decide how the product implementation should adopt the change.
3. Edit manually if needed.
4. Rerun the dry run until remaining conflicts are understood.

Do not use forceful file replacement to hide ownership conflicts.

### 6. Apply

```bash
pnpm exec agentic-webapp-upgrade \
  --to "$TARGET_VERSION" \
  --apply
```

Applied migrations update `workspace.template.json` and synchronize the repository-local runner under `tools/template`.

### 7. Refresh dependencies

```bash
pnpm install --frozen-lockfile
```

If the migration intentionally changed dependency versions and lockfile generation is part of the release instructions, follow those instructions exactly and review the lockfile diff.

### 8. Validate

```bash
pnpm template:identity:check
pnpm check
pnpm db:status
git status --short
git diff --stat
git diff
```

When the upgrade includes database migrations:

```bash
pnpm infra:up
pnpm db:migrate
pnpm db:status
pnpm nx run database:test
```

When it affects delivery:

```bash
pnpm preview:up
pnpm performance:load
pnpm preview:down
```

### 9. Remove the temporary artifact dependency if not retained

The applied migration synchronizes the local runner. Follow release notes, then remove the tarball dependency if appropriate and verify the lockfile.

### 10. Commit separately

```bash
git add -A
git commit -m "chore: upgrade workspace template to $TARGET_VERSION"
```

Do not mix product features with the upgrade commit. Separate commits simplify review and recovery.

## Recovery after an unsuccessful upgrade

### Before apply

A dry run does not write files. Remove the temporary package if no longer needed.

### After apply but before commit

Inspect:

```bash
git status --short
git diff
```

If no desired work needs preservation, restore from the clean branch:

```bash
git reset --hard HEAD
git clean -fd
```

> **Destructive:** `git reset --hard` and `git clean -fd` discard uncommitted tracked and untracked files. Confirm that all work is committed or backed up.

Then reinstall:

```bash
pnpm install --frozen-lockfile
```

### After commit

Revert the dedicated upgrade commit or create a corrective migration. Do not rewrite shared branch history unless repository policy explicitly permits it.

If database migrations were applied, do not assume source rollback can reverse data. Follow the release rollback runbook, assess schema compatibility, and prefer roll-forward unless a verified down path and backup exist.

## Maintainer release versus application upgrade

Template maintainers use `template:release:*` commands and the template release workflow. Generated application teams normally consume releases and use the upgrade binary. Do not copy upstream maintainer release tasks into a generated repository unless the team intentionally becomes a template publisher.

## Related pages

- [Production Readiness](Production-Readiness)
- [Validation and Testing](Validation-and-Testing)
- [Troubleshooting](Troubleshooting)

## Next steps

1. [Troubleshooting](Troubleshooting)
2. [Documentation Audit](Documentation-Audit)

[Back to Home](Home)
