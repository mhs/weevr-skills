---
name: weevr-authoring
description: >
  Author weevr YAML artifacts (threads, weaves, looms, warps) for Microsoft Fabric
  data pipelines. weevr is a configuration-driven execution framework for Spark —
  users declare data shaping intent in YAML and a stable PySpark engine interprets it.
  Use when the user wants to: (1) create new threads with transform steps,
  (2) design weaves with thread DAGs and lookups, (3) build looms with cascading
  defaults, (4) define warps for schema contracts, (5) configure connections, write
  modes, and load modes, (6) design dimension/fact analytical targets.
  Triggers: "create thread", "new weave", "build loom", "define warp", "weevr YAML",
  "data pipeline design", "transform steps", "weevr project", "thread steps",
  "join sources", "merge write", "incremental load", "SCD Type 2", "dimension table",
  "fact table".
---

> **CRITICAL NOTES**
>
> 1. This skill is for **YAML authoring only**. Route to `weevr-cli` for validation (`weevr validate`), deployment (`weevr deploy`), and all CLI operations.
> 2. Route to `weevr-consumption` for execution, monitoring, preview, and debugging of weevr pipelines.
> 3. Route to Fabric skills (`spark-authoring-cli`, `sqldw-authoring-cli`, `powerbi-authoring-cli`) when the user needs to create or manage the underlying Fabric resources (workspaces, lakehouses, warehouses, semantic models).
> 4. Use Fabric MCP Server tools (`docs_item-definitions`, `docs_best-practices`) to look up Fabric artifact schemas when designing pipelines that create Fabric items.

# weevr Authoring Skill

## Table of Contents

| Task | Reference | Notes |
|---|---|---|
| Thread Authoring | [resources/thread-authoring.md](resources/thread-authoring.md) | Sources, steps, targets, write modes, load modes |
| Weave Authoring | [resources/weave-authoring.md](resources/weave-authoring.md) | Thread DAGs, lookups, column sets, hooks, variables |
| Loom Authoring | [resources/loom-authoring.md](resources/loom-authoring.md) | Weave packaging, shared defaults, params, connections |
| Warp Authoring | [resources/warp-authoring.md](resources/warp-authoring.md) | Schema contracts, column definitions, enforcement |
| Step Types Reference | [resources/step-types-reference.md](resources/step-types-reference.md) | All 23 transform step types |
| Config Resolution | [resources/config-resolution.md](resources/config-resolution.md) | Inheritance, variable interpolation, cascade rules |
| Patterns and Examples | [resources/patterns-and-examples.md](resources/patterns-and-examples.md) | Common pipeline patterns, worked examples |

## RULES

1. **MUST** generate valid YAML conforming to weevr schemas. Every file **MUST** have `config_version: "1.0"`.
2. **MUST** respect the config cascade (loom -> weave -> thread, most specific wins, scalar replacement, no deep merge) — never duplicate settings already inherited from a higher level.
3. **MUST** use `${param.*}` for environment-varying values (workspace IDs, lakehouse names, dates). Use `${var.*}` for computed/internal variables, `${run.*}` for runtime metadata, and `${fabric.*}` for Fabric environment bindings.
4. **PREFER** composition over monolithic threads — keep each thread focused on a single target. Use `with:` blocks for intermediate sub-pipelines instead of cramming logic into one long `steps:` list.
5. **PREFER** warps for any table that will be consumed downstream — schema contracts prevent silent breakage when upstream threads change.
6. **MUST** route to `weevr-cli` skill for validation (`weevr validate`), deployment (`weevr deploy`), and status commands.
7. **MUST** route to `weevr-consumption` skill for execution, preview, and debugging.

## Quick Start Examples

### Example 1 — Basic Thread: Sources, Steps, and Target

A thread that reads raw orders, filters and enriches them, and writes to a curated table.

```yaml
config_version: "1.0"
name: load_curated_orders

sources:
  orders:
    type: delta
    connection: bronze_lh
    table: orders
    schema: raw

  customers:
    type: delta
    connection: bronze_lh
    table: customers
    schema: raw

steps:
  - filter:
      expr: "order_date >= '2024-01-01' AND order_id IS NOT NULL"

  - join:
      source: customers
      type: left
      on: "orders.customer_id = customers.customer_id"
      include: [customer_name, segment]

  - derive:
      columns:
        order_year: "year(order_date)"
        order_month: "month(order_date)"
        is_high_value: "CASE WHEN order_total > 1000 THEN true ELSE false END"

  - select:
      columns:
        - order_id
        - order_date
        - order_year
        - order_month
        - customer_id
        - customer_name
        - segment
        - order_total
        - is_high_value

target:
  connection: silver_lh
  table: curated_orders
  schema: curated

keys:
  business_key: [order_id]

write:
  mode: merge
  match_keys: [order_id]
  on_match: update
  on_no_match_target: insert
  on_no_match_source: ignore

load:
  mode: incremental_watermark
  watermark_column: updated_at
  watermark_type: timestamp

assertions:
  - type: row_count
    min: 1
    severity: error
  - type: column_not_null
    columns: [order_id, customer_id]
    severity: error
```

