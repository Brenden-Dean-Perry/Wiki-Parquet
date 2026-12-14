# Python

This guide covers common Parquet workflows in Python with pandas and PyArrow. For Polars examples and a pandas comparison, see the [Polars guide](Polars.md). For SQL queries directly against Parquet files, see [DuckDB](DuckDb.md). For C# examples, see the [.NET guide](DotNet.md).

## Install

Install pandas and the PyArrow Parquet engine in your active Python environment:

```console
python -m pip install pandas pyarrow
```

Pandas uses PyArrow to read and write Parquet in the examples below. Keep your package versions managed in your project's dependency file so the same environment can be recreated later.

## Create and write a Parquet file

A DataFrame can be written to Parquet with `to_parquet`. The output path's parent directory must already exist.

```python
from pathlib import Path

import pandas as pd

output_path = Path("data/events.parquet")
output_path.parent.mkdir(parents=True, exist_ok=True)

events = pd.DataFrame(
    {
        "event_id": [1, 2, 3],
        "event_type": ["view", "purchase", "view"],
        "user_id": [101, 102, 101],
        "amount": [0.0, 29.99, 0.0],
    }
)

events.to_parquet(output_path, engine="pyarrow", index=False)
```

`index=False` avoids writing the DataFrame index as an extra column. Parquet is a typed columnar format; unlike CSV, it preserves column types such as integers, strings, and floating-point values.

## Read and inspect a Parquet file

```python
import pandas as pd

frame = pd.read_parquet("data/events.parquet", engine="pyarrow")
print(frame.head())
print(frame.dtypes)
print(frame.columns)
```

Use `columns` to load only the fields needed for an analysis, which can reduce the amount of data read:

```python
subset = pd.read_parquet(
    "data/events.parquet",
    columns=["event_type", "amount"],
    engine="pyarrow",
)
```

## Filter and transform data

Once loaded, use normal pandas operations to filter and aggregate the data:

```python
purchases = frame.loc[frame["event_type"] == "purchase"]
by_type = frame.groupby("event_type", as_index=False)["amount"].sum()

print(purchases)
print(by_type)
```

Pandas generally loads the selected data into memory. For files too large for available memory, or for queries that can be pushed down to the file scan, consider using DuckDB instead.

## Write filtered results

Write a DataFrame to a new Parquet file, again omitting the index unless it is intentionally part of the dataset:

```python
purchases.to_parquet("data/purchases.parquet", index=False, engine="pyarrow")
```

Writing to a new path keeps the original dataset unchanged. If you intend to replace existing data, make that choice explicit in your workflow and ensure no other process is reading or writing the same destination.

## Partitioned datasets

For datasets split into directories by a column, pandas can write a partitioned dataset:

```python
frame.to_parquet(
    "data/events_by_type",
    engine="pyarrow",
    index=False,
    partition_cols=["event_type"],
)
```

This creates a directory containing multiple Parquet files, rather than one file. Read the directory as a dataset with `pd.read_parquet("data/events_by_type")`. Partitioning is useful when readers commonly filter by the partition column, but creating too many small files or partitions can hurt performance. Choose partition columns and file sizes based on how the data will be queried.

## pandas and Polars

Both libraries provide Python DataFrames and can read and write Parquet. The right choice depends on the surrounding code, workflow, and workload; benchmark representative data before making a performance decision.

| Consideration | pandas | Polars |
| --- | --- | --- |
| Typical API | Familiar DataFrame operations; many operations execute eagerly. | Expression-based API with eager and lazy execution. |
| Parquet workflow | `read_parquet` and `to_parquet`; the examples above use PyArrow as the Parquet engine. | `read_parquet` and `write_parquet` for eager work; `scan_parquet` for lazy query plans. |
| Index | Supports a row index, which may be written to Parquet unless disabled. | Does not use a pandas-style index by default; represent needed identifiers as columns. |
| Ecosystem | Broadly used across Python data-science libraries and integrations. | Separate DataFrame API; check compatibility when downstream tools expect pandas objects. |
| Good starting point | Existing pandas projects, pandas-compatible libraries, and workflows that benefit from its established ecosystem. | New DataFrame workflows that benefit from expression chains or lazy query optimization. |

For pandas, `index=False` is often appropriate when writing a dataset whose row index is not meaningful data. For Polars, use lazy scans when you can filter or select before materializing results. Neither choice guarantees a faster or smaller output for every dataset.

## Practical notes

- Parquet stores data and schema metadata in a binary format; it is not intended for manual text editing.
- Keep column names and types consistent when appending or combining files. Schema changes may require readers and downstream queries to be updated.
- Use column selection when you only need part of a wide dataset.
- For SQL queries, larger-than-memory processing, or exploring many files, see the [DuckDB guide](DuckDb.md).
