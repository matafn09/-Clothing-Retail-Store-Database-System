Clothing Retail Store Database (Oracle SQL)

A relational database for a clothing store, with a menu-driven shell interface. It tracks items, sizes, employees, shifts, purchases and refunds. I built it with a team of 3 for a database systems course at Toronto Metropolitan University.

This is a course project, not a production system. The employees, items and sales are sample data.

What this project shows
Modelling a store's operations with entities and relationships
Enforcing data rules with primary keys, foreign keys, unique and check constraints
Answering business questions with SQL queries
Normalizing a schema to 3NF/BCNF, including with Bernstein's algorithm
Running database operations from a shell menu
Architecture
You (terminal)
      |
      v
+------------+        +----------+        +-----------------+
| Shell menu | -----> | SQL*Plus | -----> | Oracle Database |
+------------+        +----------+        +-----------------+
Schema (normalized design)

Normalized schema

Tech used

Oracle Database, SQL, SQL*Plus, Unix shell

Run it
Set up Oracle Database and SQL*Plus.
Clone this repo and open the folder in a terminal with bash (on Windows, Git Bash).
Set your own connection details in assignment5.sh. Don't commit your password.
Start the menu:
bash assignment5.sh
Create and fill the tables, then run the queries.
Screenshots
