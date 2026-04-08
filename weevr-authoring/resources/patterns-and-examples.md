# Patterns and Examples

Common pipeline patterns with complete, valid YAML examples.

---

## 1. SCD Type 2 Dimension with Change Detection Groups

A slowly-changing dimension that versions rows when Type 2 attributes change and overwrites in place when Type 1 attributes change. System members provide sentinel rows for unknown or not-applicable foreign key references.

```yaml
config_version: "1.0"
name: load_dim_product

sources:
  products:
    type: delta
    connection: bronze_lh
    table: products
    schema: raw
    dedup:
      keys: [product_id]
      order_by: "modified_at DESC"

steps:
  - filter:
      expr: "product_id IS NOT NULL"

  - string_ops:
      columns: [product_name, brand, category, sub_category]
      expr: "trim({col})"

  - derive:
      columns:
        full_category: "concat(category, ' > ', sub_category)"

  - select:
      columns:
        - product_id
        - product_name
        - brand
        - category
        - sub_category
        - full_category
        - unit_cost
        - list_price
        - weight_kg
        - is_active

target:
  connection: silver_lh
  table: dim_product
  schema: curated
  dimension:
    business_key: [product_id]
    surrogate_key:
      name: sk_product
      algorithm: sha256
      columns: [product_id]
    track_history: true
    change_detection:
      overwrite_group:
        columns: [product_name, brand, weight_kg, is_active]
        on_change: overwrite
      versioned_group:
        columns: [category, sub_category, full_category, unit_cost, list_price]
        on_change: version
    system_members:
      - sk: -1
        code: "Unknown"
        label: "Unknown"
      - sk: -2
        code: "Not Applicable"
        label: "Not Applicable"

keys:
  business_key: [product_id]
  change_detection:
    name: _row_hash
    columns: [product_name, brand, category, sub_category, full_category, unit_cost, list_price, weight_kg, is_active]
    algorithm: sha256

write:
  mode: merge
  match_keys: [product_id]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: soft_delete
  soft_delete_column: _is_deleted
  soft_delete_value: true
  soft_delete_active_value: false

assertions:
  - type: column_not_null
    columns: [product_id, sk_product]
    severity: error
  - type: unique
    columns: [sk_product]
    severity: error
  - type: row_count
    min: 1
    severity: error
```

---

## 2. Incremental Watermark Fact Load with Merge

An incremental fact load that reads only rows newer than the last watermark, enriches them via joins and foreign key resolution, and merges into the target. Assertions enforce a minimum row count and uniqueness on the fact key.

```yaml
config_version: "1.0"
name: load_fact_shipments

sources:
  shipments:
    type: delta
    connection: bronze_lh
    table: shipments
    schema: raw

steps:
  - filter:
      expr: "shipment_id IS NOT NULL AND ship_date IS NOT NULL"

  - derive:
      columns:
        ship_year: "year(ship_date)"
        ship_month: "month(ship_date)"
        delivery_days: "datediff(delivery_date, ship_date)"
        is_late: "CASE WHEN delivery_date > promised_date THEN true ELSE false END"

  - join:
      source: carriers
      type: left
      on: "shipments.carrier_id = carriers.carrier_id"
      include: [carrier_name, service_level]

  - resolve:
      lookup: dim_customer
      match:
        customer_id: customer_id
      include: [sk_customer]
      on_unknown: -1

  - resolve:
      lookup: dim_warehouse
      match:
        warehouse_id: warehouse_id
      include: [sk_warehouse]
      on_unknown: -1
      effective:
        current: _is_current

  - select:
      columns:
        - shipment_id
        - order_id
        - ship_date
        - ship_year
        - ship_month
        - delivery_date
        - promised_date
        - delivery_days
        - is_late
        - sk_customer
        - sk_warehouse
        - carrier_name
        - service_level
        - shipping_cost
        - weight_kg
        - package_count

target:
  connection: silver_lh
  table: fact_shipments
  schema: curated
  partition_by: [ship_year, ship_month]
  fact:
    foreign_keys: [sk_customer, sk_warehouse, sk_date]
    sentinel_values:
      invalid: -4
      missing: -1

keys:
  business_key: [shipment_id]
  change_detection:
    name: _row_hash
    columns: [order_id, delivery_date, delivery_days, is_late, shipping_cost, weight_kg, package_count]
    algorithm: sha256

write:
  mode: merge
  match_keys: [shipment_id]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: ignore

load:
  mode: incremental_watermark
  watermark_column: modified_at
  watermark_type: timestamp

assertions:
  - type: row_count
    min: 1
    severity: error
  - type: unique
    columns: [shipment_id]
    severity: error
  - type: column_not_null
    columns: [shipment_id, ship_date, sk_customer, sk_warehouse]
    severity: error
```

Sources referenced in `resolve` steps (`dim_customer`, `dim_warehouse`, `carriers`) are typically provided as weave-level lookups or additional thread sources in the parent weave.

---

## 3. CDC Pipeline from Delta Change Data Feed

A minimal CDC thread that reads changes from a Delta table with Change Data Feed enabled. The `delta_cdf` preset tells the engine to interpret `_change_type` and `_commit_version` columns automatically.

```yaml
config_version: "1.0"
name: load_cdc_inventory

sources:
  inventory:
    type: delta
    connection: bronze_lh
    table: inventory_levels
    schema: raw

steps:
  - filter:
      expr: "warehouse_id IS NOT NULL AND sku IS NOT NULL"

  - derive:
      columns:
        snapshot_date: "current_date()"

target:
  connection: silver_lh
  table: inventory_current
  schema: curated

keys:
  business_key: [warehouse_id, sku]

write:
  mode: merge
  match_keys: [warehouse_id, sku]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: delete

load:
  mode: cdc
  cdc:
    preset: delta_cdf

assertions:
  - type: column_not_null
    columns: [warehouse_id, sku]
    severity: error
```

---

## 4. CDC with Explicit Operation Column + Watermark (SAP Pattern)

An SAP table landed via Fabric Open Database Mirror where changes carry an explicit operation flag column (`OPFLAG`). The watermark column (`AEDATTM`) is a string-typed timestamp used to track the last processed change. Soft delete preserves history for deleted rows.

```yaml
config_version: "1.0"
name: load_sap_material_master

sources:
  mara:
    type: delta
    connection: bronze_lh
    table: sap_mara
    schema: mirrored

steps:
  - filter:
      expr: "MATNR IS NOT NULL"

  - rename:
      columns:
        MATNR: material_number
        MTART: material_type
        MBRSH: industry_sector
        MATKL: material_group
        MEINS: base_unit_of_measure
        BRGEW: gross_weight
        NTGEW: net_weight
        GEWEI: weight_unit
        AESSION: session_id
        AEDATTM: change_timestamp

  - derive:
      columns:
        material_number_trimmed: "trim(material_number)"

  - select:
      columns:
        - material_number_trimmed
        - material_type
        - industry_sector
        - material_group
        - base_unit_of_measure
        - gross_weight
        - net_weight
        - weight_unit

target:
  connection: silver_lh
  table: material_master
  schema: curated

keys:
  business_key: [material_number_trimmed]

write:
  mode: merge
  match_keys: [material_number_trimmed]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: soft_delete
  soft_delete_column: _is_deleted
  soft_delete_value: true
  soft_delete_active_value: false

load:
  mode: cdc
  watermark_column: AEDATTM
  watermark_type: timestamp
  watermark_format: "yyyyMMddHHmmss"
  cdc:
    operation_column: OPFLAG
    insert_value: "I"
    update_value: "U"
    delete_value: "D"
    on_delete: soft_delete

assertions:
  - type: column_not_null
    columns: [material_number_trimmed, material_type]
    severity: error
  - type: row_count
    min: 1
    severity: warn
```

---

## 5. Fan-Out: Template Thread Reused with Different Params

A weave that references the same thread template multiple times with different parameters. Each instance gets its own alias via `as`, allowing the DAG to treat them as independent nodes.

### Weave file (`weaves/load_staging.weave`)

```yaml
config_version: "1.0"
name: load_staging_tables

threads:
  - ref: templates/load_table.thread
    as: load_customers
    params:
      source_table: raw.customers
      target_table: staging.customers
      business_key_col: customer_id

  - ref: templates/load_table.thread
    as: load_orders
    params:
      source_table: raw.orders
      target_table: staging.orders
      business_key_col: order_id

  - ref: templates/load_table.thread
    as: load_products
    params:
      source_table: raw.products
      target_table: staging.products
      business_key_col: product_id

  - ref: templates/load_table.thread
    as: load_suppliers
    params:
      source_table: raw.suppliers
      target_table: staging.suppliers
      business_key_col: supplier_id

defaults:
  write:
    mode: merge
    on_match: update
    on_no_match_target: insert
    on_no_match_source: ignore
  load:
    mode: incremental_watermark
    watermark_column: updated_at
    watermark_type: timestamp
  naming:
    columns: snake_case

connections:
  main_lh:
    type: onelake
    workspace: "${fabric.workspace_id}"
    lakehouse: "${fabric.lakehouse_id}"
```

