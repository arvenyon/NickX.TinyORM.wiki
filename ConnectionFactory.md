The ```SqlConnectionFactory``` is responsible for creating ```SqlConnection```s and creating your database structures the way you defined it in your mapping.
If you'd want to plug onto an existing database without changing any of its structure you can set createDb to false.

> Make sure the user you defined in your connection string has necessary permissions to create databases if you have set createDb to true.

There are multiple ways to instantiate a new SqlConnectionFactory:
## Passing a fluent mapping
```c#
var connectionString = @"Server=myServer\myInstance;Database=myDatabase;User Id=myUser;Password=mySuperSecretPassword";
var mapping = OrmConfiguration.Mapping; // Normally, you'd want to outsource your mapping, since it can get pretty big.

var conFactory = new SqlConnectionFactory(sqlConnectionString: connectionString, mapping: mapping, createDb: true);
```

## Passing no mapping, indicating to use AnnotationMapping
```c#
var connectionString = new SqlConnectionStringBuilder(
    InitialCatalog = "myDatabase",
    DataSource = "myServer,1433",
    UserId = "myUser",
    Password = "mySuperSecretPassword").ConnectionString;

var conFactory = new SqlConnectionFactory(sqlConnectionString: connectionString, createDb: true);
var mapping = (AnnotationMapping)conFactory.Mapping;
```