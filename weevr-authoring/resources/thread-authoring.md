# Thread Authoring Reference

A **thread** (`.thread`) is the smallest unit of work in weevr. It defines a single data transformation pipeline: read one or more sources, apply steps, and write to a target.

Every thread file must declare `config_version: "1.0"`.

---

## Top-Level Structure

```yaml
config_version: "1.0"
name: <thread_name>

sources:    # One or more data sources
with:       # Sub-pipelines (CTE-like)
steps:      # Ordered transformation steps
target:     # Where to write (includes dimension/fact config)
keys:       # Business key and change detection
write:      # Write mode and merge behavior
load:       # Load strategy (full, incremental, CDC)
execution:  # Logging and tracing
naming:     # Column/table naming conventions
assertions: # Data quality checks
exports:    # Secondary outputs
failure:    # Failure handling
audit_templates:  # Audit column templates
```

---

## sources

Declares the data inputs for the thread. At least one source is required. The first source listed is the primary source used in `steps` unless overridden.

### Source Types

| Type | Description | Required Fields |
|------|-------------|-----------------|
| `delta` | Delta Lake table from metastore | `alias` or `connection` + `table` |
| `csv` | CSV file | `path` |
| `json` | JSON file | `path` |
| `parquet` | Parquet file | `path` |
| `excel` | Excel file | `path` |
| `date_sequence` | Generated date range | `column`, `start`, `end` |
| `int_sequence` | Generated integer range | `column`, `start`, `end` |

### Source Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | string | Source type (see table above). Required. |
| `alias` | string | Metastore alias for delta sources (e.g., `raw.customers`). |
| `path` | string | File path for file-based sources. |
| `connection` | string | Named connection (defined at weave/loom level). |
| `table` | string | Table name when using `connection`. |
| `schema` | string | Schema override when using `connection`. |
| `lookup` | string | Reference a lookup defined at weave/loom level. |
| `options` | object | Spark DataFrameReader options passed through. |
| `dedup` | object | Deduplication applied at read time. |
| `dedup.keys` | list | Columns to deduplicate on. |
| `dedup.order_by` | string | Order expression to determine which row to keep. |

### Delta Source Examples

```yaml
sources:
  # Using metastore alias
  customers:
    type: delta
    alias: raw.customers

  # Using a named connection
  orders:
    type: delta
    connection: main_lh
    table: orders
    schema: raw

  # With deduplication at read time
  events:
    type: delta
    alias: raw.click_events
    dedup:
      keys: [event_id]
      order_by: "event_timestamp DESC"

  # Using a lookup defined in the parent weave
  currency_rates:
    type: delta
    lookup: currency_rates
```

### File Source Examples

```yaml
sources:
  # CSV with options
  products_csv:
    type: csv
    path: "Files/imports/products.csv"
    options:
      header: "true"
      delimiter: "|"
      inferSchema: "true"

  # JSON
  config_data:
    type: json
    path: "Files/config/mappings.json"
    options:
      multiLine: "true"

  # Parquet
  archive:
    type: parquet
    path: "Files/archive/2024/"

  # Excel
  manual_input:
    type: excel
    path: "Files/uploads/adjustments.xlsx"
    options:
      header: "true"
      sheetName: "Sheet1"
```

### Generated Source Examples

```yaml
sources:
  # Date sequence — generates one row per day
  date_range:
    type: date_sequence
    column: calendar_date
    start: "2020-01-01"
    end: "2030-12-31"
    step: day  # day | week | month | year

  # Monthly sequence
  month_range:
    type: date_sequence
    column: month_start
    start: "2024-01-01"
    end: "2024-12-31"
    step: month

  # Integer sequence
  id_range:
    type: int_sequence
    column: row_id
    start: 1
    end: 1000000
    step: 5
```

---

## with

Sub-pipelines that act like CTEs (Common Table Expressions). Each entry defines a named intermediate result that can be referenced by later `with` entries or by the main `steps`.

```yaml
with:
  active_customers:
    from: customers
    steps:
      - filter:
          expr: "status = 'ACTIVE'"
      - select:
          columns: [customer_id, name, email, region]

  regional_totals:
    from: orders
    steps:
      - join:
          source: active_customers
          type: inner
          on: "orders.customer_id = active_customers.customer_id"
      - aggregate:
          group_by: [region]
          measures:
            total_orders: "count(*)"
            total_revenue: "sum(order_total)"
```

Each `with` entry has:

| Parameter | Type | Description |
|-----------|------|-------------|
| `from` | string | Source name or earlier `with` entry name. Required. |
| `steps` | list | Ordered list of transformation steps. Required. |

