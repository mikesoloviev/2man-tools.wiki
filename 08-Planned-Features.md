# Planned Features

### MS SQL Shell Support

Purpose: to enable MS SQL support via the SQL migration scripts.

Example:

`sqlcmd -S localhost -U root -P mapleace -i migrate.sql`

See: 
* [sqlcmd Utility](https://docs.microsoft.com/en-us/sql/tools/sqlcmd-utility?view=sql-server-2017)
* [sqlcmd - Use the utility](https://docs.microsoft.com/en-us/sql/relational-databases/scripting/sqlcmd-use-the-utility?view=sql-server-2017)

### ANSI SQL

Purpose: to enable cross-database platform programming.

The SQL can be written in ANSI SQL and then transformed to the SQL syntax of the target database platform.

Some derivation from ANSI is possible, for example, _IDENTITY_ is used instead of _GENERATED ALWAYS AS IDENTITY_.

**Transformation examples**

| ANSI           | MySQL          | MS SQL         | SQLite         | Oracle         |  
| -------------- | -------------- | -------------- | -------------- | -------------- |
| "              | `              | "              | "              | "              |
| IDENTITY       | AUTO_INCREMENT | IDENTITY       | AUTOINCREMENT  | GENERATED ALWAYS AS IDENTITY |