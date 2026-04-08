# Gold Patterns

Gold is the business-modeled, analytics-ready layer. It implements a star schema with dimension tables (SCD Type 1 and Type 2), fact tables with foreign key resolution, aggregate summary tables, and date dimensions. Every gold table has a `.warp` schema contract.

**Key principles:**
- Star schema — dimensions and facts with proper surrogate keys
- SCD Type 2 for tracking history on slowly changing dimensions
- FK resolution via `resolve` steps and weave-level `lookups`
- Warps enforce schema contracts on all gold tables
- Quality assertions validate data integrity post-write
- Audit columns track gold-layer lineage

---

## SCD Type 2 Dimension Thread

A fully configured SCD Type 2 dimension with surrogate key generation, change detection split into Type 1 (overwrite) and Type 2 (version) attributes, system members for unknown/not applicable, and soft-delete handling.

```yaml
config_version: "1.0"
name: dim_customer

sources:
  customers:
    type: delta
    connection: silver_lh
    table: customers
    schema: cleansed

steps:
  - filter:
      expr: "customer_id IS NOT NULL"

  - derive:
      columns:
        full_name: "concat(first_name, ' ', last_name)"

  - select:
      columns:
        - customer_id
        - first_name
        - last_name
        - full_name
        - email
        - phone
        - credit_limit
        - customer_status
        - signup_date

target:
  connection: gold_lh
  table: dim_customer
  schema: analytics
  audit_template: gold_lineage
  dimension:
    business_key: [customer_id]
    surrogate_key:
      name: pk_customer
      algorithm: sha256
      columns: [customer_id]
    track_history: true
    change_detection:
      overwrite_attrs:
        columns: [email, phone]
        on_change: overwrite
      versioned_attrs:
        columns: [credit_limit, customer_status, first_name, last_name]
        on_change: version
    system_members:
      - sk: -1
        code: "UNKNOWN"
        label: "Unknown"
      - sk: -2
        code: "NOT_APPLICABLE"
        label: "Not Applicable"
      - sk: -3
        code: "NOT_AVAILABLE"
        label: "Not Available"
  naming:
    columns: snake_case

keys:
  business_key: [customer_id]
  surrogate_key:
    name: pk_customer
    algorithm: sha256
  change_detection:
    name: _row_hash
    columns: [first_name, last_name, email, phone, credit_limit, customer_status]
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

load:
  mode: incremental_watermark
  watermark_column: _cleansed_at
  watermark_type: timestamp

validations:
  - name: customer_id_not_null
    rule: "customer_id IS NOT NULL"
    severity: error
  - name: customer_id_unique
    rule: "COUNT(DISTINCT customer_id) = COUNT(*)"
    severity: error

assertions:
  - type: column_not_null
    columns: [customer_id, pk_customer]
    severity: error
  - type: unique
    columns: [pk_customer]
    severity: error
  - type: row_count
    min: 1
    severity: error

execution:
  log_level: standard
```

---

## Type 1 Dimension Thread (Overwrite Only)

A simpler dimension that overwrites attributes in place on change — no history tracking. Suitable for slowly changing attributes where history is not required.

```yaml
config_version: "1.0"
name: dim_product

sources:
  products:
    type: delta
    connection: silver_lh
    table: products
    schema: cleansed

steps:
  - filter:
      expr: "product_id IS NOT NULL"

  - select:
      columns:
        - product_id
        - product_name
        - category
        - subcategory
        - unit_cost
        - list_price
        - margin_pct
        - weight_kg
        - is_active
        - launch_date

target:
  connection: gold_lh
  table: dim_product
  schema: analytics
  audit_template: gold_lineage
  dimension:
    business_key: [product_id]
    surrogate_key:
      name: pk_product
      algorithm: sha256
      columns: [product_id]
    track_history: false
    change_detection:
      overwrite_attrs:
        columns: [product_name, category, subcategory, unit_cost, list_price, is_active, launch_date]
        on_change: overwrite
    system_members:
      - sk: -1
        code: "UNKNOWN"
        label: "Unknown"
      - sk: -2
        code: "NOT_APPLICABLE"
        label: "Not Applicable"
  naming:
    columns: snake_case

keys:
  business_key: [product_id]
  surrogate_key:
    name: pk_product
    algorithm: sha256
  change_detection:
    name: _row_hash
    columns: [product_name, category, subcategory, unit_cost, list_price, is_active]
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

load:
  mode: incremental_watermark
  watermark_column: _cleansed_at
  watermark_type: timestamp

validations:
  - name: product_id_not_null
    rule: "product_id IS NOT NULL"
    severity: error
  - name: product_id_unique
    rule: "COUNT(DISTINCT product_id) = COUNT(*)"
    severity: error

assertions:
  - type: column_not_null
    columns: [product_id, pk_product]
    severity: error
  - type: unique
    columns: [pk_product]
    severity: error

execution:
  log_level: standard
```

