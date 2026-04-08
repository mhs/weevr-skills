# Config Resolution Reference

How weevr resolves configuration across the three-level hierarchy and interpolates variables at runtime.

---

## Config Cascade

weevr uses a three-level configuration cascade:

```
loom defaults → weave defaults → thread config
```

**Most specific wins.** Thread-level config takes precedence over weave-level defaults, which take precedence over loom-level defaults.

### Scalar Replacement, Not Deep Merge

When the same key appears at multiple levels, the most specific value **replaces** the inherited value entirely. There is no deep merge of sibling keys within the same parent object across levels.

```yaml
# Loom defaults
defaults:
  write:
    mode: overwrite
  naming:
    columns: snake_case
    tables: snake_case

# Weave defaults
defaults:
  write:
    mode: append  # replaces loom's write.mode

# Thread config
write:
  mode: merge           # replaces weave's write.mode
  match_keys: [order_id]
  on_match: update
```

In this example, the thread gets `write.mode: merge` — the entire `write` block from the thread replaces the weave-level value, which already replaced the loom-level value.

### What Cascades

The following configuration blocks cascade through all three levels:

| Block | Description |
|-------|-------------|
| `write` | Write mode and merge behavior. |
| `target` | Default target connection, schema. |
| `execution` | Log level and tracing. |
| `naming` | Column/table naming conventions. |
| `load` | Load strategy defaults. |
| `failure` | Failure handling behavior. |
| `lookups` | Shared lookup datasets. |
| `column_sets` | Shared column mapping sets. |
| `variables` | Scoped variables. |
| `audit_templates` | Audit column templates. |
| `connections` | Named data connections. |

### What Does NOT Cascade

- `sources` — always thread-specific.
- `steps` — always thread-specific.
- `with` — always thread-specific.
- `keys` — always thread-specific.
- `mapping` — always thread-specific.
- `assertions` — always thread-specific.
- `exports` — always thread-specific.
- `dimension` / `fact` — always thread-specific.
- `threads` — weave-specific.
- `weaves` — loom-specific.

---

## Variable Interpolation

weevr supports variable interpolation in string values throughout YAML config files using the `${...}` syntax.

### Variable Namespaces

| Namespace | Prefix | Description |
|-----------|--------|-------------|
| Parameters | `${param.*}` | User-supplied parameters. |
| Variables | `${var.*}` | Weave/loom-scoped variables set by hooks. |
| Runtime | `${run.*}` | Execution context values. |
| Fabric | `${fabric.*}` | Microsoft Fabric environment values. |
| Config | `${thread.*}`, `${weave.*}`, `${loom.*}` | Config metadata. |

### Parameter Variables: `${param.*}`

Reference declared parameters:

```yaml
params:
  env:
    name: env
    type: string
    required: true
  source_schema:
    name: source_schema
    type: string
    default: raw

# Usage
sources:
  orders:
    type: delta
    alias: "${param.source_schema}.orders"
```

### Scoped Variables: `${var.*}`

Reference variables set by `pre_steps` hooks:

```yaml
variables:
  load_timestamp:
    type: timestamp
    default: null

pre_steps:
  - type: sql_statement
    sql: "SELECT max(updated_at) FROM curated.fact_orders"
    set_var: load_timestamp

# Usage in threads or post_steps
post_steps:
  - type: log_message
    message: "Loaded data since ${var.load_timestamp}"
    level: info
```

### Runtime Variables: `${run.*}`

Automatically populated by the weevr engine at execution time.

| Variable | Type | Description |
|----------|------|-------------|
| `${run.id}` | string | Unique execution run ID. |
| `${run.timestamp}` | string | Execution start timestamp. |

```yaml
exports:
  - name: archive
    type: parquet
    path: "Files/archive/orders/${run.id}/"
    mode: overwrite

audit_templates:
  standard:
    columns:
      _run_id: "'${run.id}'"
      _loaded_at: "current_timestamp()"
```

### Fabric Variables: `${fabric.*}`

Automatically populated from the Microsoft Fabric execution environment.

| Variable | Type | Description |
|----------|------|-------------|
| `${fabric.workspace_id}` | string | Current Fabric workspace ID. |
| `${fabric.lakehouse_id}` | string | Current Fabric lakehouse ID. |
| `${fabric.workspace_name}` | string | Current Fabric workspace name. |

```yaml
connections:
  main_lh:
    type: onelake
    workspace: "${fabric.workspace_id}"
    lakehouse: "${fabric.lakehouse_id}"
    default_schema: curated
```

### Config Metadata Variables

| Variable | Type | Description |
|----------|------|-------------|
| `${thread.name}` | string | Current thread name. |
| `${weave.name}` | string | Current weave name. |
| `${loom.name}` | string | Current loom name. |

```yaml
audit_templates:
  standard:
    columns:
      _source_thread: "'${thread.name}'"
      _source_weave: "'${weave.name}'"
```

---

## Resolution Order

When a `${param.*}` variable is resolved, the engine checks these sources in priority order:

1. **Runtime parameters** — passed via CLI or API at execution time.
2. **Parameter files** — YAML files loaded at execution time.
3. **Config defaults** — `default` values in param declarations.

The first source that provides a value wins.

```bash
# Runtime parameter (highest priority)
weevr run my_loom.loom --param env=production

# Parameter file (second priority)
weevr run my_loom.loom --params params/production.yaml

# Config default (lowest priority)
# In the loom/weave YAML:
params:
  env:
    name: env
    type: string
    default: development  # used only if no runtime or file value
```

---

## Default Values

Use the `:-` syntax to specify inline defaults for variable references:

```yaml
target:
  alias: "${param.target_schema:-curated}.fact_orders"
```

