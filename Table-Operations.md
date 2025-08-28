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
