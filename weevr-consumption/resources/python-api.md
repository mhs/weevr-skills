# Python API

## Context

The `Context` class is the main entry point for running weevr pipelines. It binds a Spark session to a deployed weevr project.

### Constructor

```python
from weevr import Context

ctx = Context(spark, project_path, **kwargs)
```

| Parameter | Type | Required | Description |
|---|---|---|---|
| `spark` | `SparkSession` | Yes | Active Spark session (built-in in Fabric notebooks) |
| `project_path` | `str` | Yes | Path to the deployed `.weevr` project file on OneLake |

**Example paths:**
```python
# Default lakehouse — most common
ctx = Context(spark, "/lakehouse/default/Files/weevr/my_project.weevr")

# Explicit lakehouse mount
ctx = Context(spark, "/lakehouse/my_lakehouse/Files/weevr/my_project.weevr")

# Full abfss path (cross-workspace)
ctx = Context(spark, "abfss://workspace-guid@onelake.dfs.fabric.microsoft.com/lakehouse-guid/Files/weevr/my_project.weevr")
```

---

## run()

Executes a loom in the specified mode.

```python
result = ctx.run(loom, mode="execute", params=None)
```

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `loom` | `str` | Yes | — | Name of the loom file to run (e.g., `"daily_load.loom"`) |
| `mode` | `str` | No | `"execute"` | Execution mode: `"execute"`, `"validate"`, `"plan"`, `"preview"` |
| `params` | `dict` | No | `None` | Runtime parameters — overrides `${param.*}` variables in config |

**Returns:** `RunResult`

### Examples

```python
# Basic execute
result = ctx.run("daily_load.loom")

# Explicit mode
result = ctx.run("daily_load.loom", mode="execute")

# With parameters
result = ctx.run("daily_load.loom", mode="execute", params={
    "env": "prod",
    "load_date": "2025-01-01",
    "batch_size": "10000"
})

# Validate only
result = ctx.run("daily_load.loom", mode="validate")

# Preview sample output
result = ctx.run("daily_load.loom", mode="preview")

# Plan (dry-run DAG)
result = ctx.run("daily_load.loom", mode="plan")
```

---

## RunResult

The object returned by `ctx.run()`. Contains execution status, metrics, thread-level results, and diagnostics.

### Properties

| Property | Type | Available In | Description |
|---|---|---|---|
| `status` | `str` | All modes | `"success"` or `"failure"` |
| `mode` | `str` | All modes | The mode that was executed |
| `errors` | `list[str]` | All modes | List of error messages (empty on success) |
| `warnings` | `list[str]` | All modes | List of warning messages |
| `metrics` | `Metrics` | execute, preview | Aggregate metrics (row counts, timing) |
| `threads` | `dict[str, ThreadResult]` | execute, preview | Per-thread results keyed by thread name |
| `plan` | `list[PlanStep]` | plan | Ordered execution plan |
| `resolved_config` | `dict` | plan | Fully resolved configuration with all variables substituted |
| `lineage` | `Lineage` | execute | Source-to-target lineage information |
| `duration` | `float` | All modes | Total execution time in seconds |

### Status Checking

```python
result = ctx.run("daily_load.loom", mode="execute")

if result.status == "success":
    print(f"Pipeline completed in {result.duration:.1f}s")
    print(f"Total rows: {result.metrics.total_rows}")
else:
    print("Pipeline failed:")
    for error in result.errors:
        print(f"  ERROR: {error}")
```

### Warnings

Warnings are non-fatal issues that don't prevent execution but may indicate problems:

```python
result = ctx.run("daily_load.loom", mode="validate")

for warning in result.warnings:
    print(f"WARNING: {warning}")
```

Common warnings:
- Unused parameter provided but not referenced in config.
- Column cast that may lose precision (e.g., `double` to `int`).
- Watermark column with null values.

---

## ThreadResult

Per-thread execution result, accessed via `result.threads["thread_name"]`.

### Properties

