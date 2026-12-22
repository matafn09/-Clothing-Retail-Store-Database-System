# Clothing Retail Store Database (Oracle SQL)

A relational database for a clothing store, with a menu-driven shell interface. It tracks items, sizes, employees, shifts, purchases and refunds. I built it with a team of 3 for a database systems course at Toronto Metropolitan University.

This is a course project, not a production system. The employees, items and sales are sample data.

## What this project shows

* Modelling a store's operations with entities and relationships
* Enforcing data rules with primary keys, foreign keys, unique and check constraints
* Answering business questions with SQL queries
* Normalizing a schema to 3NF/BCNF, including with Bernstein's algorithm
* Running database operations from a shell menu

## Architecture

```
You (terminal)
      |
      v
+------------+        +----------+        +-----------------+
| Shell menu | -----> | SQL*Plus | -----> | Oracle Database |
+------------+        +----------+        +-----------------+
```

## Schema (normalized design)

![Normalized schema](er-diagram.png)

## Tech used

Oracle Database, SQL, SQL*Plus, Unix shell

## Run it

1. Set up Oracle Database and SQL*Plus.
2. Clone this repo and open the folder in a terminal with bash (on Windows, Git Bash).
3. Set your own connection details in `assignment5.sh`. Don't commit your password.
4. Start the menu:

```
bash assignment5.sh
```

5. Create and fill the tables, then run the queries.

## Sample results

**Best-selling clothing (top 3)**

| Item | Units sold | Revenue |
|---|--:|--:|
| Classic Crew Tee | 4 | 79.96 |
| Graphic Print Tee | 3 | 74.97 |
| V-Neck Tee | 2 | 43.98 |

**Employee sales performance (top 3)**

| Employee | Sales | Revenue |
|---|--:|--:|
| Daniel Kim | 3 | 264.95 |
| Priya Patel | 3 | 144.96 |
| Marcus Lee | 2 | 139.95 |

**Refunds by style**

| Style | Refunds | Total refunded |
|---|--:|--:|
| Formal | 1 | 79.99 |
| Denim | 1 | 59.99 |
| Casual | 1 | 39.98 |
| Streetwear | 1 | 24.99 |

**Never purchased:** Relaxed Fit Jeans, Basic Tank Top

## What I learned

* How related tables represent real store activity
* How constraints stop bad data from being saved
* How to join and summarize data to answer questions
* How to find and remove partial and transitive dependencies
