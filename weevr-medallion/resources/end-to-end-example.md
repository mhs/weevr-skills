# End-to-End Example

A complete, copy-paste-ready medallion architecture project demonstrating Bronze → Silver → Gold data flows for a retail orders domain. This project includes customers, orders, and products flowing through all three layers into a star schema.

---

## Project Structure

```
retail_analytics.weevr/
├── bronze/
│   ├── threads/
│   │   ├── land_customers.thread
│   │   ├── land_orders.thread
│   │   └── land_products.thread
│   └── bronze.weave
├── silver/
│   ├── threads/
│   │   ├── clean_customers.thread
│   │   ├── clean_orders.thread
│   │   └── clean_products.thread
│   └── silver.weave
├── gold/
│   ├── threads/
│   │   ├── dim_customer.thread
│   │   ├── dim_product.thread
│   │   ├── dim_date.thread
│   │   └── fact_orders.thread
│   ├── warps/
│   │   ├── dim_customer.warp
│   │   ├── dim_product.warp
│   │   └── fact_orders.warp
│   └── gold.weave
└── medallion.loom
```

---

## medallion.loom

The top-level deployment unit. Defines connections for all three lakehouses, shared defaults, environment parameters, and weave execution order.

```yaml
config_version: "1.0"
name: medallion

weaves:
  - name: bronze
    ref: bronze/bronze.weave
  - name: silver
    ref: silver/silver.weave
    dependencies:
      - bronze
  - name: gold
    ref: gold/gold.weave
    dependencies:
      - silver

connections:
  bronze_lh:
    type: onelake
    workspace: "${param.workspace_id}"
    lakehouse: "${param.bronze_lakehouse_id}"
    default_schema: raw

  silver_lh:
    type: onelake
    workspace: "${param.workspace_id}"
    lakehouse: "${param.silver_lakehouse_id}"
    default_schema: cleansed

  gold_lh:
    type: onelake
    workspace: "${param.workspace_id}"
    lakehouse: "${param.gold_lakehouse_id}"
    default_schema: analytics

defaults:
  naming:
    columns: snake_case
    reserved_words:
      strategy: suffix
      preset: [ansi, tsql, dax]
  execution:
    log_level: standard

params:
  workspace_id:
    name: workspace_id
    type: string
    required: true
    description: "Fabric workspace ID"
  bronze_lakehouse_id:
    name: bronze_lakehouse_id
    type: string
    required: true
    description: "Bronze tier lakehouse ID"
  silver_lakehouse_id:
    name: silver_lakehouse_id
    type: string
    required: true
    description: "Silver tier lakehouse ID"
  gold_lakehouse_id:
    name: gold_lakehouse_id
    type: string
    required: true
    description: "Gold tier lakehouse ID"
  run_date:
    name: run_date
    type: date
    required: false
    default: "2026-01-01"
    description: "Logical run date for the pipeline"

execution:
  log_level: standard
  trace: false
```

---

## Bronze Layer

### bronze/bronze.weave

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

### bronze/threads/land_customers.thread

```yaml
config_version: "1.0"
name: land_customers

sources:
  customers:
    type: delta
    connection: bronze_lh
    table: customers_source
    schema: source_erp

target:
  connection: bronze_lh
  table: customers
  schema: raw
  audit_template: bronze_lineage

write:
  mode: overwrite

load:
  mode: full

execution:
  log_level: standard
```

### bronze/threads/land_orders.thread

```yaml
config_version: "1.0"
name: land_orders

sources:
  orders:
    type: delta
    connection: bronze_lh
    table: orders_source
    schema: source_erp

target:
  connection: bronze_lh
  table: orders
  schema: raw
  audit_template: bronze_lineage

write:
  mode: append

load:
  mode: incremental_watermark
  watermark_column: modified_at
  watermark_type: timestamp

execution:
  log_level: standard
```

### bronze/threads/land_products.thread

```yaml
config_version: "1.0"
name: land_products

sources:
  products:
    type: delta
    connection: bronze_lh
    table: products_source
    schema: source_erp

target:
  connection: bronze_lh
  table: products
  schema: raw
  audit_template: bronze_lineage

write:
  mode: overwrite

load:
  mode: full

execution:
  log_level: standard
```

