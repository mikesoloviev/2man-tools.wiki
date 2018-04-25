# Cross-SQL

The purpose of **Cross-SQL** to enable cross-database platform programming, 
when the SQL code can be written using the uniform syntax and then transformed 
to the SQL syntax of the target database platform.

Then a database shell can be executed to run the SQL script on a target database.
This enables the database programming without need to learn how to use the
database management software. Also it simplifies complex database modifications
and data migrations in the middle of the development process.

In short -- it gives the ability to 'Database-First' Entity Framework approach 
without deep knowledge of database development.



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