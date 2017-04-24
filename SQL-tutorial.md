# SQL Tutorial

## STATEMENTS

### Overview

*     SELECT - extracts data from a database
*     UPDATE - updates data in a database
*     DELETE - deletes data from a database
*     INSERT INTO - inserts new data into a database
*     CREATE DATABASE - creates a new database
*     ALTER DATABASE - modifies a database
*     CREATE TABLE - creates a new table
*     ALTER TABLE - modifies a table
*     DROP TABLE - deletes a table
*     CREATE INDEX - creates an index (search key)
*     DROP INDEX - deletes an index

### SELECT  

Return Columns from a table

`SELECT *
FROM table_name;`

`SELECT column1, column2, ...
FROM table_name;`

Return distinct (different) values from a table

`SELECT DISTINCT column1, column2, ...`
`FROM table_name; `

Return the number of different (distinct) Country

`SELECT COUNT(DISTINCT Country) FROM Customers; `

Since the above doesn't work for firefox and IE, a workaround is:

`SELECT Count(*) AS DistinctCountries
FROM (SELECT DISTINCT Country FROM Customers);`

### WHERE

WHERE is used to filter records which respects a condition 

`SELECT column1, column2, ...`COUNT() Syntax

FROM table_name
WHERE condition;`

Example

`SELECT * FROM Customers
WHERE Country='Mexico';`

`SELECT * FROM Customers
WHERE CustomerID=1;`

In general, is good to remember that text has to be inserted in quotes, numbers not. 

Operators in condition  

* `=` 	Equal
* `<>` 	Not equal. Note: In some versions of SQL this operator may be written as !=
* `>` 	Greater than
* `<` 	Less than
* `>=` 	Greater than or equal
* `<=` 	Less than or equal
* `BETWEEN` 	Between an inclusive range
* `LIKE` 	Search for a pattern
* `IN` 	To specify multiple possible values for a column

Operators can be combined: 

`SELECT * FROM Customers
WHERE Country='Germany' AND (City='Berlin' OR City='München');`

### ORDER BY
The ORDER BY keyword is used to sort the result-set in ascending or descending order.

`SELECT column1, column2, ...
FROM table_name
ORDER BY column1, column2, ... ASC|DESC;` (Default is ASC) 
`COUNT() Syntax

### INSERT INTO

INSERT INTO statement is used to insert new records in a table.

`INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);`

If you are adding values for all the columns of the table, you do not need to specify the column names in the SQL query. However, make sure the order of the values is in the same order as the columns in the table

`INSERT INTO table_name
VALUES (value1, value2, value3, ...);`

### NULL Values

A field with a NULL value is a field with no value.
If a field in a table is optional, it is possible to insert a new record or update a record without adding a value to this field.

To Test for NULL Values:

`SELECT column_names
FROM table_name
WHERE column_name IS NULL;`

`SELECT column_names
FROM table_name
WHERE column_name IS NOT NULL;`


### UPDATE

The UPDATE statement is used to modify the existing records in a table.

`UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;`

If you omit the WHERE clause, all records in the table will be updated!

Update multiple records:

`UPDATE Customers
SET ContactName='Juan'
WHERE Country='Mexico';`

### DELETE

The DELETE statement is used to delete existing records in a table.

`DELETE FROM table_name
WHERE condition;`

Delete all records

`DELETE FROM table_name;`


INSERT INTO - inserts new data into a database

CREATE DATABASE - creates a new database

ALTER DATABASE - modifies a database

CREATE TABLE - creates a new table


