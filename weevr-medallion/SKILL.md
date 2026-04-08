---
name: weevr-medallion
description: >
  Design and implement Medallion Architecture (Bronze/Silver/Gold) lakehouse patterns
  using weevr in Microsoft Fabric. Use when the user wants to: (1) design a
  Bronze/Silver/Gold data lakehouse with weevr, (2) build multi-layer ingestion-to-analytics
  pipelines, (3) implement incremental/CDC data flows across medallion layers, (4) design
  star schema gold layer with dimensions and facts, (5) set up data quality gates between
  layers. Triggers: "medallion architecture", "bronze silver gold", "lakehouse layers",
  "weevr medallion", "data lakehouse pattern", "multi-layer pipeline", "bronze to gold",
  "star schema weevr", "data quality layers".
---

> **CRITICAL NOTES**
> 1. This skill provides architecture patterns. Route to `weevr-authoring` for detailed YAML syntax questions.
> 2. Route to `weevr-cli` for project initialization and deployment.
> 3. Route to `weevr-consumption` for execution and monitoring.
> 4. Route to `spark-authoring-cli` to create the underlying Fabric lakehouses for each tier.

# weevr Medallion Architecture Skill

## Table of Contents

| Task | Reference | Notes |
|---|---|---|
| RULES | [SKILL.md § RULES](#rules) | **MUST read** |
| Architecture Overview | [resources/architecture-overview.md](resources/architecture-overview.md) | Layers, project structure, design principles |
| Bronze Patterns | [resources/bronze-patterns.md](resources/bronze-patterns.md) | Raw ingestion, CDC, append, audit |
| Silver Patterns | [resources/silver-patterns.md](resources/silver-patterns.md) | Cleanse, conform, deduplicate, quality |
| Gold Patterns | [resources/gold-patterns.md](resources/gold-patterns.md) | Star schema, dimensions, facts, aggregates |
| End-to-End Example | [resources/end-to-end-example.md](resources/end-to-end-example.md) | Complete worked medallion project |

---

## RULES

1. **MUST** use separate connections for each medallion layer (`bronze_lh`, `silver_lh`, `gold_lh`) — one Fabric lakehouse per tier.
2. **MUST** include audit columns at every layer for lineage tracking via `audit_templates`.
3. **MUST** implement quality gates between layers (`pre_steps` on silver/gold weaves).
4. **PREFER** incremental load modes (`incremental_watermark` or `cdc`) over `full` loads for silver and gold layers.
5. **MUST** use warps (`.warp` files) for all gold-layer tables to enforce schema contracts.
6. **PREFER** `merge` write mode for silver and gold to handle late-arriving data and upserts.
7. **MUST** parameterize environment-specific values (workspace IDs, lakehouse IDs) via `${param.*}` syntax so the same YAML runs in dev, staging, and prod.
8. **MUST** design gold layer as a star schema with proper `dimension` and `fact` configurations.
9. **MUST** set `config_version: "1.0"` on every `.thread`, `.weave`, `.loom`, and `.warp` file.
10. **MUST** use `snake_case` naming for all columns and tables across all layers.
11. **PREFER** `soft_delete` over `hard_delete` for merge-mode threads to preserve audit trails.
12. **MUST** define `business_key`, `surrogate_key`, and `change_detection` in keys for all merge-mode threads.

---

## Quick Start

A medallion loom ties three weaves together in dependency order:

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
    description: "Bronze lakehouse ID"
  silver_lakehouse_id:
    name: silver_lakehouse_id
    type: string
    required: true
    description: "Silver lakehouse ID"
  gold_lakehouse_id:
    name: gold_lakehouse_id
    type: string
    required: true
    description: "Gold lakehouse ID"
```

See [resources/end-to-end-example.md](resources/end-to-end-example.md) for a complete, copy-paste-ready project.
