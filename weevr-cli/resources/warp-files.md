# Warp Files via CLI

Warp files define schema contracts in weevr projects. The CLI provides commands for creating, auto-generating, and validating warp files.

## What Are Warp Files?

Warp files are YAML artifacts that define the schema contract for data targets (tables, views, etc.). They specify column names, data types, constraints, and metadata that downstream consumers depend on.

**Note:** For editing warp file YAML content and structure, route to the `weevr-authoring` skill. This document covers CLI operations only.

---

## Creating Warp Files

### Manual Scaffolding

Use `weevr new warp` to create a warp file from a template:

```bash
weevr new warp sales_schema
weevr new warp customer_profile --path ./warps/
```

This generates a skeleton warp YAML file that the user can then populate with column definitions, types, and constraints. Route to `weevr-authoring` for guidance on filling in the YAML content.

---

## Auto-Generating Warp Files

### weevr schema

The `weevr schema` command introspects existing remote targets and auto-generates warp files that match the current schema.

```bash
weevr schema --path .
```

**How it works:**
1. Connects to the configured target (using `DefaultAzureCredential`).
2. Reads the schema of existing tables/views in the lakehouse.
3. Generates warp YAML files with column names, data types, and nullable flags.
4. Writes the generated files to the project.

**When to use:**
- Bootstrapping a new project against an existing lakehouse with tables already in place.
- Capturing the current state of a schema as a baseline.
- Detecting schema drift — regenerate and diff against existing warp files.

### Schema Drift Detection Pattern

```bash
# 1. Generate fresh warp files from remote
weevr schema --path /tmp/schema-check

# 2. Diff against project warp files
diff -r ./warps/ /tmp/schema-check/warps/
```

If differences are found, the schema has drifted from what the warp files declare.

---

## Validating Warp Files

Warp files are validated as part of `weevr validate`:

```bash
weevr validate
weevr validate --strict
```

**What is validated:**
- YAML schema conformance — the warp file must follow the expected structure.
- Data type validity — column types must be recognized.
- Reference integrity — if other artifacts reference a warp, the referenced columns must exist.
- Variable binding — any templated variables in the warp must be resolvable.

### Strict Mode

```bash
weevr validate --strict
```

In strict mode, warnings (e.g., unused columns, deprecated types) are treated as errors and cause a non-zero exit code. Recommended for CI/CD pipelines.

---

## Deploying Warp Files

Warp files are deployed alongside all other artifacts via `weevr deploy`:

```bash
# Deploy everything including warps
weevr deploy --target dev

# Deploy only warp files
weevr deploy warps/ --target dev
```

Warp files follow the same remote path mapping as other artifacts:

```
Files/{path_prefix}/{project_folder}/warps/{warp_name}.yaml
```

---

## Typical Warp Workflow

### New Project (Greenfield)

1. Scaffold: `weevr new warp my_table_schema`
2. Edit YAML content (route to `weevr-authoring`)
3. Validate: `weevr validate --strict`
4. Deploy: `weevr deploy --target dev`

### Existing Project (Brownfield)

1. Auto-generate from remote: `weevr schema`
2. Review generated files and adjust as needed (route to `weevr-authoring`)
3. Validate: `weevr validate --strict`
4. Commit warp files to version control
5. Deploy: `weevr deploy --target dev`

### Schema Change

1. Edit warp YAML to reflect new schema (route to `weevr-authoring`)
2. Validate: `weevr validate --strict`
3. Dry run: `weevr deploy --dry-run --target dev`
4. Deploy: `weevr deploy --target dev`
5. Verify: `weevr status --target dev`
