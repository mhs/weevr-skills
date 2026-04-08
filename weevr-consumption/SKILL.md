---
name: weevr-consumption
description: >
  Execute, validate, preview, and monitor weevr pipelines in Microsoft Fabric.
  Use when the user wants to: (1) run a weevr loom/weave/thread, (2) validate
  pipeline configuration, (3) preview transform output, (4) plan execution DAG,
  (5) debug pipeline failures, (6) monitor execution metrics, (7) integrate weevr
  with Fabric notebooks. Triggers: "run weevr", "execute loom", "validate pipeline",
  "preview thread", "weevr execution", "pipeline status", "debug weevr", "weevr notebook",
  "run pipeline", "execution mode", "weevr context", "pipeline metrics".
---

> **CRITICAL NOTES**
> 1. This skill is for running/reading, not authoring. Route to `weevr-authoring` for YAML changes.
> 2. Route to `weevr-cli` for deployment and CLI operations.
> 3. Route to `spark-consumption-cli` for ad-hoc PySpark/Spark SQL queries against lakehouse data.
> 4. Route to `sqldw-consumption-cli` for SQL queries against output tables.

# weevr Consumption Skill

## Table of Contents

| Task | Reference | Notes |
|---|---|---|
| RULES | [SKILL.md - RULES](#rules) | **MUST read** |
| Execution Modes | [resources/execution-modes.md](resources/execution-modes.md) | execute, validate, plan, preview |
| Python API | [resources/python-api.md](resources/python-api.md) | Context, run(), RunResult |
| Fabric Integration | [resources/fabric-integration.md](resources/fabric-integration.md) | Notebooks, OneLake, variables |
| Troubleshooting | [resources/troubleshooting.md](resources/troubleshooting.md) | Common errors and fixes |

## RULES

1. MUST ask for execution mode if ambiguous (execute vs. validate vs. plan vs. preview).
2. MUST recommend `validate` or `plan` before `execute` for new or modified pipelines.
3. PREFER `preview` mode for iterating on transform logic.
4. MUST route to `weevr-authoring` if the user wants to change YAML configuration files.
5. MUST route to `weevr-cli` if the project needs deployment (`weevr deploy`).
6. MUST route to `spark-consumption-cli` or `sqldw-consumption-cli` for querying output data.
7. MUST use Fabric MCP Server OneLake tools to inspect deployed project files when debugging.
8. NEVER guess parameter values — ask the user for `params` if the loom expects runtime parameters.
9. ALWAYS surface `RunResult` metrics (row counts, timing, warnings) after execution.
10. MUST warn the user before running `execute` mode against production targets.

## Quick Start

Running a weevr pipeline in a Fabric notebook:

```python
from weevr import Context

# 1. Initialize context — spark is a built-in in Fabric notebooks
ctx = Context(spark, "/lakehouse/default/Files/weevr/my_project.weevr")

# 2. Validate first (recommended for new/modified pipelines)
validation = ctx.run("daily_load.loom", mode="validate")
print(validation.status)       # "success" or "failure"
print(validation.warnings)     # List of validation warnings

# 3. Preview to inspect sample output
preview = ctx.run("daily_load.loom", mode="preview")
preview.threads["customer_load"].sample.show()

# 4. Execute the full pipeline
result = ctx.run("daily_load.loom", mode="execute")
print(result.status)
print(result.metrics)
```

## Workflow: Choosing an Execution Mode

```
User wants to run a pipeline
            |
            v
  Is the pipeline new/modified?
       /           \
     YES            NO
      |              |
      v              v
  validate       execute
      |
      v
  Errors? --YES--> Fix config (route to weevr-authoring)
      |
      NO
      |
      v
  preview (inspect sample output)
      |
      v
  Looks correct? --NO--> Iterate (adjust config, re-preview)
      |
     YES
      |
      v
   execute
```

## Routing Guide

| User Intent | Route To |
|---|---|
| Run / validate / preview / plan a pipeline | **This skill** |
| Edit YAML config (looms, weaves, threads) | `weevr-authoring` |
| Deploy project to OneLake | `weevr-cli` |
| Query output tables with PySpark | `spark-consumption-cli` |
| Query output tables with SQL | `sqldw-consumption-cli` |