---

## Date Dimension Thread

A generated date dimension using `date_sequence` source. This is an overwrite-mode thread — no merge, no keys, no validations.

```yaml
config_version: "1.0"
name: dim_date

sources:
  dates:
    type: date_sequence
    start: "1970-01-01"
    end: "2099-12-31"
    column: calendar_date
    step: day

steps:
  - derive:
      columns:
        pk_date: "cast(date_format(calendar_date, 'yyyyMMdd') as int)"
        year: "year(calendar_date)"
        quarter: "quarter(calendar_date)"
        month: "month(calendar_date)"
        month_name: "date_format(calendar_date, 'MMMM')"
        month_short: "date_format(calendar_date, 'MMM')"
        day_of_month: "dayofmonth(calendar_date)"
        day_of_week: "dayofweek(calendar_date)"
        day_of_year: "dayofyear(calendar_date)"
        day_name: "date_format(calendar_date, 'EEEE')"
        week_of_year: "weekofyear(calendar_date)"
        is_weekend: |
          CASE WHEN dayofweek(calendar_date) IN (1, 7)
            THEN true ELSE false END
        is_month_end: |
          CASE WHEN calendar_date = last_day(calendar_date)
            THEN true ELSE false END
        fiscal_year: |
          CASE WHEN month(calendar_date) >= 7
            THEN year(calendar_date) + 1
            ELSE year(calendar_date) END
        fiscal_quarter: |
          CASE WHEN month(calendar_date) >= 7
            THEN quarter(calendar_date) - 2
            ELSE quarter(calendar_date) + 2 END
        year_month: "date_format(calendar_date, 'yyyy-MM')"
        year_quarter: "concat(year(calendar_date), '-Q', quarter(calendar_date))"

target:
  connection: gold_lh
  table: dim_date
  schema: analytics
  audit_template: gold_lineage
  naming:
    columns: snake_case

write:
  mode: overwrite

execution:
  log_level: standard
```

---

## Fact Thread with FK Resolution

A fact thread that resolves foreign keys to dimension surrogate keys using `resolve` steps. Lookups are defined at the weave level and referenced here. Sentinel values handle unresolved keys.

