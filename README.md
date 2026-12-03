# Query Data – SQL Assignment

## Overview

This assignment demonstrates how to create a relational database and query employee data using MySQL. It covers filtering, sorting, joins, aggregate functions, grouping, aliases, NULL values and updating records.

**Tools:** MySQL, MySQL Workbench  
**Database:** `assignment_2`

## Database setup

| Table | Purpose | Initial records |
| --- | --- | ---: |
| `departments` | Stores department IDs and names | 13 |
| `location` | Stores location IDs and city names | 4 |
| `employees` | Stores employee details, department, location and salary | 30 |

The `employees` table references `departments` through `department_id` and `location` through `location_id`.

### Setup commands and their purpose

| Command / keyword | Purpose |
| --- | --- |
| `CREATE DATABASE` | Creates the assignment database. |
| `USE` | Selects the database to work with. |
| `CREATE TABLE` | Creates a table with specified columns and data types. |
| `PRIMARY KEY` | Uniquely identifies each record. |
| `FOREIGN KEY ... REFERENCES` | Maintains relationships between tables and enforces referential integrity. |
| `ALTER TABLE ... RENAME COLUMN` | Corrects `deparment_name` to `department_name`. |
| `AUTO_INCREMENT` | Automatically generates location IDs. |
| `INSERT INTO ... VALUES` | Inserts records into the tables. |
| `INT` | Stores whole numbers. |
| `VARCHAR` | Stores variable-length text. |
| `ENUM('M','F')` | Defines the permitted gender labels. |
| `DATE` | Stores dates. |
| `NUMERIC(8,2)` | Stores exact decimal salary values with eight total digits and two decimal places. |
| `NULL` | Represents a missing or unknown value. |

**Setup execution order:** Create database → Select database → Create departments → Rename department column → Insert departments → Create location → Insert locations → Create employees → Insert employees.

## SQL logical execution order

The logical processing order of a typical `SELECT` query is:

`FROM / JOIN / ON` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY` → `LIMIT`

Only clauses present in a query are included in its execution order below. This is the conceptual processing order, not necessarily the physical order chosen by the MySQL optimizer.

## Assignment questions and solutions

### 1. Find employees sorted by department ID in ascending order and salary in descending order

```sql
SELECT e.employee_id, e.employee_name, d.department_id, d.department_name
FROM employees e
INNER JOIN departments d ON e.department_id = d.department_id
ORDER BY d.department_id ASC, e.salary DESC;
```

**Purpose of commands**

- `FROM employees e`: Uses employees as the source table; `e` is its alias.
- `INNER JOIN departments d`: Combines matching employee and department records; `d` is the department alias.
- `ON`: Matches records using `department_id`.
- `SELECT`: Retrieves employee IDs, employee names, department IDs and department names.
- `ORDER BY`: Sorts the result by department ID first and salary within each department.
- `ASC`: Sorts department IDs from lowest to highest.
- `DESC`: Sorts salaries from highest to lowest.

**Logical execution order:** `FROM` → `INNER JOIN / ON` → `SELECT` → `ORDER BY`.

### 2. Display the first 5 employees hired in the year 2018

```sql
SELECT employee_name, employee_id
FROM employees
WHERE hire_date BETWEEN '2018-01-01' AND '2018-12-31'
ORDER BY hire_date ASC
LIMIT 5;
```

**Purpose of commands**

- `FROM`: Reads the employees table.
- `WHERE`: Filters employees by hire date.
- `BETWEEN ... AND`: Includes dates within the specified range, including both endpoints.
- `SELECT`: Retrieves employee names and IDs.
- `ORDER BY ... ASC`: Places the earliest hire dates first.
- `LIMIT 5`: Returns only the first five matching rows.

**Logical execution order:** `FROM` → `WHERE` → `SELECT` → `ORDER BY` → `LIMIT`.

### 3. List the maximum salary for each location

```sql
SELECT l.location, MAX(e.salary)
FROM employees e
INNER JOIN location l ON e.location_id = l.location_id
GROUP BY l.location_id;
```

**Purpose of commands**

- `FROM`: Reads employee records.
- `INNER JOIN ... ON`: Matches employees to locations using `location_id`.
- `GROUP BY`: Groups employees according to their location ID.
- `MAX()`: Calculates the highest salary in each group.
- `SELECT`: Displays the location name and maximum salary.

**Logical execution order:** `FROM` → `INNER JOIN / ON` → `GROUP BY` (calculate `MAX`) → `SELECT`.

### 4. Calculate the average salary for each designation containing the word 'Analyst'

```sql
SELECT designation, AVG(salary) AS Average_Salary
FROM employees
WHERE designation LIKE '%Analyst%'
GROUP BY designation;
```

**Purpose of commands**

- `FROM`: Reads employee records.
- `WHERE`: Filters records before grouping.
- `LIKE`: Performs pattern matching on designations.
- `%`: Matches zero or more characters before or after `Analyst`.
- `GROUP BY`: Creates a separate group for each matching designation.
- `AVG()`: Calculates the average salary of each group, ignoring NULL salaries.
- `AS`: Gives the calculated column the alias `Average_Salary`.
- `SELECT`: Displays each matching designation and its average salary.

**Logical execution order:** `FROM` → `WHERE / LIKE` → `GROUP BY` (calculate `AVG`) → `SELECT / AS`.

### 5. Find departments with less than 3 employees

```sql
SELECT d.department_id, d.department_name
FROM departments d
LEFT JOIN employees e ON d.department_id = e.department_id
GROUP BY d.department_id
HAVING COUNT(DISTINCT e.employee_id) < 3;
```

**Purpose of commands**

- `FROM`: Uses departments as the source table.
- `LEFT JOIN ... ON`: Includes all departments, even those without matching employees.
- `GROUP BY`: Groups records by department ID.
- `COUNT(DISTINCT e.employee_id)`: Counts unique, non-NULL employee IDs in each department.
- `HAVING`: Filters the grouped results.
- `< 3`: Retains departments with zero, one or two employees.
- `SELECT`: Displays the qualifying department IDs and names.

**Logical execution order:** `FROM` → `LEFT JOIN / ON` → `GROUP BY` (calculate `COUNT`) → `HAVING` → `SELECT`.

### 6. Find locations with female employees whose average age is below 30

```sql
SELECT l.location_id, l.location
FROM location l
INNER JOIN employees e ON l.location_id = e.location_id
WHERE e.gender = 'F'
GROUP BY l.location_id, l.location
HAVING AVG(age) < 30;
```

**Purpose of commands**

- `FROM`: Uses location as the source table.
- `INNER JOIN ... ON`: Matches locations with their employees.
- `WHERE`: Retains only female employees before grouping.
- `=`: Tests whether gender equals `'F'`.
- `GROUP BY`: Groups the filtered employees by location. The `l.` prefix avoids ambiguity because both joined tables contain `location_id`.
- `AVG()`: Calculates the average age of female employees in each location.
- `HAVING`: Retains groups whose average age is below 30.
- `SELECT`: Displays the qualifying location IDs and names.

**Logical execution order:** `FROM` → `INNER JOIN / ON` → `WHERE` → `GROUP BY` (calculate `AVG`) → `HAVING` → `SELECT`.

### 7. List employee names, designations and department names where employees are assigned to a department

```sql
SELECT e.employee_name, e.designation, d.department_name
FROM employees e
INNER JOIN departments d ON e.department_id = d.department_id;
```

**Purpose of commands**

- `FROM`: Reads employee records.
- `INNER JOIN`: Includes only employees with matching departments.
- `ON`: Defines the matching department ID condition.
- `SELECT`: Retrieves employee names, designations and department names.

**Logical execution order:** `FROM` → `INNER JOIN / ON` → `SELECT`.

### 8. List all departments with the total number of employees, including departments with no employees

```sql
SELECT d.department_id, d.department_name, COUNT(DISTINCT employee_id)
FROM departments d
LEFT JOIN employees e ON d.department_id = e.department_id
GROUP BY d.department_id;
```

**Purpose of commands**

- `FROM`: Uses departments as the source table.
- `LEFT JOIN ... ON`: Preserves every department even if it has no employees.
- `GROUP BY`: Groups records by department ID.
- `COUNT(DISTINCT employee_id)`: Counts unique non-NULL employee IDs, returning zero for empty departments.
- `SELECT`: Displays department IDs, names and employee counts.

**Logical execution order:** `FROM` → `LEFT JOIN / ON` → `GROUP BY` (calculate `COUNT`) → `SELECT`.

### 9. Display all locations with employee names, including locations with no employees

```sql
SELECT l.location_id, l.location, e.employee_name
FROM employees e
RIGHT JOIN location l ON e.location_id = l.location_id;
```

**Purpose of commands**

- `FROM`: Uses employees as the source table.
- `RIGHT JOIN`: Preserves all records from the right-side table (`location`).
- `ON`: Matches employees and locations using `location_id`.
- `SELECT`: Displays location IDs, location names and employee names. Unmatched locations have NULL employee names.

**Logical execution order:** `FROM` → `RIGHT JOIN / ON` → `SELECT`.

### 10. Retrieve distinct salaries from the employees table

```sql
SELECT DISTINCT salary FROM employees;
```

**Purpose of commands**

- `FROM`: Reads employee records.
- `SELECT`: Retrieves the salary column.
- `DISTINCT`: Removes duplicate salary values from the result.

**Logical execution order:** `FROM` → `SELECT` → `DISTINCT`.

### 11. Provide aliases for age and salary as Employee_Age and Employee_Salary

```sql
SELECT age AS Employee_Age, salary AS Employee_Salary
FROM employees;
```

**Purpose of commands**

- `FROM`: Reads employee records.
- `SELECT`: Retrieves age and salary.
- `AS`: Assigns temporary output column names without changing the table structure.

**Logical execution order:** `FROM` → `SELECT / AS`.

### 12. Retrieve employees with a salary greater than ₹50,000 and hired before 2016-01-01

```sql
SELECT employee_id, employee_name
FROM employees
WHERE hire_date < '2016-01-01' AND salary > 50000;
```

**Purpose of commands**

- `FROM`: Reads employee records.
- `WHERE`: Filters employees according to the specified conditions.
- `<`: Includes hire dates before 1 January 2016.
- `>`: Includes salaries strictly greater than ₹50,000.
- `AND`: Requires both conditions to be true.
- `SELECT`: Displays the matching employee IDs and names.

**Logical execution order:** `FROM` → `WHERE` (both conditions) → `SELECT`.

### 13. Find the employee whose designation is missing and fill it with 'Data Scientist'

```sql
SELECT employee_id, employee_name, designation
FROM employees
WHERE designation IS NULL;

