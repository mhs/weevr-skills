# Loom Authoring Reference

A **loom** (`.loom`) is the top-level deployment unit in weevr. It groups weaves into a single executable pipeline, provides the outermost layer of configuration defaults, and defines resources shared across all weaves and threads.

Every loom file must declare `config_version: "1.0"`.

---

## Config Cascade

The loom sits at the top of the three-level configuration cascade:

```
loom defaults → weave defaults → thread config
```

**Most specific wins.** When the same key appears at multiple levels, the thread-level value takes precedence over the weave-level value, which takes precedence over the loom-level value.

**Scalar replacement, not deep merge.** If a thread defines `write.mode`, it replaces the entire `write.mode` value from the weave or loom — there is no merging of sibling keys within the same parent object across levels.

See [Config Resolution](config-resolution.md) for full cascade rules and worked examples.

---

## Top-Level Structure

```yaml
config_version: "1.0"
name: <loom_name>

weaves:          # Weave entries (references or inline)
defaults:        # Configuration inherited by ALL weaves and threads
params:          # Declared parameters
execution:       # Logging and tracing
naming:          # Column/table naming conventions
lookups:         # Shared lookup datasets
column_sets:     # Shared column mapping sets
variables:       # Loom-scoped variables
pre_steps:       # Hooks executed before weaves
post_steps:      # Hooks executed after weaves
audit_templates: # Shared audit column templates
connections:     # Named data connections
```

---

## weaves

The `weaves` list declares all weaves in the loom. Weaves execute in declaration order.

### Weave Entry Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `ref` | string | Path to an external `.weave` file. |
| `name` | string | Name for an inline weave definition. |
| `condition` | object | Conditional execution. |
| `condition.when` | string | Expression evaluated at runtime. Weave runs only if truthy. |

### Examples

```yaml
weaves:
  # External references — execute in order
  - ref: weaves/load_reference_data.weave
  - ref: weaves/load_dimensions.weave
  - ref: weaves/load_facts.weave
  - ref: weaves/build_aggregates.weave

  # Conditional weave — only runs if condition is met
  - ref: weaves/rebuild_snapshots.weave
    condition:
      when: "table_exists('curated.dim_customer')"

  # Conditional on parameter
  - ref: weaves/full_rebuild.weave
    condition:
      when: "${param.full_refresh} = 'true'"

  # Inline weave (useful for small pipelines)
  - name: quick_validation
    condition:
      when: "${param.run_validation} = 'true'"
```

---

## defaults

Configuration inherited by **all weaves and threads** in the loom. This is the lowest-priority layer in the cascade.

```yaml
defaults:
  write:
    mode: overwrite

  target:
    connection: main_lh
    schema: curated

  execution:
    log_level: standard
    trace: false

  naming:
    columns: snake_case
    tables: snake_case
    reserved_words:
      strategy: suffix
      preset: [ansi, tsql, dax]

  load:
    mode: full

  failure:
    on_failure: abort_weave
```

Any key set at the weave level overrides the corresponding key from loom `defaults`. Any key set at the thread level overrides both.

### Cascade Example

```yaml
# Loom defaults
defaults:
  write:
    mode: overwrite
  execution:
    log_level: standard
```

If a weave sets `execution.log_level: verbose`, all threads in that weave inherit `verbose` unless they override it themselves. Threads in other weaves still get `standard`.

---

## params

Parameters declared at the loom level. These are the outermost parameter definitions and can be supplied at runtime or from parameter files.

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | string | Parameter name. Referenced as `${param.<name>}`. |
| `type` | string | Data type: `string`, `int`, `boolean`, `date`, `timestamp`. |
| `required` | boolean | Whether the parameter must be supplied at runtime. Default: `false`. |
| `default` | any | Default value if not supplied. |

```yaml
params:
  workspace_id:
    name: workspace_id
    type: string
    required: true

  lakehouse_id:
    name: lakehouse_id
    type: string
    required: true

  env:
    name: env
    type: string
    required: true

  full_refresh:
    name: full_refresh
    type: boolean
    required: false
    default: false

  load_date:
    name: load_date
    type: date
    required: false
    default: null

  raw_lakehouse_id:
    name: raw_lakehouse_id
    type: string
    required: false
    default: null

  ref_lakehouse_id:
    name: ref_lakehouse_id
    type: string
    required: false
    default: null
```

---

## execution

Loom-level logging and tracing. Inherited by all weaves and threads.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `log_level` | string | `standard` | `minimal`, `standard`, `verbose`, `debug`. |
| `trace` | boolean | `false` | Enable detailed execution tracing. |

```yaml
execution:
  log_level: standard
  trace: true
```

---

## naming

Loom-level naming conventions. Inherited by all weaves and threads.

```yaml
naming:
  columns: snake_case
  tables: snake_case
  exclude: ["_*"]
  on_collision: suffix
  reserved_words:
    strategy: suffix
    preset: [ansi, tsql, dax, powerbi]
```

---

## lookups