```yaml
config_version: "1.0"
name: fact_orders

sources:
  orders:
    type: delta
    connection: silver_lh
    table: orders
    schema: cleansed
  dim_customer:
    lookup: dim_customer
  dim_product:
    lookup: dim_product

steps:
  # Filter valid orders
  - filter:
      expr: "order_id IS NOT NULL AND customer_id IS NOT NULL"

  # Resolve customer FK
  - resolve:
      name: pk_customer
      lookup: dim_customer
      match:
        customer_id: customer_id
      pk: pk_customer
      on_invalid: -4
      on_unknown: -1

  # Resolve product FK
  - resolve:
      name: pk_product
      lookup: dim_product
      match:
        product_id: product_id
      pk: pk_product
      on_invalid: -4
      on_unknown: -1

  # Resolve date FK (computed from order_date)
  - derive:
      columns:
        pk_date: "cast(date_format(order_date, 'yyyyMMdd') as int)"

  # Compute fact measures
  - derive:
      columns:
        gross_amount: "ROUND(quantity * unit_price, 2)"
        discount_amount: "ROUND(quantity * unit_price * COALESCE(discount_pct, 0), 2)"
        net_amount: "ROUND(quantity * unit_price * (1 - COALESCE(discount_pct, 0)), 2)"

  # Final column selection
  - select:
      columns:
        - order_id
        - pk_customer
        - pk_product
        - pk_date
        - order_date
        - ship_date
        - quantity
        - unit_price
        - discount_pct
        - gross_amount
        - discount_amount
        - net_amount
        - order_status
        - is_cancelled

  - cast:
      columns:
        unit_price: "decimal(18,2)"
        gross_amount: "decimal(18,2)"
        discount_amount: "decimal(18,2)"
        net_amount: "decimal(18,2)"

target:
  connection: gold_lh
  table: fact_orders
  schema: analytics
  partition_by: [order_date]
  audit_template: gold_lineage
  fact:
    foreign_keys: [pk_customer, pk_product, pk_date]
    sentinel_values:
      invalid: -4
      missing: -1
  naming:
    columns: snake_case

keys:
  business_key: [order_id]
  surrogate_key:
    name: pk_order
    algorithm: sha256
  change_detection:
    name: _row_hash
    columns: [pk_customer, pk_product, quantity, unit_price, discount_pct, order_status]
    algorithm: sha256

write:
  mode: merge
  match_keys: [order_id]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: ignore

load:
  mode: incremental_watermark
  watermark_column: _cleansed_at
  watermark_type: timestamp

validations:
  - name: order_id_not_null
    rule: "order_id IS NOT NULL"
    severity: error
  - name: order_id_unique
    rule: "COUNT(DISTINCT order_id) = COUNT(*)"
    severity: error

assertions:
  - type: column_not_null
    columns: [order_id, pk_customer, pk_product, pk_date]
    severity: error
  - type: unique
    columns: [order_id]
    severity: error
  - type: row_count
    min: 1
    severity: error
  - type: fk_sentinel_rate
    columns: [pk_customer, pk_product]
    sentinels:
      invalid:
        value: -4
      unknown:
        value: -1
    max_rate: 0.05

execution:
  log_level: standard
```

---

## Aggregate Summary Thread

An aggregate thread that computes daily sales summaries. Aggregates read from gold fact tables and produce pre-computed rollups.

```yaml
config_version: "1.0"
name: agg_daily_sales

sources:
  orders:
    type: delta
    connection: gold_lh
    table: fact_orders
    schema: analytics

steps:
  - filter:
      expr: "is_cancelled = false"

  - aggregate:
      group_by: [order_date, pk_customer]
      measures:
        total_orders: "COUNT(*)"
        total_quantity: "SUM(quantity)"
        gross_revenue: "SUM(gross_amount)"
        total_discounts: "SUM(discount_amount)"
        net_revenue: "SUM(net_amount)"
        avg_order_value: "AVG(net_amount)"

  - derive:
      columns:
        pk_date: "cast(date_format(order_date, 'yyyyMMdd') as int)"

  - cast:
      columns:
        gross_revenue: "decimal(18,2)"
        total_discounts: "decimal(18,2)"
        net_revenue: "decimal(18,2)"
        avg_order_value: "decimal(18,2)"

target:
  connection: gold_lh
  table: agg_daily_sales
  schema: analytics
  partition_by: [order_date]
  audit_template: gold_lineage
  naming:
    columns: snake_case

keys:
  business_key: [order_date, pk_customer]

write:
  mode: merge
  match_keys: [order_date, pk_customer]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: ignore

assertions:
  - type: row_count
    min: 1
    severity: warn
  - type: expression
    expression: "SUM(CASE WHEN net_revenue < 0 THEN 1 ELSE 0 END) = 0"
    severity: warn

execution:
  log_level: standard
```

---

## Gold Weave with Dimension Lookups

The gold weave orchestrates dimensions first (they must exist before facts resolve FKs), then facts, then aggregates. Lookups project only surrogate keys from dimension tables for FK resolution in fact threads.

