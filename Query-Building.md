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

## Select
Depending on how you want to iterate over the data results, there are a few operations available to retrieve them.

### FirstOrDefault()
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

### AsEnumerable()
```csharp
foreach (ExampleTable row in dbConnector.QueryBuilder().Build(query => query
    .Select()
    .From<ExampleTable>()
    .Limit(10)
).AsEnumerable<ExampleTable>()) {
    // Do something with row
}
```


### ToList()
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

### Select Join Results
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

## Insert
### Single row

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

### Multiple row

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

## Update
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

## Delete
```csharp
// Delete a specific row using Query Expressions
dbConnector.QueryBuilder().Build(query => query
    .From <ExampleTable>()
    .Where<ExampleTable>((row) => row.Id, row.Id)
    .Delete()
).Execute();
```