---

## Silver Layer

### silver/silver.weave

```yaml
config_version: "1.0"
name: silver

lookups:
  country_codes:
    source:
      type: delta
      connection: bronze_lh
      table: country_codes
      schema: reference
    materialize: true
    strategy: broadcast

variables:
  batch_ts:
    type: timestamp

pre_steps:
  - type: quality_gate
    name: check_bronze_customers
    check: table_exists
    source: raw.customers

  - type: quality_gate
    name: check_bronze_orders
    check: table_exists
    source: raw.orders

  - type: quality_gate
    name: check_bronze_products
    check: table_exists
    source: raw.products

  - type: quality_gate
    name: check_customers_freshness
    check: source_freshness
    source: raw.customers
    max_age: "24h"

  - type: quality_gate
    name: check_orders_freshness
    check: source_freshness
    source: raw.orders
    max_age: "24h"

  - type: sql_statement
    name: capture_batch_ts
    sql: "SELECT current_timestamp()"
    set_var: batch_ts

post_steps:
  - type: quality_gate
    name: check_silver_customers
    check: row_count
    target: cleansed.customers
    min_count: 1
    on_failure: warn

  - type: quality_gate
    name: check_silver_orders
    check: row_count
    target: cleansed.orders
    min_count: 1
    on_failure: warn

  - type: quality_gate
    name: check_silver_products
    check: row_count
    target: cleansed.products
    min_count: 1
    on_failure: warn

  - type: quality_gate
    name: check_customer_row_delta
    check: row_count_delta
    target: cleansed.customers
    max_decrease_pct: 20.0
    on_failure: warn

  - type: log_message
    name: silver_complete
    message: "Silver cleansing complete at ${var.batch_ts}"
    level: info

threads:
  - name: clean_customers
    ref: threads/clean_customers.thread
  - name: clean_orders
    ref: threads/clean_orders.thread
  - name: clean_products
    ref: threads/clean_products.thread

audit_templates:
  silver_lineage:
    columns:
      _cleansed_at: "current_timestamp()"
      _source_thread: "'${thread.name}'"
      _batch_id: "'${run.id}'"

execution:
  log_level: standard
```

### silver/threads/clean_customers.thread

```yaml
config_version: "1.0"
name: clean_customers

sources:
  raw_customers:
    type: delta
    connection: bronze_lh
    table: customers
    schema: raw
    dedup:
      keys: [customer_id]
      order_by: "_ingested_at DESC"

steps:
  - filter:
      expr: "customer_id IS NOT NULL AND customer_id != ''"

  - cast:
      columns:
        customer_id: "string"
        first_name: "string"
        last_name: "string"
        email: "string"
        phone: "string"
        credit_limit: "decimal(18,2)"
        signup_date: "date"
        last_modified: "timestamp"

  - string_ops:
      columns: [first_name, last_name, email]
      expr: "trim({col})"
  - string_ops:
      columns: [email]
      expr: "lower({col})"

  - derive:
      columns:
        full_name: "concat(trim(first_name), ' ', trim(last_name))"
        customer_status: |
          CASE
            WHEN status = 'A' THEN 'Active'
            WHEN status = 'I' THEN 'Inactive'
            WHEN status = 'C' THEN 'Closed'
            ELSE 'Unknown'
          END

  - fill_null:
      columns:
        phone: "'N/A'"
        credit_limit: "0.00"
        email: "'unknown@unknown.com'"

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
        - last_modified

target:
  connection: silver_lh
  table: customers
  schema: cleansed
  audit_template: silver_lineage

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
  watermark_column: last_modified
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
    columns: [customer_id]
    severity: error

execution:
  log_level: standard
```

### silver/threads/clean_orders.thread

