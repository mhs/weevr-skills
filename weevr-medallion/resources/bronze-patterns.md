# Bronze Patterns

Bronze is the raw ingestion layer. Threads here land data from source systems into the bronze lakehouse with minimal transformation — just enough to persist the data and track its origin.

**Key principles:**
- Preserve source fidelity — no business logic, no filtering, no type casting
- Add audit columns for lineage (`_ingested_at`, `_source_file`, `_batch_id`)
- Use `append` for event/transaction data, `overwrite` for snapshot/reference data
- Enable Delta Change Data Feed on bronze tables that will be consumed via CDC downstream

---

## Full Load Landing Thread

The simplest bronze pattern: read everything from source every run, overwrite the target.

```yaml
config_version: "1.0"
name: land_customers

sources:
  customers:
    type: delta
    connection: bronze_lh
    table: customers_raw
    schema: source_system

target:
  connection: bronze_lh
  table: customers
  schema: raw

write:
  mode: overwrite

load:
  mode: full

audit_templates:
  bronze_lineage:
    columns:
      _ingested_at: "current_timestamp()"
      _source_file: "'${thread.name}'"
      _batch_id: "'${run.id}'"

execution:
  log_level: standard
```

---

## Incremental Watermark Landing Thread

Track a high-watermark column to only ingest new or changed rows since the last run. The watermark value is persisted automatically in Delta table properties.

```yaml
config_version: "1.0"
name: land_orders

sources:
  orders:
    type: delta
    connection: bronze_lh
    table: orders_raw
    schema: source_system

target:
  connection: bronze_lh
  table: orders
  schema: raw

write:
  mode: append

load:
  mode: incremental_watermark
  watermark_column: modified_at
  watermark_type: timestamp

audit_templates:
  bronze_lineage:
    columns:
      _ingested_at: "current_timestamp()"
      _source_file: "'${thread.name}'"
      _batch_id: "'${run.id}'"

execution:
  log_level: standard
```

---

## CDC Landing Thread — Delta Change Data Feed

Read changes from a Delta table that has Change Data Feed enabled. The `delta_cdf` preset automatically reads `_change_type`, `_commit_version`, and `_commit_timestamp` columns.

```yaml
config_version: "1.0"
name: land_products_cdc

sources:
  products:
    type: delta
    connection: bronze_lh
    table: products_source
    schema: source_system

target:
  connection: bronze_lh
  table: products
  schema: raw

write:
  mode: merge
  match_keys: [product_id]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: ignore

load:
  mode: cdc
  cdc:
    preset: delta_cdf

audit_templates:
  bronze_lineage:
    columns:
      _ingested_at: "current_timestamp()"
      _source_file: "'${thread.name}'"
      _batch_id: "'${run.id}'"

execution:
  log_level: standard
```

---

## CDC Landing Thread — Explicit Operation Column

For source systems (like SAP, Infor, or custom CDC) that provide an explicit operation column instead of Delta CDF. Combines an operation column with a watermark for incremental reads.

```yaml
config_version: "1.0"
name: land_inventory_cdc

sources:
  inventory:
    type: delta
    connection: bronze_lh
    table: inventory_changes
    schema: source_system

target:
  connection: bronze_lh
  table: inventory
  schema: raw

write:
  mode: merge
  match_keys: [warehouse_id, item_number]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: ignore

load:
  mode: cdc
  cdc:
    operation_column: change_operation
    insert_value: "I"
    update_value: "U"
    delete_value: "D"
    on_delete: soft_delete

keys:
  business_key: [warehouse_id, item_number]

audit_templates:
  bronze_lineage:
    columns:
      _ingested_at: "current_timestamp()"
      _source_file: "'${thread.name}'"
      _batch_id: "'${run.id}'"
      _cdc_operation: "change_operation"

execution:
  log_level: standard
```

---

## Append-Mode Landing with Audit Columns

For event/transaction data where you want to accumulate all records over time. Each run appends new rows. Audit columns track which batch and when.

