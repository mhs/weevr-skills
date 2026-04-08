---
name: weevr-cli
description: >
  Execute weevr CLI commands for project initialization, scaffolding, validation,
  deployment, and status management. Use when the user wants to: (1) initialize a new
  weevr project, (2) scaffold new threads/weaves/looms/warps, (3) validate project
  artifacts, (4) deploy to Fabric lakehouse, (5) check deployment status, (6) set up
  CI/CD pipelines for weevr. Triggers: "weevr init", "weevr deploy", "weevr validate",
  "weevr new", "weevr status", "deploy pipeline", "weevr configuration", "cli config",
  "CI/CD pipeline", "deploy to fabric", "weevr project setup".
---

> **CRITICAL NOTES**
> 1. This skill executes terminal commands. Route to `weevr-authoring` for YAML content decisions.
> 2. Route to `weevr-consumption` for execution/monitoring after deployment.
> 3. Always check for `.weevr/cli.yaml` before running deploy commands — prompt user to configure if missing.
> 4. Use Fabric MCP Server OneLake tools to verify deployment landed correctly (list remote files).

# weevr CLI Skill

## Table of Contents

| Task | Reference | Notes |
|---|---|---|
| RULES | [SKILL.md § RULES](#rules) | **MUST read** |
| CLI Reference | [resources/cli-reference.md](resources/cli-reference.md) | All commands and flags |
| Configuration | [resources/configuration.md](resources/configuration.md) | .weevr/cli.yaml setup |
| Deploy Workflows | [resources/deploy-workflows.md](resources/deploy-workflows.md) | Smart sync, full, clean, dry-run |
| Warp Files | [resources/warp-files.md](resources/warp-files.md) | Schema contracts via CLI |
| CI/CD Patterns | [resources/ci-cd-patterns.md](resources/ci-cd-patterns.md) | GitHub Actions, Azure DevOps |

## RULES

1. MUST check for `.weevr/cli.yaml` before running deploy commands — prompt user to configure if missing.
2. MUST recommend `--dry-run` before actual deploy for first-time or major changes.
3. MUST recommend `weevr validate --strict` before deploy.
4. PREFER smart sync (default) over `--full` unless user has specific reason.
5. MUST use Fabric MCP Server OneLake tools to verify deployment landed correctly.
6. MUST route to `weevr-authoring` when user asks about YAML content/structure.
7. NEVER deploy without confirming target profile with the user first.

## Quick Start

### Initialize a new project

```bash
weevr init --path .
```

This creates the `.weevr/` directory with a default `cli.yaml` config. The user must then edit `cli.yaml` to add workspace and lakehouse IDs for their targets.

### Scaffold artifacts

```bash
weevr new thread my_thread
weevr new weave my_weave
weevr new loom my_loom
weevr new warp my_warp
```

### Validate before deploying

```bash
weevr validate --strict
```

### Deploy with dry-run first

```bash
# Preview what would change
weevr deploy --dry-run --target dev

# Actually deploy
weevr deploy --target dev
```

### Check deployment status

```bash
weevr status --target dev
```

## Workflow: First-Time Project Setup

1. Run `weevr init` to create project structure.
2. Edit `.weevr/cli.yaml` — add workspace ID, lakehouse ID, and path prefix for each target.
3. Scaffold initial artifacts with `weevr new`.
4. Route to `weevr-authoring` skill for editing YAML content within artifact files.
5. Run `weevr validate --strict` to verify everything is well-formed.
6. Run `weevr deploy --dry-run --target dev` to preview.
7. Run `weevr deploy --target dev` to push to Fabric lakehouse.
8. Use Fabric MCP Server OneLake tools to confirm files landed at `Files/{path_prefix}/{project}/`.

## Workflow: Ongoing Development Cycle

1. Edit or add artifact files locally.
2. Run `weevr validate` to catch errors early.
3. Run `weevr deploy --dry-run --target dev` to see what changed (MD5-based diff).
4. Run `weevr deploy --target dev` — smart sync uploads only changed files.
5. Run `weevr status --target dev` to confirm everything is in sync.

## Workflow: CI/CD Pipeline Setup

1. See [resources/ci-cd-patterns.md](resources/ci-cd-patterns.md) for templates.
2. Configure service principal credentials (Azure AD app registration).
3. Set environment variables: `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_CLIENT_SECRET`.
4. Pipeline should run: `weevr validate --strict` then `weevr deploy --target prod`.

## Routing Guide

| User intent | Route to |
|---|---|
| Run CLI commands (init, deploy, validate, status) | **This skill** |
| Edit YAML content in thread/weave/loom/warp files | `weevr-authoring` |
| Monitor execution or query results after deployment | `weevr-consumption` |
| Verify files landed in OneLake | Fabric MCP Server OneLake tools |
