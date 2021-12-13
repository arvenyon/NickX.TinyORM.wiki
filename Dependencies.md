The solution currently has 4 dependencies.

## FastMember
**Compatibility:** Version 1.5.0 or higher\
**Project:** [GitHub | FastMember](https://github.com/mgravell/fast-member)\
**Package:** [Nuget | FastMember](https://www.nuget.org/packages/FastMember/)\
**Reason for implementation:**\
FastMember is used for simple mapping between a DataRow gotten through select operations on the database and the object you'll get in return.\

## System.Data.SqlClient
**Compatibility:** Version 4.8.3 or higher\
**Project:** [GitHub | System.Data.SqlClient](https://github.com/dotnet/SqlClient)\
**Package:** [Nuget | System.Data.SqlClient](https://www.nuget.org/packages/System.Data.SqlClient/)\
**Reason for implementation:**\
System.Data.SqlClient is used for all database interaction, be it select, update, delete, database structure creation and so on.

## System.Linq.Expressions
**Compatibility:** Version 4.3.0 or higher\
**Project:** [GitHub | System.Linq.Expressions](https://github.com/dotnet/runtime/tree/main/src/libraries/System.Linq.Expressions)\
**Package:** [Nuget | System.Linq.Expressions](https://www.nuget.org/packages/System.Linq.Expressions/)\
**Reason for implementation:**
System.Linq.Expressions is used for your convenience. It is used for your mapping between properties & database columns.

## Humanizer
**Compatibility:** Version 2.13.14 or higher\
**Project:** [GitHub | Humanizer](https://github.com/Humanizr/Humanizer)\
**Package:** [Nuget | Humanizer](https://www.nuget.org/packages/Humanizer/)\
**Reason for implementation:**\
Humanizer is used for generating the sql table name if no custom name is specified. By default, the ORM pluralizes the model name for table name.