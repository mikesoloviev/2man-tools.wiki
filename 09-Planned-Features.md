# Planned Features

Note: this is a work in progress and the descriptions below are incomplete.

***

### Module _basicmssql_

Purpose: MS SQL support.

* Install and reference MS SQL EF

```
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
ef dbcontext scaffold ...  Microsoft.EntityFrameworkCore.SqlServer ...
```

* In Startup.ConfigureServices use options.UseSqlServer

```
services.AddDbContext<DataStore>(options => options.UseSqlServer(Configuration.GetConnectionString("DataStore")));
```

* Use MS SQL Shell

```
sqlcmd -S localhost -U root -P mapleace -i migrate.sql
```

See: 
* [sqlcmd Utility](https://docs.microsoft.com/en-us/sql/tools/sqlcmd-utility?view=sql-server-2017)
* [sqlcmd - Use the utility](https://docs.microsoft.com/en-us/sql/relational-databases/scripting/sqlcmd-use-the-utility?view=sql-server-2017)
