There are currently three ways of mapping your Models to Tables:

## Absolute Bare Minimum
In this case, you only define the PrimaryKey columns and let the ORM decide on the rest, which means:
* ORM will pluralize the name of your models type and use it as table name.
* ORM will use the name of your properties type and use it as column name.
* ORM will automatically assign SQL data types to your .NET types.
* ORM will **NOT** create any foreign key definitions.

## Annotation Mapping
In this case the mapping is done via Attributes.

### TableAttribute ```NickX.TinyORM.Mapping.Attributes.TableAttribute```
**Definition:**\
Defines the table name which should be used for this specific class. This attribute will not be read by inheritece.\
\
**Optional:**\
Yes. If you do not set this attribute, TinyORM will pluralize the name of your model and use that as table name.\
\
**Usage:**
```c#
[Table("tblFoos")]
public class Foo
{
    public int Id { get; set; }
    public string Name { get; set; }
}
```

### ColumnAttribute ```NickX.TinyORM.Mapping.Attributes.ColumnAttribute```
**Definition:**\
Defines a properties column name, column length, if the column allows null values, optional default values.\
\
**Optional:**\
Yes. If you do not set this attribute, TinyORM will use the name of your models type as column name, use the default (max) length as column length, set DefaultValues to DefaultValues.None and not use any custom default value.\
\
**Usage:**
```c#
public class Foo
{
    public int Id { get; set; }
    [Column(columnName: nameof(Name), allowsNull: true, defaultValue: DefaultValues.Custom, "Max", columnLength: 25)
    public string Name { get; set; }
}
```

### IgnoreAttribute ```NickX.TinyORM.Mapping.Attributes.IgnoreAttribute```
**Definition:**\
Will mark the property as ignored. The property will never be considered in any operation.\
\
**Optional:**\
Yes. If you do not set this attribute, TinyORM will consider the property.\
\
**Usage:**
```c#
public class Foo
{
    public int Id { get; set; }
    public string Name { get; set; }
    [Ignore]
    public string IgnoreMe { get; set; }
}
```

### PrimaryKeyAttribute ```NickX.TinyORM.Mapping.Attributes.PrimaryKeyAttribute```
**Definition:**\
Will mark the property as primary key for the table.\
\
**Optional:**\
No. This attribute is the only one that is **NOT** optional. You will need to define a primary key for each model/table.\
If you need to have this column to be populated automatically, use it together with ```ColumnAttribute```.
\
**Usage:**
```c#
public class Foo
{
    [PrimaryKey, Column(nameof(Id), allowsNull: false, defaultValue: DefaultValues.AutoIncrement)]
    public int Id { get; set; }
    public string Name { get; set; }
    public string IgnoreMe { get; set; }
}
```

### ForeignKeyAttribute ```NickX.TinyORM.Mapping.Attributes.ForeignKeyAttribute```
**Definition:**\
Will mark the property as foreign key referencing another type/table.\
\
**Optional:**\
Yes. If you do not mark any properties as foreign key, the ORM will simply not create any foreign keys at all.
\
**Usage:**
```c#
public class Foo
{
    public int Id { get; set; }
    public string Name { get; set; }
    [ForeignKey(referencedType: typeof(Bar), referencedPropertyName: nameof(Bar.Id))]
    public int BarId { get; set; }
}
```
> The ForeignKeyAttribute (ofc) underlies the standard SQL requirements. Which means, the referenced property must be marked as primary key.

## FluentMapping
As opposed to the ```AnnotationMapping```, this way you can keep your Models clean by defining the mapping via fluent api. To make things simple, here's an example of a fluent mapping with any possible configuration:

```c#
public static class OrmConfiguration
{
    public static IMapping Mapping => new FluentMapping()
        .MapTable<CompanyModel>("tblCompanies") // Map Type CompanyModel To TableName "tblCompanies"
            .MapColumn( 
                propertyExpression: c => c.Guid, // Map Property "Guid"
                columnName: nameof(CompanyModel.Guid), // To ColumnName "Guid"
                allowsNull: false, // Do not allow null values
                length: default, // Use default length, which results in max
                defaultValue: DefaultValues.UniqueIdentifier, // automatically populate this column with identity(1,1)
                customDefaultValue: null) // no custom default value
            .MapColumn(c => c.Name, "col_CompanyName") // Map Column "Name" to ColumnName "col_CompanyName"
            .SetPrimaryKey(c => c.Guid) // Mark Property "Guid" as Primary Key
        .PackUp() // Automatically map all remaining columns with default configuration & values
        .MapTable<PersonModel>() // Map type PersonMOdel to TableName "PersonModels"
            .MapColumn(
                propertyExpression: c => c.Guid, // Map Property "Guid"
                columnName: nameof(PersonModel.Guid), // To ColumnName "Guid"
                allowsNull: false, // Do not allow null values
                length: default, // Use default length, which results in max
                defaultValue: DefaultValues.UniqueIdentifier, // Automatically populate this column with identity(1,1)
                customDefaultValue: null) // no custom default value
            .MapColumn(c => c.Firstname, "colFirstname") // Map Property "Firstname" to Column Name "colFirstname"
            .MapColumn(
                propertyExpression: c => c.Lastname, // Map Property "Lastname"
                columnName: nameof(PersonModel.Lastname), // To ColumnName "Lastname"
                allowsNull: true, // Do not allow null values
                length: 255, // Use custom length
                defaultValue: DefaultValues.Custom, // Set this column to have a custom default value
                customDefaultValue: "Dickus") // define the custom value to be "Dickus"
            .IgnoreProperty(c => c.Title) // Ignore Property "Title"
            .SetPrimaryKey(c => c.Guid) // Mark Property "Guid" as Primary Key
            .AddForeignKey<CompanyModel>(person => person.CompanyGuid, company => company.Guid) // Mark Property "CompanyGuid" as Foreign Key which References Type "CompanyModel" with its as PrimaryKey marked Property "Guid"
        .PackUp(); // Automatically map all remaining columns with default configuration & values
}
```

## There's another one
Just not yet. I plan on implementing the possibility to define a custom mapping via configuration file.