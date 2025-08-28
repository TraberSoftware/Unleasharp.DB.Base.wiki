# Namespace Imports

```csharp
// Main QueryBuilding Namespace - Required for advanced operations
using Unleasharp.DB.Base.QueryBuilding;

// Specific database engine implementation
using Unleasharp.DB.SQLite;  // For SQLite
// using Unleasharp.DB.MySQL;  // For MySQL  
// using Unleasharp.DB.PostgreSQL;  // For PostgreSQL
```

> 📝 **Note**: The `QueryBuilding` namespace is only required for advanced operations. Basic functionality works without it.

# Connection Setup

The ConnectorManager follows the same Fluent principles as the QueryBuilder and the Query classes. There are multiple ways to initialize the ConnectorManager.

## Basic Setup

```csharp
// Initialize database connection
ConnectorManager dbConnector = new ConnectorManager("Data Source=unleasharp.db;Version=3;");
```

## Advanced Setup using database-specific ConnectionStringBuilder
```csharp
// MySQL example
ConnectorManager dbConnector = new ConnectorManager(
    new MySqlConnectionStringBuilder("Server=localhost;Database=unleasharp;Uid=unleasharp;Pwd=unleasharp;")
);

// PostgreSQL example
ConnectorManager dbConnector = new ConnectorManager(
    new NpgsqlConnectionStringBuilder("Host=localhost;Port=5432;Database=unleasharp;Username=unleasharp;Password=unleasharp;")
);
```

## Advanced Setup with Fluent Configuration
```csharp
ConnectorManager dbConnector = new ConnectorManager("Data Source=unleasharp.db;Version=3;")
    // Automatic connection recycling (recommended for long-running applications)
    .WithAutomaticConnectionRenewal(true)
    
    // Set automatic connection renewal interval (default: 900 seconds)
    .WithAutomaticConnectionRenewalInterval(TimeSpan.FromHours(1))
    
    // Exception handling callback
    .WithOnQueryExceptionAction((query, ex) => {
        Console.WriteLine($"Exception executing query: {query.QueryRenderedString}");
        Console.WriteLine($"Exception message: {ex.Message}");
        // Log to your preferred logging framework
    })
    
    // Pre-execution callback
    .WithBeforeQueryExecutionAction((query) => {
        Console.WriteLine($"Preparing query for execution: {query.Render()}");
    })
    
    // Post-execution callback (even on exceptions)
    .WithAfterQueryExecutionAction((query) => {
        Console.WriteLine($"Executed query: {query.QueryRenderedString}");
    })
;
```

## Special Configurations

### PostgreSQL
PostgreSQL requires special configuration when performing operations with Enums. In PostgreSQL, Enums can be defined as a specific type. This requires creating the Enum type first in PostgreSQL, which can be done with Unleasharp.DB, but also requires to Map first the C# Enum to the PostgreSQL Enum before creating the database connection.

```csharp
// Custom PostgreSQL constructor
ConnectorManager dbConnector = new ConnectorManager(new NpgsqlDataSourceBuilder(
        "Host=localhost;Port=5432;Database=unleasharp;Username=unleasharp;Password=unleasharp;Include Error Detail=true"
    ))
    // Built-in way to map C# Enum types to PostgreSQL Enums. It does automatically name the Enum the same way as the C# Enum, but lowercase
    .WithMappedEnum<EnumExample>()
    // Use PostgreSQL DataSourceBuilder to add the C# Enum using MapEnum<T>()
    .WithDataSourceBuilderSetup(sourceBuilder => {
        sourceBuilder.MapEnum<EnumExample>("enumexample");
    })
;

// Create the PostgreSQL Enum type based on the C# Enum type if it doesn't exist already
dbConnector.QueryBuilder().Build(query => query.CreateEnumType<EnumExample>()).Execute();
```

> ⚠️ **Note**: When creating the Enum type using the previous method, given Enum will not be mapped to PostgreSQL Enum in the ConnectorManager, it will require re-instantiating it or resetting the application. A future workaround should improve this behaviour.

# Data Mapping

One of the basics to start performing operations with the database is mapping the data. Unleasharp.DB handles data serialization to C# classes, but requires to setup previously the data structure of the classes for a better mapping.

## Fields vs Properties
While most of the ORMs out there require you to use Properties when defining the data classes, Unleasharp.DB does not. Fields can be used as long as there are correctly defined by either the Field name or the Column Attribute. However, we highly encourage to use Properties when possible.

