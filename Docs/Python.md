# Python

This guide covers common Parquet workflows in Python with pandas and PyArrow. For SQL queries directly against Parquet files, see [DuckDB](DuckDb.md).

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

## Practical notes

- Parquet stores data and schema metadata in a binary format; it is not intended for manual text editing.
- Keep column names and types consistent when appending or combining files. Schema changes may require readers and downstream queries to be updated.
- Use `columns` when you only need a subset of a wide dataset.
- For larger-than-memory data, complex SQL, or exploring many files, see the [DuckDB guide](DuckDb.md).