### Template thread file (`templates/load_table.thread`)

```yaml
config_version: "1.0"
name: load_generic_table

sources:
  source_data:
    type: delta
    alias: "${param.source_table}"

steps:
  - filter:
      expr: "${param.business_key_col} IS NOT NULL"

target:
  alias: "${param.target_table}"

keys:
  business_key: ["${param.business_key_col}"]

write:
  mode: merge
  match_keys: ["${param.business_key_col}"]

assertions:
  - type: column_not_null
    columns: ["${param.business_key_col}"]
    severity: error
  - type: row_count
    min: 1
    severity: warn
```

---

## 6. Lookup Enrichment with Broadcast Materialization

A weave that declares a small reference lookup cached with broadcast strategy and a thread that uses `resolve` to enrich fact rows with the lookup values. Sentinel handling ensures unresolved keys get a known default.

### Weave file (`weaves/enrich_transactions.weave`)

```yaml
config_version: "1.0"
name: enrich_transactions

lookups:
  store_regions:
    source:
      type: delta
      connection: ref_lh
      table: store_region_mapping
      schema: reference
    materialize: true
    strategy: broadcast
    key: [store_id]
    values: [region_name, district_name, territory_code]
    filter: "effective_to IS NULL OR effective_to >= current_date()"
    unique_key: true

  currency_rates:
    source:
      type: delta
      connection: ref_lh
      table: daily_exchange_rates
      schema: reference
    materialize: true
    strategy: broadcast
    key: [currency_code, rate_date]
    values: [exchange_rate_usd]
    unique_key: true

threads:
  - ref: threads/enrich_fact_transactions.thread

connections:
  bronze_lh:
    type: onelake
    workspace: "${fabric.workspace_id}"
    lakehouse: "${param.bronze_lakehouse_id}"
    default_schema: raw

  silver_lh:
    type: onelake
    workspace: "${fabric.workspace_id}"
    lakehouse: "${param.silver_lakehouse_id}"
    default_schema: curated

  ref_lh:
    type: onelake
    workspace: "${fabric.workspace_id}"
    lakehouse: "${param.ref_lakehouse_id}"
    default_schema: reference
```

### Thread file (`threads/enrich_fact_transactions.thread`)

```yaml
config_version: "1.0"
name: enrich_fact_transactions

sources:
  transactions:
    type: delta
    connection: bronze_lh
    table: pos_transactions
    schema: raw

steps:
  - filter:
      expr: "transaction_id IS NOT NULL AND transaction_date IS NOT NULL"

  - derive:
      columns:
        transaction_year: "year(transaction_date)"
        rate_date: "to_date(transaction_date)"

  - resolve:
      lookup: store_regions
      match:
        store_id: store_id
      include: [region_name, district_name, territory_code]
      on_unknown: "UNKNOWN"

  - resolve:
      lookup: currency_rates
      match:
        currency_code: transaction_currency
        rate_date: rate_date
      include: [exchange_rate_usd]
      on_unknown: 1.0

  - derive:
      columns:
        amount_usd: "ROUND(transaction_amount * exchange_rate_usd, 2)"

  - select:
      columns:
        - transaction_id
        - transaction_date
        - transaction_year
        - store_id
        - region_name
        - district_name
        - territory_code
        - transaction_amount
        - transaction_currency
        - exchange_rate_usd
        - amount_usd
        - customer_id
        - payment_method

target:
  connection: silver_lh
  table: fact_transactions
  schema: curated
  partition_by: [transaction_year]

keys:
  business_key: [transaction_id]

write:
  mode: merge
  match_keys: [transaction_id]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: ignore

load:
  mode: incremental_watermark
  watermark_column: modified_at
  watermark_type: timestamp

assertions:
  - type: column_not_null
    columns: [transaction_id, transaction_date, store_id]
    severity: error
  - type: row_count
    min: 1
    severity: error
```

---

## 7. Data Quality Gates (Pre/Post Hooks)

A weave that uses `pre_steps` to validate source readiness before running threads and `post_steps` to verify output quality afterward. Variables capture intermediate values for use in log messages and downstream checks.