```yaml
config_version: "1.0"
name: clean_orders

sources:
  raw_orders:
    type: delta
    connection: bronze_lh
    table: orders
    schema: raw
    dedup:
      keys: [order_id]
      order_by: "_ingested_at DESC"

steps:
  - filter:
      expr: "order_id IS NOT NULL AND order_date IS NOT NULL"

  - cast:
      columns:
        order_id: "string"
        customer_id: "string"
        product_id: "string"
        quantity: "int"
        unit_price: "decimal(18,2)"
        discount_pct: "decimal(5,4)"
        order_date: "date"
        ship_date: "date"
        modified_at: "timestamp"

  - derive:
      columns:
        order_year: "year(order_date)"
        order_month: "month(order_date)"
        line_total: "ROUND(quantity * unit_price * (1 - COALESCE(discount_pct, 0)), 2)"
        order_status: |
          CASE
            WHEN status_code = 'O' THEN 'Open'
            WHEN status_code = 'S' THEN 'Shipped'
            WHEN status_code = 'D' THEN 'Delivered'
            WHEN status_code = 'C' THEN 'Cancelled'
            WHEN status_code = 'R' THEN 'Returned'
            ELSE 'Unknown'
          END
        is_cancelled: "CASE WHEN status_code = 'C' THEN true ELSE false END"

  - fill_null:
      columns:
        discount_pct: "0.0"

  - select:
      columns:
        - order_id
        - customer_id
        - product_id
        - order_date
        - order_year
        - order_month
        - ship_date
        - quantity
        - unit_price
        - discount_pct
        - line_total
        - order_status
        - is_cancelled
        - modified_at

target:
  connection: silver_lh
  table: orders
  schema: cleansed
  audit_template: silver_lineage

keys:
  business_key: [order_id]
  surrogate_key:
    name: pk_order
    algorithm: sha256
  change_detection:
    name: _row_hash
    columns: [customer_id, product_id, order_date, ship_date, quantity, unit_price, discount_pct, order_status]
    algorithm: sha256

write:
  mode: merge
  match_keys: [order_id]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: ignore

load:
  mode: incremental_watermark
  watermark_column: modified_at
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
    columns: [order_id, customer_id, order_date]
    severity: error
  - type: unique
    columns: [order_id]
    severity: error
  - type: row_count
    min: 1
    severity: error

execution:
  log_level: standard
```

### silver/threads/clean_products.thread

```yaml
config_version: "1.0"
name: clean_products

sources:
  raw_products:
    type: delta
    connection: bronze_lh
    table: products
    schema: raw

steps:
  - filter:
      expr: "product_id IS NOT NULL"

  - cast:
      columns:
        product_id: "string"
        product_name: "string"
        category: "string"
        subcategory: "string"
        unit_cost: "decimal(18,2)"
        list_price: "decimal(18,2)"
        weight_kg: "decimal(10,3)"
        launch_date: "date"
        modified_at: "timestamp"

  - string_ops:
      columns: [product_name, category, subcategory]
      expr: "trim({col})"
  - string_ops:
      columns: [category, subcategory]
      expr: "upper({col})"

  - derive:
      columns:
        margin_pct: |
          CASE WHEN list_price > 0
            THEN ROUND((list_price - unit_cost) / list_price, 4)
            ELSE 0.0
          END
        is_active: "CASE WHEN status = 'A' THEN true ELSE false END"

  - fill_null:
      columns:
        weight_kg: "0.0"
        subcategory: "'UNCATEGORIZED'"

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
        - modified_at

target:
  connection: silver_lh
  table: products
  schema: cleansed
  audit_template: silver_lineage

keys:
  business_key: [product_id]
  surrogate_key:
    name: pk_product
    algorithm: sha256
  change_detection:
    name: _row_hash
    columns: [product_name, category, subcategory, unit_cost, list_price, weight_kg, is_active]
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
  watermark_column: modified_at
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
    columns: [product_id, product_name, category]
    severity: error
  - type: unique
    columns: [product_id]
    severity: error

execution:
  log_level: standard
```

---

## Gold Layer

### gold/gold.weave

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
  # Dimensions — no inter-dependencies (parallel execution)
  - name: dim_customer
    ref: threads/dim_customer.thread
  - name: dim_product
    ref: threads/dim_product.thread
  - name: dim_date
    ref: threads/dim_date.thread
    condition:
      when: "NOT table_exists('analytics.dim_date')"

  # Facts — depend on dimensions
  - name: fact_orders
    ref: threads/fact_orders.thread
    dependencies:
      - dim_customer
      - dim_product
      - dim_date

