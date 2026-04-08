# Step Types Reference

Complete reference for all 23 step types available in weevr thread `steps` and `with` blocks.

Each step is a single entry in the `steps` list with the step type as the key.

---

## 1. filter

Filter rows using a Spark SQL WHERE expression.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `expr` | string | Yes | Spark SQL boolean expression. |

```yaml
- filter:
    expr: "status = 'ACTIVE' AND order_date >= '2024-01-01'"
```

```yaml
- filter:
    expr: "amount > 0 AND customer_id IS NOT NULL"
```

---

## 2. derive

Add or overwrite columns using Spark SQL expressions.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `columns` | object | Yes | Map of column name → Spark SQL expression. |

```yaml
- derive:
    columns:
      order_year: "year(order_date)"
      order_month: "month(order_date)"
      full_name: "concat(first_name, ' ', last_name)"
      is_high_value: "CASE WHEN order_total > 1000 THEN true ELSE false END"
      days_since_order: "datediff(current_date(), order_date)"
```

---

## 3. join

Join with another source or CTE.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `source` | string | Yes | — | Name of the source, CTE, or lookup to join with. |
| `type` | string | No | `inner` | Join type: `inner`, `left`, `right`, `full`, `cross`, `semi`, `anti`. |
| `on` | string | Conditional | — | Join condition as Spark SQL expression. Required unless `left_on`/`right_on` used. |
| `left_on` | string/list | Conditional | — | Column(s) from the left (primary) dataset. |
| `right_on` | string/list | Conditional | — | Column(s) from the right (joined) dataset. |
| `alias` | string | No | — | Alias for the joined source in the `on` expression. |
| `filter` | string | No | — | Post-join filter expression. |
| `include` | list | No | — | Columns to include from the joined source. |
| `exclude` | list | No | — | Columns to exclude from the joined source. |
| `prefix` | string | No | — | Prefix added to all columns from the joined source. |
| `rename` | object | No | — | Map of old → new column names from the joined source. |

```yaml
# Join using on expression
- join:
    source: customers
    type: left
    on: "orders.customer_id = customers.customer_id"
    include: [customer_name, segment]

# Join using left_on / right_on
- join:
    source: products
    type: inner
    left_on: product_code
    right_on: product_id
    include: [product_name, category]
    prefix: "product_"

# Join with filter and rename
- join:
    source: dim_date
    type: inner
    on: "fact.order_date = dim_date.calendar_date"
    rename:
      calendar_year: order_year
      calendar_month: order_month

# Anti join — find unmatched rows
- join:
    source: existing_records
    type: anti
    on: "new_records.id = existing_records.id"

# Cross join
- join:
    source: date_range
    type: cross

# Join with exclude
- join:
    source: customers
    type: left
    on: "orders.customer_id = customers.customer_id"
    exclude: [customer_id, _loaded_at, _run_id]
```

---

## 4. select

Keep only the specified columns, in order.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `columns` | list | Yes | Ordered list of column names to keep. |

```yaml
- select:
    columns:
      - order_id
      - order_date
      - customer_id
      - product_id
      - quantity
      - unit_price
      - order_total
```

---

## 5. drop

Remove specified columns.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `columns` | list | Yes | List of column names to drop. |

```yaml
- drop:
    columns: [_internal_id, _temp_flag, _processing_note]
```

---

## 6. rename

Rename columns.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `columns` | object | Yes | Map of old name → new name. |

```yaml
- rename:
    columns:
      CustomerID: customer_id
      OrderDate: order_date
      TotalAmount: total_amount
      ProductSKU: product_sku
```

---

## 7. cast

Change column data types.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `columns` | object | Yes | Map of column name → target Spark SQL type. |

```yaml
- cast:
    columns:
      order_id: "string"
      quantity: "int"
      unit_price: "decimal(18,2)"
      order_date: "date"
      is_active: "boolean"
      event_timestamp: "timestamp"
```

---

## 8. dedup

Remove duplicate rows.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `keys` | list | Yes | — | Columns to deduplicate on. |
| `order_by` | string | No | — | Order expression to determine which row to keep (first row after ordering is kept). |

```yaml
# Keep most recent per customer
- dedup:
    keys: [customer_id]
    order_by: "updated_at DESC"

# Simple dedup — keep any one row per key
- dedup:
    keys: [order_id, line_item_id]
```

---

## 9. sort

Order rows.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `columns` | list | Yes | — | Column names, optionally suffixed with `DESC`. |
| `ascending` | boolean | No | `true` | Default sort direction for columns without explicit `DESC`/`ASC`. |

```yaml
- sort:
    columns:
      - order_date DESC
      - customer_id
```

```yaml
- sort:
    columns: [region, total_revenue DESC]
```

