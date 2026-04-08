# Architecture Overview

This document describes the Medallion Architecture pattern implemented with weevr in Microsoft Fabric. It covers the three-layer design, project structure, connection strategy, config cascade, naming conventions, and audit strategy.

---

## Medallion Layers

| Layer | Purpose | Data Quality | Write Mode | Load Mode |
|-------|---------|-------------|------------|-----------|
| **Bronze** | Land raw data as-is from source systems | Minimal — preserve source fidelity | `append` or `overwrite` | `full`, `incremental_watermark`, `cdc` |
| **Silver** | Cleanse, deduplicate, standardize, conform | Enforced — quality gates, validations | `merge` (upsert on business keys) | `incremental_watermark`, `cdc` |
| **Gold** | Business-modeled, analytics-ready (star schema) | Strict — warps, assertions, FK validation | `merge` for dims/facts, `overwrite` for date dims | `incremental_watermark` or `full` for reference |

### Data Flow

```
Source Systems
    │
    ▼
┌─────────┐  land_*.thread    ┌─────────┐  clean_*.thread   ┌─────────┐
│  BRONZE │ ───────────────── │  SILVER │ ────────────────── │  GOLD   │
│  (Raw)  │                   │(Cleansed)│                   │(Modeled)│
└─────────┘                   └─────────┘                   └─────────┘
 append/overwrite              merge (upsert)               merge (SCD/facts)
 minimal transforms            filter, dedup, cast          dim/fact configs
 audit: _ingested_at           audit: _cleansed_at          audit: _loaded_at
```

---

## Design Principles

1. **One lakehouse per tier** — Bronze, silver, and gold each get their own Fabric lakehouse. This provides storage isolation, independent access control, and clean lineage boundaries.

2. **Source fidelity in bronze** — Bronze threads do no business transformation. They land data exactly as it arrives, adding only audit columns (`_ingested_at`, `_source_file`, `_batch_id`).

3. **Conform in silver** — Silver is where you clean, deduplicate, standardize types, normalize column names, and apply basic business rules. Silver tables have consistent naming and data types.

4. **Model in gold** — Gold is a star schema with proper dimension/fact configurations. Dimensions use surrogate keys and SCD Type 2 versioning. Facts resolve foreign keys via lookups.

5. **Incremental by default** — Use `incremental_watermark` or `cdc` load modes for silver and gold. Full loads are reserved for bronze initial loads and static reference data (e.g., date dimension).

6. **Quality gates at boundaries** — Every silver and gold weave should have `pre_steps` quality gates that validate upstream data exists, is fresh, and meets minimum quality thresholds.

7. **Schema contracts in gold** — Every gold table has a `.warp` file defining the expected schema. The weevr engine validates output against the warp before writing.

8. **Environment parameterization** — Workspace IDs, lakehouse IDs, and environment-specific values use `${param.*}` syntax. The same YAML project runs in dev, staging, and prod by swapping parameters.

---

## Project Directory Structure

```
my_project.weevr/
├── .weevr/
│   └── cli.yaml                    # CLI configuration
├── connections/
│   └── connections.yaml            # (optional — can be inline in loom)
├── bronze/
│   ├── threads/
│   │   ├── land_customers.thread   # Raw landing: customers
│   │   ├── land_orders.thread      # Raw landing: orders
│   │   └── land_products.thread    # Raw landing: products
│   └── bronze.weave                # Bronze orchestration
├── silver/
│   ├── threads/
│   │   ├── clean_customers.thread  # Cleanse: customers
│   │   ├── clean_orders.thread     # Cleanse: orders
│   │   └── clean_products.thread   # Cleanse: products
│   └── silver.weave                # Silver orchestration
├── gold/
│   ├── threads/
│   │   ├── dim_customer.thread     # SCD Type 2 customer dimension
│   │   ├── dim_product.thread      # SCD Type 2 product dimension
│   │   ├── dim_date.thread         # Generated date dimension
│   │   ├── fact_orders.thread      # Orders fact with FK resolution
│   │   └── agg_daily_sales.thread  # Daily sales aggregate
│   ├── gold.weave                  # Gold orchestration
│   └── warps/
│       ├── dim_customer.warp       # Schema contract: dim_customer
│       ├── dim_product.warp        # Schema contract: dim_product
│       └── fact_orders.warp        # Schema contract: fact_orders
├── medallion.loom                  # Top-level deployment unit
└── mappings/
    └── column_map.yaml             # (optional) Shared column mappings
```

### Key Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Bronze threads | `land_<entity>.thread` | `land_customers.thread` |
| Silver threads | `clean_<entity>.thread` | `clean_customers.thread` |
| Gold dimensions | `dim_<entity>.thread` | `dim_customer.thread` |
| Gold facts | `fact_<entity>.thread` | `fact_orders.thread` |
| Gold aggregates | `agg_<summary>.thread` | `agg_daily_sales.thread` |
| Weave files | `<layer>.weave` | `bronze.weave` |
| Warp files | `<table_name>.warp` | `dim_customer.warp` |
| Thread refs | Relative from weave | `ref: threads/land_customers.thread` |