```yaml
config_version: "1.0"
name: quality_gated_pipeline

variables:
  last_load_watermark:
    type: timestamp
    default: null
  source_order_count:
    type: int
    default: 0

pre_steps:
  # Abort if source data is stale
  - type: quality_gate
    check: source_freshness
    source: raw_orders
    max_age: "24h"
    on_failure: abort

  # Abort if source table doesn't exist or is empty
  - type: quality_gate
    check: row_count
    target: raw.orders
    min_count: 1
    on_failure: abort

  # Capture the current max watermark for logging
  - type: sql_statement
    sql: "SELECT max(updated_at) FROM curated.fact_orders"
    set_var: last_load_watermark

  # Capture source row count for post-step comparison
  - type: sql_statement
    sql: "SELECT count(*) FROM raw.orders WHERE updated_at > '${var.last_load_watermark}'"
    set_var: source_order_count

  # Log start
  - type: log_message
    message: "Pipeline starting — last watermark: ${var.last_load_watermark}, new rows: ${var.source_order_count}"
    level: info

threads:
  - ref: threads/load_dim_customer.thread
  - ref: threads/load_dim_product.thread
  - ref: threads/load_fact_orders.thread
    dependencies:
      - load_dim_customer
      - load_dim_product

post_steps:
  # Warn if target row count decreased by more than 5%
  - type: quality_gate
    check: row_count_delta
    target: curated.fact_orders
    max_decrease_pct: 5
    on_failure: warn

  # Custom expression check — verify referential integrity
  - type: quality_gate
    check: expression
    sql: >
      SELECT CASE
        WHEN count(*) = 0 THEN true
        ELSE false
      END
      FROM curated.fact_orders f
      LEFT JOIN curated.dim_customer d ON f.sk_customer = d.sk_customer
      WHERE d.sk_customer IS NULL AND f.sk_customer NOT IN (-1, -2)
    on_failure: warn

  # Verify fact table has rows
  - type: quality_gate
    check: row_count
    target: curated.fact_orders
    min_count: 1
    on_failure: abort

  # Log completion
  - type: log_message
    message: "Pipeline complete — processed ${var.source_order_count} source rows"
    level: info

defaults:
  write:
    mode: merge
    on_match: update
    on_no_match_target: insert
    on_no_match_source: ignore
  execution:
    log_level: verbose
  naming:
    columns: snake_case

connections:
  bronze_lh:
    type: onelake
    workspace: "${fabric.workspace_id}"
    lakehouse: "${param.bronze_lakehouse_id}"
    default_schema: raw

  silver_lh:
    type: onelake
    workspace: "${fabric.workspace_id}"
    lakehouse: "${param.silver_lakehouse_id}"
    default_schema: curated
```

---

## 8. Multi-Lakehouse Pipeline with Connections

A loom that defines three connections pointing to separate lakehouses (source, staging, curated) across different workspaces. Threads read from one connection and write to another, enabling cross-lakehouse data movement. The current workspace is referenced via `${fabric.workspace_id}` while remote workspaces use explicit parameter GUIDs.

```yaml
config_version: "1.0"
name: cross_lakehouse_pipeline

connections:
  source_lh:
    type: onelake
    workspace: "${param.source_workspace_id}"
    lakehouse: "${param.source_lakehouse_id}"
    default_schema: raw

  staging_lh:
    type: onelake
    workspace: "${fabric.workspace_id}"
    lakehouse: "${param.staging_lakehouse_id}"
    default_schema: staging

  curated_lh:
    type: onelake
    workspace: "${fabric.workspace_id}"
    lakehouse: "${param.curated_lakehouse_id}"
    default_schema: curated

params:
  source_workspace_id:
    name: source_workspace_id
    type: string
    required: true
  source_lakehouse_id:
    name: source_lakehouse_id
    type: string
    required: true
  staging_lakehouse_id:
    name: staging_lakehouse_id
    type: string
    required: true
  curated_lakehouse_id:
    name: curated_lakehouse_id
    type: string
    required: true

defaults:
  execution:
    log_level: standard
  naming:
    columns: snake_case
    tables: snake_case
    reserved_words:
      strategy: suffix
      preset: [ansi, tsql, dax]
  failure:
    on_failure: skip_downstream

weaves:
  # Stage 1: land from remote source into local staging
  - ref: weaves/ingest_to_staging.weave

  # Stage 2: transform staged data into curated
  - ref: weaves/build_curated.weave

pre_steps:
  - type: log_message
    message: "Starting cross-lakehouse pipeline — source workspace: ${param.source_workspace_id}"
    level: info

post_steps:
  - type: log_message
    message: "Cross-lakehouse pipeline complete at ${run.timestamp}"
    level: info

audit_templates:
  standard:
    columns:
      _loaded_at: "current_timestamp()"
      _loaded_by: "'weevr_engine'"
      _run_id: "'${run.id}'"
      _environment: "'${param.environment:-production}'"
```

