# Weave Authoring Reference

A **weave** (`.weave`) groups threads into a directed acyclic graph (DAG). It defines execution order via dependencies, provides shared configuration inherited by all threads, and declares shared resources like lookups, connections, and variables.

Every weave file must declare `config_version: "1.0"`.

---

## Top-Level Structure

```yaml
config_version: "1.0"
name: <weave_name>

threads:         # Thread entries (references or inline)
defaults:        # Configuration inherited by all threads
params:          # Declared parameters
execution:       # Logging and tracing
naming:          # Column/table naming conventions
lookups:         # Shared lookup datasets
column_sets:     # Shared column mapping sets
variables:       # Weave-scoped variables
pre_steps:       # Hooks executed before threads
post_steps:      # Hooks executed after threads
audit_templates: # Shared audit column templates
connections:     # Named data connections
```

---

## threads

The `threads` list declares all threads in the weave. Each entry is either an external reference or an inline definition. The weevr engine resolves dependencies and executes threads in topological order.

### Thread Entry Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `ref` | string | Path to an external `.thread` file. Required (unless inline). |
| `as` | string | Alias for the thread instance. Enables reuse of the same `.thread` file with different params. |
| `params` | object | Parameter values passed to the thread. Overrides weave-level and loom-level params. |
| `dependencies` | list | List of thread names/aliases this thread depends on. Controls execution order. |
| `condition` | object | Conditional execution. |
| `condition.when` | string | Spark SQL expression or built-in function. Thread runs only if truthy. |

### Examples

```yaml
threads:
  # Simple external reference
  - ref: threads/load_dim_customer.thread

  # External reference with explicit dependencies
  - ref: threads/load_dim_product.thread
    dependencies: []

  # Thread with parameters
  - ref: threads/load_fact_orders.thread
    params:
      source_schema: raw
      target_schema: curated
    dependencies:
      - load_dim_customer
      - load_dim_product

  # Template reuse — same .thread file, different params
  - ref: templates/load_region.thread
    as: load_region_us
    params:
      region_code: "US"
      source_table: us_regional_data

  - ref: templates/load_region.thread
    as: load_region_eu
    params:
      region_code: "EU"
      source_table: eu_regional_data

  # Conditional execution
  - ref: threads/load_snapshot.thread
    condition:
      when: "table_exists('curated.dim_customer')"

  # Conditional with parameter reference
  - ref: threads/rebuild_dimensions.thread
    condition:
      when: "${param.full_refresh} = 'true'"
```

### Dependency Resolution

