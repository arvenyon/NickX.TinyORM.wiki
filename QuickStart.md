## Get SQL Connection String
```c#
var builder = new SqlConnectionStringBuilder()
{
    InitialCatalog = "MyDatabase",
    DataSource = "MyServer,1433",
    UserID = "MySuperUser",
    Password = "MySuperSecretPassword"
};
```

## Pick your preferred way of mapping
### FluentMapping
```c#
var mapping = new FluentMapping()
    .MapTable<Foo>("tblFoos")
		.MapColumn(c => c.Id, allowsNull: false, length: default, DefaultValues.AutoIncrement)
		.MapColumn(c => c.Firstname, "AnotherNameForYourColumn")
		.MapColumn(c => c.DateCreate, allowsNull: false, length: default, DefaultValues.Timestamp)
		.SetPrimaryKey(c => c.Id)
		.PackUp()
	.MapTable<Bar>()
		.MapColumn(c => c.Id, allowsNull: false, length: default, DefaultValues.AutoIncrement)
		.MapColumn(c => c.FooId, allowsNull: false, length: default, DefaultValues.None);
		.SetPrimaryKey(c => c.Id)
		.AddForeignKey<Foo>(b => b.FooId, f => f.Id)
		.PackUp();
```
### AnnotationMapping
In this case, you'd need to populate your Models (POCOs) with attributes.
> Just a heads up: The used ColumnAttribute, TableAttribute, ForeignKeyAttribute & PrimaryKeyAttribute
> are the ones provided in ```NickX.TinyORM.Mapping.Attributes``` and **NOT** the ones in ```System.ComponentModel.DataAnnotations```.

#### Populate Models with Attributes
```c#
[Table("tblFoos")]
public class Foo
{
    [PrimaryKey, Column(columnName: nameof(Id), allowsNull: false, defaultValues: DefaultValues.AutoIncrement)]
    public int Id { get; set; }

    [Column("foo_name")]
    public string Name { get; set; }
}

public class Bar
{
    [PrimaryKey, Column(columnName: nameof(Id), allowsNull: false, defaultValues: DefaultValues.AutoIncrement)]
    public int Id { get; set; }

    [Column(columnName: nameof(DateCreate), allowsNull: true, defaultValues: DefaultValues.Timestamp)]
    public DateTime DateCreate { get; set; }

    [ForeignKey(typeof(Foo), nameof(Foo.Id))]
    public int FooId { get; set; }
}
```
> Just a heads up: All annotations are optional with the exception of PrimaryKeyAttribute. Each class you want to register **MUST** have a PrimaryKeyAttribute set!

#### Register Models
```c#
var conFactory = new SqlConnectionFactory(sqlConnectionString: conString, createDb: true);
var mapping = (AnnotationMapping)conFactory.Mapping;
mapping.RegisterType<CompanyModel>();
mapping.RegisterType<PersonModel>();

// OR ALL
mapping.RegisterTypes(typeof(CompanyModel), typeof(PersonModel));
```
Note that we've pulled the mapping from the SqlConnectionFactory. This only applies when using AnnotationMapping which is set by instantiating the SqlConnectionFactory without the mapping parameter.

> Make sure you register your types in the correct order regarding your foreign keys. Will throw an ```InvalidOperationException``` if any type referenced in a foreign key is not (yet) mapped.

## Initialize ConnectionFactory
```c#
// Using Fluent Mapping
var conFactory = new SqlConnectionFactory(sqlConnectionString: connectionString, mapping: fluentMapping, createDb: true);

// Using Annotation Mapping
var conFactory = new SqlConnectionFactory(sqlConnectionString: connectionString, createDb: false);
((AnnotationMapping)conFactory.Mapping).RegisterTypes(typeof(Foo), typeof(Bar));
```

## Initialize Repositories
```c#
// grab repository
var foos = new SqlRepository<Foo>(conFactory);

// start manipulating data
var newFoo = new Foo()
{
	Firstname = "Biggus",
	Lastname = "Dickus"
};
int insertedKey = (int)foos.Insert(newFoo);
```