### Ingestion weave (`weaves/ingest_to_staging.weave`)

Reads from the remote `source_lh` and writes to the local `staging_lh`.

```yaml
config_version: "1.0"
name: ingest_to_staging

threads:
  - ref: threads/stage_customers.thread
  - ref: threads/stage_orders.thread
  - ref: threads/stage_products.thread

defaults:
  load:
    mode: incremental_watermark
    watermark_type: timestamp
  write:
    mode: merge
    on_match: update
    on_no_match_target: insert
    on_no_match_source: ignore
```

### Example staging thread (`threads/stage_customers.thread`)

```yaml
config_version: "1.0"
name: stage_customers

sources:
  customers:
    type: delta
    connection: source_lh
    table: customers
    schema: raw

steps:
  - filter:
      expr: "customer_id IS NOT NULL"
  - string_ops:
      columns: [first_name, last_name, email]
      expr: "trim({col})"

target:
  connection: staging_lh
  table: customers
  schema: staging

keys:
  business_key: [customer_id]

write:
  mode: merge
  match_keys: [customer_id]

load:
  mode: incremental_watermark
  watermark_column: updated_at
  watermark_type: timestamp
```

### Curated weave (`weaves/build_curated.weave`)

Reads from `staging_lh` and writes to `curated_lh`.

```yaml
config_version: "1.0"
name: build_curated

threads:
  - ref: threads/load_dim_customer.thread
  - ref: threads/load_dim_product.thread
  - ref: threads/load_fact_orders.thread
    dependencies:
      - load_dim_customer
      - load_dim_product

defaults:
  write:
    mode: merge
    on_match: update
    on_no_match_target: insert
    on_no_match_source: ignore
```

---

## 9. Date Dimension Using Generated Source

A thread that generates a date sequence and derives a rich set of calendar attributes. Uses `overwrite` mode since the dimension is fully rebuilt each run.

```yaml
config_version: "1.0"
name: load_dim_date

sources:
  date_range:
    type: date_sequence
    column: calendar_date
    start: "1970-01-01"
    end: "2099-12-31"
    step: day

steps:
  - derive:
      columns:
        date_key: "cast(date_format(calendar_date, 'yyyyMMdd') AS int)"
        calendar_year: "year(calendar_date)"
        calendar_quarter: "quarter(calendar_date)"
        calendar_month: "month(calendar_date)"
        calendar_day: "day(calendar_date)"
        day_of_week: "dayofweek(calendar_date)"
        day_of_year: "dayofyear(calendar_date)"
        week_of_year: "weekofyear(calendar_date)"
        month_name: "date_format(calendar_date, 'MMMM')"
        month_name_short: "date_format(calendar_date, 'MMM')"
        day_name: "date_format(calendar_date, 'EEEE')"
        day_name_short: "date_format(calendar_date, 'EEE')"
        is_weekend: "CASE WHEN dayofweek(calendar_date) IN (1, 7) THEN true ELSE false END"
        is_weekday: "CASE WHEN dayofweek(calendar_date) NOT IN (1, 7) THEN true ELSE false END"
        is_month_start: "CASE WHEN day(calendar_date) = 1 THEN true ELSE false END"
        is_month_end: "CASE WHEN calendar_date = last_day(calendar_date) THEN true ELSE false END"
        year_month: "date_format(calendar_date, 'yyyy-MM')"
        year_quarter: "concat(cast(year(calendar_date) AS string), '-Q', cast(quarter(calendar_date) AS string))"

  - derive:
      columns:
        fiscal_year: "CASE WHEN month(calendar_date) >= 7 THEN year(calendar_date) + 1 ELSE year(calendar_date) END"
        fiscal_quarter: "CASE WHEN month(calendar_date) >= 7 THEN quarter(calendar_date) - 2 WHEN month(calendar_date) >= 4 THEN quarter(calendar_date) + 2 ELSE quarter(calendar_date) + 2 END"
        fiscal_month: "CASE WHEN month(calendar_date) >= 7 THEN month(calendar_date) - 6 ELSE month(calendar_date) + 6 END"

  - select:
      columns:
        - date_key
        - calendar_date
        - calendar_year
        - calendar_quarter
        - calendar_month
        - calendar_day
        - day_of_week
        - day_of_year
        - week_of_year
        - month_name
        - month_name_short
        - day_name
        - day_name_short
        - is_weekend
        - is_weekday
        - is_month_start
        - is_month_end
        - year_month
        - year_quarter
        - fiscal_year
        - fiscal_quarter
        - fiscal_month

target:
  connection: silver_lh
  table: dim_date
  schema: curated
  dimension:
    business_key: [calendar_date]
    surrogate_key:
      name: sk_date
      algorithm: sha256
      columns: [calendar_date]
    track_history: false
    system_members:
      - sk: -1
        code: "Unknown"
        label: "Unknown"
      - sk: -2
        code: "Not Applicable"
        label: "Not Applicable"

keys:
  business_key: [calendar_date]

write:
  mode: overwrite

assertions:
  - type: row_count
    min: 47482
    severity: error
  - type: unique
    columns: [calendar_date]
    severity: error
  - type: unique
    columns: [date_key]
    severity: error
  - type: column_not_null
    columns: [date_key, calendar_date, calendar_year, fiscal_year]
    severity: error
```