The final `with` entry's result becomes the input to the main `steps` block unless `steps` references a specific source.

---

## steps

An ordered list of transformation steps applied to the data. See the [Step Types Reference](step-types-reference.md) for full documentation of all 23 step types.

```yaml
steps:
  - filter:
      expr: "order_date >= '2024-01-01'"
  - derive:
      columns:
        order_year: "year(order_date)"
        order_month: "month(order_date)"
        is_high_value: "CASE WHEN order_total > 1000 THEN true ELSE false END"
  - join:
      source: customers
      type: left
      on: "orders.customer_id = customers.customer_id"
      include: [customer_name, customer_segment]
  - select:
      columns: [order_id, order_date, order_year, order_month, customer_name, customer_segment, order_total, is_high_value]
```

---

## target

Declares where the thread writes its output.

| Parameter | Type | Description |
|-----------|------|-------------|
| `alias` | string | Metastore alias (e.g., `curated.fact_orders`). |
| `connection` | string | Named connection. |
| `table` | string | Table name when using `connection`. |
| `schema` | string | Schema override when using `connection`. |
| `partition_by` | list | Columns to partition the output by. |

```yaml
# Using metastore alias
target:
  alias: curated.fact_orders
  partition_by: [order_year, order_month]

# Using a named connection
target:
  connection: main_lh
  table: fact_orders
  schema: curated
```

---

## keys

Defines business keys, surrogate key, and change detection for the target.

| Parameter | Type | Description |
|-----------|------|-------------|
| `business_key` | list | Columns forming the natural business key. |
| `surrogate_key` | object | Surrogate key generation configuration. |
| `surrogate_key.name` | string | Output column name for the surrogate key. Required. |
| `surrogate_key.algorithm` | string | Hash algorithm (e.g., `sha256`). |
| `surrogate_key.output` | string | Output format for the generated key. |
| `change_detection` | object | Hash-based change detection configuration. |
| `change_detection.name` | string | Output column name for the hash. |
| `change_detection.columns` | list | Columns included in the hash. |
| `change_detection.algorithm` | string | Hash algorithm (default: `sha256`). |

> **Note:** `keys.surrogate_key` does NOT have a `columns` property. The `columns` property exists on `target.dimension.surrogate_key` (a `DimensionSurrogateKeyConfig`), which uses it to compute the surrogate key from specific columns. The top-level `keys.surrogate_key` (`SurrogateKeyConfig`) only has `name`, `algorithm`, and `output`.

```yaml
keys:
  business_key: [order_id]
  change_detection:
    name: _row_hash
    columns: [customer_id, order_date, order_total, status]
    algorithm: sha256
```

---

## Column Mapping

> **Note:** There is no top-level `mapping:` field on a thread. Column mapping is handled via the `rename` step (to rename columns during transformation) and `column_sets` (to define reusable column groupings). See the [Step Types Reference](step-types-reference.md) for details on the `rename` step.

---

## write

Controls how data is written to the target.

### Write Modes

| Mode | Description |
|------|-------------|
| `overwrite` | Replace all data in the target. |
| `append` | Add rows to the target without modifying existing data. |
| `merge` | Delta merge with match/no-match logic. |

### Write Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `mode` | string | `overwrite` | Write mode. |
| `match_keys` | list | — | Columns for merge matching (required for `merge`). |
| `on_match` | string | `update` | Action on match: `update` or `ignore`. |
| `on_no_match_target` | string | `insert` | Action for source rows with no target match: `insert` or `ignore`. |
| `on_no_match_source` | string | `ignore` | Action for target rows with no source match: `ignore`, `delete`, or `soft_delete`. |
| `soft_delete_column` | string | — | Column for soft-delete flag. |
| `soft_delete_value` | any | `true` | Value written when soft-deleting. |
| `soft_delete_active_value` | any | `false` | Value indicating an active (non-deleted) row. |

### Examples

```yaml
# Simple overwrite
write:
  mode: overwrite

# Append
write:
  mode: append

# Merge with update on match, insert new, ignore missing
write:
  mode: merge
  match_keys: [order_id]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: ignore

# Merge with soft delete
write:
  mode: merge
  match_keys: [customer_id]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: soft_delete
  soft_delete_column: is_deleted
  soft_delete_value: true
  soft_delete_active_value: false

# Merge with hard delete
write:
  mode: merge
  match_keys: [customer_id]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: delete
```

---

## load

Defines the load strategy — how much data is processed on each run.

### Load Modes

