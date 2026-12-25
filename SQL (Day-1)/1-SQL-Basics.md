# SQL Basics — SELECT, DISTINCT, WHERE, ORDER BY & LIMIT

## 1. SELECT

The `SELECT` statement retrieves data from one or more columns in a database table.

### Syntax

```sql
SELECT column1, column2
FROM table_name;
```

### Examples

```sql
-- Retrieve all columns
SELECT * FROM students;

-- Retrieve specific columns
SELECT name, age
FROM students;

-- Retrieve a single column
SELECT name
FROM students;
```

---

## 2. DISTINCT

The `DISTINCT` keyword removes duplicate values from the query result.

### Syntax

```sql
SELECT DISTINCT column_name
FROM table_name;
```

### Examples

```sql
-- Get unique department names
SELECT DISTINCT department
FROM students;

-- Get unique combinations of department and city
SELECT DISTINCT department, city
FROM students;
```

---

## 3. WHERE

The `WHERE` clause filters records based on a specified condition.

### Syntax

```sql
SELECT column1, column2
FROM table_name
WHERE condition;
```

### Examples

```sql
-- Students older than 20
SELECT *
FROM students
WHERE age > 20;

-- Students from the CSE department
SELECT *
FROM students
WHERE department = 'CSE';

-- Students with marks between 70 and 90
SELECT *
FROM students
WHERE marks BETWEEN 70 AND 90;

-- Students from CSE or ECE
SELECT *
FROM students
WHERE department IN ('CSE', 'ECE');

-- Students whose names start with A
SELECT *
FROM students
WHERE name LIKE 'A%';

-- Students whose city is not Hyderabad
SELECT *
FROM students
WHERE city <> 'Hyderabad';
```

### Common WHERE Operators

| Operator     | Meaning                             |
| ------------ | ----------------------------------- |
| `=`          | Equal to                            |
| `<>` or `!=` | Not equal to                        |
| `>`          | Greater than                        |
| `<`          | Less than                           |
| `>=`         | Greater than or equal to            |
| `<=`         | Less than or equal to               |
| `AND`        | Both conditions must be true        |
| `OR`         | At least one condition must be true |
| `NOT`        | Reverses a condition                |
| `BETWEEN`    | Checks a range                      |
| `IN`         | Matches values in a list            |
| `LIKE`       | Matches a pattern                   |

---

## 4. ORDER BY

The `ORDER BY` clause sorts query results in ascending or descending order.

- `ASC` — Ascending order (default).
- `DESC` — Descending order.

### Syntax

```sql
SELECT column1, column2
FROM table_name
ORDER BY column_name ASC;
```

### Examples

```sql
-- Sort students by age (ascending)
SELECT *
FROM students
ORDER BY age ASC;

-- Sort students by marks (descending)
SELECT *
FROM students
ORDER BY marks DESC;

-- Sort by department, then marks
SELECT *
FROM students
ORDER BY department ASC, marks DESC;
```

---

## 5. LIMIT

The `LIMIT` clause restricts the number of rows returned by a query.

### Syntax

```sql
SELECT column1, column2
FROM table_name
LIMIT number;
```

### Examples

```sql
-- Retrieve the first 5 students
SELECT *
FROM students
LIMIT 5;

-- Retrieve the top 3 students by marks
SELECT *
FROM students
ORDER BY marks DESC
LIMIT 3;

-- Skip the first 5 rows and retrieve the next 5
SELECT *
FROM students
LIMIT 5 OFFSET 5;
```

---

## 6. Combining All Concepts

These clauses can be combined to retrieve specific, filtered, sorted, and limited results.

### Example 1: Top 5 students with marks above 80

```sql
SELECT name, marks
FROM students
WHERE marks > 80
ORDER BY marks DESC
LIMIT 5;
```

### Example 2: Unique departments

```sql
SELECT DISTINCT department
FROM students
ORDER BY department ASC;
```

### Example 3: Top 3 CSE students

```sql
SELECT name, marks
FROM students
WHERE department = 'CSE'
ORDER BY marks DESC
LIMIT 3;
```

### SQL Query Execution Order

Although SQL is written in a different order, these clauses are logically processed in this sequence:

1. `FROM`
2. `WHERE`
3. `SELECT` (including `DISTINCT`)
4. `ORDER BY`
5. `LIMIT`

---

## 7. Practice Exercises

Use a table named `students` with columns:

`student_id, name, age, department, city, marks`

1. Retrieve all records from the students table.
2. Display only the name and marks of all students.
3. Find all unique departments.
4. Retrieve students whose marks are greater than 75.
5. Find students who belong to the CSE department and are older than 20.
6. Display students in descending order of marks.
7. Retrieve the first 10 students.
8. Find the top 5 students based on marks.
9. Display unique cities in alphabetical order.
10. Retrieve the next 5 students after skipping the first 5 records.

---

## 8. Quick Revision

| SQL Clause | Purpose                   |
| ---------- | ------------------------- |
| `SELECT`   | Retrieves data            |
| `DISTINCT` | Removes duplicate results |
| `WHERE`    | Filters records           |
| `ORDER BY` | Sorts results             |
| `LIMIT`    | Restricts returned rows   |

**Key Takeaway:** These SQL commands form the foundation of data retrieval and are frequently used in data analysis, database management, and AI/ML data preprocessing.
