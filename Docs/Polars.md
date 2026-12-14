# Polars

Polars is a DataFrame library for Python with a columnar, expression-based API. It can read and write Parquet files and offers both eager operations (execute immediately) and lazy queries (build a plan and execute it later). For a side-by-side overview of pandas and Polars, see the [Python guide](Python.md#pandas-and-polars).

## Install

```console
python -m pip install polars
```

## Read and inspect Parquet

`read_parquet` loads the file into an eager `DataFrame`:

```python
import polars as pl

frame = pl.read_parquet("data/events.parquet")
print(frame.head())
print(frame.schema)
```

Select columns with `columns` when you only need part of the dataset:

```python
subset = pl.read_parquet(
	"data/events.parquet",
	columns=["event_type", "amount"],
)
```

## Filter and aggregate

Polars uses expressions to describe column operations:

```python
purchases = frame.filter(pl.col("event_type") == "purchase")
by_type = frame.group_by("event_type").agg(
	pl.col("amount").sum().alias("total_amount")
)

print(purchases)
print(by_type)
```

## Write Parquet

Write a DataFrame to a new Parquet file with `write_parquet`:

```python
from pathlib import Path

output_path = Path("data/purchases.parquet")
output_path.parent.mkdir(parents=True, exist_ok=True)
purchases.write_parquet(output_path)
```

Writing to a new path leaves the input unchanged. Choose compression and other writer options based on your storage and compatibility requirements; defaults are suitable for many common workflows.

## Lazy queries

Use `scan_parquet` to create a `LazyFrame`. Chain transformations before calling `collect()` so Polars can optimize the query plan, for example by pushing column selection and filters toward the file scan:

```python
import polars as pl

result = (
	pl.scan_parquet("data/events.parquet")
	.filter(pl.col("event_type") == "purchase")
	.select(["event_id", "user_id", "amount"])
	.collect()
)
print(result)
```

A lazy query is not executed until a terminal operation such as `collect()` or a supported sink is called. `collect()` materializes the result as a DataFrame, so for very large results consider writing the lazy query directly with a sink method supported by your installed Polars version, or use DuckDB to aggregate or export without collecting all rows into Python memory.

## Practical notes

- Use `read_parquet` for straightforward eager workflows and `scan_parquet` when a sequence of operations can benefit from lazy planning.
- Polars does not add a pandas-style row index by default; include any identifier needed in downstream files as an explicit column.
- When exchanging data with pandas, check that null values, data types, and index behavior match what the receiving code expects.
- Query performance depends on file layout, data size, transformations, and hardware. Measure representative workloads rather than assuming one library will always be faster.
