# SQL Aggregate Functions — COUNT, SUM, AVG, MIN & MAX

Aggregate functions perform calculations on multiple rows and return a single result.

They are commonly used in data analysis, reporting, and database queries.

## 1. COUNT()

The `COUNT()` function returns the number of rows or non-NULL values in a column.

### Syntax

```sql
SELECT COUNT(column_name)
FROM table_name;
```

### Examples

```sql
-- Count all student records
SELECT COUNT(*)
FROM students;

-- Count students with a non-NULL name
SELECT COUNT(name)
FROM students;

-- Count unique departments
SELECT COUNT(DISTINCT department)
FROM students;
```

**Important:** `COUNT(*)` counts all rows, while `COUNT(column_name)` ignores NULL values.

---

## 2. SUM()

The `SUM()` function calculates the total of numeric values in a column.

### Syntax

```sql
SELECT SUM(column_name)
FROM table_name;
```

### Examples

```sql
-- Calculate total marks of all students
SELECT SUM(marks)
FROM students;

-- Calculate total fees collected
SELECT SUM(fees)
FROM students;

-- Calculate total marks of CSE students
SELECT SUM(marks)
FROM students
WHERE department = 'CSE';
```

---

## 3. AVG()

The `AVG()` function calculates the average of numeric values in a column.

### Syntax

```sql
SELECT AVG(column_name)
FROM table_name;
```

### Examples

```sql
-- Calculate average student marks
SELECT AVG(marks)
FROM students;

-- Calculate average age
SELECT AVG(age)
FROM students;

-- Calculate average marks of ECE students
SELECT AVG(marks)
FROM students
WHERE department = 'ECE';
```

**Important:** `AVG()` ignores NULL values.

---

## 4. MIN()

The `MIN()` function returns the smallest value in a column.

### Syntax

```sql
SELECT MIN(column_name)
FROM table_name;
```

### Examples

```sql
-- Find the lowest marks
SELECT MIN(marks)
FROM students;

-- Find the youngest student age
SELECT MIN(age)
FROM students;

-- Find the minimum marks in CSE
SELECT MIN(marks)
FROM students
WHERE department = 'CSE';
```

---

## 5. MAX()

The `MAX()` function returns the largest value in a column.

### Syntax

```sql
SELECT MAX(column_name)
FROM table_name;
```

### Examples

```sql
-- Find the highest marks
SELECT MAX(marks)
FROM students;

-- Find the oldest student age
SELECT MAX(age)
FROM students;

-- Find the maximum marks in ECE
SELECT MAX(marks)
FROM students
WHERE department = 'ECE';
```

---

## 6. Combining Aggregate Functions

Multiple aggregate functions can be used in a single query.

### Example 1: Student Statistics

```sql
SELECT
    COUNT(*) AS total_students,
    SUM(marks) AS total_marks,
    AVG(marks) AS average_marks,
    MIN(marks) AS lowest_marks,
    MAX(marks) AS highest_marks
FROM students;
```

### Example 2: Statistics for CSE Students

```sql
SELECT
    COUNT(*) AS total_students,
    AVG(marks) AS average_marks,
    MAX(marks) AS highest_marks
FROM students
WHERE department = 'CSE';
```

### Example 3: Average Marks Rounded to 2 Decimal Places

```sql
SELECT ROUND(AVG(marks), 2) AS average_marks
FROM students;
```

---

## 7. Aggregate Functions with GROUP BY

The `GROUP BY` clause groups rows with matching values and applies aggregate functions to each group.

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

### Example 3: Highest Marks in Each Department

```sql
SELECT
    department,
    MAX(marks) AS highest_marks
FROM students
GROUP BY department;
```

---

## 8. Aggregate Functions with HAVING

The `HAVING` clause filters grouped results based on aggregate conditions.

### Example 1: Departments with More Than 5 Students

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

**Difference between WHERE and HAVING:**

- `WHERE` filters individual rows before grouping.
- `HAVING` filters groups after aggregation.

---

## 9. Quick Revision

| Function  | Purpose                        | Example      |
| --------- | ------------------------------ | ------------ |
| `COUNT()` | Counts rows or non-NULL values | `COUNT(*)`   |
| `SUM()`   | Calculates total               | `SUM(marks)` |
| `AVG()`   | Calculates average             | `AVG(marks)` |
| `MIN()`   | Finds minimum value            | `MIN(marks)` |
| `MAX()`   | Finds maximum value            | `MAX(marks)` |

### Important Points

- Aggregate functions generally ignore NULL values.
- `COUNT(*)` counts every row.
- `GROUP BY` creates groups for aggregation.
- `HAVING` filters aggregated groups.
- `WHERE` filters rows before aggregation.

---

## 10. Practice Exercises

Use a table named `students` with columns:

`student_id, name, age, department, city, marks`

1. Count the total number of students.
2. Calculate the total marks of all students.
3. Find the average marks of students.
4. Find the highest and lowest marks.
5. Count the number of students in the CSE department.
6. Calculate the average marks for each department.
7. Find the total marks for each department.
8. Display departments having more than 10 students.
9. Display departments whose average marks are greater than 80.
10. Find the highest marks in each department.

**Key Takeaway:** Aggregate functions help summarize large datasets into meaningful statistics. They are essential for SQL-based data analysis and AI/ML data exploration.
