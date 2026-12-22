👕 Clothing Retail Store Database System
Clothing retail store database built with Oracle SQL and a Unix shell menu. Tracks inventory, sizes, employees, shifts, purchases and refunds, with advanced sales and refund queries. Team project for a database systems course at TMU.
What is it?

A database that helps a clothing store keep track of its items, sizes, employees, shifts, purchases and refunds. You work with it through a menu in the terminal, and it can answer questions such as which clothes sell best or which have never been bought. I built it with a team of 3 for a database systems course at Toronto Metropolitan University.

Technologies Involved
Oracle Database and SQL: tables, constraints, sample data and queries
SQL*Plus: runs the SQL from the command line
Unix shell: the menu-driven interface
Features
Stores clothing items with their stock and size guide measurements
Records employee shifts, purchases and refunds
Protects data with primary keys, foreign keys and check constraints (for example, stock can't be negative)
Allows at most one refund per purchase
Includes five advanced queries:
Best-selling clothing
Employee sales performance
Never-purchased clothing
Refund analysis
Above-average purchases
Process
Design: we identified the entities and relationships and drew an ER diagram.
Build: we created the tables in Oracle, added sample data and wrote queries.
Interface: we added a shell menu to run database operations.
Normalize: we analyzed functional dependencies and redesigned the schema to 3NF/BCNF, including with Bernstein's algorithm.

Normalized schema

What I Learned

Turning real-world store activities into related tables
Using constraints to stop bad data from being saved
Writing queries that join and summarize data
Finding partial and transitive dependencies and removing them
Working on a shared project with a team

How It Can Be Improved

Ask for the database password once per session instead of for every query
Format the query output so each row fits on one line
Update stock automatically after a purchase or refund
Build a web interface instead of the terminal menu

Running the Project
Install Oracle Database Free and SQL*Plus.
Set your own connection details in assignment5.sh. Don't commit your password.
Run it from a terminal:
