# SQL Joins – Complete Learning Guide

> Learn how to combine data from multiple tables using SQL JOINs, with simple explanations, practical examples, expected outputs, and exercises.

---

## 1. What Are SQL Joins?

In a database, information is usually stored in multiple tables instead of keeping everything in one table.

For example, imagine a college database.

**Students Table**

| student_id | student_name | department_id |
| ---------- | ------------ | ------------- |
| 1          | Harsha       | 101           |
| 2          | Rahul        | 102           |
| 3          | Priya        | 103           |
| 4          | Arjun        | 104           |

**Departments Table**

| department_id | department_name |
| ------------- | --------------- |
| 101           | CSE             |
| 102           | ECE             |
| 103           | IT              |
| 105           | MECH            |

Suppose we want to display each student's name along with their department name.

The student name is stored in the `Students` table, while the department name is stored in the `Departments` table.

We use a **JOIN** to combine information from these tables.

### Basic JOIN Syntax

```sql
SELECT column_names
FROM table1
JOIN table2
ON table1.common_column = table2.common_column;
```

### Understanding the Syntax

- `SELECT`: Specifies the columns we want.
- `FROM`: Specifies the first table.
- `JOIN`: Specifies the second table.
- `ON`: Defines the condition used to match rows.

---

## 2. Prepare the Example Database

Before learning JOINs, create the following tables.

### Create Students Table

```sql
CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(50),
    department_id INT
);
```

### Insert Student Records

```sql
INSERT INTO Students VALUES
(1, 'Harsha', 101),
(2, 'Rahul', 102),
(3, 'Priya', 103),
(4, 'Arjun', 104),
(5, 'Sneha', NULL);
```

### Create Departments Table

```sql
CREATE TABLE Departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(50)
);
```

### Insert Department Records

```sql
INSERT INTO Departments VALUES
(101, 'CSE'),
(102, 'ECE'),
(103, 'IT'),
(105, 'MECH'),
(106, 'CIVIL');
```

### View the Tables

```sql
SELECT * FROM Students;

SELECT * FROM Departments;
```

We will use these two tables throughout this lesson.

Notice:

- Arjun has department ID 104, which does not exist in Departments.
- Sneha has a NULL department ID.
- MECH and CIVIL have no matching students.

These unmatched records will help us understand different JOIN operations.

---

## 3. INNER JOIN

### What Is INNER JOIN?

INNER JOIN returns only the records that have matching values in both tables.

In simple words:

**If a record exists in both tables and satisfies the JOIN condition, it appears in the result.**

### Syntax

```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.common_column = table2.common_column;
```

### Example

Display students along with their department names.

```sql
SELECT
    Students.student_id,
    Students.student_name,
    Departments.department_name
FROM Students
INNER JOIN Departments
ON Students.department_id = Departments.department_id;
```

### Expected Output

| student_id | student_name | department_name |
| ---------- | ------------ | --------------- |
| 1          | Harsha       | CSE             |
| 2          | Rahul        | ECE             |
| 3          | Priya        | IT              |

### How Does It Work?

1. SQL takes a student record.
2. It searches for a matching department ID.
3. If a matching department exists, both records are combined.
4. If no matching department exists, that student is excluded.

For example:

- Harsha has department ID 101.
- Departments contains department ID 101.
- Therefore, Harsha appears with CSE.

Arjun and Sneha do not have matching department records, so they are excluded.

### When Should You Use INNER JOIN?

Use INNER JOIN when you only want records that have matching information in both tables.

**Real-world examples:**

- Students who belong to existing departments.
- Employees assigned to departments.
- Customers who have placed orders.
- Products that have matching categories.

---

## 4. LEFT JOIN (LEFT OUTER JOIN)

### What Is LEFT JOIN?

LEFT JOIN returns:

1. All records from the left table.
2. Matching records from the right table.
3. NULL values for right-table columns when no matching record exists.

In simple words:

**Keep everything from the left table, even when there is no match in the right table.**