---

## 10. union

Combine rows from one or more sources.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `sources` | list | Yes | — | Names of the sources or CTEs to union with. |
| `mode` | string | No | `by_name` | Union mode: `by_name` (match columns by name) or `by_position` (match by ordinal). |
| `allow_missing` | boolean | No | `false` | If `true`, fill missing columns with nulls in `by_name` mode. |

```yaml
# Union by column name
- union:
    sources: [archived_orders]
    mode: by_name
    allow_missing: true

# Union by position
- union:
    sources: [legacy_data]
    mode: by_position
```

---

## 11. aggregate

Group and aggregate rows.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `group_by` | list | Yes | Columns to group by. |
| `measures` | object | Yes | Map of output alias → Spark SQL aggregate expression. |

```yaml
- aggregate:
    group_by: [region, product_category, order_year]
    measures:
      total_orders: "count(*)"
      total_revenue: "sum(order_total)"
      avg_order_value: "avg(order_total)"
      unique_customers: "count(DISTINCT customer_id)"
      max_order_date: "max(order_date)"
      min_order_date: "min(order_date)"
```

---

## 12. window

Apply window functions to create new columns. Each step defines a single window specification shared across all functions. Multiple window specs require multiple window steps.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `functions` | object | Yes | — | Map of output column name → window function expression. |
| `partition_by` | list | Yes | — | Partition columns. |
| `order_by` | list | No | — | Order expression(s). |
| `frame` | object | No | — | Window frame specification (`type`, `start`, `end`). |

```yaml
# Row number
- window:
    functions:
      row_num: "row_number()"
    partition_by: [customer_id]
    order_by: ["order_date DESC"]

# Running total
- window:
    functions:
      running_total: "sum(order_total)"
    partition_by: [customer_id]
    order_by: ["order_date"]
    frame:
      type: rows
      start: -2147483648  # unbounded preceding
      end: 0              # current row

# Lag / Lead
- window:
    functions:
      prev_order_date: "lag(order_date, 1)"
    partition_by: [customer_id]
    order_by: ["order_date"]

# Multiple functions in one window spec
- window:
    functions:
      revenue_rank: "dense_rank()"
      pct_rank: "percent_rank()"
    partition_by: [region]
    order_by: ["total_revenue DESC"]
```

---

## 13. pivot

Rotate rows into columns.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `group_by` | list | Yes | Columns to keep as rows. |
| `pivot_column` | string | Yes | Column whose distinct values become new columns. |
| `values` | list | No | Specific values to pivot on. If omitted, uses all distinct values. |
| `aggregate` | string | Yes | Spark SQL aggregate expression applied to each cell. |

```yaml
- pivot:
    group_by: [customer_id, order_year]
    pivot_column: product_category
    values: [Electronics, Clothing, Food]
    aggregate: "sum(order_total)"
```

---

## 14. unpivot

Rotate columns into rows (reverse of pivot).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `columns` | list | Yes | Columns to unpivot into rows. |
| `name_column` | string | Yes | Output column name for the original column names. |
| `value_column` | string | Yes | Output column name for the values. |

```yaml
- unpivot:
    columns: [Electronics, Clothing, Food]
    name_column: product_category
    value_column: total_spent
```

---

## 15. case_when

Create a column using conditional logic.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `column` | string | Yes | — | Output column name. |
| `cases` | list | Yes | — | List of `when`/`then` pairs. |
| `otherwise` | any | No | `null` | Default value when no case matches. |

Each case entry:

| Parameter | Type | Description |
|-----------|------|-------------|
| `when` | string | Spark SQL boolean expression. |
| `then` | any | Value or expression when condition is true. |

```yaml
- case_when:
    column: customer_tier
    cases:
      - when: "lifetime_value > 10000"
        then: "'Platinum'"
      - when: "lifetime_value > 5000"
        then: "'Gold'"
      - when: "lifetime_value > 1000"
        then: "'Silver'"
    otherwise: "'Bronze'"
```

```yaml
- case_when:
    column: age_band
    cases:
      - when: "age < 18"
        then: "'Under 18'"
      - when: "age BETWEEN 18 AND 25"
        then: "'18-25'"
      - when: "age BETWEEN 26 AND 35"
        then: "'26-35'"
      - when: "age BETWEEN 36 AND 50"
        then: "'36-50'"
      - when: "age > 50"
        then: "'Over 50'"
    otherwise: "'Unknown'"
```

---

## 16. fill_null

Replace null values.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `columns` | object | Conditional | Map of column name → replacement value. |
| `mode` | string | Conditional | Use `type_defaults` to fill nulls with type-appropriate defaults. |

