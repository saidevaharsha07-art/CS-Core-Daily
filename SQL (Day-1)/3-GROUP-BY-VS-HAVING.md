# SQL — GROUP BY vs HAVING

## 1. GROUP BY

The `GROUP BY` clause groups rows that have the same values in specified columns.

It is commonly used with aggregate functions such as `COUNT()`, `SUM()`, `AVG()`, `MIN()`, and `MAX()`.

### Syntax

```sql
SELECT column_name, AGGREGATE_FUNCTION(column_name)
FROM table_name
GROUP BY column_name;
```

### Example 1: Count Students in Each Department

```sql
SELECT
    department,
    COUNT(*) AS total_students
FROM students
GROUP BY department;
```

### Example 2: Average Marks by Department

```sql
SELECT
    department,
    AVG(marks) AS average_marks
FROM students
GROUP BY department;
```

### Example 3: Total Marks by City

```sql
SELECT
    city,
    SUM(marks) AS total_marks
FROM students
GROUP BY city;
```

---

## 2. HAVING

The `HAVING` clause filters groups created by `GROUP BY` based on specified conditions.

It is generally used with aggregate functions.

### Syntax

```sql
SELECT column_name, AGGREGATE_FUNCTION(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

### Example 1: Departments Having More Than 5 Students

```sql
SELECT
    department,
    COUNT(*) AS total_students
FROM students
GROUP BY department
HAVING COUNT(*) > 5;
```

### Example 2: Departments with Average Marks Above 75

```sql
SELECT
    department,
    AVG(marks) AS average_marks
FROM students
GROUP BY department
HAVING AVG(marks) > 75;
```

### Example 3: Cities with Total Marks Above 500

```sql
SELECT
    city,
    SUM(marks) AS total_marks
FROM students
GROUP BY city
HAVING SUM(marks) > 500;
```

---

## 3. Difference Between WHERE and HAVING

| WHERE                                                                     | HAVING                                   |
| ------------------------------------------------------------------------- | ---------------------------------------- |
| Filters individual rows.                                                  | Filters grouped results.                 |
| Applied before `GROUP BY`.                                                | Applied after `GROUP BY`.                |
| Generally used with row-level conditions.                                 | Commonly used with aggregate conditions. |
| Cannot directly filter using aggregate functions in the same query level. | Can filter using aggregate functions.    |
| Works without `GROUP BY`.                                                 | Commonly used with `GROUP BY`.           |

### Example: WHERE vs HAVING

**Using WHERE — Filter students before grouping**

```sql
SELECT
    department,
    COUNT(*) AS total_students
FROM students
WHERE marks > 60
GROUP BY department;
```

This query counts only students whose marks are greater than 60 in each department.

**Using HAVING — Filter departments after grouping**

```sql
SELECT
    department,
    COUNT(*) AS total_students
FROM students
GROUP BY department
HAVING COUNT(*) > 5;
```

This query displays only departments containing more than 5 students.

---

## 4. Combining WHERE, GROUP BY and HAVING

These clauses can be used together in a single SQL query.

### Example: Departments with More Than 3 Students Scoring Above 70

```sql
SELECT
    department,
    COUNT(*) AS total_students,
    AVG(marks) AS average_marks
FROM students
WHERE marks > 70
GROUP BY department
HAVING COUNT(*) > 3;
```

**Explanation:**

1. `WHERE marks > 70` filters individual student records.
2. `GROUP BY department` groups the remaining students by department.
3. `COUNT(*)` counts students in each department.
4. `AVG(marks)` calculates the average marks for each department.
5. `HAVING COUNT(*) > 3` keeps only departments with more than 3 qualifying students.

---

## 5. SQL Logical Order of Execution

SQL queries are written in one order but logically processed in another order.

### Logical Execution Order

1. `FROM` — Identifies the source table.
2. `WHERE` — Filters individual rows.
3. `GROUP BY` — Groups rows with matching values.
4. `HAVING` — Filters grouped results.
5. `SELECT` — Selects the output columns and calculates expressions.
6. `DISTINCT` — Removes duplicate output rows.
7. `ORDER BY` — Sorts the result.
8. `LIMIT` / `OFFSET` — Restricts and skips output rows.

### Example

```sql
SELECT
    department,
    AVG(marks) AS average_marks
FROM students
WHERE marks > 50
GROUP BY department
HAVING AVG(marks) > 75
ORDER BY average_marks DESC
LIMIT 3;
```

**Execution:**

- `FROM` → Read the students table.
- `WHERE` → Keep students with marks above 50.
- `GROUP BY` → Group students by department.
- `HAVING` → Keep departments with average marks above 75.
- `SELECT` → Return department and average marks.
- `ORDER BY` → Sort by average marks in descending order.
- `LIMIT` → Return only the top 3 departments.

---

## 6. GROUP BY vs HAVING — Quick Comparison

| Feature                       | GROUP BY              | HAVING                |
| ----------------------------- | --------------------- | --------------------- |
| Main purpose                  | Groups records        | Filters groups        |
| Works on                      | Rows                  | Groups                |
| Used with aggregate functions | Yes                   | Yes                   |
| Position                      | Before HAVING         | After GROUP BY        |
| Example                       | `GROUP BY department` | `HAVING COUNT(*) > 5` |

### Remember

- `WHERE` filters rows.
- `GROUP BY` creates groups.
- `HAVING` filters groups.
- `ORDER BY` sorts results.
- `LIMIT` restricts the number of results.

---

## 7. Practice Exercises

Use a table named `students` with columns:

`student_id, name, age, department, city, marks`

1. Count the number of students in each department using `GROUP BY`.
2. Find the average marks of each department.
3. Display departments having more than 5 students using `HAVING`.
4. Find departments with an average score above 80.
5. Count students scoring above 70 in each department using `WHERE` and `GROUP BY`.
6. Display departments having more than 3 students whose marks are above 70.
7. Find the total marks for each city and display cities with totals above 500.
8. Display the top 3 departments based on average marks.
9. Find departments where the minimum student marks are greater than 40.
10. Write a query combining `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, and `LIMIT`.

**Key Takeaway:** `GROUP BY` creates groups, while `HAVING` filters those groups. Understanding their logical execution order is essential for writing correct SQL queries.