### Syntax

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.common_column = table2.common_column;
```

### Example

Display all students, including those who do not have a matching department.

```sql
SELECT
    Students.student_id,
    Students.student_name,
    Departments.department_name
FROM Students
LEFT JOIN Departments
ON Students.department_id = Departments.department_id;
```

### Expected Output

| student_id | student_name | department_name |
| ---------- | ------------ | --------------- |
| 1          | Harsha       | CSE             |
| 2          | Rahul        | ECE             |
| 3          | Priya        | IT              |
| 4          | Arjun        | NULL            |
| 5          | Sneha        | NULL            |

### How Does It Work?

The Students table is on the LEFT side.

SQL keeps every student record.

- Harsha has a matching department, so CSE is displayed.
- Rahul has a matching department, so ECE is displayed.
- Priya has a matching department, so IT is displayed.
- Arjun has no matching department, so the department name becomes NULL.
- Sneha has no department ID, so the department name becomes NULL.

### When Should You Use LEFT JOIN?

Use LEFT JOIN when all records from the first table are important, whether or not matching records exist in the second table.

**Real-world examples:**

- Display all students, including students without departments.
- Display all customers, including customers who have never ordered.
- Display all employees, including employees without assigned projects.

---

## 5. RIGHT JOIN (RIGHT OUTER JOIN)

### What Is RIGHT JOIN?

RIGHT JOIN returns:

1. All records from the right table.
2. Matching records from the left table.
3. NULL values for left-table columns when no matching record exists.

In simple words:

**Keep everything from the right table, even when there is no match in the left table.**

### Syntax

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.common_column = table2.common_column;
```

### Example

Display all departments, including departments that have no students.

```sql
SELECT
    Students.student_name,
    Departments.department_id,
    Departments.department_name
FROM Students
RIGHT JOIN Departments
ON Students.department_id = Departments.department_id;
```

### Expected Output

| student_name | department_id | department_name |
| ------------ | ------------- | --------------- |
| Harsha       | 101           | CSE             |
| Rahul        | 102           | ECE             |
| Priya        | 103           | IT              |
| NULL         | 105           | MECH            |
| NULL         | 106           | CIVIL           |

### How Does It Work?

The Departments table is on the RIGHT side.

SQL keeps every department record.

- CSE has a matching student.
- ECE has a matching student.
- IT has a matching student.
- MECH has no matching student, so student_name becomes NULL.
- CIVIL has no matching student, so student_name becomes NULL.

### When Should You Use RIGHT JOIN?

Use RIGHT JOIN when all records from the second table must appear in the result.

**Real-world examples:**

- Display all departments, including empty departments.
- Display all product categories, even if no products belong to them.
- Display all projects, including projects without assigned employees.

---

## 6. FULL OUTER JOIN

### What Is FULL OUTER JOIN?

FULL OUTER JOIN returns:

1. All matching records from both tables.
2. Unmatched records from the left table.
3. Unmatched records from the right table.

In simple words:

**Keep everything from both tables.**

### Syntax

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.common_column = table2.common_column;
```

### Example

Display every student and every department, whether a matching record exists or not.

```sql
SELECT
    Students.student_name,
    Students.department_id AS student_department_id,
    Departments.department_name
FROM Students
FULL OUTER JOIN Departments
ON Students.department_id = Departments.department_id;
```

### Expected Output

| student_name | student_department_id | department_name |
| ------------ | --------------------- | --------------- |
| Harsha       | 101                   | CSE             |
| Rahul        | 102                   | ECE             |
| Priya        | 103                   | IT              |
| Arjun        | 104                   | NULL            |
| Sneha        | NULL                  | NULL            |
| NULL         | NULL                  | MECH            |
| NULL         | NULL                  | CIVIL           |

### How Does It Work?

FULL OUTER JOIN combines the behavior of LEFT JOIN and RIGHT JOIN.

- Matching records appear together.
- Unmatched students still appear.
- Unmatched departments still appear.

### Important: MySQL Compatibility

MySQL does not directly support FULL OUTER JOIN.

You can achieve similar results using LEFT JOIN, RIGHT JOIN, and UNION.

```sql
SELECT
    Students.student_name,
    Students.department_id,
    Departments.department_name
