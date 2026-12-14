# Wiki-Parquet
A wiki for working with Parquet files.

Guide to working with Parquet files in Python, including reading, writing, and manipulating data.

## What is Parquet?
Parquet is a columnar storage file format optimized for use with big data processing frameworks. It is designed to efficiently store and retrieve large datasets, making it ideal for analytical workloads.

Parquet is widely used in data engineering and data science because its compression and encoding schemes can reduce storage use. Its columnar layout is especially effective for analytical queries that read a subset of columns; performance depends on the workload and is not guaranteed to be faster for every read or write.

Parquet files can represent evolving schemas, but changing columns or types does not guarantee that existing readers and queries will continue to work. Validate schema compatibility when producing or combining datasets.

Parquet files store schema and structural metadata in a footer, allowing readers to inspect the schema without scanning all the column data.

## Guide
- [Python](Docs/Python.md)
- [DuckDb](Docs/DuckDb.md)