If `param.target_schema` is not supplied, the value resolves to `curated.fact_orders`.

```yaml
connections:
  main_lh:
    type: onelake
    workspace: "${param.workspace_id:-${fabric.workspace_id}}"
    lakehouse: "${param.lakehouse_id:-${fabric.lakehouse_id}}"
```

Nested defaults are supported — the outer variable is checked first, then the default expression is evaluated.

---

## Type Preservation

### Whole-Value References

When a variable reference is the **entire** value (not embedded in a string), the native type is preserved:

```yaml
params:
  batch_size:
    name: batch_size
    type: int
    default: 10000

# Whole-value ref — resolves to integer 10000, not string "10000"
execution:
  batch_size: ${param.batch_size}
```

### Embedded References

When a variable reference is **embedded** within a string, the result is always coerced to a string:

```yaml
# Embedded ref — resolves to string "schema_10000" (coerced)
target:
  alias: "schema_${param.batch_size}"
```

### Examples

```yaml
# Whole-value — preserves boolean type
full_refresh: ${param.full_refresh}  # → true (boolean)

# Embedded — coerces to string
message: "Full refresh: ${param.full_refresh}"  # → "Full refresh: true" (string)

# Whole-value — preserves integer type
min_rows: ${param.min_count}  # → 100 (integer)

# Embedded — coerces to string
path: "output/${param.min_count}/data"  # → "output/100/data" (string)
```

---

## Connection Cascade

Connections follow the same cascade rules. A connection declared at the loom level is available to all weaves and threads. A weave or thread can override a connection by declaring one with the same name.

```yaml
# Loom level
connections:
  main_lh:
    type: onelake
    workspace: "${fabric.workspace_id}"
    lakehouse: "${fabric.lakehouse_id}"
    default_schema: curated

# Weave level — overrides main_lh for this weave only
connections:
  main_lh:
    type: onelake
    workspace: "${param.staging_workspace_id}"
    lakehouse: "${param.staging_lakehouse_id}"
    default_schema: staging
```

Threads in the overriding weave use the staging connection. Threads in other weaves use the loom-level connection.

---

## Worked Examples

### Example 1: Write Mode Cascade

```yaml
# === Loom: enterprise.loom ===
config_version: "1.0"
name: enterprise
defaults:
  write:
    mode: overwrite

# === Weave: incremental_facts.weave ===
config_version: "1.0"
name: incremental_facts
defaults:
  write:
    mode: append

threads:
  - ref: threads/fact_orders.thread    # inherits write.mode: append
  - ref: threads/fact_returns.thread   # inherits write.mode: append

# === Thread: fact_orders.thread ===
config_version: "1.0"
name: fact_orders
# No write block → inherits from weave → mode: append

# === Thread: fact_returns.thread ===
config_version: "1.0"
name: fact_returns
write:
  mode: merge           # overrides weave default
  match_keys: [return_id]
  on_match: update
```

Resolution:
- `fact_orders` → `write.mode: append` (from weave defaults)
- `fact_returns` → `write.mode: merge` (thread override)
- Threads in other weaves → `write.mode: overwrite` (from loom defaults)

### Example 2: Naming Convention Cascade

```yaml
# === Loom ===
defaults:
  naming:
    columns: snake_case
    tables: snake_case

# === Weave: legacy_import.weave ===
defaults:
  naming:
    columns: none  # keep original casing for legacy sources

# === Thread: import_sap_data.thread ===
# No naming block → inherits columns: none from weave

# === Thread: normalize_sap_data.thread ===
naming:
  columns: snake_case  # override back to snake_case for normalized output
```

### Example 3: Connection Override

```yaml
# === Loom ===
connections:
  target_lh:
    type: onelake
    workspace: "${fabric.workspace_id}"
    lakehouse: "${param.prod_lakehouse_id}"
    default_schema: curated

# === Weave: dev_override.weave ===
connections:
  target_lh:
    type: onelake
    workspace: "${fabric.workspace_id}"
    lakehouse: "${param.dev_lakehouse_id}"
    default_schema: dev

# Threads in dev_override.weave write to dev lakehouse.
# Threads in all other weaves write to prod lakehouse.
```

### Example 4: Parameter Resolution Order

```yaml
# === Loom: pipeline.loom ===
params:
  target_schema:
    name: target_schema
    type: string
    default: curated  # priority 3

# === params/production.yaml (parameter file) ===
target_schema: gold  # priority 2

# === CLI invocation ===
# weevr run pipeline.loom --param target_schema=silver  # priority 1
```

- With CLI param: resolves to `silver`.
- Without CLI param, with param file: resolves to `gold`.
- Without either: resolves to `curated`.

### Example 5: Variable Interpolation and Type Preservation

```yaml
params:
  retry_count:
    name: retry_count
    type: int
    default: 3
  enable_trace:
    name: enable_trace
    type: boolean
    default: false

# Whole-value — types preserved
execution:
  retries: ${param.retry_count}       # → 3 (int)
  trace: ${param.enable_trace}        # → false (boolean)

# Embedded — coerced to string
post_steps:
  - type: log_message
    message: "Retries: ${param.retry_count}, Trace: ${param.enable_trace}"
    level: info
    # → "Retries: 3, Trace: false" (string)
```

### Example 6: Default Syntax in Variable References

```yaml
# If param.archive_path is set, use it. Otherwise fall back to a default.
exports:
  - name: archive
    type: parquet
    path: "${param.archive_path:-Files/archive/default}/${run.id}/"
    mode: overwrite

# If param.log_level is set, use it. Otherwise use "standard".
execution:
  log_level: "${param.log_level:-standard}"
```