FROM Students
LEFT JOIN Departments
ON Students.department_id = Departments.department_id

UNION

SELECT
    Students.student_name,
    Students.department_id,
    Departments.department_name
FROM Students
RIGHT JOIN Departments
ON Students.department_id = Departments.department_id;
```

`UNION` combines the results and removes duplicate rows.

### When Should You Use FULL OUTER JOIN?

Use it when you need to find all records from both tables, including unmatched records.

**Real-world examples:**

- Comparing two employee databases.
- Finding missing records between two systems.
- Comparing old and new customer records.
- Identifying unmatched transactions.

---

## 7. CROSS JOIN

### What Is CROSS JOIN?

CROSS JOIN returns the Cartesian product of two tables.

It combines every row from the first table with every row from the second table.

### Syntax

```sql
SELECT columns
FROM table1
CROSS JOIN table2;
```

### Example

Create two small tables.

**Colors**

| color |
| ----- |
| Red   |
| Blue  |

**Sizes**

| size   |
| ------ |
| Small  |
| Medium |
| Large  |

Create them in SQL:

```sql
CREATE TABLE Colors (
    color VARCHAR(20)
);

INSERT INTO Colors VALUES
('Red'),
('Blue');

CREATE TABLE Sizes (
    size VARCHAR(20)
);

INSERT INTO Sizes VALUES
('Small'),
('Medium'),
('Large');
```

### Perform CROSS JOIN

```sql
SELECT
    Colors.color,
    Sizes.size
FROM Colors
CROSS JOIN Sizes;
```

### Expected Output

| color | size   |
| ----- | ------ |
| Red   | Small  |
| Red   | Medium |
| Red   | Large  |
| Blue  | Small  |
| Blue  | Medium |
| Blue  | Large  |

### How Does It Work?

There are:

- 2 rows in Colors.
- 3 rows in Sizes.

Total combinations:

```text
2 × 3 = 6 rows
```

### Formula

If the first table contains M rows and the second table contains N rows:

```text
Total Rows = M × N
```

### When Should You Use CROSS JOIN?

**Real-world examples:**

- Generating every product-size combination.
- Creating combinations of dates and locations.
- Generating test data.
- Building possible combinations of options.

Be careful: CROSS JOIN can produce a very large result when tables contain many rows.

---

## 8. SELF JOIN

### What Is SELF JOIN?

SELF JOIN means joining a table with itself.

It is useful when records in the same table are related to other records in that table.

For example, imagine an Employees table where every employee has a manager, and the manager is also an employee.

### Example Table

| employee_id | employee_name | manager_id |
| ----------- | ------------- | ---------- |
| 1           | David         | NULL       |
| 2           | Harsha        | 1          |
| 3           | Rahul         | 1          |
| 4           | Priya         | 2          |

Here:

- David is the manager of Harsha and Rahul.
- Harsha is the manager of Priya.

### Create the Table

```sql
CREATE TABLE Employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(50),
    manager_id INT
);
```

### Insert Records

```sql
INSERT INTO Employees VALUES
(1, 'David', NULL),
(2, 'Harsha', 1),
(3, 'Rahul', 1),
(4, 'Priya', 2);
```

### SELF JOIN Query

```sql
SELECT
    E.employee_name AS Employee,
    M.employee_name AS Manager