| Mode | Description |
|------|-------------|
| `full` | Process all source data every run. |
| `incremental_watermark` | Track a high-watermark column; only process rows beyond it. |
| `incremental_parameter` | Use an externally-supplied parameter to filter. |
| `cdc` | Change Data Capture — process only changed rows. |

### Load Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `mode` | string | Load mode. Required. |
| `watermark_column` | string | Column for watermark tracking (for `incremental_watermark`). |
| `watermark_type` | string | Data type of watermark: `timestamp`, `date`, `int`, `long`. |
| `watermark_format` | string | Format string for string-typed watermark columns. |
| `cdc` | object | CDC configuration. |

### CDC Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `preset` | string | Use `delta_cdf` for Delta Change Data Feed. |
| `operation_column` | string | Column containing the operation indicator. |
| `insert_value` | string | Value indicating an insert. |
| `update_value` | string | Value indicating an update. |
| `delete_value` | string | Value indicating a delete. |
| `on_delete` | string | `hard_delete` or `soft_delete`. |

### Examples

```yaml
# Full load
load:
  mode: full

# Incremental watermark — timestamp
load:
  mode: incremental_watermark
  watermark_column: updated_at
  watermark_type: timestamp

# Incremental watermark — integer
load:
  mode: incremental_watermark
  watermark_column: sequence_id
  watermark_type: long

# Incremental watermark — string column with format
load:
  mode: incremental_watermark
  watermark_column: change_date_str
  watermark_type: date
  watermark_format: "yyyy-MM-dd HH:mm:ss"

# Incremental parameter — externally supplied
load:
  mode: incremental_parameter

# CDC with Delta Change Data Feed
load:
  mode: cdc
  cdc:
    preset: delta_cdf

# CDC with explicit operation column
load:
  mode: cdc
  cdc:
    operation_column: op_flag
    insert_value: "I"
    update_value: "U"
    delete_value: "D"
    on_delete: hard_delete

# CDC with soft delete
load:
  mode: cdc
  cdc:
    operation_column: change_type
    insert_value: "INSERT"
    update_value: "UPDATE"
    delete_value: "DELETE"
    on_delete: soft_delete
```

---

## execution

Controls logging and tracing for the thread.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `log_level` | string | `standard` | `minimal`, `standard`, `verbose`, `debug`. |
| `trace` | boolean | `true` | Enable detailed execution tracing. |

```yaml
execution:
  log_level: verbose
  trace: true
```

---

## naming

Controls column and table naming conventions applied to the output.

| Parameter | Type | Description |
|-----------|------|-------------|
| `columns` | string | Column naming convention. |
| `tables` | string | Table naming convention. |
| `exclude` | list | Patterns to exclude from renaming. |
| `on_collision` | string | Action on name collision: `suffix` or `error`. |
| `reserved_words.strategy` | string | How to handle reserved words: `quote`, `prefix`, `suffix`, `rename`, `revert`, `drop`, `error`. Default: `quote`. |
| `reserved_words.preset` | list | Reserved word lists to apply: `ansi`, `tsql`, `dax`, `m`, `powerbi`. |

### Naming Conventions

Supported values: `snake_case`, `camelCase`, `PascalCase`, `UPPER_SNAKE_CASE`, `Title_Snake_Case`, `Title Case`, `lowercase`, `UPPERCASE`, `kebab-case`, `none`.

```yaml
naming:
  columns: snake_case
  tables: snake_case
  exclude: ["_*"]  # Skip columns starting with underscore
  on_collision: suffix
  reserved_words:
    strategy: quote
    preset: [ansi, tsql, dax]
```

---

## assertions

Data quality checks executed after transformation, before or during write. If a check fails at `error` severity, the thread aborts.

### Assertion Types

| Type | Description | Parameters |
|------|-------------|------------|
| `row_count` | Validate row count is within bounds. | `min`, `max` |
| `column_not_null` | Validate columns contain no nulls. | `columns` |
| `unique` | Validate column uniqueness. | `columns` |
| `expression` | Custom Spark SQL boolean expression. | `expression` |

### Assertion Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `type` | string | — | Assertion type. Required. |
| `severity` | string | `warn` | `info`, `warn`, `error`, or `fatal`. `error` aborts the thread; `warn` logs and continues. |
| `columns` | list | — | Target columns (for `column_not_null`, `unique`). |
| `min` | int | — | Minimum row count (for `row_count`). |
| `max` | int | — | Maximum row count (for `row_count`). |
| `expression` | string | — | Spark SQL expression (for `expression`). |