When `mode: type_defaults` is used, nulls are replaced with: `""` for strings, `0` for numerics, `false` for booleans, `1970-01-01` for dates.

```yaml
# Explicit values
- fill_null:
    columns:
      discount: 0.00
      region: "UNKNOWN"
      is_active: true

# Type-based defaults
- fill_null:
    mode: type_defaults
```

---

## 17. coalesce

Select the first non-null value from an ordered list of columns.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `columns` | object | Yes | Map of output column name → ordered list of source columns. |

```yaml
- coalesce:
    columns:
      effective_email: [preferred_email, work_email, personal_email]
      display_name: [nickname, full_name, username]
      phone: [mobile_phone, home_phone, work_phone]
```

---

## 18. concat

Concatenate multiple columns into a single string column.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `target` | string | Yes | — | Output column name. |
| `columns` | list | Yes | — | Columns to concatenate. |
| `separator` | string | No | `""` | Separator between values. |
| `null_mode` | string | No | `skip` | How to handle nulls: `skip` (omit), `empty` (treat as `""`), `literal` (include the string `"null"`). |
| `trim` | boolean | No | `false` | Trim whitespace from each value before concatenation. |
| `collapse_separators` | boolean | No | `false` | Collapse consecutive separators caused by null/empty values. |

```yaml
- concat:
    target: full_address
    columns: [street, city, state, zip_code]
    separator: ", "
    null_mode: skip
    trim: true
    collapse_separators: true
```

```yaml
- concat:
    target: composite_key
    columns: [region_code, store_id, register_id]
    separator: "-"
    null_mode: empty
```

---

## 19. map

Replace values in a column using a lookup dictionary.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `column` | string | Yes | — | Column to map values in. |
| `values` | object | Yes | — | Dictionary of original value → replacement value. |
| `default` | any | No | — | Value for entries not found in the mapping. If omitted, unmapped values pass through unchanged. |

```yaml
- map:
    column: status
    values:
      "A": "Active"
      "I": "Inactive"
      "P": "Pending"
      "C": "Closed"
    default: "Unknown"
```

```yaml
- map:
    column: country_code
    values:
      "US": "United States"
      "GB": "United Kingdom"
      "DE": "Germany"
      "FR": "France"
```

---

## 20. format

Apply formatting to column values. Each entry in the `columns` map is a FormatSpec.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `columns` | object | Yes | Map of target column name → FormatSpec. |

### FormatSpec

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `source` | string | No | Source column name (defaults to the target column name). |
| `pattern` | string | Conditional | Generic format pattern. Exactly one of `pattern`, `number`, or `date` must be set. |
| `number` | string | Conditional | Number format string (e.g., `"#,##0.00"`). |
| `date` | string | Conditional | Date format string (e.g., `"yyyy-MM-dd"`). |
| `on_short` | string | No | Behavior when input is shorter than pattern: `null` or `partial`. Default: `null`. |
| `strict_types` | boolean | No | Enforce strict type checking. Default: `false`. |

```yaml
# Date formatting
- format:
    columns:
      order_date:
        date: "yyyy-MM-dd"

# Number formatting
- format:
    columns:
      revenue:
        number: "#,##0.00"

# Multiple columns with different formats
- format:
    columns:
      display_date:
        date: "dd MMMM yyyy"
      revenue:
        number: "#,##0.00"
      order_date_str:
        source: order_date
        pattern: "yyyy-MM-dd"
```

---

## 21. resolve

Foreign key resolution — look up a surrogate key from a dimension, with support for SCD Type 2 effective date narrowing and sentinel values for unmatched/invalid rows.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `name` | string | Conditional | — | Output surrogate key column name (required in single mode). |
| `lookup` | string | Conditional | — | Lookup source name (weave-level lookup, CTE, or source). |
| `match` | object | Conditional | — | Map of source column → lookup column for join matching. |
| `pk` | string | Conditional | — | Surrogate key column to retrieve from the lookup. |
| `on_invalid` | integer | No | `-4` | Sentinel value for keys that fail lookup validation. |
| `on_unknown` | integer | No | `-1` | Sentinel value for null source keys. |
| `on_duplicate` | string | No | `warn` | Behavior on duplicate keys: `error`, `warn`, `first`. |
| `on_failure` | string | No | `abort` | Failure behavior: `abort` or `warn`. |
| `normalize` | string | No | — | Key normalization: `trim_lower`, `trim_upper`, `trim`, `none`. |
| `drop_source_columns` | boolean | No | `false` | Drop the source join columns after resolution. |
| `include` | list/object | No | — | Additional columns to bring from the lookup (list or rename map). |
| `include_prefix` | string | No | — | Prefix for included columns. |
| `effective` | object | No | — | SCD Type 2 narrowing configuration. |
| `where` | string | No | — | Filter applied to the lookup before matching. |
| `batch` | list | No | — | List of per-FK specs for multi-FK batch resolution. |