FROM Employees E
LEFT JOIN Employees M
ON E.manager_id = M.employee_id;
```

### Expected Output

| Employee | Manager |
| -------- | ------- |
| David    | NULL    |
| Harsha   | David   |
| Rahul    | David   |
| Priya    | Harsha  |

### How Does It Work?

We use aliases to represent the same table twice.

- `E` represents the employee.
- `M` represents the manager.

The condition:

```sql
E.manager_id = M.employee_id
```

matches an employee's manager ID with another employee's ID.

### When Should You Use SELF JOIN?

**Real-world examples:**

- Employee-manager relationships.
- Parent-child relationships.
- Product-category hierarchies.
- Comparing records within the same table.
- Finding people who report to the same manager.

---

## 9. Understanding NULL Values in JOINs

### What Is NULL?

NULL represents a missing or unknown value.

It is not the same as:

- Zero.
- An empty string.
- A blank space.

Example:

| student_name | department_id |
| ------------ | ------------- |
| Harsha       | 101           |
| Sneha        | NULL          |

Sneha's department ID is unknown or unavailable.

### Important Rule

NULL does not match NULL using the normal equality operator.

```sql
SELECT *
FROM Students
JOIN Departments
ON Students.department_id = Departments.department_id;
```

If both tables contain NULL in the JOIN column, the condition `NULL = NULL` is not TRUE. Therefore, those rows do not match.

### Find Records With NULL

Use `IS NULL`.

```sql
SELECT *
FROM Students
WHERE department_id IS NULL;
```

### Find Records Without NULL

Use `IS NOT NULL`.

```sql
SELECT *
FROM Students
WHERE department_id IS NOT NULL;
```

### Incorrect NULL Comparison

```sql
SELECT *
FROM Students
WHERE department_id = NULL;
```

This does not correctly find NULL values.

Correct:

```sql
SELECT *
FROM Students
WHERE department_id IS NULL;
```

### Replace NULL Using COALESCE()

`COALESCE()` returns the first non-NULL value from the provided arguments.

Syntax:

```sql
COALESCE(value1, value2, value3, ...)
```

Example:

```sql
SELECT
    student_name,
    COALESCE(department_id, 0) AS department_id
FROM Students;
```

Expected Output:

| student_name | department_id |
| ------------ | ------------- |
| Harsha       | 101           |
| Rahul        | 102           |
| Priya        | 103           |
| Arjun        | 104           |
| Sneha        | 0             |

Here, Sneha's NULL department ID is displayed as 0.

Important: COALESCE changes how the result is displayed. It does not update the original table.

---

## 10. Difference Between ON and WHERE

This is one of the most important concepts when learning JOINs.

### ON Clause

The ON clause specifies how two tables should be matched.

Example:

```sql
SELECT *
FROM Students S
LEFT JOIN Departments D
ON S.department_id = D.department_id;
```

### WHERE Clause

The WHERE clause filters the final result.

Example:

```sql
SELECT *
FROM Students S
LEFT JOIN Departments D
ON S.department_id = D.department_id
WHERE S.student_name = 'Harsha';
```

This returns only Harsha's record.

### Important Difference With LEFT JOIN

Consider this query:

```sql
SELECT
    S.student_name,
    D.department_name
FROM Students S
LEFT JOIN Departments D
ON S.department_id = D.department_id
AND D.department_name = 'CSE';
```

This keeps all students, but only matches department records where the department is CSE.

Expected result:

| student_name | department_name |
| ------------ | --------------- |
| Harsha       | CSE             |
| Rahul        | NULL            |
| Priya        | NULL            |
| Arjun        | NULL            |
| Sneha        | NULL            |

Now compare it with:

```sql
SELECT
    S.student_name,
    D.department_name
FROM Students S
LEFT JOIN Departments D
ON S.department_id = D.department_id
WHERE D.department_name = 'CSE';
```

This returns only Harsha.

Why?

The WHERE condition filters out rows where `department_name` is NULL.

### Remember

- ON determines which records match.
- WHERE filters the rows returned by the query.
- A condition on the right table in WHERE can remove unmatched rows from a LEFT JOIN.

---

## 11. JOINs Using Table Aliases

Aliases give shorter names to tables.

Instead of writing:

```sql
Students.student_name
Departments.department_name
```

You can write:

```sql
S.student_name
D.department_name
```

### Example

```sql
SELECT
    S.student_name,
    D.department_name