### Example 2 — Weave: Thread DAG with Lookups

A weave that groups dimension and fact threads, shares a lookup, and defines execution order.

```yaml
config_version: "1.0"
name: sales_star_schema

defaults:
  execution:
    log_level: standard
  naming:
    columns: snake_case
    reserved_words:
      strategy: suffix
      preset: [ansi, tsql]

connections:
  bronze_lh:
    workspace: "${param.bronze_workspace_id}"
    lakehouse: "${param.bronze_lakehouse_id}"
  silver_lh:
    workspace: "${param.silver_workspace_id}"
    lakehouse: "${param.silver_lakehouse_id}"

lookups:
  currency_rates:
    type: delta
    connection: bronze_lh
    table: currency_exchange_rates
    schema: ref
    materialize: broadcast

parameters:
  bronze_workspace_id:
    description: "Workspace GUID for Bronze lakehouse"
  bronze_lakehouse_id:
    description: "Lakehouse GUID for Bronze lakehouse"
  silver_workspace_id:
    description: "Workspace GUID for Silver lakehouse"
  silver_lakehouse_id:
    description: "Lakehouse GUID for Silver lakehouse"

threads:
  load_dim_customer:
    path: threads/load_dim_customer.thread
    dependencies: []

  load_dim_product:
    path: threads/load_dim_product.thread
    dependencies: []

  load_dim_store:
    path: threads/load_dim_store.thread
    dependencies: []

  load_fact_sales:
    path: threads/load_fact_sales.thread
    dependencies:
      - load_dim_customer
      - load_dim_product
      - load_dim_store

hooks:
  pre_steps:
    - log_message:
        message: "Starting sales star schema weave — run ${run.id}"
  post_steps:
    - quality_gate:
        thread: load_fact_sales
        assertion: row_count
        min: 1
        severity: error
    - log_message:
        message: "Sales star schema weave complete — run ${run.id}"
```

### Example 3 — Loom: Deployment Unit with Cascading Defaults

A loom that packages multiple weaves with shared parameters and connection definitions.

```yaml
config_version: "1.0"
name: enterprise_data_platform

defaults:
  execution:
    log_level: standard
    trace: false
  naming:
    columns: snake_case
    tables: snake_case
    reserved_words:
      strategy: suffix
      preset: [ansi, tsql, dax]
  write:
    mode: merge
    on_match: update
    on_no_match_target: insert
    on_no_match_source: ignore
  load:
    mode: incremental_watermark
    watermark_type: timestamp
  failure:
    on_failure: skip_downstream

parameters:
  environment:
    description: "Deployment environment (dev, test, prod)"
    default: "dev"
  bronze_workspace_id:
    description: "Workspace GUID for Bronze lakehouse"
  bronze_lakehouse_id:
    description: "Lakehouse GUID for Bronze lakehouse"
  silver_workspace_id:
    description: "Workspace GUID for Silver lakehouse"
  silver_lakehouse_id:
    description: "Lakehouse GUID for Silver lakehouse"
  gold_workspace_id:
    description: "Workspace GUID for Gold lakehouse"
  gold_lakehouse_id:
    description: "Lakehouse GUID for Gold lakehouse"

connections:
  bronze_lh:
    workspace: "${param.bronze_workspace_id}"
    lakehouse: "${param.bronze_lakehouse_id}"
  silver_lh:
    workspace: "${param.silver_workspace_id}"
    lakehouse: "${param.silver_lakehouse_id}"
  gold_lh:
    workspace: "${param.gold_workspace_id}"
    lakehouse: "${param.gold_lakehouse_id}"

weaves:
  sales_star_schema:
    path: weaves/sales_star_schema.weave
  inventory_pipeline:
    path: weaves/inventory_pipeline.weave
    dependencies:
      - sales_star_schema
  finance_reporting:
    path: weaves/finance_reporting.weave
    dependencies:
      - sales_star_schema
```
