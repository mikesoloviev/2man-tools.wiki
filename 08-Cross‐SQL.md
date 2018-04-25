# Cross-SQL

The purpose of **Cross-SQL** to enable cross-database platform programming, 
when the SQL code can be written using the uniform syntax and then transformed 
to the SQL syntax of the target database platform.

Then a database shell can be executed to run the SQL script on a target database.
This enables the database programming without need to learn how to use the
database management software. Also it simplifies complex database modifications
and data migrations in the middle of the development process.

In short -- it gives the ability to use 'Database-First' Entity Framework approach 
without deep knowledge of database development.

After analysis of ANSI SQL syntax and syntax of other relational database platforms 
of interest -- MySQL, MS SQL, Oracle, SQLite -- we concluded that the best candidate
for **Cross-SQL**  is a subset of MS SQL (short for Microsoft's flavor of SQL, aka Transact-SQL).
It also has an additional benefit of using SQL editing support of Visual Studio and other
related Microsoft software development tools.

### Current SQL platform support

* MS SQL: supported as no SQL transform is needed
* MySQL: SQL transform provided as indicated below
* SQLite: not supported
* Oracle: not supported

### Supported* and planned^ Cross-SQL transforms

| Cross-SQL       | MS SQL*         | MySQL*          | SQLite^         | Oracle^         |  
| --------------- | --------------- | --------------- | --------------- | --------------- |
| " (id quote)    | "               | `               | "               | "               |
| IDENTITY        | IDENTITY        | AUTO_INCREMENT  | AUTOINCREMENT   | GENERATED ALWAYS AS IDENTITY |
| CREATE DATABASE | CREATE DATABASE | CREATE DATABASE | N/A             | CREATE SCHEMA   |
| USE             | USE             | USE             | N/A             | SET SCHEMA      |
| DATETIME        | DATETIME        | DATETIME        | DATETIME        | TIMESTAMP(3)    |
| BIT             | BIT             | BOOL            | BOOLEAN         | NUMBER(1)       |
| INT             | INT             | INT             | INT             | NUMBER(10)      |
| BIGINT          | BIGINT          | BIGINT          | BIGINT          | NUMBER(19)      |
| REAL            | REAL            | FLOAT           | FLOAT           | BINARY_FLOAT    |
| FLOAT           | FLOAT           | DOUBLE          | DOUBLE          | BINARY_DOUBLE   |
| VARCHAR(MAX)    | VARCHAR(MAX)    | LONGTEXT        | CLOB            | CLOB            |
| NVARCHAR(MAX)   | NVARCHAR(MAX)   | LONGTEXT        | CLOB            | NCLOB           |
| VARBINARY(MAX)  | VARBINARY(MAX)  | LONGBLOB        | BLOB            | BLOB            |

### Cross-SQL statements and declarations supported on all platforms

**Structure**

CREATE TABLE, PRIMARY KEY, UNIQUE, FOREIGN KEY ("column") REFERENCES "table"("column")

**Data types**

VARCHAR(size), NVARCHAR(size)