---

## 10. Cross-Lakehouse Join

A thread that reads sources from two different lakehouses (via different connections), joins them, and writes the result to a third lakehouse. The connections are defined at the weave or loom level.

### Weave file (`weaves/cross_lakehouse_reporting.weave`)

```yaml
config_version: "1.0"
name: cross_lakehouse_reporting

connections:
  sales_lh:
    type: onelake
    workspace: "${param.sales_workspace_id}"
    lakehouse: "${param.sales_lakehouse_id}"
    default_schema: curated

  crm_lh:
    type: onelake
    workspace: "${param.crm_workspace_id}"
    lakehouse: "${param.crm_lakehouse_id}"
    default_schema: curated

  analytics_lh:
    type: onelake
    workspace: "${fabric.workspace_id}"
    lakehouse: "${param.analytics_lakehouse_id}"
    default_schema: gold

params:
  sales_workspace_id:
    name: sales_workspace_id
    type: string
    required: true
  sales_lakehouse_id:
    name: sales_lakehouse_id
    type: string
    required: true
  crm_workspace_id:
    name: crm_workspace_id
    type: string
    required: true
  crm_lakehouse_id:
    name: crm_lakehouse_id
    type: string
    required: true
  analytics_lakehouse_id:
    name: analytics_lakehouse_id
    type: string
    required: true

threads:
  - ref: threads/build_customer_360.thread

defaults:
  execution:
    log_level: standard
  naming:
    columns: snake_case
```

### Thread file (`threads/build_customer_360.thread`)

```yaml
config_version: "1.0"
name: build_customer_360

sources:
  sales_summary:
    type: delta
    connection: sales_lh
    table: customer_sales_summary
    schema: curated

  crm_profiles:
    type: delta
    connection: crm_lh
    table: customer_profiles
    schema: curated

steps:
  - join:
      source: crm_profiles
      type: left
      on: "sales_summary.customer_id = crm_profiles.customer_id"
      include:
        - customer_name
        - email
        - phone
        - segment
        - acquisition_date
        - account_manager

  - derive:
      columns:
        customer_tenure_days: "datediff(current_date(), acquisition_date)"
        lifetime_value_tier: >
          CASE
            WHEN total_revenue > 100000 THEN 'Enterprise'
            WHEN total_revenue > 25000 THEN 'Mid-Market'
            WHEN total_revenue > 5000 THEN 'SMB'
            ELSE 'Starter'
          END
        last_activity_days: "datediff(current_date(), last_order_date)"
        is_at_risk: "CASE WHEN datediff(current_date(), last_order_date) > 90 THEN true ELSE false END"

  - fill_null:
      columns:
        segment: "Unknown"
        account_manager: "Unassigned"
        total_revenue: 0.00
        total_orders: 0

  - select:
      columns:
        - customer_id
        - customer_name
        - email
        - phone
        - segment
        - account_manager
        - acquisition_date
        - customer_tenure_days
        - total_orders
        - total_revenue
        - lifetime_value_tier
        - last_order_date
        - last_activity_days
        - is_at_risk

target:
  connection: analytics_lh
  table: customer_360
  schema: gold

keys:
  business_key: [customer_id]

write:
  mode: merge
  match_keys: [customer_id]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: ignore

assertions:
  - type: column_not_null
    columns: [customer_id]
    severity: error
  - type: unique
    columns: [customer_id]
    severity: error
  - type: row_count
    min: 1
    severity: error
```
