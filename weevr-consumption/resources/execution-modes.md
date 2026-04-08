# Execution Modes

weevr supports four execution modes, each serving a different stage in the pipeline development and operations lifecycle.

## Mode Summary

| Mode | Reads Data | Writes Data | Runs Transforms | Use Case |
|---|---|---|---|---|
| `execute` | Yes | Yes | Yes | Full production/development run |
| `validate` | No | No | No | Schema and dependency checks only |
| `plan` | No | No | No | Dry-run DAG — shows execution order and resolved config |
| `preview` | Yes (sample) | No | Yes (sample) | Inspect transform output without writing |

---

## execute

Full pipeline run. Reads all sources, applies transforms, writes results to targets.

```python
result = ctx.run("daily_load.loom", mode="execute")
```

**What happens:**
1. Resolves all variables and parameters.
2. Validates schema and dependencies.
3. Reads source data from lakehouse tables, files, or external connections.
4. Applies all transforms in dependency order (threads within weaves, weaves within looms).
5. Writes output to target tables (insert, merge, overwrite, append).
6. Records metrics: row counts, timing per thread, lineage.

**When to use:**
- Production pipeline runs.
- Development runs after validation and preview have passed.
- Scheduled execution via Fabric pipelines or notebook activities.

**With parameters:**
```python
result = ctx.run("daily_load.loom", mode="execute", params={
    "env": "prod",
    "load_date": "2025-01-01",
    "batch_size": "10000"
})
```

**Caution:** Execute mode writes data. Always validate or plan first for new or modified pipelines.

---

## validate

Schema and dependency check only. No data is read or written.

```python
result = ctx.run("daily_load.loom", mode="validate")
```

**What happens:**
1. Resolves all variables and parameters.
2. Checks that all source tables/files exist and are accessible.
3. Validates column references against source schemas.
4. Checks type compatibility for casts and merge keys.
5. Verifies thread dependency ordering (detects cycles).
6. Reports warnings and errors without touching any data.

**When to use:**
- After editing pipeline configuration (before running).
- As a CI/CD gate to catch config errors before deployment.
- To verify that a deployed project is correctly wired to its sources.

**Result inspection:**
```python
result = ctx.run("daily_load.loom", mode="validate")

if result.status == "success":
    print("Validation passed")
    for w in result.warnings:
        print(f"  WARNING: {w}")
else:
    print("Validation failed")
    for e in result.errors:
        print(f"  ERROR: {e}")
```

**Common validation errors:**
- Source alias not found in metastore.
- Column referenced in transform does not exist in source schema.
- Merge key column missing from source or target.
- Circular dependency between threads.
- Unresolved variable `${param.x}` with no default.

---

## plan

Dry-run DAG. Shows execution order, resolved configuration, and dependency graph without reading any data.

```python
result = ctx.run("daily_load.loom", mode="plan")
```

**What happens:**
1. Resolves all variables and parameters.
2. Builds the full execution DAG (loom -> weaves -> threads).
3. Returns the resolved execution order and configuration.
4. Does NOT validate against live schemas (unlike `validate`).

**When to use:**
- To understand what a pipeline will do before running it.
- To inspect resolved variable values and parameter substitution.
- To visualize the dependency graph and execution order.
- Quick sanity check — faster than `validate` since it skips schema lookups.

**Result inspection:**
```python
result = ctx.run("daily_load.loom", mode="plan")

# Execution order
for step in result.plan:
    print(f"{step.order}. {step.thread_name} (weave: {step.weave_name})")
    print(f"   Source: {step.resolved_source}")
    print(f"   Target: {step.resolved_target}")
    print(f"   Depends on: {step.dependencies}")

# Resolved config
print(result.resolved_config)
```

---

## preview

Sample output. Executes transforms on a sample of source data and shows results without writing to targets.

```python
result = ctx.run("daily_load.loom", mode="preview")
```

**What happens:**
1. Resolves all variables and parameters.
2. Validates schema and dependencies.
3. Reads a **sample** of source data (default: 1000 rows per source).
4. Applies all transforms to the sampled data.
5. Returns the transformed DataFrames for inspection — does NOT write to targets.

**When to use:**
- Iterating on transform logic — see output before committing to a full run.
- Debugging data quality issues — inspect how transforms affect sample rows.
- Validating that type casts, joins, and filters produce expected results.

**Result inspection:**
```python
result = ctx.run("daily_load.loom", mode="preview")

# Inspect a specific thread's output
df = result.threads["customer_load"].sample
df.show(20, truncate=False)
df.printSchema()

# Check row counts
for name, thread_result in result.threads.items():
    print(f"{name}: {thread_result.sample.count()} rows")
```

**With parameters:**
```python
result = ctx.run("daily_load.loom", mode="preview", params={
    "env": "dev",
    "load_date": "2025-01-01"
})
```

---

## Mode Comparison: Decision Guide

```
Need to check config is valid?          --> validate
Need to see execution order?            --> plan
Need to inspect transform output?       --> preview
Ready to load data?                     --> execute
```

**Recommended progression for new pipelines:**
1. `plan` — verify execution order and resolved config.
2. `validate` — verify schemas and dependencies against live sources.
3. `preview` — inspect sample output from transforms.
4. `execute` — run the full pipeline.
