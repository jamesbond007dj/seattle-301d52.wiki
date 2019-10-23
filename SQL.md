# SQL QUIZ
### 
* What does SQL stand for? Why does people use it?
 **Structured Query language**, is a language designed to allow both technical and non-technical users query, manipulate, and transform data from a relational database. And due to its simplicity, SQL databases provide safe and scalable storage for millions of websites and mobile applications. 
* What are  main popular SQL databases? **SQLite, MySQL, Postgres, Oracle and Microsoft SQL Server**
* What is same in all SQL databases and what may differ between SQL databases? **All Same is the language and additional features and storage types it supports may differ.**
* What does a relational database represent? **A relational database represents a collection of related (two-dimensional) tables. Each of the tables are similar to an Excel spreadsheet, with a fixed number of named columns (the attributes or properties of the table) and any number of rows of data.**
* What do we need to do to retrieve data from a SQL database?** We need to write SELECT statements, which are often colloquially referred to as queries. A query in itself is just a statement which declares what data we are looking for, where to find it in the database, and optionally, how to transform it before it is returned. It has a specific syntax.**
* What do we need to use in the query in order to filter certain results from being returned? **We need to use a WHERE clause in the query.**
* Which keyword are we using to discard rows that have a duplicate column value ?** DISTINCT**
* Why is Database normalization useful? **Because it minimizes duplicate data in any single table, and allows for data in the database to grow independently of each other.** 
* Which function does find the average numerical value in the specified column for all rows in the group? **AVG(column)**
# **Query order of execution**
1. FROM and JOINs
The FROM clause, and subsequent JOINs are first executed to determine the total working set of data that is being queried. This includes subqueries in this clause, and can cause temporary tables to be created under the hood containing all the columns and rows of the tables being joined.

2. WHERE
Once we have the total working set of data, the first-pass WHERE constraints are applied to the individual rows, and rows that do not satisfy the constraint are discarded. Each of the constraints can only access columns directly from the tables requested in the FROM clause. Aliases in the SELECT part of the query are not accessible in most databases since they may include expressions dependent on parts of the query that have not yet executed.

3. GROUP BY
The remaining rows after the WHERE constraints are applied are then grouped based on common values in the column specified in the GROUP BY clause. As a result of the grouping, there will only be as many rows as there are unique values in that column. Implicitly, this means that you should only need to use this when you have aggregate functions in your query.

4. HAVING
If the query has a GROUP BY clause, then the constraints in the HAVING clause are then applied to the grouped rows, discard the grouped rows that don't satisfy the constraint. Like the WHERE clause, aliases are also not accessible from this step in most databases.

5. SELECT
Any expressions in the SELECT part of the query are finally computed.

6. DISTINCT
Of the remaining rows, rows with duplicate values in the column marked as DISTINCT will be discarded.

7. ORDER BY
If an order is specified by the ORDER BY clause, the rows are then sorted by the specified data in either ascending or descending order. Since all the expressions in the SELECT part of the query have been computed, you can reference aliases in this clause.

8. LIMIT / OFFSET
Finally, the rows that fall outside the range specified by the LIMIT and OFFSET are discarded, leaving the final set of rows to be returned from the query.

All the SQL all the time:

SQL = Structured Query Language
A relational database represents a collection of related (two-dimensional) tables
An SQL query lets you interact with an existing database
To retrieve data from a SQL database write SELECT statements (aka queries)
A query is just a statement which declares what data we are looking for, where to find it, and how to transform it (optional)
If you want to retrieve all the columns of data from a table, you can use the asterisk (*)
In order to filter certain results from being returned, use a WHERE clause in the query
Complex clauses can be constructed by joining numerous AND or OR logical keywords
=, !=, < <=, >, >= (Standard numerical operators)
BETWEEN … AND … (Number is within range of two values (inclusive))
NOT BETWEEN … AND … (Number is not within range of two values (inclusive))
IN (…) (Number exists in a list)
NOT IN (…) (Number does not exist in a list)
SQL supports a number of useful operators to do things like case-insensitive string comparison and wildcard pattern matching
= (Case sensitive exact string comparison (notice the single equals))
!= or <> (Case sensitive exact string inequality comparison)
LIKE (Case insensitive exact string comparison)
NOT LIKE (Case insensitive exact string inequality comparison)
% (Used anywhere in a string to match a sequence of zero or more characters (only with LIKE or NOT LIKE))
_ (Used anywhere in a string to match a single character (only with LIKE or NOT LIKE))
IN (…) (String exists in a list)
NOT IN (…) (String does not exist in a list)
All strings must be quoted so that the query parser can distinguish words in the string from SQL keywords.
The DISTINCT keyword will blindly remove duplicate rows
When an ORDER BY clause is specified, each row is sorted alpha-numerically based on the specified column's value
LIMIT will reduce the number of rows to return
OFFSET will specify where to begin counting the number rows from
the database schema is what describes the structure of each table, and the datatypes that each column of the table can contain
When inserting data into a database, use an INSERT statement
To update existing data, use an UPDATE statement
 