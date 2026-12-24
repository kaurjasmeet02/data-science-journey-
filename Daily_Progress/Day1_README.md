# Day 01: Introduction to Databases & SQL

Today marked the first day of my data analytics journey. I focused on understanding databases, the fundamentals of **SQL (Structured Query Language)**, core data types, command categories, and setting up my local environment.

---

## Core Concepts: Database vs. SQL vs. DBMS vs. Server
* **Database:** A structured container used to store and organize data.
* **SQL (Structured Query Language):** The language used to communicate with a database to retrieve, manage, and analyze data.
* **DBMS (Database Management System):** Software used to create, manage, and control access to databases.
* **Server:** The machine or environment where databases live and run.

---

## Why Learn SQL?
* Lets analysts communicate directly with data.
* High demand across data analytics and data science roles.
* Industry standard for working with structured data.

---

## Types of Databases
1. **Relational Database (SQL-based):** Stores data in structured tables with rows and columns. *(Focus area for my learning)*
2. **Key-Value Database (NoSQL):** Stores data as simple key-value pairs.
3. **Document Database (NoSQL):** Stores data in flexible document formats (such as JSON).
4. **Column-Based Database (NoSQL):** Stores data by columns rather than rows for fast analytical reads.
5. **Graph Database (NoSQL):** Stores data as nodes and relationships for connected data.

---

## Relational Database Structure
```text
Server
 └── Databases
      └── Schemas
           └── Tables (Rows & Columns)
```
## Common SQL Data Types
Every column uses a data type to define what values it can store:
* **Numeric:**
  * `INT` — Whole numbers (integers).
  * `DECIMAL` — Numbers with fractional/decimal precision.
* **Text (Strings):**
  * `CHAR` — Fixed-length character strings.
  * `VARCHAR` — Variable-length character strings.
* **Date & Time:**
  * `DATE` — Calendar dates.
  * `TIME` — Time-of-day values.

## Categories of SQL Commands
* **DDL (Data Definition Language):** Defines and modifies database and table structures (`CREATE`, `ALTER`, `DROP`).
* **DML (Data Manipulation Language):** Inserts, updates, and deletes data inside tables (`INSERT`, `UPDATE`, `DELETE`).
* **DQL (Data Query Language):** Queries and retrieves data from tables (`SELECT`).

## 🛠️ Practical Work & Environment Setup
* Installed **SQL Server 2022 Express Edition** (including SQL Server Profiler and core server components).
* Installed **SQL Server Management Studio (SSMS)** to manage the server and run queries.
* Created **2 new databases** on the local server to prepare for hands-on practice.

