# DuckDB

DuckDB is an embedded analytical database: it runs in the application that uses it and does not require a separate database server. Its SQL engine can query Parquet files directly, including selecting columns and filtering rows during the scan. DuckDB is also available for other languages and can read formats such as CSV. For C# examples, see the [.NET guide](DotNet.md).

## Install the Python packages

The examples use pandas to convert query results to DataFrames:

```console
python -m pip install duckdb pandas
```

## Query a Parquet file from Python

`duckdb.connect()` without a filename creates an in-memory database. The source Parquet file remains a file; the query result is returned as a pandas DataFrame in this example.

```python
import duckdb

connection = duckdb.connect()
try:
    result = connection.execute(
        """
        SELECT event_type, COUNT(*) AS event_count, SUM(amount) AS total_amount
        FROM read_parquet('data/events.parquet')
        GROUP BY event_type
        ORDER BY event_type
        """
    ).df()
    print(result)
finally:
    connection.close()
```

DuckDB can infer the columns and types from the Parquet metadata. To inspect a file's schema, run:

```python
import duckdb

connection = duckdb.connect()
try:
    schema = connection.execute(
        "DESCRIBE SELECT * FROM read_parquet('data/events.parquet')"
    ).df()
    print(schema)
finally:
    connection.close()
```

## Filter and select columns

Use ordinary SQL to request only the needed columns and rows. DuckDB can apply these operations as it reads the file, avoiding the need to first load the entire dataset into a pandas DataFrame.

```python
import duckdb

connection = duckdb.connect()
try:
    purchases = connection.execute(
        """
        SELECT event_id, user_id, amount
        FROM read_parquet('data/events.parquet')
        WHERE event_type = 'purchase' AND amount > 0
        """
    ).df()
    print(purchases)
finally:
    connection.close()
```

For data larger than available memory, avoid fetching every row into a DataFrame at once. Aggregate in SQL, write the result to a file, or fetch results in manageable batches.

## Write query results to Parquet

Use `COPY` to export the results of a query. The output directory must exist.

```python
import duckdb

connection = duckdb.connect()
try:
    connection.execute(
        """
        COPY (
            SELECT event_id, user_id, amount
            FROM read_parquet('data/events.parquet')
            WHERE event_type = 'purchase'
        ) TO 'data/purchases.parquet' (FORMAT PARQUET)
        """
    )
finally:
    connection.close()
```

To persist a DuckDB database instead of using an in-memory connection, pass a database filename to `duckdb.connect("analysis.duckdb")`. The Parquet files you query remain separate unless you explicitly create tables in that database.

## Query multiple files and CSV

DuckDB can query matching Parquet files using a glob pattern:

```python
import duckdb

connection = duckdb.connect()
try:
    totals = connection.execute(
        """
        SELECT event_type, SUM(amount) AS total_amount
        FROM read_parquet('data/events/*.parquet')
        GROUP BY event_type
        """
    ).df()
    print(totals)
finally:
    connection.close()
```

CSV files can be queried with `read_csv_auto`, which attempts to infer their schema:

```python
connection.execute(
    "SELECT * FROM read_csv_auto('data/events.csv') LIMIT 5"
).df()
```

Paths in these examples are SQL string literals. If a path comes from user input, validate it and use DuckDB's supported parameter-binding or identifier-quoting approach rather than concatenating untrusted text into SQL.

## Choosing between pandas and DuckDB

- Use pandas when the selected data fits comfortably in memory and you want to work with DataFrames and Python libraries.
- Use DuckDB when you want SQL, need to query files without loading the full dataset into a DataFrame, or want to combine and aggregate multiple files.
- Both tools can read and write Parquet; choose based on the workflow, and validate schemas when datasets are produced by different processes.
