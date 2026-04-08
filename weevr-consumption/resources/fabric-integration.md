# Fabric Integration

## Notebook Setup

weevr runs inside Microsoft Fabric Spark notebooks. The `spark` session is a built-in — no additional configuration is required.

### Minimal Notebook Cell

```python
from weevr import Context

ctx = Context(spark, "/lakehouse/default/Files/weevr/my_project.weevr")
result = ctx.run("daily_load.loom", mode="execute")
print(result.status)
```

### Prerequisites

1. **weevr library installed** — The weevr Python package must be available in the Spark environment. Install via Fabric environment configuration or inline:
   ```python
   %pip install weevr
   ```

2. **Project deployed** — The `.weevr` project file must be deployed to OneLake Files. Use `weevr deploy` from the CLI (see `weevr-cli` skill).

3. **Lakehouse attached** — The notebook must have a default lakehouse attached, or use explicit paths.

---

## OneLake Paths

weevr projects are stored as `.weevr` files in OneLake. The path format depends on how the lakehouse is referenced.

### Default Lakehouse (Most Common)

When a lakehouse is attached as the default in a Fabric notebook:

```python
ctx = Context(spark, "/lakehouse/default/Files/weevr/my_project.weevr")
```

The `/lakehouse/default/` mount points to the notebook's attached default lakehouse.

### Named Lakehouse Mount

When referencing a specific attached lakehouse:

```python
ctx = Context(spark, "/lakehouse/my_lakehouse/Files/weevr/my_project.weevr")
```

### Full abfss Path (Cross-Workspace)

For referencing a project in a different workspace or lakehouse:

```python
ctx = Context(
    spark,
    "abfss://<workspace-guid>@onelake.dfs.fabric.microsoft.com/<lakehouse-guid>/Files/weevr/my_project.weevr"
)
```

Use this pattern when:
- The project is deployed in a shared workspace.
- Running cross-workspace pipelines.
- The notebook's workspace differs from the project's workspace.

---

## Fabric Variables

At runtime, weevr automatically injects `${fabric.*}` variables from the active Spark session. These are available in all YAML config files without explicit parameter passing.

| Variable | Description | Example Value |
|---|---|---|
| `${fabric.workspace_id}` | Current workspace GUID | `a1b2c3d4-...` |
| `${fabric.lakehouse_id}` | Current (default) lakehouse GUID | `e5f6g7h8-...` |
| `${fabric.workspace_name}` | Current workspace display name | `my-workspace` |

### Usage in Config

```yaml
# In a thread or weave YAML file — define connections, then reference by name
connections:
  my_lh:
    type: onelake
    workspace: ${fabric.workspace_id}
    lakehouse: ${fabric.lakehouse_id}

sources:
  - alias: raw_customers
    connection: my_lh
    table: raw_customers
```

### How It Works

weevr reads these values from the Spark session's runtime configuration, which Fabric populates automatically. No user action is required — the variables are available as long as the notebook runs in a Fabric Spark environment.

### Combining with Parameters

Fabric variables and user-provided parameters can be used together:

```yaml
connections:
  my_lh:
    type: onelake
    workspace: ${fabric.workspace_id}
    lakehouse: ${fabric.lakehouse_id}

sources:
  - alias: raw_customers
    connection: my_lh
    table: raw_customers_${param.env}
```

```python
result = ctx.run("daily_load.loom", mode="execute", params={"env": "prod"})
# Resolves to: raw_customers_prod in the current workspace/lakehouse
```

---

## Lakehouse Source and Target Patterns

### Single Lakehouse (Default)

Most pipelines read from and write to the same default lakehouse:

```python
ctx = Context(spark, "/lakehouse/default/Files/weevr/my_project.weevr")
```

Source and target tables resolve against the default lakehouse metastore.

### Cross-Lakehouse

Pipelines can reference tables in different lakehouses using workspace and lakehouse GUIDs in the YAML config:

```yaml
# Thread reads from one lakehouse, writes to another
connections:
  source_lh:
    type: onelake
    workspace: ${fabric.workspace_id}
    lakehouse: "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"  # Source lakehouse
  target_lh:
    type: onelake
    workspace: ${fabric.workspace_id}
    lakehouse: ${fabric.lakehouse_id}  # Default lakehouse

sources:
  - alias: raw_data
    connection: source_lh
    table: raw_data

target:
  connection: target_lh
  table: processed_data
```

### Cross-Workspace

For reading from lakehouses in different workspaces, specify both workspace and lakehouse GUIDs:

```yaml
connections:
  remote_lh:
    type: onelake
    workspace: "11111111-2222-3333-4444-555555555555"  # Remote workspace
    lakehouse: "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"  # Remote lakehouse

sources:
  - alias: shared_reference_data
    connection: remote_lh
    table: shared_reference_data
```

**Note:** The Fabric identity running the notebook must have read access to the remote workspace and lakehouse.

---

## Scheduled Execution

### Via Fabric Pipeline

1. Add a **Notebook activity** to a Fabric pipeline.
2. Point it to a notebook that runs weevr.
3. Pass pipeline parameters to the notebook, then forward to weevr:

```python
# Notebook receives pipeline parameters as widgets
load_date = notebookutils.widgets.get("load_date")
env = notebookutils.widgets.get("env")

from weevr import Context

ctx = Context(spark, "/lakehouse/default/Files/weevr/my_project.weevr")
result = ctx.run("daily_load.loom", mode="execute", params={
    "load_date": load_date,
    "env": env
})

if result.status == "failure":
    raise Exception(f"Pipeline failed: {result.errors}")
```

Raising an exception on failure causes the Notebook activity to fail, which can trigger pipeline retry/alerting logic.

### Via Fabric Notebook Scheduling

Fabric notebooks support built-in scheduling (cron-like). Configure the schedule directly on the notebook, with the weevr execution in the first cell.

---

## Monitoring and Observability

### In-Notebook Metrics

After execution, inspect the `RunResult` to log metrics:

```python
result = ctx.run("daily_load.loom", mode="execute")

print(f"Status: {result.status}")
print(f"Duration: {result.duration:.1f}s")
print(f"Total rows: {result.metrics.total_rows}")

for name, thread in result.threads.items():
    print(f"  {name}: {thread.rows_written} rows in {thread.duration:.1f}s")

if result.warnings:
    print("Warnings:")
    for w in result.warnings:
        print(f"  - {w}")
```

### Fabric Monitoring Hub

Spark job runs are visible in the Fabric Monitoring Hub. Each `ctx.run()` corresponds to Spark jobs that appear in the monitoring UI with their standard Spark metrics (stages, tasks, shuffle, etc.).

### Failure Alerting

Combine weevr execution with Fabric pipeline alerting:

```python
result = ctx.run("daily_load.loom", mode="execute")

if result.status == "failure":
    # Pipeline activity fails, triggers Fabric pipeline alert
    raise Exception(f"weevr pipeline failed: {'; '.join(result.errors)}")
```