---

## Connection Strategy

Connections define how threads reach each Fabric lakehouse. In a medallion architecture, you define one connection per tier, either at the loom level (shared) or inline in each thread (self-contained).

### Loom-Level Connections (Recommended)

Define connections once in the `.loom` file. All threads inherit them via config cascade.

```yaml
# medallion.loom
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
```

Threads reference connections by name:

```yaml
# In a bronze thread
sources:
  customers:
    type: delta
    connection: bronze_lh
    table: customers

target:
  connection: bronze_lh
  table: customers_raw
```

### Inline Connections (Self-Contained)

For threads that must be independently runnable (e.g., during development or testing), define connections directly in the thread:

```yaml
# In a thread file
connections:
  silver:
    type: onelake
    workspace: "5ffb4ae4-cf90-4b4e-8e41-5d83aa23557f"
    lakehouse: "2afd8be5-c174-4885-90e3-7566ad6230fb"
    default_schema: inforxa

  gold:
    type: onelake
    workspace: "5ffb4ae4-cf90-4b4e-8e41-5d83aa23557f"
    lakehouse: "1a50b2c9-23c4-4ef9-a3c6-f2523508a93f"
    default_schema: dimension
```

### Cross-Tier Reads

Silver threads read from bronze, gold threads read from silver. Use the appropriate connection:

```yaml
# Silver thread reading from bronze
sources:
  raw_customers:
    type: delta
    connection: bronze_lh
    table: customers_raw

target:
  connection: silver_lh
  table: customers
```

---

## Config Cascade Strategy

weevr supports configuration inheritance: **loom → weave → thread**. Values set at a higher level are inherited by all children unless explicitly overridden.

### What to Set at Each Level

| Level | Configuration |
|-------|--------------|
| **Loom** | `connections`, `params`, `defaults.naming`, `defaults.execution` |
| **Weave** | `lookups`, `pre_steps`/`post_steps`, `audit_templates`, `variables` |
| **Thread** | `sources`, `steps`, `target`, `keys`, `write`, `load`, `dimension`/`fact`, `assertions` |

### Example Cascade

```yaml
# medallion.loom — shared defaults
defaults:
  naming:
    columns: snake_case
  execution:
    log_level: standard
  write:
    mode: overwrite   # safe default — threads override as needed
```

A silver thread overrides the write mode:

```yaml
# clean_customers.thread — overrides default write mode
write:
  mode: merge
  match_keys: [customer_id]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: ignore
```

---

## Naming Conventions

All layers use `snake_case` for columns and tables. Set this in the loom defaults:

```yaml
defaults:
  naming:
    columns: snake_case
    tables: snake_case
    exclude: ["_*"]        # Preserve underscore-prefixed audit columns
    reserved_words:
      strategy: suffix
      preset: [ansi, tsql, dax]
```

### Column Naming by Layer

| Layer | Prefix Convention | Examples |
|-------|------------------|----------|
| Bronze | None (preserve source names) | `CustomerID`, `ORDER_DATE` — normalized by naming config |
| Silver | None (normalized) | `customer_id`, `order_date` |
| Gold dimensions | `pk_<entity>` for surrogate keys | `pk_customer`, `pk_product` |
| Gold facts | `pk_<entity>` for FKs, `sk_<entity>` alternate | `pk_customer`, `sk_date` |
| Audit | `_` prefix | `_ingested_at`, `_cleansed_at`, `_loaded_at` |

---

## Audit Strategy

Every layer adds audit columns to track data lineage. Define audit templates at the weave level and reference them in thread targets.

### Bronze Audit

```yaml
# bronze.weave
audit_templates:
  bronze_lineage:
    columns:
      _ingested_at: "current_timestamp()"
      _source_file: "'${thread.name}'"
      _batch_id: "'${run.id}'"
```

### Silver Audit

```yaml
# silver.weave
audit_templates:
  silver_lineage:
    columns:
      _cleansed_at: "current_timestamp()"
      _source_thread: "'${thread.name}'"
      _batch_id: "'${run.id}'"
```

### Gold Audit

```yaml
# gold.weave
audit_templates:
  gold_lineage:
    columns:
      _loaded_at: "current_timestamp()"
      _loaded_by: "'weevr_engine'"
      _run_id: "'${run.id}'"
```

### Referencing Audit Templates

In thread targets, reference the template by name:

```yaml
target:
  connection: gold_lh
  table: dim_customer
  schema: analytics
  audit_template: gold_lineage
```

The engine merges the template's audit columns into the output automatically.
