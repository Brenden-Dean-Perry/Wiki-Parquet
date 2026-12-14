# Wiki-Parquet

A practical, beginner-friendly guide to creating, reading, querying, and processing [Apache Parquet](https://parquet.apache.org/) data with Python, .NET, pandas, Polars, and DuckDB.

## Start here

Choose the guide that fits the way you want to work:

- [Python and pandas](Docs/Python.md) — create Parquet files, read and transform data with pandas, and compare pandas with Polars.
- [.NET](Docs/DotNet.md) — create, read, and query Parquet files from C# with DuckDB.NET.
- [Polars](Docs/Polars.md) — work with Parquet using Polars DataFrames, expressions, and lazy queries.
- [DuckDB](Docs/DuckDb.md) — query Parquet files with SQL, combine files, and write query results.

Each guide lists the packages it uses. You do not need to install every tool; use the library that fits your workflow and existing project.

## What is Parquet?

Parquet is a columnar file format designed for analytical data. Its layout and compression can be efficient when a query reads selected columns, but performance depends on the data and workload.

Parquet files store schema and structural metadata in a footer. The format can represent evolving schemas, but changes to columns or types do not guarantee compatibility with existing readers and queries. Validate schemas when combining data or changing a pipeline.

## Typical workflow

1. Choose a stable schema for the dataset, including column names and data types.
2. Create or obtain data with pandas, Polars, or DuckDB, or query existing files directly with DuckDB.
3. Write results to Parquet and verify the resulting schema and representative rows.
4. Keep downstream readers aligned with any intentional schema changes.

## Project contents

```text
Docs/
  Python.md   pandas and Python Parquet workflows
  DotNet.md   .NET Parquet workflows with DuckDB.NET
  Polars.md   Polars Parquet workflows
  DuckDb.md   DuckDB SQL workflows
```

Examples use paths such as `data/events.parquet`; create or point them at your own data files before running the examples. Parquet is a binary format and is not intended for manual text editing.