Shared lookups available to all weaves and threads in the loom. Same structure as weave-level lookups.

```yaml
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

  country_codes:
    source:
      type: delta
      connection: ref_lh
      table: country_codes
    materialize: true
    strategy: broadcast
    key: [country_code]
    values: [country_name, region]
    unique_key: true
```

If a weave defines a lookup with the same name, the weave-level lookup takes precedence for that weave's threads.

---

## column_sets

Shared column mapping sets available to all weaves and threads.

```yaml
column_sets:
  standard_rename:
    source:
      type: yaml
      path: mappings/enterprise_column_map.yaml
    on_unmapped: pass_through
    on_extra: ignore
```

---

## variables

Loom-scoped variables. Can be set by `pre_steps` and referenced throughout the loom.

```yaml
variables:
  pipeline_start:
    type: timestamp
    default: null

  global_batch_id:
    type: string
    default: null
```

---

## pre_steps

Hooks executed before any weaves run. Same step types as weave-level hooks: `quality_gate`, `sql_statement`, `log_message`.

```yaml
pre_steps:
  - type: log_message
    message: "Loom ${loom.name} starting in ${param.env} environment"
    level: info

  - type: sql_statement
    sql: "SELECT current_timestamp()"
    set_var: pipeline_start

  - type: quality_gate
    check: custom_sql
    sql: "SELECT CASE WHEN count(*) > 0 THEN true ELSE false END FROM raw.orders"
    on_failure: abort
```

---

## post_steps

Hooks executed after all weaves complete.

```yaml
post_steps:
  - type: log_message
    message: "Loom ${loom.name} completed at ${run.timestamp}. Started at ${var.pipeline_start}"
    level: info

  - type: quality_gate
    check: row_count
    target: curated.fact_orders
    min: 1
    on_failure: warn

  - type: sql_statement
    sql: "OPTIMIZE curated.fact_orders ZORDER BY (order_date, customer_id)"
```

---

## audit_templates

Shared audit column templates. Inherited by all weaves and threads.

```yaml
audit_templates:
  standard:
    columns:
      _loaded_at: "current_timestamp()"
      _loaded_by: "'weevr_engine'"
      _run_id: "'${run.id}'"
      _loom_name: "'${loom.name}'"
      _environment: "'${param.env}'"
```

---

## connections

Named connections shared across all weaves and threads.

```yaml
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

  analytics_lh:
    type: onelake
    workspace: "${param.analytics_workspace_id}"
    lakehouse: "${param.analytics_lakehouse_id}"
    default_schema: gold
```

Connections cascade: a weave or thread can override a loom-level connection by declaring one with the same name.

---

## Complete Loom Example

```yaml
config_version: "1.0"
name: enterprise_sales_loom

weaves:
  - ref: weaves/load_reference_data.weave
  - ref: weaves/load_dimensions.weave
  - ref: weaves/load_facts.weave
  - ref: weaves/build_aggregates.weave
    condition:
      when: "${param.build_aggregates} = 'true'"
  - ref: weaves/publish_gold.weave
    condition:
      when: "${param.publish_gold} = 'true'"

defaults:
  write:
    mode: overwrite
  target:
    connection: main_lh
    schema: curated
  execution:
    log_level: standard
    trace: false
  naming:
    columns: snake_case
    tables: snake_case
    reserved_words:
      strategy: suffix
      preset: [ansi, tsql, dax]
  failure:
    on_failure: abort_weave

params:
  workspace_id:
    name: workspace_id
    type: string
    required: true
  lakehouse_id:
    name: lakehouse_id
    type: string
    required: true
  env:
    name: env
    type: string
    required: true
  raw_lakehouse_id:
    name: raw_lakehouse_id
    type: string
    required: true
  ref_lakehouse_id:
    name: ref_lakehouse_id
    type: string
    required: true
  build_aggregates:
    name: build_aggregates
    type: boolean
    required: false
    default: true
  publish_gold:
    name: publish_gold
    type: boolean
    required: false
    default: false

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

column_sets:
  standard_rename:
    source:
      type: yaml
      path: mappings/enterprise_column_map.yaml
    on_unmapped: pass_through
    on_extra: ignore

variables:
  pipeline_start:
    type: timestamp
    default: null

pre_steps:
  - type: log_message
    message: "Starting enterprise_sales_loom in ${param.env}"
    level: info
  - type: sql_statement
    sql: "SELECT current_timestamp()"
    set_var: pipeline_start
  - type: quality_gate
    check: source_freshness
    source: raw_orders
    max_age: "24h"
    on_failure: abort

post_steps:
  - type: quality_gate
    check: row_count
    target: curated.fact_orders
    min: 1
    on_failure: warn
  - type: log_message
    message: "Loom completed. Started: ${var.pipeline_start}, Finished: ${run.timestamp}"
    level: info

audit_templates:
  standard:
    columns:
      _loaded_at: "current_timestamp()"
      _loaded_by: "'weevr_engine'"
      _run_id: "'${run.id}'"
      _environment: "'${param.env}'"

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
