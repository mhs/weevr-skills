# Warp Authoring Reference

A **warp** (`.warp`) defines a schema contract for a target table. It declares the expected columns, data types, nullability, and key constraints. Warps are used to validate thread output before writing, enforce schema consistency across environments, and optionally pre-initialize target tables.

Every warp file must declare `config_version: "1.0"`.

---

## Purpose

- **Schema validation**: Verify that a thread's output matches the declared schema before writing.
- **Contract enforcement**: Ensure target tables conform to a shared definition across teams and environments.
- **Pre-initialization**: Create target tables with the correct schema before the first pipeline run.
- **Documentation**: Serve as a human-readable schema reference for each target table.

---

## Top-Level Structure

```yaml
config_version: "1.0"
name: <table_name>

columns:
  - name: <column_name>
    type: <spark_sql_type>
    nullable: true|false
    key: primary|business  # optional

enforcement: enforce|warn|off
```

---

## columns

An ordered list of column definitions. Each column declares the expected schema.

### Column Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `name` | string | — | Column name. Required. |
| `type` | string | — | Spark SQL data type (e.g., `string`, `int`, `long`, `double`, `decimal(18,2)`, `boolean`, `date`, `timestamp`). Required. |
| `nullable` | boolean | `true` | Whether the column allows null values. |
| `key` | string | — | Key type: `primary` or `business`. Optional. |

### Key Types

| Key | Description |
|-----|-------------|
| `primary` | Primary/surrogate key — uniquely identifies rows, typically not null. |
| `business` | Natural business key — the real-world identifier for the entity. |

### Supported Data Types

Standard Spark SQL types are supported:

| Type | Examples |
|------|---------|
| String | `string` |
| Numeric | `int`, `long`, `float`, `double`, `decimal(18,2)`, `decimal(10,0)` |
| Boolean | `boolean` |
| Date/Time | `date`, `timestamp` |
| Binary | `binary` |
| Complex | `array<string>`, `map<string,int>`, `struct<name:string,age:int>` |

---

## enforcement

Controls how the warp is applied during thread execution.

| Mode | Behavior |
|------|----------|
| `enforce` | Thread fails if output schema does not match the warp. Missing columns, extra columns, type mismatches, and nullability violations all cause errors. |
| `warn` | Schema mismatches are logged as warnings but the thread continues. |
| `off` | Warp is ignored during execution (documentation only). |

```yaml
enforcement: enforce
```

---

## Examples

### Dimension Table Warp

```yaml
config_version: "1.0"
name: dim_customer

columns:
  - name: sk_customer
    type: string
    nullable: false
    key: primary
  - name: customer_id
    type: string
    nullable: false
    key: business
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
  - name: phone
    type: string
    nullable: true
  - name: address
    type: string
    nullable: true
  - name: city
    type: string
    nullable: true
  - name: state
    type: string
    nullable: true
  - name: zip_code
    type: string
    nullable: true
  - name: country
    type: string
    nullable: true
  - name: segment
    type: string
    nullable: true
  - name: _is_current
    type: boolean
    nullable: false
  - name: _valid_from
    type: timestamp
    nullable: false
  - name: _valid_to
    type: timestamp
    nullable: true
  - name: _is_deleted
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

enforcement: enforce
```

### Fact Table Warp

```yaml
config_version: "1.0"
name: fact_orders

columns:
  - name: order_id
    type: string
    nullable: false
    key: business
  - name: order_date
    type: date
    nullable: false
  - name: order_year
    type: int
    nullable: false
  - name: order_month
    type: int
    nullable: false
  - name: sk_customer
    type: string
    nullable: false
  - name: sk_product
    type: string
    nullable: false
  - name: sk_date
    type: string
    nullable: false
  - name: quantity
    type: int
    nullable: false
  - name: unit_price
    type: decimal(18,2)
    nullable: false
  - name: discount
    type: decimal(18,2)
    nullable: true
  - name: order_total
    type: decimal(18,2)
    nullable: false
  - name: net_amount
    type: decimal(18,2)
    nullable: false
  - name: currency_code
    type: string
    nullable: true
  - name: exchange_rate
    type: decimal(18,6)
    nullable: true
  - name: order_total_usd
    type: decimal(18,2)
    nullable: true
  - name: _row_hash
    type: string
    nullable: false
  - name: _loaded_at
    type: timestamp
    nullable: false
  - name: _run_id
    type: string
    nullable: false

enforcement: enforce
```

### Reference Table Warp (Warn Mode)

```yaml
config_version: "1.0"
name: ref_currency_rates

columns:
  - name: currency_code
    type: string
    nullable: false
    key: business
  - name: currency_name
    type: string
    nullable: true
  - name: exchange_rate
    type: decimal(18,6)
    nullable: false
  - name: effective_date
    type: date
    nullable: false
  - name: source_system
    type: string
    nullable: true

enforcement: warn
```

### Staging Table Warp (Enforcement Off)

```yaml
config_version: "1.0"
name: stg_raw_orders

columns:
  - name: order_id
    type: string
    nullable: true
  - name: customer_id
    type: string
    nullable: true
  - name: order_date
    type: string
    nullable: true
  - name: amount
    type: string
    nullable: true
  - name: status
    type: string
    nullable: true

enforcement: off
```

---

## CLI Integration

Warps are typically managed via the weevr CLI:

### Create a New Warp

```bash
weevr new warp dim_customer
```

This scaffolds a new `.warp` file that you fill in with column definitions.

### Generate a Warp from an Existing Target

```bash
weevr schema --from curated.dim_customer --output warps/dim_customer.warp
```

This introspects an existing Delta table and generates a warp file matching its current schema. Useful for bootstrapping contracts from existing tables.

### Validate a Target Against a Warp

Schema validation happens automatically when a thread references a warp. The warp is matched to a thread's target and validated during execution based on the `enforcement` mode.

---

## Using Warps with Threads

Warps are associated with threads through naming convention or explicit reference. When a thread's target matches a warp's `name`, the engine validates the output schema.

### In quality gate hooks (weave/loom)

```yaml
pre_steps:
  - type: quality_gate
    check: schema_match
    source: raw_orders
    warp: warps/raw_orders.warp
    on_failure: warn
```

---

## Pre-Initialization Pattern

Use warps to create target tables before the first pipeline run, ensuring the schema is correct from the start:

1. Define the warp with all columns and enforcement set to `enforce`.
2. Run `weevr schema --init` to create empty Delta tables from warp definitions.
3. Run the pipeline — threads write into pre-created tables with guaranteed schema consistency.

This prevents schema drift caused by Spark's type inference and ensures all consumers (Power BI, SQL endpoints, etc.) see a stable schema from day one.

---

## Best Practices

- **Always define warps for curated/gold layer tables.** These are consumed by downstream tools (Power BI, SQL analytics) that are sensitive to schema changes.
- **Use `enforce` for production targets.** Catch schema drift early.
- **Use `warn` for development/staging.** Flexibility during development without silent failures.
- **Use `off` for raw/bronze tables.** Schema may legitimately vary across loads.
- **Include audit columns in warps.** If your audit template adds `_loaded_at`, `_run_id`, etc., include them in the warp.
- **Regenerate warps after intentional schema changes.** Use `weevr schema --from` to update the warp after modifying the pipeline.
- **Mark business keys and primary keys.** This documents intent and can be used by downstream tools for relationship inference.