| Property | Type | Available In | Description |
|---|---|---|---|
| `status` | `str` | execute, preview | `"success"` or `"failure"` |
| `rows_read` | `int` | execute | Number of rows read from source |
| `rows_written` | `int` | execute | Number of rows written to target |
| `rows_matched` | `int` | execute (merge) | Rows matched on merge keys |
| `rows_inserted` | `int` | execute (merge) | Rows inserted during merge |
| `rows_updated` | `int` | execute (merge) | Rows updated during merge |
| `rows_deleted` | `int` | execute (merge) | Rows deleted during merge |
| `duration` | `float` | execute, preview | Thread execution time in seconds |
| `sample` | `DataFrame` | preview | Sample output DataFrame |
| `error` | `str` | execute, preview | Error message if thread failed |

### Inspecting Thread Results

```python
result = ctx.run("daily_load.loom", mode="execute")

for name, thread in result.threads.items():
    if thread.status == "success":
        print(f"{name}: {thread.rows_read} read, {thread.rows_written} written ({thread.duration:.1f}s)")
    else:
        print(f"{name}: FAILED — {thread.error}")
```

### Merge Metrics

For threads using merge write strategy:

```python
thread = result.threads["customer_merge"]
print(f"Matched: {thread.rows_matched}")
print(f"Inserted: {thread.rows_inserted}")
print(f"Updated: {thread.rows_updated}")
print(f"Deleted: {thread.rows_deleted}")
```

### Preview Sample

In `preview` mode, thread results contain a sample DataFrame:

```python
result = ctx.run("daily_load.loom", mode="preview")

df = result.threads["customer_load"].sample
df.show(20, truncate=False)
df.printSchema()
print(f"Sample rows: {df.count()}")
```

---

## Metrics

Aggregate metrics from the run, accessed via `result.metrics`.

| Property | Type | Description |
|---|---|---|
| `total_rows` | `int` | Total rows written across all threads |
| `total_duration` | `float` | Total wall-clock time in seconds |
| `threads_succeeded` | `int` | Number of threads that succeeded |
| `threads_failed` | `int` | Number of threads that failed |

```python
m = result.metrics
print(f"Rows: {m.total_rows}")
print(f"Duration: {m.total_duration:.1f}s")
print(f"Success: {m.threads_succeeded}, Failed: {m.threads_failed}")
```

---

## PlanStep

Execution plan entry, accessed via `result.plan` in `plan` mode.

| Property | Type | Description |
|---|---|---|
| `order` | `int` | Execution order (1-based) |
| `weave_name` | `str` | Parent weave name |
| `thread_name` | `str` | Thread name |
| `resolved_source` | `str` | Fully resolved source reference |
| `resolved_target` | `str` | Fully resolved target reference |
| `dependencies` | `list[str]` | Thread names this step depends on |

```python
result = ctx.run("daily_load.loom", mode="plan")

for step in result.plan:
    deps = ", ".join(step.dependencies) if step.dependencies else "none"
    print(f"{step.order}. [{step.weave_name}] {step.thread_name}")
    print(f"   {step.resolved_source} -> {step.resolved_target}")
    print(f"   depends on: {deps}")
```

---

## Parameter Passing

Runtime parameters override `${param.*}` variables in weevr config files.

```python
# Pipeline config references ${param.load_date} and ${param.env}
result = ctx.run("daily_load.loom", mode="execute", params={
    "load_date": "2025-01-01",
    "env": "prod"
})
```

**Rules:**
- Parameters are string key-value pairs.
- They substitute `${param.<key>}` references in YAML config.
- If a `${param.*}` variable has no default and is not provided, validation fails.
- Extra parameters (provided but not referenced) generate a warning.

---

## Error Handling

```python
result = ctx.run("daily_load.loom", mode="execute")

if result.status == "failure":
    # Check for pipeline-level errors
    for error in result.errors:
        print(f"Pipeline error: {error}")

    # Check for thread-level errors
    for name, thread in result.threads.items():
        if thread.status == "failure":
            print(f"Thread '{name}' failed: {thread.error}")
```

**Execution behavior on failure:**
- If a thread fails, dependent threads are skipped.
- Independent threads (no dependency on the failed thread) continue executing.
- The overall `result.status` is `"failure"` if any thread fails.
- All errors are collected in `result.errors` and per-thread in `thread.error`.
