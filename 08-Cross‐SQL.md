# Cross-SQL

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
| " (id quote)    | "               | `               | "               | "               |
| IDENTITY        | IDENTITY        | AUTO_INCREMENT  | AUTOINCREMENT   | GENERATED ALWAYS AS IDENTITY |
| CREATE DATABASE | CREATE DATABASE | CREATE DATABASE | N/A             | CREATE SCHEMA   |
| USE             | USE             | USE             | N/A             | SET SCHEMA      |

**Statements and declarations supported on all platforms**

CREATE TABLE, PRIMARY KEY, VARCHAR(size)