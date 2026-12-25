
# SQL Queries – Learning and Practical Implementation

## 1. Introduction to SQL Queries

### Definition
An SQL query is a statement used to communicate with a database. It allows users to retrieve information by asking questions to the database.

### Key Points
- Used to retrieve data from databases.
- Helps access specific information.
- SELECT queries do not modify existing records.
- The database processes queries and returns results.

---

## 2. SELECT Statement

### Definition
The SELECT statement is used to retrieve data from a database table. It can retrieve all columns or specific columns.

### Syntax
```sql
SELECT column_name
FROM table_name;
```

```sql
SELECT * FROM table_name;
```

### Key Points
- Retrieves data from a table.
- `*` represents all columns.
- Can retrieve selected columns.

### Practical Implementation

<!-- Insert screenshot here -->

![SELECT](images/select.png)

---

## 3. FROM Clause

### Definition
The FROM clause specifies the table from which data is to be retrieved.

### Syntax
```sql
SELECT column_name
FROM table_name;
```

### Key Points
- Identifies the source table.
- Specifies where SQL retrieves data from.
- Used with SELECT.

### Practical Implementation

<!-- Insert screenshot here -->

![FROM](images/from.png)

---

## 4. WHERE Clause

### Definition
The WHERE clause filters records according to specified conditions and returns only matching records.

### Syntax
```sql
SELECT column_name
FROM table_name
WHERE condition;
```

### Key Points
- Filters individual records.
- Uses conditions.
- Supports comparison and logical operators.

### Practical Implementation

<!-- Insert screenshot here -->

![WHERE](images/where.png)

---

## 5. ORDER BY Clause

### Definition
The ORDER BY clause arranges retrieved records in ascending or descending order.

### Syntax
```sql
SELECT column_name
FROM table_name
ORDER BY column_name ASC|DESC;
```

### Key Points
- ASC means ascending order.
- DESC means descending order.
- ASC is the default sorting order.
- Sorts numerical and alphabetical data.

### Practical Implementation

<!-- Insert screenshot here -->

![ORDER BY](images/order-by.png)

---

## 6. Multiple Column ORDER BY

### Definition
Multiple-column sorting is used to arrange records based on two or more columns. The next column is used when values in the previous column are equal.

### Syntax
```sql
SELECT column1, column2
FROM table_name
ORDER BY column1 ASC, column2 DESC;
```

### Key Points
- Sorts records using multiple columns.
- First column has the highest priority.
- Each column can have a different sorting order.

### Practical Implementation

<!-- Insert screenshot here -->

![Multiple ORDER BY](images/multiple-order-by.png)

---

## 7. GROUP BY Clause

### Definition
The GROUP BY clause groups rows having the same values in specified columns. It is commonly used with aggregate functions.

### Syntax
```sql
SELECT column_name, aggregate_function(column_name)
FROM table_name
GROUP BY column_name;
```

### Common Aggregate Functions

| Function | Definition |
|---|---|
| COUNT() | Counts records |
| SUM() | Calculates the total |
| AVG() | Calculates the average |
| MIN() | Finds the minimum value |
| MAX() | Finds the maximum value |

### Key Points
- Groups similar records.
- Commonly used with aggregate functions.
- Helps analyse grouped data.

### Practical Implementation

<!-- Insert screenshot here -->

![GROUP BY](images/group-by.png)

---

## 8. HAVING Clause

### Definition
The HAVING clause filters grouped records based on specified conditions. It is generally used with GROUP BY.

### Syntax
```sql
SELECT column_name, aggregate_function(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

### Key Points
- Filters groups of records.
- Commonly used with aggregate functions.
- Applied after GROUP BY.

### Difference Between WHERE and HAVING

| WHERE | HAVING |
|---|---|
| Filters individual rows. | Filters groups. |
| Applied before GROUP BY. | Applied after GROUP BY. |
| Cannot directly use aggregate functions in its condition. | Can use aggregate functions. |

### Practical Implementation

<!-- Insert screenshot here -->

![HAVING](images/having.png)

---

## 9. DISTINCT Keyword

### Definition
The DISTINCT keyword eliminates duplicate rows from the query result and displays only unique values.

### Syntax
```sql
SELECT DISTINCT column_name
FROM table_name;
```

### Key Points
- Removes duplicate results.
- Displays unique values.
- Can be used with multiple columns.
- Does not delete records from the original table.

### Practical Implementation

<!-- Insert screenshot here -->

![DISTINCT](images/distinct.png)

---

## 10. TOP Clause

### Definition
The TOP clause limits the number or percentage of records returned by a SELECT statement. It is supported in Microsoft SQL Server.

### Syntax
```sql
SELECT TOP (number) column_name
FROM table_name;
```

### Key Points
- Limits the returned records.
- Can retrieve a specific number of rows.
- Supports percentage-based selection.
- Can be combined with ORDER BY.

### Practical Implementation

<!-- Insert screenshot here -->

![TOP](images/top.png)

---

## 11. JOIN Clause

### Definition
The JOIN clause combines records from two or more tables using related columns.

### Syntax
```sql
SELECT columns
FROM table1
JOIN table2
ON table1.common_column = table2.common_column;
```

### Types of JOIN

**1. INNER JOIN:** Returns matching records from both tables.

**2. LEFT JOIN:** Returns all records from the left table and matching records from the right table.

**3. RIGHT JOIN:** Returns all records from the right table and matching records from the left table.

**4. FULL OUTER JOIN:** Returns matching and non-matching records from both tables.

### Key Points
- Combines information from multiple tables.
- Uses related columns.
- Helps retrieve connected information.

### Practical Implementation

<!-- Insert screenshot here -->

![JOIN](images/join.png)

---

## 12. SQL Query Writing Order

The general order in which SQL clauses are written:

```sql
SELECT
FROM
WHERE
GROUP BY
HAVING
ORDER BY;
```

---

## 13. SQL Logical Execution Order

SQL logically processes query clauses in the following order:

| Order | Clause | Purpose |
|---|---|---|
| 1 | FROM | Identifies the source table |
| 2 | WHERE | Filters individual records |
| 3 | GROUP BY | Groups similar records |
| 4 | HAVING | Filters groups |
| 5 | SELECT | Selects required columns |
| 6 | DISTINCT | Removes duplicate results |
| 7 | ORDER BY | Sorts the result |
| 8 | TOP | Limits returned rows in SQL Server |

---