- Threads with no `dependencies` run first (or in parallel if the engine supports it).
- Dependencies reference thread names (from the `.thread` file's `name` field) or aliases (from `as`).
- Circular dependencies cause a validation error.

---

## defaults

Configuration inherited by all threads in the weave. Thread-level config overrides weave defaults (scalar replacement, not deep merge).

```yaml
defaults:
  write:
    mode: overwrite

  target:
    connection: main_lh
    schema: curated

  execution:
    log_level: standard

  naming:
    columns: snake_case

  load:
    mode: full

  failure:
    on_failure: abort_weave
```

Any key that appears in the thread's own config takes precedence over the corresponding key in `defaults`. See [Config Resolution](config-resolution.md) for full cascade rules.

---

## params

Declared parameters for the weave. These can be supplied at runtime, from parameter files, or from the parent loom.

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | string | Parameter name (used as `${param.<name>}`). |
| `type` | string | Data type: `string`, `int`, `boolean`, `date`, `timestamp`. |
| `required` | boolean | Whether the parameter must be supplied. Default: `false`. |
| `default` | any | Default value if not supplied. |

```yaml
params:
  env:
    name: env
    type: string
    required: true

  load_date:
    name: load_date
    type: date
    required: false
    default: null

  full_refresh:
    name: full_refresh
    type: boolean
    required: false
    default: false

  batch_size:
    name: batch_size
    type: int
    required: false
    default: 10000
```

---

## execution

Weave-level logging and tracing settings. Inherited by all threads unless overridden.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `log_level` | string | `standard` | `minimal`, `standard`, `verbose`, `debug`. |
| `trace` | boolean | `false` | Enable detailed execution tracing. |

```yaml
execution:
  log_level: standard
  trace: false
```

---

## naming

Weave-level naming conventions. Inherited by all threads unless overridden.

```yaml
naming:
  columns: snake_case
  tables: snake_case
  exclude: ["_*"]
  on_collision: suffix
  reserved_words:
    strategy: suffix
    preset: [ansi, tsql, dax]
```

See the [Thread Authoring Reference](thread-authoring.md) for full naming parameter documentation.

---

## lookups

Shared lookup datasets available to all threads in the weave. Threads reference lookups in their `sources` section via `lookup: <lookup_name>` or in `resolve` steps.

### Lookup Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | object | Source definition (same as thread source). Required. |
| `materialize` | boolean | Cache the lookup in memory. Default: `false`. |
| `strategy` | string | Join strategy: `broadcast` or `shuffle`. Default: engine-determined. |
| `key` | list | Key columns for lookup matching. |
| `values` | list | Value columns to return from the lookup. |
| `filter` | string | Spark SQL filter applied to the lookup before use. |
| `unique_key` | boolean | Assert that the key is unique. Default: `false`. |

### Examples

```yaml
lookups:
  # Simple reference lookup
  currency_rates:
    source:
      type: delta
      alias: ref.currency_rates
    materialize: true
    strategy: broadcast
    key: [currency_code]
    values: [exchange_rate, rate_date]
    filter: "effective_date = current_date()"
    unique_key: true

  # Lookup from a connection
  country_codes:
    source:
      type: delta
      connection: ref_lh
      table: country_codes
      schema: reference
    materialize: true
    strategy: broadcast
    key: [country_code]
    values: [country_name, region, sub_region]
    unique_key: true

  # Lookup with no filter — full dataset
  product_categories:
    source:
      type: delta
      alias: ref.product_hierarchy
    key: [product_id]
    values: [category, sub_category, department]
    materialize: false
    strategy: shuffle
```

Threads reference lookups:

```yaml
# In a thread's sources section
sources:
  rates:
    type: delta
    lookup: currency_rates

# Or in a resolve step
steps:
  - resolve:
      source: currency_rates  # lookup name
      on:
        currency_code: transaction_currency
      select: [exchange_rate]
      sentinel: 1.0
```

---

## column_sets

Shared column mapping/rename sets. Useful for standardizing column names across multiple threads.

### Column Set Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | object | Where to load the mapping from. |
| `source.type` | string | `yaml` (from a YAML mapping file). |
| `source.path` | string | Path to the mapping file. |
| `on_unmapped` | string | Action for source columns not in the mapping: `pass_through` or `drop`. Default: `pass_through`. |
| `on_extra` | string | Action for mapping entries not found in source: `ignore` or `error`. Default: `ignore`. |

### Examples

```yaml
column_sets:
  standard_rename:
    source:
      type: yaml
      path: mappings/column_map.yaml
    on_unmapped: pass_through
    on_extra: ignore

  strict_rename:
    source:
      type: yaml
      path: mappings/strict_column_map.yaml
    on_unmapped: drop
    on_extra: error
```

The referenced YAML mapping file contains a flat map of old name → new name:

```yaml
# mappings/column_map.yaml
CustomerID: customer_id
FirstName: first_name
LastName: last_name
EmailAddress: email
PhoneNumber: phone
```

---

## variables

Weave-scoped variables that can be set by `pre_steps` and referenced by threads and `post_steps` via `${var.<name>}`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | string | Variable type: `string`, `int`, `boolean`, `timestamp`, `date`. |
| `default` | any | Default value. |

```yaml
variables:
  load_timestamp:
    type: timestamp
    default: null

  source_row_count:
    type: int
    default: 0

  batch_label:
    type: string
    default: "default_batch"
```

---

## pre_steps

Hooks executed **before** any threads run. Use for data freshness checks, variable initialization, and environment validation.

### Hook Step Types

| Type | Description |
|------|-------------|
| `quality_gate` | Run a data quality check; abort or warn on failure. |
| `sql_statement` | Execute a Spark SQL statement; optionally capture the result into a variable. |
| `log_message` | Write a message to the execution log. |

### quality_gate

| Parameter | Type | Description |
|-----------|------|-------------|
| `check` | string | Quality check type. |
| `on_failure` | string | `abort` or `warn`. |

**Quality gate checks:**

| Check | Description | Additional Parameters |
|-------|-------------|----------------------|
| `source_freshness` | Verify a source has been updated recently. | `source`, `max_age` (e.g., `"24h"`, `"7d"`). |
| `row_count` | Verify a table has rows. | `target`, `min` (optional). |
| `row_count_delta` | Verify row count hasn't decreased beyond threshold. | `target`, `max_decrease_pct`. |
| `schema_match` | Verify source schema matches expected. | `source`, `warp` (path to `.warp` file). |
| `custom_sql` | Run a SQL expression and check it returns true. | `sql`. |

```yaml
pre_steps:
  # Check source freshness
  - type: quality_gate
    check: source_freshness
    source: raw_orders
    max_age: "24h"
    on_failure: abort

  # Verify source has rows
  - type: quality_gate
    check: row_count
    target: raw.customers
    min: 1
    on_failure: abort

  # Schema validation
  - type: quality_gate
    check: schema_match
    source: raw_orders
    warp: warps/raw_orders.warp
    on_failure: warn

  # Custom SQL check
  - type: quality_gate
    check: custom_sql
    sql: "SELECT CASE WHEN max(updated_at) > current_date() - INTERVAL 1 DAY THEN true ELSE false END FROM raw.orders"
    on_failure: abort
```

### sql_statement

| Parameter | Type | Description |
|-----------|------|-------------|
| `sql` | string | Spark SQL statement to execute. |
| `set_var` | string | Variable name to capture the scalar result into. |

```yaml
pre_steps:
  # Capture max watermark into a variable
  - type: sql_statement
    sql: "SELECT max(updated_at) FROM curated.fact_orders"
    set_var: load_timestamp

  # Run a setup statement
  - type: sql_statement
    sql: "CREATE SCHEMA IF NOT EXISTS curated"
```

### log_message

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | string | Log message (supports variable interpolation). |
| `level` | string | Log level: `info`, `warn`, `error`, `debug`. |

```yaml
pre_steps:
  - type: log_message
    message: "Starting weave execution at ${run.timestamp}"
    level: info
```

---

## post_steps

Hooks executed **after** all threads complete. Use for validation, notifications, and cleanup.

Same step types as `pre_steps`: `quality_gate`, `sql_statement`, `log_message`.

```yaml
post_steps:
  # Validate output hasn't shrunk
  - type: quality_gate
    check: row_count_delta
    target: curated.fact_orders
    max_decrease_pct: 10
    on_failure: warn

  # Verify row count
  - type: quality_gate
    check: row_count
    target: curated.fact_orders
    min: 1
    on_failure: abort

  # Log completion
  - type: log_message
    message: "Weave completed successfully at ${run.timestamp}. Load timestamp: ${var.load_timestamp}"
    level: info

  # Run cleanup SQL
  - type: sql_statement
    sql: "OPTIMIZE curated.fact_orders ZORDER BY (order_date)"

  # Custom validation
  - type: quality_gate
    check: custom_sql
    sql: "SELECT CASE WHEN count(*) = count(DISTINCT order_id) THEN true ELSE false END FROM curated.fact_orders"
    on_failure: warn
```

---

## audit_templates

Shared audit column templates inherited by all threads. Thread-level `audit_templates` override weave-level ones.

```yaml
audit_templates:
  standard:
    columns:
      _loaded_at: "current_timestamp()"
      _loaded_by: "'weevr_engine'"
      _run_id: "'${run.id}'"
      _source_weave: "'${weave.name}'"

  extended:
    columns:
      _loaded_at: "current_timestamp()"
      _loaded_by: "'weevr_engine'"
      _run_id: "'${run.id}'"
      _source_weave: "'${weave.name}'"
      _source_thread: "'${thread.name}'"
      _environment: "'${param.env}'"
```

---

## connections

Named data connections that threads reference via `connection: <name>` in their `sources` and `target` blocks. This avoids repeating connection details across threads.

### Connection Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | string | Connection type: `onelake`. |
| `workspace` | string | Fabric workspace ID. Supports variable interpolation. |
| `lakehouse` | string | Fabric lakehouse ID. Supports variable interpolation. |
| `default_schema` | string | Default schema for tables. |

```yaml
connections:
  # Primary lakehouse
  main_lh:
    type: onelake
    workspace: "${fabric.workspace_id}"
    lakehouse: "${fabric.lakehouse_id}"
    default_schema: curated

  # Reference data lakehouse
  ref_lh:
    type: onelake
    workspace: "${param.ref_workspace_id}"
    lakehouse: "${param.ref_lakehouse_id}"
    default_schema: reference

  # Raw data lakehouse (separate workspace)
  raw_lh:
    type: onelake
    workspace: "${param.raw_workspace_id}"
    lakehouse: "${param.raw_lakehouse_id}"
    default_schema: raw
```

Threads use connections:

```yaml
# In a thread
sources:
  orders:
    type: delta
    connection: raw_lh
    table: orders

target:
  connection: main_lh
  table: fact_orders
  schema: curated
```

---

## Complete Weave Example

```yaml
config_version: "1.0"
name: curated_sales_pipeline

threads:
  # Dimensions first — no dependencies
  - ref: threads/load_dim_customer.thread
  - ref: threads/load_dim_product.thread
  - ref: threads/load_dim_store.thread
  - ref: threads/load_dim_date.thread

  # Facts depend on dimensions
  - ref: threads/load_fact_orders.thread
    dependencies:
      - load_dim_customer
      - load_dim_product
      - load_dim_date

  - ref: threads/load_fact_returns.thread
    dependencies:
      - load_dim_customer
      - load_dim_product
      - load_dim_date

  # Aggregates depend on facts
  - ref: threads/build_agg_daily_sales.thread
    dependencies:
      - load_fact_orders
    condition:
      when: "${param.build_aggregates} = 'true'"

  # Regional threads — template reuse
  - ref: templates/load_region_data.thread
    as: load_region_us
    params:
      region_code: "US"
      source_table: us_sales
    dependencies: [load_fact_orders]

  - ref: templates/load_region_data.thread
    as: load_region_eu
    params:
      region_code: "EU"
      source_table: eu_sales
    dependencies: [load_fact_orders]

defaults:
  write:
    mode: overwrite
  target:
    connection: main_lh
    schema: curated
  execution:
    log_level: standard
  naming:
    columns: snake_case
  failure:
    on_failure: abort_weave

params:
  env:
    name: env
    type: string
    required: true
  build_aggregates:
    name: build_aggregates
    type: boolean
    required: false
    default: true

execution:
  log_level: standard
  trace: false

naming:
  columns: snake_case
  tables: snake_case

lookups:
  currency_rates:
    source:
      type: delta
      alias: ref.currency_rates
    materialize: true
    strategy: broadcast
    key: [currency_code]
    values: [exchange_rate]
    filter: "effective_date = current_date()"
    unique_key: true

  store_regions:
    source:
      type: delta
      alias: ref.store_regions
    materialize: true
    strategy: broadcast
    key: [store_id]
    values: [region, district, territory]
    unique_key: true

column_sets:
  standard_rename:
    source:
      type: yaml
      path: mappings/sales_column_map.yaml
    on_unmapped: pass_through
    on_extra: ignore

variables:
  last_load_timestamp:
    type: timestamp
    default: null
  source_row_count:
    type: int
    default: 0

pre_steps:
  - type: quality_gate
    check: source_freshness
    source: raw_orders
    max_age: "24h"
    on_failure: abort

  - type: sql_statement
    sql: "SELECT max(updated_at) FROM curated.fact_orders"
    set_var: last_load_timestamp

  - type: log_message
    message: "Starting curated_sales_pipeline. Last load: ${var.last_load_timestamp}"
    level: info

post_steps:
  - type: quality_gate
    check: row_count_delta
    target: curated.fact_orders
    max_decrease_pct: 10
    on_failure: warn

  - type: quality_gate
    check: row_count
    target: curated.dim_customer
    min: 1
    on_failure: abort

  - type: log_message
    message: "Pipeline completed at ${run.timestamp}"
    level: info

audit_templates:
  standard:
    columns:
      _loaded_at: "current_timestamp()"
      _loaded_by: "'weevr_engine'"
      _run_id: "'${run.id}'"

connections:
  main_lh:
    type: onelake
    workspace: "${fabric.workspace_id}"
    lakehouse: "${fabric.lakehouse_id}"
    default_schema: curated

  raw_lh:
    type: onelake
    workspace: "${fabric.workspace_id}"
    lakehouse: "${param.raw_lakehouse_id}"
    default_schema: raw

  ref_lh:
    type: onelake
    workspace: "${fabric.workspace_id}"
    lakehouse: "${param.ref_lakehouse_id}"
    default_schema: reference
```
