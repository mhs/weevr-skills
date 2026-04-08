# weevr CLI Reference

Complete reference for all weevr CLI commands, flags, and options.

## Global Options

These options are available on most commands:

| Flag | Description |
|---|---|
| `--path <dir>` | Project root directory (defaults to current directory) |
| `--help` | Show help for the command |

---

## weevr init

Initialize a new weevr project.

```bash
weevr init [--path <dir>]
```

**What it does:**
- Creates `.weevr/` directory in the target path
- Generates a default `cli.yaml` configuration file
- The user must then edit `cli.yaml` to set workspace/lakehouse IDs

**Options:**

| Flag | Description | Default |
|---|---|---|
| `--path <dir>` | Directory to initialize | `.` (current directory) |

**Example:**

```bash
weevr init
weevr init --path /home/user/my-project
```

---

## weevr new

Scaffold new artifact files.

```bash
weevr new <type> <name> [--path <dir>]
```

**Artifact types:**

| Type | Command | Description |
|---|---|---|
| Thread | `weevr new thread <name>` | Create a new thread file |
| Weave | `weevr new weave <name>` | Create a new weave file |
| Loom | `weevr new loom <name>` | Create a new loom file |
| Warp | `weevr new warp <name>` | Create a new warp file |

**Options:**

| Flag | Description | Default |
|---|---|---|
| `--path <dir>` | Output directory for the new file | `.` (current directory) |

**Examples:**

```bash
weevr new thread customer_ingestion
weevr new weave daily_etl
weevr new loom spark_cluster
weevr new warp sales_schema
weevr new thread my_thread --path ./threads/
```

---

## weevr validate

Validate project artifacts against schema and dependency rules.

```bash
weevr validate [--strict] [--path <dir>]
```

**What it validates:**
- YAML schema conformance for all artifact files
- Dependency resolution (all referenced artifacts exist)
- Variable binding (all variables are defined and resolvable)

**Options:**

| Flag | Description | Default |
|---|---|---|
| `--strict` | Treat warnings as errors (non-zero exit code on warnings) | `false` |
| `--path <dir>` | Project root directory | `.` |

**Examples:**

```bash
weevr validate
weevr validate --strict
weevr validate --strict --path /home/user/my-project
```

**Exit codes:**
- `0` — All validations passed (or only warnings in non-strict mode)
- `1` — Validation errors found (or warnings in strict mode)

---

## weevr deploy

Deploy project artifacts to a Fabric lakehouse via OneLake.

```bash
weevr deploy [paths...] [--full] [--clean] [--dry-run] [--target <name>] [--path <dir>]
```

**What it does:**
- By default, performs **smart sync**: computes MD5 hashes of local files and compares against remote — only uploads changed files.
- Uses `DefaultAzureCredential` for authentication (supports service principal, managed identity, Azure CLI login, etc.).
- Remote files are placed at: `Files/{path_prefix}/{project_folder}/...`

**Options:**

| Flag | Description | Default |
|---|---|---|
| `--full` | Upload all files regardless of diff | `false` |
| `--clean` | Remove remote files that do not exist locally | `false` |
| `--dry-run` | Preview changes without uploading anything | `false` |
| `--target <name>` | Target profile from `cli.yaml` | `default_target` from config |
| `--path <dir>` | Project root directory | `.` |
| `[paths...]` | Selective paths to deploy (positional args) | All project files |

**Examples:**

```bash
# Smart sync to default target
weevr deploy

# Preview changes before deploying
weevr deploy --dry-run --target dev

# Full upload to prod
weevr deploy --full --target prod

# Clean deploy (remove stale remote files)
weevr deploy --clean --target dev

# Deploy only specific paths
weevr deploy threads/customer_ingestion.yaml weaves/daily_etl.yaml

# Combine flags
weevr deploy --full --clean --target prod
```

**Authentication:**
Uses Azure `DefaultAzureCredential`, which checks (in order):
1. Environment variables (`AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_CLIENT_SECRET`)
2. Managed identity
3. Azure CLI (`az login`)
4. Other credential providers in the chain

---

## weevr status

Check deployment status against a remote target.

```bash
weevr status [--target <name>] [--path <dir>]
```

**What it shows:**
- Files that are **in sync** (local matches remote)
- Files that are **modified** (local differs from remote)
- Files that are **missing** remotely (local exists, remote does not)
- Files that are **orphaned** remotely (remote exists, local does not)

**Options:**

| Flag | Description | Default |
|---|---|---|
| `--target <name>` | Target profile from `cli.yaml` | `default_target` from config |
| `--path <dir>` | Project root directory | `.` |

**Examples:**

```bash
weevr status
weevr status --target prod
```

---

## weevr list

List all project artifacts.

```bash
weevr list [--path <dir>]
```

**What it shows:**
- All threads, weaves, looms, and warps in the project, organized by type.

**Options:**

| Flag | Description | Default |
|---|---|---|
| `--path <dir>` | Project root directory | `.` |

**Example:**

```bash
weevr list
weevr list --path /home/user/my-project
```

---

## weevr schema

Schema operations for warp files.

```bash
weevr schema [--path <dir>]
```

**What it does:**
- Auto-generates warp files from existing targets by inspecting remote schemas.

**Options:**

| Flag | Description | Default |
|---|---|---|
| `--path <dir>` | Project root directory | `.` |

**Example:**

```bash
weevr schema
```

---

## weevr plugins

Plugin management for extending weevr CLI capabilities.

```bash
weevr plugins
```

**What it does:**
- Lists, installs, and manages CLI plugins.

---

## Command Summary

| Command | Purpose |
|---|---|
| `weevr init` | Initialize a new project |
| `weevr new <type> <name>` | Scaffold a new artifact |
| `weevr validate` | Validate project artifacts |
| `weevr deploy` | Deploy to Fabric lakehouse |
| `weevr status` | Check deployment sync status |
| `weevr list` | List all project artifacts |
| `weevr schema` | Auto-generate warp files |
| `weevr plugins` | Manage plugins |