```yaml
config_version: "1.0"
name: land_click_events

sources:
  clicks:
    type: delta
    connection: bronze_lh
    table: click_stream
    schema: source_system

target:
  connection: bronze_lh
  table: click_events
  schema: raw
  partition_by: [event_date]

write:
  mode: append

load:
  mode: incremental_watermark
  watermark_column: event_timestamp
  watermark_type: timestamp

mapping:
  event_date:
    expr: "to_date(event_timestamp)"
    type: "date"

audit_templates:
  bronze_lineage:
    columns:
      _ingested_at: "current_timestamp()"
      _source_file: "'${thread.name}'"
      _batch_id: "'${run.id}'"

execution:
  log_level: standard
```

---

## File-Based Landing Thread

Land data from CSV/Parquet/JSON files dropped into the lakehouse Files area.

```yaml
config_version: "1.0"
name: land_manual_adjustments

sources:
  adjustments:
    type: csv
    path: "Files/uploads/adjustments/"
    options:
      header: "true"
      delimiter: ","
      inferSchema: "true"

target:
  connection: bronze_lh
  table: manual_adjustments
  schema: raw

write:
  mode: append

load:
  mode: full

audit_templates:
  bronze_lineage:
    columns:
      _ingested_at: "current_timestamp()"
      _source_file: "'manual_adjustments_csv'"
      _batch_id: "'${run.id}'"

execution:
  log_level: standard
```

---

## Bronze Weave with Quality Gates

The bronze weave orchestrates all landing threads. Quality gates in `post_steps` verify that data actually landed.

```yaml
config_version: "1.0"
name: bronze

threads:
  - name: land_customers
    ref: threads/land_customers.thread
  - name: land_orders
    ref: threads/land_orders.thread
  - name: land_products
    ref: threads/land_products.thread

variables:
  batch_ts:
    type: timestamp

pre_steps:
  - type: sql_statement
    name: capture_batch_ts
    sql: "SELECT current_timestamp()"
    set_var: batch_ts

post_steps:
  - type: quality_gate
    name: verify_customers_landed
    check: row_count
    target: raw.customers
    min_count: 1
    on_failure: warn

  - type: quality_gate
    name: verify_orders_landed
    check: row_count
    target: raw.orders
    min_count: 1
    on_failure: warn

  - type: quality_gate
    name: verify_products_landed
    check: row_count
    target: raw.products
    min_count: 1
    on_failure: warn

  - type: log_message
    name: bronze_complete
    message: "Bronze ingestion complete at ${var.batch_ts}"
    level: info

audit_templates:
  bronze_lineage:
    columns:
      _ingested_at: "current_timestamp()"
      _source_file: "'${thread.name}'"
      _batch_id: "'${run.id}'"

execution:
  log_level: standard
```

---

## Connection Configuration for Bronze Lakehouse

Bronze connections point to the raw landing lakehouse. Define at the loom level for shared use, or inline for self-contained threads.

### Loom-Level (Shared)

```yaml
# In medallion.loom
connections:
  bronze_lh:
    type: onelake
    workspace: "${param.workspace_id}"
    lakehouse: "${param.bronze_lakehouse_id}"
    default_schema: raw
```

### Inline (Self-Contained)

```yaml
# In a bronze thread
connections:
  bronze_lh:
    type: onelake
    workspace: "5ffb4ae4-cf90-4b4e-8e41-5d83aa23557f"
    lakehouse: "aaaa1111-bbbb-cccc-dddd-eeee2222ffff"
    default_schema: raw
```

---

## Bronze Pattern Decision Guide

| Source Pattern | Load Mode | Write Mode | When to Use |
|---------------|-----------|------------|-------------|
| Full snapshot from source | `full` | `overwrite` | Small reference tables, daily snapshots |
| Incremental by timestamp | `incremental_watermark` | `append` | Transaction/event data with a reliable timestamp |
| Incremental by sequence | `incremental_watermark` | `append` | Data with monotonic sequence IDs |
| Delta CDF | `cdc` + `preset: delta_cdf` | `merge` | Source is a Delta table with CDF enabled |
| Explicit CDC column | `cdc` + `operation_column` | `merge` | ERP/SAP extracts with I/U/D flags |
| File drops | `full` | `append` or `overwrite` | Manual uploads, external file feeds |