or`COUNT() Syntax


`DELETE * FROM table_name;`

### TOP, LIMIT or ROWNUM Clause

The SELECT TOP clause is useful on large tables with thousands of records. Returning a large number of records can impact on performance.
Not all database systems support the SELECT TOP clause. MySQL supports the LIMIT clause to select a limited number of records, while Oracle uses ROWNUM.

SQL Server / MS Access Syntax:

`SELECT TOP number|percent column_name(s)
FROM table_name
WHERE condition;`

EXAMPLE:

`SELECT TOP 3 * FROM Customers;`

`SELECT TOP 50 PERCENT * FROM Customers;`

`SELECT TOP 3 * FROM Customers
WHERE Country='Germany';`

MySQL Syntax:

`SELECT column_name(s)
FROM table_name
WHERE condition
LIMIT number;`

EXAMPLE:

`SELECT * FROM Customers
LIMIT 3;`

`SELECT * FROM Customers
WHERE Country='Germany'
LIMIT 3;`

Oracle Syntax:

`SELECT column_name(s)
FROM table_name
WHERE ROWNUM <= number;`

EXAMPLE:

`SELECT * FROM Customers
WHERE ROWNUM <= 3;`

`SELECT * FROM Customers
WHERE Country='Germany' AND ROWNUM <= 3;`

### SQL MIN() and MAX() Functions

The MIN() function returns the smallest value of the selected column.

The MAX() function returns the largest value of the selected column.

MIN() Syntax

`SELECT MIN(column_name)
FROM table_name
WHERE condition;`

MAX() Syntax

`SELECT MAX(column_name)
FROM table_name
WHERE condition;`

SQL COUNT(), AVG() and SUM() Functions

The COUNT() function returns the number of rows that matches a specified criteria.

`SELECT COUNT(column_name)  
FROM table_name  
WHERE condition;`  

The AVG() function returns the average value of a numeric column.


`SELECT AVG(column_name)  
FROM table_name  
WHERE condition;`  

The SUM() function returns the total sum of a numeric column.


`SELECT SUM(column_name)  
FROM table_name  
WHERE condition;`  

### SQL LIKE Operator

The LIKE operator is used in a WHERE clause to search for a specified pattern in a column.

There are two wildcards used in conjunction with the LIKE operator:

   % - The percent sign represents zero, one, or multiple characters  
   _ - The underscore represents a single character  ( MS Access uses a question mark (?) instead of the underscore (_).)

`SELECT column1, column2, ...
FROM table_name
WHERE columnn (NOT) LIKE pattern;`

LIKE Operator	                Description  
WHERE CustomerName LIKE 'a%'	Finds any values that starts with "a"  
WHERE CustomerName LIKE '%a'	Finds any values that ends with "a"  
WHERE CustomerName LIKE '%or%'	Finds any values that have "or" in any position  
WHERE CustomerName LIKE '_r%'	Finds any values that have "r" in the second position  
WHERE CustomerName LIKE 'a_%_%'	Finds any values that starts with "a" and are at least 3 characters in length  
WHERE ContactName LIKE 'a%o'	Finds any values that starts with "a" and ends with "o"  

Examples

`SELECT * FROM Customers
WHERE City LIKE 'ber%';`

`SELECT * FROM Customers
WHERE City LIKE '_erlin';`

In MS Access and SQL Server you can also use:

[charlist] - Defines sets and ranges of characters to match
[^charlist] or [!charlist] - Defines sets and ranges of characters NOT to match

EXAMPLES

The following SQL statement selects all customers with a City starting with "b", "s", or "p":

`SELECT * FROM Customers
WHERE City LIKE '[bsp]%';`

The following SQL statement selects all customers with a City starting with "a", "b", or "c":

`SELECT * FROM Customers
WHERE City LIKE '[a-c]%';`

### IN Operator

IN Operator allows to specify multiple values in a WHERE clause.

The IN operator is a shorthand for multiple OR conditions.

SYNTAX

`SELECT column_name(s)
FROM table_name
WHERE column_name IN (value1, value2, ...);`

or:

`SELECT column_name(s)
FROM table_name
WHERE column_name IN (SELECT STATEMENT);`

EXAMPLE

The following SQL statement selects all customers that are from the same countries as the suppliers:

`SELECT * FROM Customers
WHERE Country IN (SELECT Country FROM Suppliers);`

BETWEEN Operator

The BETWEEN operator selects values within a given range. The values can be numbers, text, or dates.

The BETWEEN operator is inclusive: begin and end values are included. 

`SELECT column_name(s)
FROM table_name
WHERE column_name BETWEEN value1 AND value2;`

### Aliases

SQL aliases are used to give a table, or a column in a table, a temporary name.  
Aliases are often used to make column names more readable.  
An alias only exists for the duration of the query.  
It requires double quotation marks or square brackets if the alias name contains spaces:

Alias Column Syntax

`SELECT column_name AS alias_name
FROM table_name;`

Alias Table Syntax

`SELECT column_name(s)
FROM table_name AS alias_name;`

Alias for columns EXAMPLE

The following SQL statement creates an alias named "Address" that combine four columns (Address, PostalCode, City and Country):

`SELECT CustomerName, Address + ', ' + PostalCode + ' ' + City + ', ' + Country AS Address
FROM Customers;`

Note: To get the SQL statement above to work in MySQL use the following:

`SELECT CustomerName, CONCAT(Address,', ',PostalCode,', ',City,', ',Country) AS Address
FROM Customers;`

Alias for tables example

The following SQL statement selects all the orders from the customer with CustomerID=4 (Around the Horn). We use the "Customers" and "Orders" tables, and give them the table aliases of "c" and "o" respectively (Here we use aliases to make the SQL shorter):

`SELECT o.OrderID, o.OrderDate, c.CustomerName
FROM Customers AS c, Orders AS o
WHERE c.CustomerName="Around the Horn" AND c.CustomerID=o.CustomerID;`


### JOIN

A JOIN clause is used to combine rows from two or more tables, based on a related column between them.

Example

`SELECT Orders.OrderID, Customers.CustomerName, Orders.OrderDate
FROM Orders
INNER JOIN Customers ON Orders.CustomerID=Customers.CustomerID;`

Different Types of SQL JOINs

Here are the different types of the JOINs in SQL:

(INNER) JOIN: Returns records that have matching values in both tables   
LEFT (OUTER) JOIN: Return all records from the left table, and the matched records from the right table    
RIGHT (OUTER) JOIN: Return all records from the right table, and the matched records from the left table     
FULL (OUTER) JOIN: Return all records when there is a match in either left or right table    

### UNION Operator

The UNION operator is used to combine the result-set of two or more SELECT statements.

* Each SELECT statement within UNION must have the same number of columns
* The columns must also have similar data types
* The columns in each SELECT statement must also be in the same order

UNION Syntax

`SELECT column_name(s) FROM table1
UNION
SELECT column_name(s) FROM table2;`

UNION ALL Syntax

The UNION operator selects only distinct values by default. To allow duplicate values, use UNION ALL:

`SELECT column_name(s) FROM table1
UNION ALL
SELECT column_name(s) FROM table2;`

Note: The column names in the result-set are usually equal to the column names in the first SELECT statement in the UNION.

### GROUP BY Statement

The GROUP BY statement is often used with aggregate functions (COUNT, MAX, MIN, SUM, AVG) to group the result-set by one or more columns.

`GROUP BY Syntax
SELECT column_name(s)
FROM table_name
WHERE condition
GROUP BY column_name(s)
ORDER BY column_name(s);`

### SQL HAVING Clause

The HAVING clause was added to SQL because the WHERE keyword could not be used with aggregate functions.

HAVING Syntax  

`SELECT column_name(s)
FROM table_name
WHERE condition
GROUP BY column_name(s)
HAVING condition
ORDER BY column_name(s);`

### EXISTS Operator

The SQL EXISTS Operator
The EXISTS operator is used to test for the existence of any record in a subquery.

The EXISTS operator returns true if the subquery returns one or more records.

`EXISTS Syntax
SELECT column_name(s)
FROM table_name
WHERE EXISTS
(SELECT column_name FROM table_name WHERE condition);`

### ANY and ALL Operators

The SQL ANY and ALL Operators
The ANY and ALL operators are used with a WHERE or HAVING clause.
The ANY operator returns true if any of the subquery values meet the condition.
The ALL operator returns true if all of the subquery values meet the condition.

ANY Syntax

`SELECT column_name(s)
FROM table_name
WHERE column_name operator ANY
(SELECT column_name FROM table_name WHERE condition);`

ALL Syntax

`SELECT column_name(s)
FROM table_name
WHERE column_name operator ALL
(SELECT column_name FROM table_name WHERE condition);`