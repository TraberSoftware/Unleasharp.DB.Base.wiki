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