```yaml
assertions:
  - type: row_count
    min: 1
    severity: error

  - type: row_count
    min: 100
    max: 10000000
    severity: warn

  - type: column_not_null
    columns: [customer_id, order_id]
    severity: error

  - type: unique
    columns: [order_id]
    severity: error

  - type: expression
    expression: "count(*) > 0 AND count(DISTINCT customer_id) > 0"
    severity: error

  - type: expression
    expression: "sum(CASE WHEN order_total < 0 THEN 1 ELSE 0 END) = 0"
    severity: warn
```

---

## exports

Secondary outputs written alongside the primary target. Useful for archiving, downstream feeds, or cross-format publishing.

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | string | Export identifier. Required. |
| `type` | string | Output format: `parquet`, `csv`, `json`, `delta`, `orc`. Required. |
| `path` | string | Output path. Required. |
| `mode` | string | Write mode: `overwrite`. Default: `overwrite`. |
| `on_failure` | string | `warn` (log and continue) or `abort` (fail thread). Default: `warn`. |

```yaml
exports:
  - name: archive_parquet
    type: parquet
    path: "Files/archive/fact_orders/${run.timestamp}/"
    mode: overwrite
    on_failure: warn

  - name: csv_feed
    type: csv
    path: "Files/exports/orders_latest.csv"
    mode: overwrite
    on_failure: abort

  - name: json_api_feed
    type: json
    path: "Files/api/orders.json"
    mode: overwrite
    on_failure: warn
```

---

## failure

Controls thread-level failure behavior within a weave.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `on_failure` | string | `abort_weave` | `abort_weave`, `skip_downstream`, `continue`. |

| Value | Behavior |
|-------|----------|
| `abort_weave` | Fail the entire weave immediately. |
| `skip_downstream` | Skip threads that depend on this one, continue others. |
| `continue` | Log the failure and continue executing the weave. |

```yaml
failure:
  on_failure: skip_downstream
```

---

## dimension (under target)

Configuration for dimension targets — SCD Type 1, Type 2, and system members. This block is nested under `target`.

### Dimension Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `business_key` | list | Natural key columns identifying a dimension member. |
| `surrogate_key` | object | Surrogate key generation configuration. |
| `surrogate_key.name` | string | Output column name for the surrogate key. Required. |
| `surrogate_key.algorithm` | string | Hash algorithm (e.g., `sha256`). |
| `surrogate_key.columns` | list | Columns used to compute the surrogate key. |
| `surrogate_key.output` | string | Output format for the generated key. |
| `track_history` | boolean | Enable SCD Type 2 versioning. |
| `change_detection` | object | Defines Type 1 and Type 2 attribute groups. |
| `system_members` | list | Pre-seeded rows (e.g., Unknown, Not Applicable). |

### Change Detection

`change_detection` is a named map of change detection groups. Each group is a `ChangeDetectionGroupConfig` with the following properties:

| Parameter | Type | Description |
|-----------|------|-------------|
| `columns` | list or `"auto"` | Columns in this change detection group. Use `"auto"` to auto-detect. |
| `on_change` | string | Action on change: `version` (create new row), `overwrite` (update in place), or `static` (never changes). |

### System Members

| Parameter | Type | Description |
|-----------|------|-------------|
| `sk` | integer | Surrogate key value for the system member. Must be negative. |
| `code` | string | Short business code identifying the member (e.g., `UNKNOWN`). Required. |
| `label` | string | Description label. |

### Example — SCD Type 2 Dimension

```yaml
config_version: "1.0"
name: load_dim_customer

sources:
  customers:
    type: delta
    alias: raw.customers

steps:
  - filter:
      expr: "customer_id IS NOT NULL"
  - derive:
      columns:
        full_name: "concat(first_name, ' ', last_name)"

target:
  alias: curated.dim_customer
  dimension:
    business_key: [customer_id]
    surrogate_key:
      name: sk_customer
      algorithm: sha256
      columns: [customer_id]
    track_history: true
    change_detection:
      overwrite_group:
        columns: [email, phone]
        on_change: overwrite
      versioned_group:
        columns: [address, city, state, zip_code]
        on_change: version
    system_members:
      - sk: -1
        code: "UNKNOWN"
        label: "Unknown"
      - sk: -2
        code: "NA"
        label: "Not Applicable"
      - sk: -3
        code: "UNAVAIL"
        label: "Not Available"

keys:
  business_key: [customer_id]
  change_detection:
    name: _row_hash
    columns: [first_name, last_name, email, phone, address, city, state, zip_code]
    algorithm: sha256

write:
  mode: merge
  match_keys: [customer_id]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: soft_delete
  soft_delete_column: _is_deleted
  soft_delete_value: true
  soft_delete_active_value: false

assertions:
  - type: column_not_null
    columns: [customer_id, sk_customer]
    severity: error
  - type: unique
    columns: [sk_customer]
    severity: error
```