audit_templates:
  gold_lineage:
    columns:
      _loaded_at: "current_timestamp()"
      _loaded_by: "'weevr_engine'"
      _run_id: "'${run.id}'"

execution:
  log_level: standard
```

### gold/threads/dim_customer.thread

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

### gold/threads/dim_product.thread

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

### gold/threads/dim_date.thread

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

write:
  mode: overwrite

execution:
  log_level: standard
```

### gold/threads/fact_orders.thread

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
  - filter:
      expr: "order_id IS NOT NULL AND customer_id IS NOT NULL"

  # Resolve customer FK to surrogate key
  - resolve:
      name: pk_customer
      lookup: dim_customer
      match:
        customer_id: customer_id
      pk: pk_customer
      on_invalid: -4
      on_unknown: -1

  # Resolve product FK to surrogate key
  - resolve:
      name: pk_product
      lookup: dim_product
      match:
        product_id: product_id
      pk: pk_product
      on_invalid: -4
      on_unknown: -1

  # Derive date FK
  - derive:
      columns:
        pk_date: "cast(date_format(order_date, 'yyyyMMdd') as int)"

  # Compute fact measures
  - derive:
      columns:
        gross_amount: "ROUND(quantity * unit_price, 2)"
        discount_amount: "ROUND(quantity * unit_price * COALESCE(discount_pct, 0), 2)"
        net_amount: "ROUND(quantity * unit_price * (1 - COALESCE(discount_pct, 0)), 2)"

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

## Warp Files

### gold/warps/dim_customer.warp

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

### gold/warps/dim_product.warp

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

### gold/warps/fact_orders.warp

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

## Running the Pipeline

```bash
# Plan mode — preview execution without writing
weevr run medallion.loom --mode plan \
  --param workspace_id="5ffb4ae4-cf90-4b4e-8e41-5d83aa23557f" \
  --param bronze_lakehouse_id="aaaa1111-bbbb-cccc-dddd-eeee2222ffff" \
  --param silver_lakehouse_id="bbbb2222-cccc-dddd-eeee-ffff3333aaaa" \
  --param gold_lakehouse_id="cccc3333-dddd-eeee-ffff-aaaa4444bbbb"

# Execute full pipeline
weevr run medallion.loom \
  --param workspace_id="5ffb4ae4-cf90-4b4e-8e41-5d83aa23557f" \
  --param bronze_lakehouse_id="aaaa1111-bbbb-cccc-dddd-eeee2222ffff" \
  --param silver_lakehouse_id="bbbb2222-cccc-dddd-eeee-ffff3333aaaa" \
  --param gold_lakehouse_id="cccc3333-dddd-eeee-ffff-aaaa4444bbbb"

# Execute a single layer
weevr run silver/silver.weave \
  --param workspace_id="5ffb4ae4-cf90-4b4e-8e41-5d83aa23557f" \
  --param bronze_lakehouse_id="aaaa1111-bbbb-cccc-dddd-eeee2222ffff" \
  --param silver_lakehouse_id="bbbb2222-cccc-dddd-eeee-ffff3333aaaa"

# Execute a single thread
weevr run silver/threads/clean_customers.thread \
  --param workspace_id="5ffb4ae4-cf90-4b4e-8e41-5d83aa23557f" \
  --param bronze_lakehouse_id="aaaa1111-bbbb-cccc-dddd-eeee2222ffff" \
  --param silver_lakehouse_id="bbbb2222-cccc-dddd-eeee-ffff3333aaaa"
```

---

## Execution Order

The weevr engine resolves the full DAG across all three weaves:

```
Bronze Weave:
  Group 1 (parallel): land_customers, land_orders, land_products

Silver Weave (depends on bronze):
  Pre-steps:  check_bronze_* (table_exists, freshness)
  Group 1 (parallel): clean_customers, clean_orders, clean_products
  Post-steps: check_silver_* (row_count, row_count_delta)

Gold Weave (depends on silver):
  Pre-steps:  check_silver_* (table_exists, freshness)
  Group 1 (parallel): dim_customer, dim_product, dim_date
  Group 2 (depends on dims): fact_orders
  Post-steps: check_dim_*, check_fact_* (row_count, row_count_delta)
```
