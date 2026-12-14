# .NET

This guide covers common Parquet workflows in C# using the DuckDB.NET ADO.NET provider and DuckDB SQL. DuckDB runs inside your application; it does not require a separate database server. For pandas workflows, see the [Python guide](Python.md). For more DuckDB SQL examples, see the [DuckDB guide](DuckDb.md).

## Install

In a .NET console project, install the provider with its native DuckDB library:

```console
dotnet add package DuckDB.NET.Data.Full
```

`DuckDB.NET.Data` is the managed-only provider and does **not** include the native DuckDB library. Use it instead of the Full package only if you supply a compatible native library yourself. See the [DuckDB.NET getting-started guide](https://duckdb.net/docs/getting-started.html) for package details and supported configurations. Keep your package version in the project file so the environment can be recreated.

The examples below can be used as separate console programs. Run the first example to create `data/events.parquet` before running the others. Paths are relative to the application's working directory.

## Create and write a Parquet file

Create an in-memory table and export it with `COPY`:

```csharp
using System.IO;
using DuckDB.NET.Data;

Directory.CreateDirectory("data");

using var connection = new DuckDBConnection("Data Source=:memory:");
connection.Open();
using var command = connection.CreateCommand();

command.CommandText = @"
	CREATE TABLE events (
		event_id INTEGER,
		event_type VARCHAR,
		user_id INTEGER,
		amount DOUBLE
	)";
command.ExecuteNonQuery();

command.CommandText = @"
	INSERT INTO events VALUES
		(1, 'view', 101, 0.0),
		(2, 'purchase', 102, 29.99),
		(3, 'view', 101, 0.0)";
command.ExecuteNonQuery();

command.CommandText = "COPY events TO 'data/events.parquet' (FORMAT PARQUET)";
command.ExecuteNonQuery();
```

The table exists only in the in-memory database, but the exported Parquet file remains after the connection is disposed. `COPY` writes the typed columns to Parquet; the output directory must already exist. Choose a new destination if you need to preserve an existing file.

## Read and inspect a Parquet file

Use `read_parquet` to query a file directly. A data reader consumes rows without first collecting the entire result into a .NET collection:

```csharp
using System;
using DuckDB.NET.Data;

using var connection = new DuckDBConnection("Data Source=:memory:");
connection.Open();
using var command = connection.CreateCommand();
command.CommandText = "SELECT * FROM read_parquet('data/events.parquet') LIMIT 5";
using var reader = command.ExecuteReader();

for (int i = 0; i < reader.FieldCount; i++)
	Console.Write($"{reader.GetName(i)}\t");
Console.WriteLine();

while (reader.Read())
{
	for (int i = 0; i < reader.FieldCount; i++)
		Console.Write($"{(reader.IsDBNull(i) ? "NULL" : reader.GetValue(i))}\t");
	Console.WriteLine();
}
```

To inspect column names and DuckDB types without reading all rows, use `DESCRIBE`:

```csharp
using System;
using DuckDB.NET.Data;

using var connection = new DuckDBConnection("Data Source=:memory:");
connection.Open();
using var command = connection.CreateCommand();
command.CommandText = "DESCRIBE SELECT * FROM read_parquet('data/events.parquet')";
using var reader = command.ExecuteReader();
while (reader.Read())
	Console.WriteLine($"{reader.GetString(0)}: {reader.GetString(1)}");
```

## Filter and aggregate data

Select only the columns and rows you need. DuckDB can push projections and filters into the Parquet scan:

```csharp
using System;
using DuckDB.NET.Data;

using var connection = new DuckDBConnection("Data Source=:memory:");
connection.Open();
using var command = connection.CreateCommand();
command.CommandText = @"
	SELECT event_type, COUNT(*) AS event_count, SUM(amount) AS total_amount
	FROM read_parquet('data/events.parquet')
	WHERE amount > 0
	GROUP BY event_type
	ORDER BY event_type";
using var reader = command.ExecuteReader();
while (reader.Read())
	Console.WriteLine($"{reader.GetString(0)}: {reader.GetInt64(1)} events, {reader.GetDouble(2)} total");
```

These typed reads match the non-null example data and its SQL types. For other datasets, check `IsDBNull` before reading nullable values and use getters appropriate for the actual result types.

## Write filtered results

Export a query to a separate file to leave the source unchanged:

```csharp
using DuckDB.NET.Data;

using var connection = new DuckDBConnection("Data Source=:memory:");
connection.Open();
using var command = connection.CreateCommand();
command.CommandText = @"
	COPY (
		SELECT event_id, event_type, user_id, amount
		FROM read_parquet('data/events.parquet')
		WHERE event_type = 'purchase'
	) TO 'data/purchases.parquet' (FORMAT PARQUET)";
command.ExecuteNonQuery();
```

## Partitioned datasets

DuckDB can export a dataset partitioned by a column. Use a new output directory for this example:

```csharp
using DuckDB.NET.Data;

using var connection = new DuckDBConnection("Data Source=:memory:");
connection.Open();
using var command = connection.CreateCommand();
command.CommandText = @"
	COPY (SELECT * FROM read_parquet('data/events.parquet'))
	TO 'data/events_by_type' (FORMAT PARQUET, PARTITION_BY (event_type))";
command.ExecuteNonQuery();

command.CommandText = @"
	SELECT event_type, COUNT(*)
	FROM read_parquet('data/events_by_type/*/*.parquet', hive_partitioning = true)
	GROUP BY event_type
	ORDER BY event_type";
using var reader = command.ExecuteReader();
while (reader.Read())
	System.Console.WriteLine($"{reader.GetString(0)}: {reader.GetInt64(1)}");
```

This produces directories such as `event_type=purchase` containing Parquet files. Hive partition discovery restores the partition column from directory names. Partitioning can help queries that filter on the partition column, but too many small files or partitions can hurt performance.

## Practical notes

- DuckDB can query and export Parquet without loading a whole file into a .NET collection. Large queries can still require significant memory or temporary disk space.
- Dispose connections, commands, and readers when finished. Use `Data Source=analysis.duckdb` for a persistent database; Parquet files remain separate unless explicitly imported.
- Keep column names and types consistent when combining datasets, and check null and type handling when exchanging data with other tools.
- Paths in these examples are fixed SQL string literals. Do not concatenate untrusted paths or values into SQL; use supported parameter binding for values and validate inputs.
