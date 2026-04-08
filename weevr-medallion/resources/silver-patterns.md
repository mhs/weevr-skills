# Silver Patterns

Silver is the cleansed and conformed layer. Threads here read from bronze, apply data quality rules, standardize types and naming, deduplicate, and write clean data to the silver lakehouse.

**Key principles:**
- Clean and standardize — filter invalid records, deduplicate, normalize types and names
- Conform — apply consistent business rules and value standardizations
- Merge for upserts — use `merge` write mode to handle late-arriving and corrected data
- Incremental — use `incremental_watermark` to process only new/changed records
- Quality gates — validate data before and after transformation
- Audit — track cleansing lineage with `_cleansed_at`, `_source_thread`, `_batch_id`

---

## Cleansing Thread

A comprehensive cleansing thread that filters invalid records, deduplicates, normalizes types and names, and handles nulls.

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
  # Remove records with null business keys
  - filter:
      expr: "customer_id IS NOT NULL AND customer_id != ''"

  # Standardize data types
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

  # Normalize string values
  - string_ops:
      columns: [first_name, last_name, email]
      expr: "trim({col})"
  - string_ops:
      columns: [email]
      expr: "lower({col})"

  # Derive standardized columns
  - derive:
      columns:
        full_name: "concat(trim(first_name), ' ', trim(last_name))"
        email_domain: "substring_index(lower(trim(email)), '@', -1)"
        customer_status: |
          CASE
            WHEN status = 'A' THEN 'Active'
            WHEN status = 'I' THEN 'Inactive'
            WHEN status = 'C' THEN 'Closed'
            ELSE 'Unknown'
          END

  # Handle null values
  - fill_null:
      columns:
        phone: "'N/A'"
        credit_limit: "0.00"
        email: "'unknown@unknown.com'"

  # Select final output columns
  - select:
      columns:
        - customer_id
        - first_name
        - last_name
        - full_name
        - email
        - email_domain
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
  - type: row_count
    min: 1
    severity: warn

execution:
  log_level: standard
```

---

## Conforming Thread

A thread focused on standardizing values and applying business rules to conform data across source systems.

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
  # Remove invalid orders
  - filter:
      expr: "order_id IS NOT NULL AND order_date IS NOT NULL"

  # Standardize types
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

  # Apply business rules and conform values
  - derive:
      columns:
        order_year: "year(order_date)"
        order_month: "month(order_date)"
        order_quarter: "quarter(order_date)"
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

  # Handle nulls
  - fill_null:
      columns:
        discount_pct: "0.0"
        ship_date: "NULL"

  # Final column selection
  - select:
      columns:
        - order_id
        - customer_id
        - product_id
        - order_date
        - order_year
        - order_month
        - order_quarter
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
  naming:
    columns: snake_case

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
  - name: quantity_positive
    rule: "quantity > 0"
    severity: warn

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

---

## Merge-Mode Incremental Update Thread

A focused thread showing incremental merge with soft-delete for products.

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
  naming:
    columns: snake_case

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

## Silver Weave with Lookups and Quality Gates

The silver weave orchestrates all cleansing threads. It defines lookups for reference data enrichment and quality gates that validate upstream bronze data before processing.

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

  currency_rates:
    source:
      type: delta
      connection: bronze_lh
      table: currency_rates
      schema: reference
    materialize: true
    strategy: broadcast

variables:
  batch_ts:
    type: timestamp
  bronze_customer_count:
    type: int
  bronze_order_count:
    type: int

pre_steps:
  # Verify bronze tables exist and are populated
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

  # Verify bronze data is fresh (ingested within last 24 hours)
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

  # Capture batch timestamp
  - type: sql_statement
    name: capture_batch_ts
    sql: "SELECT current_timestamp()"
    set_var: batch_ts

  # Capture source counts for post-validation
  - type: sql_statement
    name: count_bronze_customers
    sql: "SELECT COUNT(*) FROM raw.customers"
    set_var: bronze_customer_count

  - type: sql_statement
    name: count_bronze_orders
    sql: "SELECT COUNT(*) FROM raw.orders"
    set_var: bronze_order_count

post_steps:
  # Verify silver tables have data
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

  # Verify no significant data loss between bronze and silver
  - type: quality_gate
    name: check_customer_row_delta
    check: row_count_delta
    target: cleansed.customers
    max_decrease_pct: 20.0
    on_failure: warn

  - type: quality_gate
    name: check_order_row_delta
    check: row_count_delta
    target: cleansed.orders
    max_decrease_pct: 10.0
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

---

## Quality Gates Between Bronze and Silver

Quality gates in the silver weave's `pre_steps` validate that upstream data is ready and reliable before cleansing begins.

### Gate Types for Silver

| Gate | Purpose | Example |
|------|---------|---------|
| `table_exists` | Verify bronze table is present | `check: table_exists` + `source: raw.customers` |
| `source_freshness` | Verify data was ingested recently | `check: source_freshness` + `max_age: "24h"` |
| `row_count` | Verify minimum row count | `check: row_count` + `min_count: 1` |
| `row_count_delta` | Verify no significant data loss | `check: row_count_delta` + `max_decrease_pct: 10.0` |
| `expression` | Custom SQL boolean check | `check: expression` + `sql: "SELECT ..."` |

### Pre-Steps Pattern

```yaml
pre_steps:
  # Hard gate — abort if source doesn't exist
  - type: quality_gate
    name: check_source_exists
    check: table_exists
    source: raw.customers

  # Soft gate — warn if data is stale but continue
  - type: quality_gate
    name: check_freshness
    check: source_freshness
    source: raw.customers
    max_age: "24h"

  # Custom expression gate
  - type: quality_gate
    name: check_data_quality
    check: expression
    sql: "SELECT COUNT(*) > 0 FROM raw.customers WHERE customer_id IS NOT NULL"
    on_failure: warn
```

---

## Silver Audit Template

The silver audit template tracks when data was cleansed, which thread processed it, and the batch ID for correlation.

```yaml
audit_templates:
  silver_lineage:
    columns:
      _cleansed_at: "current_timestamp()"
      _source_thread: "'${thread.name}'"
      _batch_id: "'${run.id}'"
```

These columns are automatically appended to every silver thread that references `audit_template: silver_lineage` in its target.

---

## Silver Pattern Decision Guide

| Source Pattern | Write Mode | Load Mode | When to Use |
|---------------|------------|-----------|-------------|
| Slowly changing master data | `merge` + `soft_delete` | `incremental_watermark` | Customer, product, supplier tables |
| Transaction data | `merge` + `ignore` unmatched | `incremental_watermark` | Orders, invoices, payments |
| Event data | `merge` or `append` | `incremental_watermark` | Click streams, logs (if dedup needed) |
| Reference/lookup data | `overwrite` | `full` | Country codes, currency rates |

### Step Ordering for Silver Threads

Apply steps in this order for consistent cleansing:

1. **filter** — Remove invalid records (null keys, bad data)
2. **dedup** — Remove duplicates (or use source-level `dedup`)
3. **cast** — Standardize data types
4. **string_ops** — Trim, lowercase, normalize strings
5. **derive** — Compute new columns, apply business rules
6. **fill_null** — Handle null values with defaults
7. **select** — Final column whitelist
