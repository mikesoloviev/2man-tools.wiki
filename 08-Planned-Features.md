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

***

### Cross-SQL

Purpose: to enable cross-database platform programming 
using either ANSI SQL syntax or the most common syntax 
in the relational database platforms of interest:
MySQL, MS SQL, Oracle, SQLite.

The SQL can be written in Cross-SQL and then transformed 
to the SQL syntax of the target database platform.

We use 'Database-First' approach when interact with databases
via Entity Framework -- combined with using the database
shells to modify databases.

That is why our main focus is the SQL statements related to creation 
and modification of databases and tables as well as to seeding and 
migration of data.

So far it seems that the most likely candidate for Cross-SQL
is a subset of MS SQL.

**Transformation examples**

| Cross-SQL       | MS SQL          | MySQL           | SQLite          | Oracle          |  
| --------------- | --------------- | --------------- | --------------- | --------------- |
| "               | "               | `               | "               | "               |
| IDENTITY        | IDENTITY        | AUTO_INCREMENT  | AUTOINCREMENT   | GENERATED ALWAYS AS IDENTITY |
| CREATE DATABASE | CREATE DATABASE | CREATE DATABASE | N/A             | CREATE SCHEMA   |
| USE             | USE             | USE             | N/A             | SET SCHEMA      |

**Statements and declarations supported on all platforms**

CREATE TABLE, PRIMARY KEY, VARCHAR(size)