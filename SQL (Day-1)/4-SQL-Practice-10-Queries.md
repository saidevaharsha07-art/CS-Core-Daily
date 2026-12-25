# SQL Practice — 10 Queries (Easy to Medium)

**Database:** PostgreSQL  
**Topics:** SELECT, DISTINCT, WHERE, ORDER BY, LIMIT, Aggregate Functions, GROUP BY, HAVING

## 1. Create the Practice Table

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name VARCHAR(50),
    age INT,
    department VARCHAR(20),
    city VARCHAR(50),
    marks DECIMAL(5,2)
);
```

## 2. Insert Sample Data

```sql
INSERT INTO students (student_id, name, age, department, city, marks)
VALUES
(1, 'Arjun', 20, 'CSE', 'Hyderabad', 92),
(2, 'Priya', 21, 'ECE', 'Warangal', 85),
(3, 'Rahul', 22, 'CSE', 'Hyderabad', 78),
(4, 'Sneha', 20, 'IT', 'Karimnagar', 95),
(5, 'Kiran', 23, 'ECE', 'Hyderabad', 67),
(6, 'Ananya', 21, 'CSE', 'Warangal', 88),
(7, 'Vikram', 22, 'IT', 'Hyderabad', 73),
(8, 'Divya', 20, 'CSE', 'Karimnagar', 81),
(9, 'Rohit', 24, 'ECE', 'Warangal', 59),
(10, 'Meena', 21, 'IT', 'Hyderabad', 90),
(11, 'Varun', 22, 'CSE', 'Hyderabad', 65),
(12, 'Pooja', 23, 'ECE', 'Karimnagar', 82);
```

## 3. Practice Queries

### Query 1 — Display All Students (Easy)

Retrieve all records from the students table.

```sql
SELECT *
FROM students;
```

### Query 2 — Display Unique Departments (Easy)

Retrieve all distinct department names.

```sql
SELECT DISTINCT department
FROM students;
```

### Query 3 — Filter Students (Easy)

Find students who scored more than 80 marks.

```sql
SELECT name, department, marks
FROM students
WHERE marks > 80;
```

### Query 4 — Sort Student Records (Easy)

Display all students in descending order of marks.

```sql
SELECT *
FROM students
ORDER BY marks DESC;
```

### Query 5 — Find Top 3 Students (Easy)

Retrieve the three students with the highest marks.

```sql
SELECT name, marks
FROM students
ORDER BY marks DESC
LIMIT 3;
```

### Query 6 — Aggregate Functions (Medium)

Calculate the total number of students, total marks, average marks, highest marks, and lowest marks.

```sql
SELECT
    COUNT(*) AS total_students,
    SUM(marks) AS total_marks,
    ROUND(AVG(marks), 2) AS average_marks,
    MAX(marks) AS highest_marks,
    MIN(marks) AS lowest_marks
FROM students;
```

### Query 7 — GROUP BY (Medium)

Calculate the number of students and average marks in each department.

```sql
SELECT
    department,
    COUNT(*) AS total_students,
    ROUND(AVG(marks), 2) AS average_marks
FROM students
GROUP BY department;
```

### Query 8 — HAVING (Medium)

Display departments having an average score greater than 80.

```sql
SELECT
    department,
    ROUND(AVG(marks), 2) AS average_marks
FROM students
GROUP BY department
HAVING AVG(marks) > 80;
```

### Query 9 — WHERE + GROUP BY + HAVING (Medium)

Find departments having at least two students who scored more than 70 marks.

```sql
SELECT
    department,
    COUNT(*) AS qualified_students,
    ROUND(AVG(marks), 2) AS average_marks
FROM students
WHERE marks > 70
GROUP BY department
HAVING COUNT(*) >= 2;
```

### Query 10 — Combined SQL Challenge (Medium)

Find the top two departments based on average marks, considering only students aged 21 or above.

```sql
SELECT
    department,
    COUNT(*) AS total_students,
    ROUND(AVG(marks), 2) AS average_marks,
    MAX(marks) AS highest_marks
FROM students
WHERE age >= 21
GROUP BY department
HAVING COUNT(*) >= 2
ORDER BY average_marks DESC
LIMIT 2;
```

---

## 4. Execution Checklist

- [ ] Create the students table.
- [ ] Insert all 12 sample records.
- [ ] Execute Query 1–5.
- [ ] Execute Query 6–8.
- [ ] Execute Query 9–10.
- [ ] Verify the output of each query.
- [ ] Understand why each clause is used.

## 5. Concepts Practiced

| SQL Concept         | Queries        |
| ------------------- | -------------- |
| SELECT              | 1              |
| DISTINCT            | 2              |
| WHERE               | 3, 9, 10       |
| ORDER BY            | 4, 5, 10       |
| LIMIT               | 5, 10          |
| Aggregate Functions | 6, 7, 8, 9, 10 |
| GROUP BY            | 7, 8, 9, 10    |
| HAVING              | 8, 9, 10       |

**Learning Goal:** Be able to write, execute, and understand basic-to-intermediate SQL queries without copying examples blindly.