## Simple classes
This is the most simple way to define a database table as a class. It will be a 1:1 representation of the table:
 * The class name is the table name.
 * The field name is the column name.

```csharp
public class example_table {
    public long?        id          { get; set; }
    public string       _mediumtext { get; set; }
    public string       _longtext   { get; set; }
    public string       _json       { get; set; }
    public byte[]       _longblob   { get; set; }
    public EnumExample? _enum       { get; set; }
    public string       _varchar    { get; set; }
}
```

> ⚠️ **Warning**: This approach is not recommended for production use as it's fragile to column name changes.

## Annotated Classes (Recommended)
There is a set of Attributes that can be applied to both the table class and the column properties to have a better definition of the table.

```csharp
[Table("example_table")]
[PrimaryKey("id")]
[UniqueKey("id", "id", "_enum")]
public class ExampleTable {
    [Column("id", ColumnDataType.UInt64, Unsigned = true, PrimaryKey = true, AutoIncrement = true, NotNull = true)]
    public long? Id {
        get; set;
    }
    [Column("_mediumtext", ColumnDataType.Text)]
    public string MediumText {
        get; set;
    }
    [Column("_longtext", ColumnDataType.Text)]
    public string Longtext {
        get; set;
    }
    [Column("_json", ColumnDataType.Json)]
    public string Json {
        get; set;
    }
    [Column("_longblob", ColumnDataType.Binary)]
    public byte[] CustomFieldName {
        get; set;
    }
    [Column("_enum", ColumnDataType.Enum)]
    public EnumExample? Enum {
        get; set;
    }
    [Column("_varchar", "varchar", Length = 255)]
    public string Varchar {
        get; set;
    }
}
```

## Joined Tables
When performing a Join between two or more tables, the results can be either retrieved in a Tuple or in a single Class that holds all the fields retrieved by the query. The following sample class provides the syntax to define a joined table for this purpose.

```csharp
public class JoinedTable {
    [Column(typeof(ExampleTable), nameof(ExampleTable.Id))]
    public long? Id {
        get; set;
    }
    [Column(typeof(ExampleTable), nameof(ExampleTable.MediumText))]
    public string MediumText {
        get; set;
    }
    [Column(typeof(ExampleTable), nameof(ExampleTable.Varchar))]
    public string Varchar {
        get; set;
    }

    [Column(typeof(ChildTable), nameof(ChildTable.ParentId))]
    public long? ParentId { get; set; }
    [Column(typeof(ChildTable), nameof(ChildTable.ExampleField))]
    public string ExampleField { get; set; }
}
```

## Enum Value Handling

> 📝 **Note**: Database engines treat enum values starting from 1, while C# enums start from 0. The `[Description]` attribute maps C# enum values to their database string representations.

### NONE as First Value
```csharp
public enum EnumExample {
    NONE,
    [Description("Y")]
    Y,
    [Description("NEGATIVE")]
    N
}
```

### Explicit First Value
```csharp
public enum EnumExample {
    [Description("Y")]
    Y = 1,
    [Description("NEGATIVE")]
    N
}
```

The `[Description]` attribute maps the C# enum value to its database string representation, as there are many characters not valid for a C# enum value, like the "-" character.

# Table Operations

Although basic, tables can be created using Unleasharp.DB. It even handles some special fields like PostgreSQL Enums, but as stated before, in a very basic way, so use with caution. Unleasharp.DB should not be used to provide a consistent DB structure, we highly recommend to define the database structure first and the table classes afterhand.

## Create Table
Creating tables requires annotated classes:

```csharp
dbConnector.QueryBuilder().Build(query => query.Create<ExampleTable>()).Execute();
```

## Drop Table
As Unleasharp.DB does not aim to provide full support for migrations or structure management on a complete basis, table dropping is not supported yet, but this feature may be added in future versions.

## Database-Specific Operations

### PostgreSQL Enum Types
PostgreSQL requires special configuration for enum types:

```csharp
// Custom PostgreSQL constructor with enum mapping
ConnectorManager dbConnector = new ConnectorManager(
    new NpgsqlDataSourceBuilder(
        "Host=localhost;Port=5432;Database=unleasharp;Username=unleasharp;Password=unleasharp;"
    ))

    // Map C# Enum to PostgreSQL Enum type
    .WithMappedEnum<EnumExample>()
;

// Create the PostgreSQL Enum type based on the C# Enum type if it doesn't exist already
dbConnector.QueryBuilder().Build(query => query.CreateEnumType<EnumExample>()).Execute();
```