---

## fact (under target)

Configuration for fact targets — foreign key references and sentinel values. This block is nested under `target`.

### Fact Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `foreign_keys` | list | Surrogate key columns referencing dimension tables. |
| `sentinel_values` | object | Values for unresolved foreign key lookups. |
| `sentinel_values.invalid` | any | Value for keys that fail lookup validation. |
| `sentinel_values.missing` | any | Value for null source keys. |

### Example — Fact Table

```yaml
config_version: "1.0"
name: load_fact_orders

sources:
  orders:
    type: delta
    alias: raw.orders

steps:
  - filter:
      expr: "order_id IS NOT NULL"
  - resolve:
      name: sk_customer
      lookup: dim_customer
      match:
        customer_id: customer_id
      pk: sk_customer
      on_invalid: -4
      on_unknown: -1
  - resolve:
      name: sk_product
      lookup: dim_product
      match:
        product_id: product_id
      pk: sk_product
      on_invalid: -4
      on_unknown: -1
  - derive:
      columns:
        order_amount_usd: "quantity * unit_price * exchange_rate"

target:
  alias: curated.fact_orders
  partition_by: [order_year]
  fact:
    foreign_keys: [sk_customer, sk_product, sk_date]
    sentinel_values:
      invalid: -4
      missing: -1

keys:
  business_key: [order_id]

write:
  mode: merge
  match_keys: [order_id]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: ignore

assertions:
  - type: column_not_null
    columns: [order_id, sk_customer, sk_product]
    severity: error
  - type: row_count
    min: 1
    severity: error
```

---

## audit_templates

Define reusable audit column templates that add system columns to the output.

```yaml
audit_templates:
  standard:
    columns:
      _created_at: "current_timestamp()"
      _created_by: "current_user()"
      _source_file: "'${thread.name}'"
      _run_id: "'${run.id}'"

  tracking:
    columns:
      _loaded_at: "current_timestamp()"
      _loaded_by: "'weevr_engine'"
      _batch_id: "'${run.id}'"
```

---

## Complete Thread Example

```yaml
config_version: "1.0"
name: load_fact_sales

sources:
  sales:
    type: delta
    alias: raw.pos_transactions
    dedup:
      keys: [transaction_id]
      order_by: "event_timestamp DESC"

  stores:
    type: delta
    alias: ref.store_master

with:
  valid_sales:
    from: sales
    steps:
      - filter:
          expr: "transaction_id IS NOT NULL AND amount > 0"
      - derive:
          columns:
            sale_date: "to_date(transaction_timestamp)"
            sale_year: "year(transaction_timestamp)"
            sale_month: "month(transaction_timestamp)"

steps:
  - join:
      source: stores
      type: left
      on: "valid_sales.store_id = stores.store_id"
      include: [store_name, region, district]
  - resolve:
      name: sk_customer
      lookup: dim_customer
      match:
        customer_id: customer_id
      pk: sk_customer
      on_invalid: -4
      on_unknown: -1
  - derive:
      columns:
        net_amount: "amount - COALESCE(discount, 0)"
  - select:
      columns:
        - transaction_id
        - sale_date
        - sale_year
        - sale_month
        - store_id
        - store_name
        - region
        - sk_customer
        - amount
        - discount
        - net_amount

target:
  alias: curated.fact_sales
  partition_by: [sale_year, sale_month]
  fact:
    foreign_keys: [sk_customer, sk_store, sk_date]
    sentinel_values:
      invalid: -4
      missing: -1

keys:
  business_key: [transaction_id]
  change_detection:
    name: _row_hash
    columns: [store_id, customer_id, amount, discount]
    algorithm: sha256

write:
  mode: merge
  match_keys: [transaction_id]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: ignore

load:
  mode: incremental_watermark
  watermark_column: event_timestamp
  watermark_type: timestamp

execution:
  log_level: standard
  trace: false

naming:
  columns: snake_case
  reserved_words:
    strategy: quote
    preset: [ansi, tsql]

assertions:
  - type: row_count
    min: 1
    severity: error
  - type: column_not_null
    columns: [transaction_id, store_id, sk_customer]
    severity: error
  - type: unique
    columns: [transaction_id]
    severity: error

exports:
  - name: daily_archive
    type: parquet
    path: "Files/archive/fact_sales/${run.timestamp}/"
    mode: overwrite
    on_failure: warn

failure:
  on_failure: abort_weave

audit_templates:
  standard:
    columns:
      _created_at: "current_timestamp()"
      _created_by: "current_user()"
      _run_id: "'${run.id}'"
```