### effective (SCD2 Narrowing)

| Parameter | Type | Description |
|-----------|------|-------------|
| `date_column` | string | Column in the source data containing the effective date. |
| `from` | string | SCD2 start-date column in the lookup. |
| `to` | string | SCD2 end-date column in the lookup. |
| `current` | string | Alternative: column in the lookup indicating the current record (e.g., `is_current`). |

```yaml
# Simple lookup
- resolve:
    name: sk_customer
    lookup: dim_customer
    match:
      customer_id: customer_id
    pk: sk_customer
    on_invalid: -4
    on_unknown: -1

# With SCD2 effective date narrowing
- resolve:
    name: sk_product
    lookup: dim_product
    match:
      product_id: product_id
    pk: sk_product
    on_invalid: -4
    on_unknown: -1
    effective:
      date_column: order_date
      from: _valid_from
      to: _valid_to

# With SCD2 current flag
- resolve:
    name: sk_store
    lookup: dim_store
    match:
      store_id: store_id
    pk: sk_store
    include: [store_name, region]
    on_invalid: -4
    on_unknown: -1
    effective:
      current: _is_current

# With include and renaming
- resolve:
    name: sk_customer
    lookup: dim_customer
    match:
      customer_id: customer_id
    pk: sk_customer
    include:
      customer_name: cust_name
      segment: customer_segment
    on_invalid: -4
    on_unknown: -1
```

---

## 22. string_ops

Apply string operations to one or more columns using a template expression.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `columns` | list | Yes | Columns to apply the operation to. |
| `expr` | string | Yes | Spark SQL expression template. Use `{col}` as a placeholder for the column name. |

```yaml
# Trim whitespace
- string_ops:
    columns: [first_name, last_name, email]
    expr: "trim({col})"

# Uppercase
- string_ops:
    columns: [country_code, currency_code]
    expr: "upper({col})"

# Lowercase
- string_ops:
    columns: [email]
    expr: "lower(trim({col}))"

# Left pad
- string_ops:
    columns: [account_number]
    expr: "lpad({col}, 10, '0')"

# Replace characters
- string_ops:
    columns: [phone_number]
    expr: "regexp_replace({col}, '[^0-9]', '')"
```

---

## 23. date_ops

Apply date/timestamp operations to one or more columns using a template expression.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `columns` | list | Yes | — | Columns to apply the operation to. |
| `expr` | string | Yes | — | Spark SQL expression template. Use `{col}` as a placeholder. |
| `on_empty` | string | No | `warn` | Behavior when a column is null/empty: `warn` or `error`. |

```yaml
# Convert string to date
- date_ops:
    columns: [order_date_str, ship_date_str]
    expr: "to_date({col}, 'yyyy-MM-dd')"
    on_empty: warn

# Convert string to timestamp
- date_ops:
    columns: [event_time_str]
    expr: "to_timestamp({col}, 'yyyy-MM-dd HH:mm:ss')"
    on_empty: error

# Truncate to month
- date_ops:
    columns: [order_date]
    expr: "date_trunc('month', {col})"

# Add days
- date_ops:
    columns: [due_date]
    expr: "date_add({col}, 30)"

# Extract components
- date_ops:
    columns: [order_date]
    expr: "year({col})"
```

---

## Step Ordering Guidelines

Steps execute in declaration order. Common patterns:

```yaml
steps:
  # 1. Filter early to reduce data volume
  - filter:
      expr: "status != 'CANCELLED' AND order_date IS NOT NULL"

  # 2. Type conversions
  - cast:
      columns:
        order_date: "date"
        amount: "decimal(18,2)"

  # 3. String cleanup
  - string_ops:
      columns: [customer_name, email]
      expr: "trim({col})"

  # 4. Derive new columns
  - derive:
      columns:
        order_year: "year(order_date)"
        net_amount: "amount - coalesce(discount, 0)"

  # 5. Join with related data
  - join:
      source: customers
      type: left
      on: "orders.customer_id = customers.customer_id"
      include: [customer_name, segment]

  # 6. Resolve foreign keys
  - resolve:
      name: sk_customer
      lookup: dim_customer
      match:
        customer_id: customer_id
      pk: sk_customer
      on_invalid: -4
      on_unknown: -1

  # 7. Handle nulls
  - fill_null:
      columns:
        discount: 0.00
        segment: "Unknown"

  # 8. Final column selection
  - select:
      columns: [order_id, order_date, order_year, sk_customer, amount, discount, net_amount, segment]

  # 9. Sort for deterministic output
  - sort:
      columns: [order_date DESC, order_id]
```
