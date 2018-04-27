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
for **Cross-SQL**  is a subset of MS SQL (aka Microsoft's flavor of SQL or Transact-SQL).
It also has an additional benefit of using SQL editing support of Visual Studio and other
related Microsoft software development tools.

### Current SQL platform support

* MS SQL: supported -- no SQL transform is needed
* MySQL: SQL transform supported as indicated below
* SQLite: SQL transform supported as indicated below
* Oracle: not supported (planned)

### Supported* and planned^ Cross-SQL transforms

| Cross-SQL / MS&nbsp;SQL* | MySQL*               | SQLite*         | Oracle^         |  
| ------------------------ | -------------------- | --------------- | --------------- |
| " (id quote)             | `                    | "               | "               |
| IDENTITY                 | AUTO_INCREMENT       | AUTOINCREMENT   | GENERATED ALWAYS AS IDENTITY |
| CREATE&nbsp;DATABASE     | CREATE&nbsp;DATABASE | N/A             | CREATE SCHEMA   |
| USE                      | USE                  | N/A             | SET SCHEMA      |
| DATETIME                 | DATETIME             | TEXT            | TIMESTAMP(3)    |
| BIT                      | BOOL                 | INTEGER         | NUMBER(1)       |
| INT                      | INT                  | INTEGER         | NUMBER(10)      |
| BIGINT                   | BIGINT               | INTEGER         | NUMBER(19)      |
| REAL                     | FLOAT                | NUMERIC         | BINARY_FLOAT    |
| FLOAT                    | DOUBLE               | NUMERIC         | BINARY_DOUBLE   |
| VARCHAR(MAX)             | LONGTEXT             | TEXT            | CLOB            |
| NVARCHAR(MAX)            | LONGTEXT             | TEXT            | NCLOB           |
| VARBINARY(MAX)           | LONGBLOB             | BLOB            | BLOB            |

### Cross-SQL statements and declarations supported on all platforms

**Structure**

* CREATE TABLE
* DROP TABLE
* PRIMARY KEY
* UNIQUE
* FOREIGN KEY ("column") REFERENCES "table"("column")

**Data types**

* VARCHAR(size)
* NVARCHAR(size)

### Requirements to identifiers

* Must be quoted by double quotes (")
* Must not have spaces
* If the target platform is MySQL then the names of databases and tables must be in lower case

Note: During the Entity Framework scaffolding the underscores in names 
are removed and the following letters capitalized. For example,
the **user_profile** table is mapped into the **UserProfile** class.

### IDENTITY specification

* To work correctly in MS SQL, MySQL, and SQLite it should be like this:
  - "Id" INT PRIMARY KEY IDENTITY
* NOT NULL generated automatically in MS SQL and MySQL, and should be NULL in SQLite
* order of keywords important for SQLite
* INTEGER must be used for SQLite (Cross-SQL transform does take care of this)

**_Examples: native SQL after transform_**

MS SQL
```SQL
CREATE TABLE "my_table" (
    "Id" INT PRIMARY KEY IDENTITY,
    "Name" VARCHAR(50) NULL
);
```

MySQL
```SQL
CREATE TABLE `my_table` (
    `Id` INT PRIMARY KEY AUTO_INCREMENT,
    `Name` VARCHAR(50) NULL
);
```

SQLite
```SQL
CREATE TABLE "my_table" (
    "Id" INTEGER PRIMARY KEY AUTOINCREMENT,
    "Name" VARCHAR(50) NULL
);
```

### Customization

The transformation tables are defined in `cross-sql.ini` file.
You can modify this file to change or create transforms.