FROM Students AS S
INNER JOIN Departments AS D
ON S.department_id = D.department_id;
```

Here:

- `S` is the alias for Students.
- `D` is the alias for Departments.

Aliases are especially useful when joining multiple tables or using SELF JOIN.

---

## 12. Joining More Than Two Tables

SQL allows us to join three or more tables.

Imagine an online shopping database.

**Customers**

| customer_id | customer_name |
| ----------- | ------------- |
| 1           | Harsha        |
| 2           | Rahul         |

**Orders**

| order_id | customer_id | product_id |
| -------- | ----------- | ---------- |
| 101      | 1           | 501        |
| 102      | 2           | 502        |

**Products**

| product_id | product_name |
| ---------- | ------------ |
| 501        | Laptop       |
| 502        | Mobile       |

### Example Query

Display customer names, order IDs, and product names.

```sql
SELECT
    C.customer_name,
    O.order_id,
    P.product_name
FROM Customers C
INNER JOIN Orders O
ON C.customer_id = O.customer_id
INNER JOIN Products P
ON O.product_id = P.product_id;
```

### Expected Output

| customer_name | order_id | product_name |
| ------------- | -------- | ------------ |
| Harsha        | 101      | Laptop       |
| Rahul         | 102      | Mobile       |

### Understanding the Query

1. Customers are joined with Orders.
2. Orders are joined with Products.
3. The SELECT statement displays the required columns.

This is how real-world databases combine information from multiple related tables.

---

## 13. Complete JOIN Comparison

| JOIN Type       | What It Returns                                   |
| --------------- | ------------------------------------------------- |
| INNER JOIN      | Only matching rows from both tables               |
| LEFT JOIN       | All left-table rows and matching right-table rows |
| RIGHT JOIN      | All right-table rows and matching left-table rows |
| FULL OUTER JOIN | All rows from both tables                         |
| CROSS JOIN      | Every possible combination of rows                |
| SELF JOIN       | A table joined with itself                        |

### Simple Way to Remember

- INNER: Only matches.
- LEFT: Everything on the left.
- RIGHT: Everything on the right.
- FULL: Everything from both.
- CROSS: Every combination.
- SELF: Same table joined with itself.

---

## 14. Common JOIN Mistakes

### Mistake 1: Forgetting the ON Condition

Incorrect:

```sql
SELECT *
FROM Students
JOIN Departments;
```

This may produce a Cartesian product in systems that allow it.

Correct:

```sql
SELECT *
FROM Students
JOIN Departments
ON Students.department_id = Departments.department_id;
```

### Mistake 2: Using = NULL

Incorrect:

```sql
WHERE department_id = NULL;
```

Correct:

```sql
WHERE department_id IS NULL;
```

### Mistake 3: Using the Wrong JOIN Type

If you want every student, INNER JOIN is not appropriate because students without matching departments will disappear.

Use LEFT JOIN instead.

### Mistake 4: Forgetting Table Aliases

When two tables contain columns with the same name, specify the table.

Instead of:

```sql
SELECT department_id
FROM Students
JOIN Departments
ON Students.department_id = Departments.department_id;
```

Use:

```sql
SELECT
    Students.department_id,
    Departments.department_name
FROM Students
JOIN Departments
ON Students.department_id = Departments.department_id;
```

### Mistake 5: Filtering Unmatched Rows Accidentally

A WHERE condition on the right table can remove NULL rows produced by a LEFT JOIN.

Understand whether the condition belongs in ON or WHERE before writing the query.

---

## 15. Practical Exercises

Use the Students and Departments tables created earlier.

Try solving these questions without looking at the answers first.

### Beginner Level

**Question 1:** Display all students with their department names using INNER JOIN.

**Question 2:** Display every student, including students without departments.

**Question 3:** Display every department, including departments without students.

**Question 4:** Find students whose department ID is NULL.

### Intermediate Level

**Question 5:** Display only students who belong to the CSE department.

**Question 6:** Display students whose department name is not available.

**Question 7:** Display all departments and replace missing student names with 'No Student'.

**Question 8:** Count the number of students in each department.

### Advanced Level

**Question 9:** Display all students and departments using FULL OUTER JOIN. If your database is MySQL, use LEFT JOIN and RIGHT JOIN with UNION.

**Question 10:** Display employees and their managers using SELF JOIN.

**Question 11:** Generate all possible combinations of colors and sizes using CROSS JOIN.

**Question 12:** Join three tables to display customer names, order IDs, and product names.

---

## 16. Exercise Solutions

### Solution 1: INNER JOIN

```sql
SELECT
    S.student_name,
    D.department_name