SET SQL_SAFE_UPDATES = 0;

UPDATE employees
SET designation = 'Data Scientist'
WHERE designation IS NULL;

SET SQL_SAFE_UPDATES = 1;

SELECT employee_id, employee_name, designation
FROM employees
WHERE employee_id = 5004;
```

**Purpose of commands**

- `SELECT`: Identifies the employee with a missing designation before updating and verifies the updated record afterward.
- `FROM`: Specifies the employees table in the SELECT statements.
- `WHERE`: Restricts the records selected or updated.
- `IS NULL`: Identifies missing designations; `= NULL` is not an equivalent test.
- `SET SQL_SAFE_UPDATES = 0`: Disables MySQL safe-update mode for the current session to allow this non-key-based update.
- `UPDATE`: Modifies existing records in the employees table.
- `SET designation = 'Data Scientist'`: Assigns the new designation to the matching record.
- `SET SQL_SAFE_UPDATES = 1`: Enables safe-update mode again.

**Statement execution order:** Find missing designation → Disable safe updates → Update matching record → Enable safe updates → Verify updated employee.

**Conceptual UPDATE processing:** Identify target table (`UPDATE`) → Identify matching rows (`WHERE`) → Apply new value (`SET`). The written SQL syntax still places `SET` before `WHERE`.

**Expected updated record:** Employee 5004, Kiara Malhotra — Data Scientist.

## How to run the assignment

1. Open MySQL Workbench and connect to a MySQL 8.0 or later server.
2. Open the assignment SQL script and execute the database setup on a fresh database.
3. Execute questions 1–12 to retrieve and analyze data.
4. Execute question 13 last because it modifies the stored data. Run the safe-update setting before the UPDATE if using the non-key-based condition.
5. Review the result grids and action output to verify execution.

The database creation and insertion statements are intended for a fresh setup; rerunning them unchanged against an existing database may produce errors.

## Learning outcomes

- Create relational tables using primary and foreign keys.
- Retrieve, filter, sort and limit records.
- Combine related tables using INNER, LEFT and RIGHT JOINs.
- Calculate summaries using MAX, AVG and COUNT.
- Understand the difference between WHERE and HAVING.
- Use DISTINCT, aliases and NULL conditions correctly.
- Understand SQL logical query processing and update existing records.