```yaml
config_version: "1.0"
name: gold

lookups:
  dim_customer:
    source:
      type: delta
      connection: gold_lh
      table: dim_customer
      schema: analytics
    materialize: true
    strategy: broadcast
    key: [customer_id]
    values: [pk_customer]
    unique_key: true
    on_failure: warn

  dim_product:
    source:
      type: delta
      connection: gold_lh
      table: dim_product
      schema: analytics
    materialize: true
    strategy: broadcast
    key: [product_id]
    values: [pk_product]
    unique_key: true
    on_failure: warn

variables:
  batch_ts:
    type: timestamp

pre_steps:
  # Verify silver tables exist
  - type: quality_gate
    name: check_silver_customers
    check: table_exists
    source: cleansed.customers

  - type: quality_gate
    name: check_silver_orders
    check: table_exists
    source: cleansed.orders

  - type: quality_gate
    name: check_silver_products
    check: table_exists
    source: cleansed.products

  # Verify silver data freshness
  - type: quality_gate
    name: check_silver_freshness
    check: source_freshness
    source: cleansed.customers
    max_age: "24h"

  - type: sql_statement
    name: capture_batch_ts
    sql: "SELECT current_timestamp()"
    set_var: batch_ts

post_steps:
  # Verify gold dimensions have data
  - type: quality_gate
    name: check_dim_customer
    check: row_count
    target: analytics.dim_customer
    min_count: 1
    on_failure: warn

  - type: quality_gate
    name: check_dim_product
    check: row_count
    target: analytics.dim_product
    min_count: 1
    on_failure: warn

  # Verify fact table integrity
  - type: quality_gate
    name: check_fact_orders
    check: row_count
    target: analytics.fact_orders
    min_count: 1
    on_failure: warn

  - type: quality_gate
    name: check_fact_no_data_loss
    check: row_count_delta
    target: analytics.fact_orders
    max_decrease_pct: 5.0
    on_failure: warn

  - type: log_message
    name: gold_complete
    message: "Gold modeling complete at ${var.batch_ts}"
    level: info

threads:
  # Dimensions first — no dependencies between dims (run in parallel)
  - name: dim_customer
    ref: threads/dim_customer.thread
  - name: dim_product
    ref: threads/dim_product.thread
  - name: dim_date
    ref: threads/dim_date.thread
    condition:
      when: "NOT table_exists('analytics.dim_date')"

  # Facts depend on dimensions
  - name: fact_orders
    ref: threads/fact_orders.thread
    dependencies:
      - dim_customer
      - dim_product
      - dim_date

  # Aggregates depend on facts
  - name: agg_daily_sales
    ref: threads/agg_daily_sales.thread
    dependencies:
      - fact_orders

audit_templates:
  gold_lineage:
    columns:
      _loaded_at: "current_timestamp()"
      _loaded_by: "'weevr_engine'"
      _run_id: "'${run.id}'"

execution:
  log_level: standard
```

---

## Warp Files for Gold Tables

Warps define schema contracts. The engine validates thread output against the warp before writing to the target. This prevents schema drift and ensures downstream consumers (Power BI, SQL endpoints) get consistent schemas.

### dim_customer.warp

```yaml
config_version: "1.0"
description: "Customer dimension schema contract"

columns:
  - name: pk_customer
    type: string
    nullable: false
    description: "Surrogate key (SHA-256 of customer_id)"
  - name: customer_id
    type: string
    nullable: false
    description: "Natural business key"
  - name: first_name
    type: string
    nullable: true
  - name: last_name
    type: string
    nullable: true
  - name: full_name
    type: string
    nullable: true
  - name: email
    type: string
    nullable: true
    default: "unknown@unknown.com"
  - name: phone
    type: string
    nullable: true
    default: "N/A"
  - name: credit_limit
    type: decimal(18,2)
    nullable: true
    default: 0.00
  - name: customer_status
    type: string
    nullable: true
    default: "Unknown"
  - name: signup_date
    type: date
    nullable: true
  - name: _is_deleted
    type: boolean
    nullable: false
    default: false
  - name: _row_hash
    type: string
    nullable: false
  - name: _loaded_at
    type: timestamp
    nullable: false
  - name: _loaded_by
    type: string
    nullable: false
  - name: _run_id
    type: string
    nullable: false

keys:
  surrogate: pk_customer
  business:
    - customer_id
```

### dim_product.warp

```yaml
config_version: "1.0"
description: "Product dimension schema contract"

columns:
  - name: pk_product
    type: string
    nullable: false
    description: "Surrogate key (SHA-256 of product_id)"
  - name: product_id
    type: string
    nullable: false
    description: "Natural business key"
  - name: product_name
    type: string
    nullable: false
  - name: category
    type: string
    nullable: false
  - name: subcategory
    type: string
    nullable: true
    default: "UNCATEGORIZED"
  - name: unit_cost
    type: decimal(18,2)
    nullable: true
  - name: list_price
    type: decimal(18,2)
    nullable: true
  - name: margin_pct
    type: decimal(10,4)
    nullable: true
  - name: weight_kg
    type: decimal(10,3)
    nullable: true
    default: 0.0
  - name: is_active
    type: boolean
    nullable: false
  - name: launch_date
    type: date
    nullable: true
  - name: _is_deleted
    type: boolean
    nullable: false
    default: false
  - name: _row_hash
    type: string
    nullable: false
  - name: _loaded_at
    type: timestamp
    nullable: false
  - name: _loaded_by
    type: string
    nullable: false
  - name: _run_id
    type: string
    nullable: false

keys:
  surrogate: pk_product
  business:
    - product_id
```

### fact_orders.warp

```yaml
config_version: "1.0"
description: "Orders fact table schema contract"

columns:
  - name: pk_order
    type: string
    nullable: false
    description: "Surrogate key (SHA-256 of order_id)"
  - name: order_id
    type: string
    nullable: false
    description: "Natural business key"
  - name: pk_customer
    type: string
    nullable: false
    description: "FK to dim_customer"
  - name: pk_product
    type: string
    nullable: false
    description: "FK to dim_product"
  - name: pk_date
    type: int
    nullable: false
    description: "FK to dim_date (yyyyMMdd integer)"
  - name: order_date
    type: date
    nullable: false
  - name: ship_date
    type: date
    nullable: true
  - name: quantity
    type: int
    nullable: false
  - name: unit_price
    type: decimal(18,2)
    nullable: false
  - name: discount_pct
    type: decimal(5,4)
    nullable: true
    default: 0.0
  - name: gross_amount
    type: decimal(18,2)
    nullable: false
  - name: discount_amount
    type: decimal(18,2)
    nullable: false
  - name: net_amount
    type: decimal(18,2)
    nullable: false
  - name: order_status
    type: string
    nullable: false
  - name: is_cancelled
    type: boolean
    nullable: false
  - name: _row_hash
    type: string
    nullable: false
  - name: _loaded_at
    type: timestamp
    nullable: false
  - name: _loaded_by
    type: string
    nullable: false
  - name: _run_id
    type: string
    nullable: false

keys:
  surrogate: pk_order
  business:
    - order_id
  foreign:
    - column: pk_customer
      references: dim_customer.pk_customer
    - column: pk_product
      references: dim_product.pk_product
    - column: pk_date
      references: dim_date.pk_date
```

---

## Gold Audit Template

```yaml
audit_templates:
  gold_lineage:
    columns:
      _loaded_at: "current_timestamp()"
      _loaded_by: "'weevr_engine'"
      _run_id: "'${run.id}'"
```

---

## Gold Pattern Decision Guide

| Table Type | `dimension` Config | `track_history` | Write Mode | Warp Required |
|-----------|-------------------|----------------|------------|---------------|
| SCD Type 2 dimension | Yes — type1/type2 attrs | `true` | `merge` + `soft_delete` | Yes |
| SCD Type 1 dimension | Yes — type1 attrs only | `false` | `merge` + `soft_delete` | Yes |
| Date dimension (generated) | No | N/A | `overwrite` | Optional |
| Fact table | `fact` config with FKs | N/A | `merge` | Yes |
| Aggregate/summary | No | N/A | `merge` or `overwrite` | Optional |

### Execution Order in Gold Weave

```
Group 1 (parallel):  dim_customer, dim_product, dim_date
Group 2 (depends on dims): fact_orders
Group 3 (depends on facts): agg_daily_sales
```

Dimensions have no dependencies on each other and run in parallel. Facts depend on dimensions (for FK resolution). Aggregates depend on facts.
