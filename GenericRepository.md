TinyORM provides a simple but effective repository layer in form of generic repositories containing basic CRUD operations.

## Getting a repository
Each model that has been mapped in your mapping will be able to be used with a repository.
So the type has either to be mapped in your fluent mapping...
```c#
var mapping = new FluentMapping()
    .MapTable<Foo>("tblFoos")
    // ...
```
or through Attributes
```c#
((AnnotationMapping)conFactory.Mapping).RegisterType<Foo>();
```

To get a repository, simply pass the connection factory:

```c#
var fooRepository = new SqlRepository<Foo>(conFactory);
```