FROM Students S
INNER JOIN Departments D
ON S.department_id = D.department_id;
```

### Solution 2: LEFT JOIN

```sql
SELECT
    S.student_name,
    D.department_name
FROM Students S
LEFT JOIN Departments D
ON S.department_id = D.department_id;
```

### Solution 3: RIGHT JOIN

```sql
SELECT
    S.student_name,
    D.department_name
FROM Students S
RIGHT JOIN Departments D
ON S.department_id = D.department_id;
```

### Solution 4: Find NULL Department IDs

```sql
SELECT *
FROM Students
WHERE department_id IS NULL;
```

### Solution 5: Find CSE Students

```sql
SELECT
    S.student_name,
    D.department_name
FROM Students S
INNER JOIN Departments D
ON S.department_id = D.department_id
WHERE D.department_name = 'CSE';
```

### Solution 6: Find Students Without Matching Departments

```sql
SELECT
    S.student_name,
    S.department_id
FROM Students S
LEFT JOIN Departments D
ON S.department_id = D.department_id
WHERE D.department_id IS NULL;
```

This returns students who do not have a matching department.

### Solution 7: Replace Missing Student Names

```sql
SELECT
    COALESCE(S.student_name, 'No Student') AS student_name,
    D.department_name
FROM Students S
RIGHT JOIN Departments D
ON S.department_id = D.department_id;
```

### Solution 8: Count Students in Each Department

```sql
SELECT
    D.department_name,
    COUNT(S.student_id) AS total_students
FROM Departments D
LEFT JOIN Students S
ON D.department_id = S.department_id
GROUP BY D.department_name;
```

Expected Output:

| department_name | total_students |
| --------------- | -------------- |
| CSE             | 1              |
| ECE             | 1              |
| IT              | 1              |
| MECH            | 0              |
| CIVIL           | 0              |

Notice that we use `COUNT(S.student_id)` instead of `COUNT(*)`.

`COUNT(S.student_id)` ignores NULL values, so departments without students correctly show zero.

---

## 17. Key Takeaways

After completing this lesson, you should understand:

- Why SQL JOINs are required.
- How two related tables are connected.
- How INNER JOIN returns matching records.
- How LEFT JOIN preserves all left-table records.
- How RIGHT JOIN preserves all right-table records.
- How FULL OUTER JOIN preserves records from both tables.
- How CROSS JOIN generates combinations.
- How SELF JOIN connects records within the same table.
- How NULL values behave during JOIN operations.
- How COALESCE() replaces NULL in query results.
- The difference between ON and WHERE.
- How to join three or more tables.
- How to identify records without matching data.

---

## 18. Final Practice Challenge

Build a small college database with these four tables:

1. Students
2. Departments
3. Courses
4. Enrollments

Your task is to write queries to:

1. Display all students and their departments.
2. Display students who have not enrolled in any course.
3. Display all courses, including courses without enrolled students.
4. Find the number of students in each course.
5. Display students, courses, and departments together.
6. Find departments without students.
7. Display all possible student-course combinations.
8. Create an employee-manager relationship using SELF JOIN.

Try to solve all eight questions independently.

---

**Learning Goal:** Understand not just the syntax of JOINs, but also why each JOIN is used, how SQL matches records, and how to choose the correct JOIN for a real-world problem.