# Query Building

## Syntax
The query syntax follows standard SQL patterns:
- SELECT, FROM, WHERE clauses work as expected
- Results can be boolean (DELETE), numeric (INSERT/UPDATE), or row sets (SELECT)

However, we need first to learn a few key elements to perform queries using Unleasharp.DB.

> ⚠️ **Note**: Right now only data retrieval is supported as a result, but more return types will be supported in the future.

## Query Expressions - Best Practice
In order to build future-proof queries that rely on class entries instead of strings to define the queries, the usage of Query Expressions is recommended. Query Expressions are used to select a field/property on a query operator, if that field/property gets modified by modifying the Column attribute, the query will automatically get adjusted without the need to change the code. Query Expressions are accepted by the following query operations.

 * Select
 * Join
 * Where, WhereIn, WhereLike
 * Set
 * GroupBy
 * OrderBy

Query expressions provide type safety and automatic maintenance:

```csharp
new Query()
    .From <ExampleTable>()
    .Set  <ExampleTable>((row) => row.MediumText,      "Edited medium text")
    .Set  <ExampleTable>((row) => row.Longtext,        "Edited long text")
    .Where<ExampleTable>((row) => row.Id,              row.Id)
    .Update()
;
```

> ✅ **Recommendation**: Use Query Expressions instead of string literals for better maintainability and refactoring support.

## QueryBuilder
The QueryBuilder does not really perform the query building but holds an active query and the DB connection, and acts as bridge between the Query and the database engine. There are multiple ways to build queries:

### Standalone Query
```csharp
Query query = new Query()
    .Select()
    .From<ExampleTable>()
    .OrderBy("id", OrderDirection.DESC)
    .Limit(1)
;
QueryBuilder builder = dbConnector.QueryBuilder(query);
```

### Built-in Build Method (Recommended)
```csharp
QueryBuilder builder = dbConnector.QueryBuilder().Build(query => query
    .Select()
    .From<example_table>()
    .OrderBy("id", OrderDirection.DESC)
    .Limit(1)
);
```

With the QueryBuilder setup with an active query, you can then retrieve the results or execute the query.
```csharp
QueryBuilder builder = dbConnector.QueryBuilder().Build(query => query
    .Delete()
    .From<example_table>()
    .OrderBy("id", OrderDirection.DESC)
    .Limit(1)
);
builder.Execute();
bool success = builer.AffectedRows > 0;
```

```csharp
QueryBuilder builder = dbConnector.QueryBuilder().Build(query => query
    .Select()
    .From<example_table>()
    .OrderBy("id", OrderDirection.DESC)
    .Limit(1)
);
example_table row = builder.FirstOrDefault<example_table>();
```

### After-query Data
After execution, the QueryBuilder provides these useful properties:

```csharp
QueryBuilder builder = dbConnector.QueryBuilder();
// ... execute query ...

builder.AffectedRows; // [int]       Useful when deleting or updating.
builder.TotalCount;   // [int]       Available when performing a Select COUNT() query.
builder.Result;       // [DataTable] Data retrieved by a Select query. Not intended to be accessed directly.
builder.ScalarValue;  // [object]    Available when using ExecuteScalar() or on a regular Select by retrieving the first column of the first row of the resultset.
```

## Operations

### Select
Depending on how you want to iterate over the data results, there are a few operations available to retrieve them.

#### FirstOrDefault()
Retrieves the first result of the query.

```csharp
// Select first row with ordering
ExampleTable row = dbConnector.QueryBuilder().Build(query => query 
    .Select()
    .From<ExampleTable>()
    .OrderBy("id", OrderDirection.DESC)
    .Limit(1)
).FirstOrDefault<ExampleTable>();
```

#### AsEnumerable()
```csharp
foreach (ExampleTable row in dbConnector.QueryBuilder().Build(query => query
    .Select()
    .From<ExampleTable>()
    .Limit(10)
).AsEnumerable<ExampleTable>()) {
    // Do something with row
}
```


#### ToList()
```csharp
List<example_table> rows = dbConnector.QueryBuilder().Build(query => query
    .Select()
    .From("example_table")
    .OrderBy("id", OrderDirection.DESC)
).ToList<example_table>();
```

#### Iterate()
The Iterate() function will iterate over all rows of the table by using the provided column as the AutoIncrement ID column, for incremental retrieval. LIMIT-OFFSET could be used for this operation, but the performance quickly degrades over large results.

