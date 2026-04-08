# weevr CLI Configuration

## .weevr/cli.yaml

The primary configuration file for a weevr project. Created by `weevr init` and located at `.weevr/cli.yaml` relative to the project root.

### Full Schema

```yaml
schema_version: "1.0"

default_target: dev

targets:
  dev:
    workspace_id: "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"
    lakehouse_id: "11111111-2222-3333-4444-555555555555"
    path_prefix: "weevr"
  staging:
    workspace_id: "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"
    lakehouse_id: "22222222-3333-4444-5555-666666666666"
    path_prefix: "weevr"
  prod:
    workspace_id: "ffffffff-gggg-hhhh-iiii-jjjjjjjjjjjj"
    lakehouse_name: "prod_lakehouse"
    path_prefix: "weevr"
```

### Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `schema_version` | string | Yes | Config schema version. Currently `"1.0"`. |
| `default_target` | string | Yes | Name of the target profile to use when `--target` is not specified. |
| `targets` | map | Yes | Map of named target profiles. |

### Target Profile Fields

Each target under `targets:` supports the following fields:

| Field | Type | Required | Description |
|---|---|---|---|
| `workspace_id` | string (UUID) | Yes | Fabric workspace GUID. |
| `lakehouse_id` | string (UUID) | Conditional | Fabric lakehouse GUID. Required if `lakehouse_name` is not set. |
| `lakehouse_name` | string | Conditional | Lakehouse display name. Required if `lakehouse_id` is not set. Resolved to an ID at runtime. |
| `path_prefix` | string | No | Prefix for the remote path in OneLake. Files are deployed to `Files/{path_prefix}/{project_folder}/...`. Defaults to `"weevr"`. |

**Note:** Provide either `lakehouse_id` or `lakehouse_name` per target. If both are set, `lakehouse_id` takes precedence.

### Minimal Example

```yaml
schema_version: "1.0"
default_target: dev
targets:
  dev:
    workspace_id: "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"
    lakehouse_id: "11111111-2222-3333-4444-555555555555"
```

### Multi-Environment Example

```yaml
schema_version: "1.0"
default_target: dev
targets:
  dev:
    workspace_id: "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"
    lakehouse_id: "11111111-2222-3333-4444-555555555555"
    path_prefix: "weevr"
  staging:
    workspace_id: "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"
    lakehouse_id: "22222222-3333-4444-5555-666666666666"
    path_prefix: "weevr"
  prod:
    workspace_id: "ffffffff-gggg-hhhh-iiii-jjjjjjjjjjjj"
    lakehouse_name: "prod_lakehouse"
    path_prefix: "weevr"
```

---

## Ignore Files

weevr supports gitignore-style patterns for excluding files from deployment. Patterns are checked during `weevr deploy` and `weevr status`.

### Supported Locations

Ignore patterns are read from (in order of priority):

1. `.weevr/ignore` — project-level ignore file inside the `.weevr/` directory
2. `.weevrignore` — project-level ignore file at the project root

If both exist, patterns from both files are merged.

### Syntax

Uses standard gitignore syntax:

```gitignore
# Comments start with #
# Ignore all .tmp files
*.tmp

# Ignore specific directories
scratch/
tests/

# Ignore a specific file
notes.md

# Negate a pattern (include despite earlier exclusion)
!tests/integration/

# Ignore files in any subdirectory
**/*.log
```

### Common Patterns

```gitignore
# Development artifacts
*.tmp
*.bak
*.swp
.DS_Store

# IDE files
.vscode/
.idea/

# Test fixtures
tests/
fixtures/

# Documentation (not deployed)
docs/
README.md

# Environment-specific overrides
.env
.env.*
```

### Behavior

- Matched files are excluded from `weevr deploy` (not uploaded).
- Matched files are excluded from `weevr status` (not compared).
- Matched files are still visible in `weevr list` (shown but marked as ignored).
- The `.weevr/` directory itself is always excluded from deployment.

---

## Finding Workspace and Lakehouse IDs

### From the Fabric Portal

1. Navigate to the workspace in the Fabric portal.
2. The workspace ID is in the URL: `https://app.fabric.microsoft.com/groups/{workspace_id}/...`
3. Open the lakehouse. The lakehouse ID is in the URL: `.../lakehouses/{lakehouse_id}`

### From the CLI (az rest)

```bash
# List workspaces
az rest --method GET --url "https://api.fabric.microsoft.com/v1/workspaces"

# List lakehouses in a workspace
az rest --method GET --url "https://api.fabric.microsoft.com/v1/workspaces/{workspace_id}/lakehouses"
```

### From Fabric MCP Server

Use the Fabric MCP Server workspace and lakehouse listing tools to discover IDs.

---

## Authentication

weevr CLI uses Azure `DefaultAzureCredential` for all remote operations (`deploy`, `status`, `schema`). The credential chain checks these sources in order:

1. **Environment variables** — `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_CLIENT_SECRET` (service principal)
2. **Managed identity** — Azure VM, App Service, or AKS managed identity
3. **Azure CLI** — credentials from `az login`
4. **Azure PowerShell** — credentials from `Connect-AzAccount`
5. **Interactive browser** — fallback browser-based login

### For Local Development

```bash
az login
weevr deploy --target dev
```

### For CI/CD

Set environment variables in your pipeline:

```bash
export AZURE_CLIENT_ID="your-client-id"
export AZURE_TENANT_ID="your-tenant-id"
export AZURE_CLIENT_SECRET="your-client-secret"
weevr deploy --target prod
```

See [ci-cd-patterns.md](ci-cd-patterns.md) for full pipeline templates.