```csharp
foreach (ExampleTable row in dbConnector.QueryBuilder().Iterate<ExampleTable>("id")) {
    // Do something with row
}
```

#### Select Join Results
When performing a Select with Join operations, the results come from more than one table, but classes are mapped to single tables. In order to serialize the data, you can either create a Joined Table (see [Joined Tables](##Joined-Tables) section) or return a Tuple with the table types for each joined table. This applies to all data-retrieval select operations defined previously.

> 📝 **Note**: The `Tuple` Type can take up to 8 types, and while ValueTuple can provide support for more than 8 returning values, there is no plan to support it.

```csharp
// Select single row as joined type
JoinedTable row = dbConnector.QueryBuilder().Build(query => query
    .Select<ExampleTable>()
    .Select<ChildTable>()
    .From<ExampleTable>()
    .Join<ChildTable, ExampleTable>(
        child  => child.ParentId,
        parent => parent.Id
    )
    .OrderBy<ExampleTable>(
        row => row.Id,
        OrderDirection.DESC
    )
    .Limit(1)
    .Select()
).FirstOrDefault<JoinedTable>();
```

```csharp
// Select single row as a class tuple
Tuple<ExampleTable, ChildTable> joinedTypeRow = dbConnector.QueryBuilder().Build(query => query
    .Select<ExampleTable>()
    .Select<ChildTable>()
    .From<ExampleTable>()
    .Join<ChildTable, ExampleTable>(
        child  => child.ParentId,
        parent => parent.Id
    )
    .OrderBy<ExampleTable>(
        row => row.Id,
        OrderDirection.DESC
    )
    .Limit(1)
    .Select()
).FirstOrDefault<ExampleTable, ChildTable>();
```

### Insert
#### Single row

```csharp
dbConnector.QueryBuilder().Build(query => query
    .Insert()
    .Into<ExampleTable>()
    .Value(new ExampleTable {
        MediumText = "Medium text example value",
        Enum       = EnumExample.N
    })
).Execute();
```

#### Multiple row

You can either call Value() multiple times or call Values() and provide multiple values at the same time, or call both!

```csharp
dbConnector.QueryBuilder().Build(query => query
    .Into<ExampleTable>()
    .Value(new ExampleTable {
        MediumText = "Medium text example value",
        Enum       = EnumExample.N
    })
    .Values(new List<ExampleTable> {
        new ExampleTable {
            Json            = @"{""sample_json_field"": ""sample_json_value""}",
            Enum            = EnumExample.Y,
            CustomFieldName = new byte[8] { 81,47,15,21,12,16,23,39 }
        },
        new ExampleTable {
            Longtext = "Long text example value",
            Enum     = EnumExample.N
        }
    })
    .Insert()
).Execute();
```

> ⚠️ **Important**: Don't mix rows with and without primary key values in the same batch. This could cause database engine failures.

```csharp
dbConnector.QueryBuilder().Build(query => query
    .Into<ExampleTable>()
    .Values(new List<ExampleTable> {
        new ExampleTable {
            Json            = @"{""sample_json_field"": ""sample_json_value""}",
            Enum            = EnumExample.Y,
            CustomFieldName = new byte[8] { 81,47,15,21,12,16,23,39 }
        },
        new ExampleTable {
            Id       = 1 // DON'T DO THIS!
            Longtext = "Long text example value",
            Enum     = EnumExample.N
        }
    })
    .Insert()
).Execute();
```

### Update
```csharp
// Update a specific row using Query Expressions
dbConnector.QueryBuilder().Build(query => query
    .From <ExampleTable>()
    .Set  <ExampleTable>((row) => row.MediumText,      "Edited medium text")
    .Set  <ExampleTable>((row) => row.Longtext,        "Edited long text")
    .Set  <ExampleTable>((row) => row.Json,            @"{""json_field"": ""json_edited_value""}")
    .Set  <ExampleTable>((row) => row.CustomFieldName, new byte[8] { 12, 13, 14, 15, 12, 13, 14, 15 })
    .Set  <ExampleTable>((row) => row.Enum,            EnumExample.N)
    .Set  <ExampleTable>((row) => row.Varchar,         "Edited varchar")
    .Where<ExampleTable>((row) => row.Id,              row.Id)
    .Update()
).Execute();
```

### Delete
```csharp
// Delete a specific row using Query Expressions
dbConnector.QueryBuilder().Build(query => query
    .From <ExampleTable>()
    .Where<ExampleTable>((row) => row.Id, row.Id)
    .Delete()
).Execute();
```
