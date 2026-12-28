# Day 2: SQL Joins & Subqueries

## 1. What are SQL JOINs?

A JOIN combines rows from two or more tables using a related column.

Example tables:

**Employees**

| emp_id | name   | dept_id |
| ------ | ------ | ------- |
| 1      | Harsha | 10      |
| 2      | Rahul  | 20      |
| 3      | Priya  | 30      |
| 4      | Alex   | NULL    |

**Departments**

| dept_id | dept_name  |
| ------- | ---------- |
| 10      | CSE        |
| 20      | ECE        |
| 40      | Mechanical |

### 1.1 INNER JOIN

Returns only rows that have matching values in both tables.

```sql
SELECT e.name, d.dept_name
FROM Employees e
INNER JOIN Departments d
ON e.dept_id = d.dept_id;
```

Result:

| name   | dept_name |
| ------ | --------- |
| Harsha | CSE       |
| Rahul  | ECE       |

**Remember:** Only matching records are returned.

### 1.2 LEFT JOIN

Returns every row from the left table and matching rows from the right table.

If there is no match, right-table columns contain NULL.

```sql
SELECT e.name, d.dept_name
FROM Employees e
LEFT JOIN Departments d
ON e.dept_id = d.dept_id;
```

Result:

| name   | dept_name |
| ------ | --------- |
| Harsha | CSE       |
| Rahul  | ECE       |
| Priya  | NULL      |
| Alex   | NULL      |

**Remember:** All left-table records are preserved.

### 1.3 RIGHT JOIN

Returns every row from the right table and matching rows from the left table.

```sql
SELECT e.name, d.dept_name
FROM Employees e
RIGHT JOIN Departments d
ON e.dept_id = d.dept_id;
```

Result:

| name   | dept_name  |
| ------ | ---------- |
| Harsha | CSE        |
| Rahul  | ECE        |
| NULL   | Mechanical |

**Remember:** All right-table records are preserved.

### 1.4 FULL OUTER JOIN

Returns all matching and non-matching records from both tables.

```sql
SELECT e.name, d.dept_name
FROM Employees e
FULL OUTER JOIN Departments d
ON e.dept_id = d.dept_id;
```

Result:

| name   | dept_name  |
| ------ | ---------- |
| Harsha | CSE        |
| Rahul  | ECE        |
| Priya  | NULL       |
| Alex   | NULL       |
| NULL   | Mechanical |

**Important:** MySQL does not directly support FULL OUTER JOIN. It can be simulated using LEFT JOIN and RIGHT JOIN with UNION.

```sql
SELECT e.name, d.dept_name
FROM Employees e
LEFT JOIN Departments d
ON e.dept_id = d.dept_id

UNION

SELECT e.name, d.dept_name
FROM Employees e
RIGHT JOIN Departments d
ON e.dept_id = d.dept_id;
```

### 1.5 CROSS JOIN

Returns the Cartesian product of both tables.

Every row from the first table is combined with every row from the second table.

```sql
SELECT e.name, d.dept_name
FROM Employees e
CROSS JOIN Departments d;
```

If the first table has 4 rows and the second has 3 rows:

Total rows = 4 × 3 = 12.

### 1.6 SELF JOIN

A SELF JOIN joins a table with itself.

It is useful when records in the same table are related.

Example:

**Employee**

| id  | name  | manager_id |
| --- | ----- | ---------- |
| 1   | Arun  | NULL       |
| 2   | Rahul | 1          |
| 3   | Priya | 1          |
| 4   | Kiran | 2          |

```sql
SELECT
    e.name AS employee,
    m.name AS manager
FROM Employee e
LEFT JOIN Employee m
ON e.manager_id = m.id;
```

Result:

| employee | manager |
| -------- | ------- |
| Arun     | NULL    |
| Rahul    | Arun    |
| Priya    | Arun    |
| Kiran    | Rahul   |

**Remember:** SELF JOIN uses aliases to represent the same table in different roles.

---

## 2. Difference Between JOIN Types

| JOIN            | Records returned           |
| --------------- | -------------------------- |
| INNER JOIN      | Matching records only      |
| LEFT JOIN       | All left + matching right  |
| RIGHT JOIN      | All right + matching left  |
| FULL OUTER JOIN | All records from both      |
| CROSS JOIN      | Every possible combination |
| SELF JOIN       | Table joined with itself   |

## 3. NULL Handling in JOINs

NULL represents a missing or unknown value.

Important points:

1. NULL is not equal to zero.
2. NULL is not an empty string.
3. Use IS NULL to check for NULL.
4. Use IS NOT NULL to exclude NULL values.
5. `NULL = NULL` does not evaluate to TRUE.
6. An equality JOIN condition does not match NULL values.

Example:

```sql
SELECT *
FROM Employees
WHERE dept_id IS NULL;
```

Find employees without matching departments:

```sql
SELECT e.name
FROM Employees e
LEFT JOIN Departments d
ON e.dept_id = d.dept_id
WHERE d.dept_id IS NULL;
```

This is called an ANTI JOIN pattern.

**Important:** Test a non-nullable key from the right table in the WHERE condition. Otherwise, you may incorrectly classify unmatched records.

---

## 4. What Are Subqueries?

A subquery is a query written inside another SQL query.

The inner query produces a result that the outer query uses.

### 4.1 Single-row subquery

Find employees earning more than the company's average salary.

```sql
SELECT name, salary
FROM Employee
WHERE salary > (
    SELECT AVG(salary)
    FROM Employee
);
```

### 4.2 Multi-row subquery with IN

Find employees working in departments that have employees earning above 80000.

```sql
SELECT name, dept_id
FROM Employee
WHERE dept_id IN (
    SELECT dept_id
    FROM Employee
    WHERE salary > 80000
);
```

### 4.3 EXISTS

EXISTS checks whether the subquery returns at least one row.

```sql
SELECT c.name
FROM Customers c
WHERE EXISTS (
    SELECT 1
    FROM Orders o
    WHERE o.customer_id = c.id
);
```

### 4.4 NOT EXISTS

Find customers who have never placed an order.

```sql
SELECT c.name
FROM Customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM Orders o
    WHERE o.customer_id = c.id
);
```

### 4.5 Correlated subquery

A correlated subquery refers to a column from the outer query.

Example:

```sql
SELECT e.name, e.salary
FROM Employee e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM Employee e2
    WHERE e2.dept_id = e.dept_id
);
```

This finds employees earning more than their own department's average salary.

---

## 5. LeetCode Solutions

### LC 175 — Combine Two Tables

**Concept:** LEFT JOIN

```sql
SELECT
    p.firstName,
    p.lastName,
    a.city,
    a.state
FROM Person p
LEFT JOIN Address a
ON p.personId = a.personId;
```

**Logic:**

- Person is the primary table.
- Every person must appear in the result.
- Address information is optional.
- LEFT JOIN preserves people without addresses.

### LC 181 — Employees Earning More Than Their Managers

**Concept:** SELF JOIN

```sql
SELECT e.name AS Employee
FROM Employee e
JOIN Employee m
ON e.managerId = m.id
WHERE e.salary > m.salary;
```

**Logic:**

- Join Employee with itself.
- `e` represents the employee.
- `m` represents the manager.
- Compare their salaries.

### LC 183 — Customers Who Never Order

**Concept:** LEFT JOIN + IS NULL

```sql
SELECT c.name AS Customers
FROM Customers c
LEFT JOIN Orders o
ON c.id = o.customerId
WHERE o.id IS NULL;
```

Alternative:

```sql
SELECT c.name AS Customers
FROM Customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM Orders o
    WHERE o.customerId = c.id
);
```

**Logic:** Find customers for whom no matching order exists.

### LC 197 — Rising Temperature

**Concept:** SELF JOIN + DATE_SUB

```sql
SELECT w1.id
FROM Weather w1
JOIN Weather w2
ON w1.recordDate = DATE_ADD(w2.recordDate, INTERVAL 1 DAY)
WHERE w1.temperature > w2.temperature;
```

**Logic:**

- `w1` represents today's record.
- `w2` represents yesterday's record.
- Match consecutive dates.
- Return today's ID when today's temperature is higher.

---

## 6. Practice Queries

Use these as independent exercises.

### Question 1: SELF JOIN

Display employee names along with their manager names.

### Question 2: SELF JOIN

Find employees earning more than their managers.

### Question 3: ANTI JOIN

Find customers who have never placed an order using LEFT JOIN and IS NULL.

### Question 4: NOT EXISTS

Solve the same customer problem using NOT EXISTS.

### Question 5: Subquery

Find employees earning more than the overall average salary.

### Question 6: Correlated Subquery

Find employees earning more than the average salary of their respective departments.

### Question 7: IN Subquery

Find employees who belong to departments where at least one employee earns more than 80000.

### Question 8: SELF JOIN + Date Comparison

Find weather records where today's temperature is greater than yesterday's.

---

## 7. Day 2 Completion Checklist

- [ ] Watch Gate Smashers Lec-43.
- [ ] Watch Gate Smashers Lec-45.
- [ ] Understand all six JOIN types.
- [ ] Understand NULL handling.
- [ ] Solve LeetCode 175.
- [ ] Solve LeetCode 181.
- [ ] Solve LeetCode 183.
- [ ] Solve LeetCode 197.
- [ ] Complete eight practice queries.
- [ ] Update the 180-day tracker.

## 8. Key Takeaways

- INNER JOIN = Matching records.
- LEFT JOIN = Preserve left table.
- RIGHT JOIN = Preserve right table.
- FULL OUTER JOIN = Preserve both tables.
- CROSS JOIN = Cartesian product.
- SELF JOIN = Same table joined with itself.
- IS NULL = Check missing values.
- NOT EXISTS = Check absence of matching records.
- Subquery = Query inside another query.
- Correlated subquery = Inner query references outer query.

**Day 2 Goal:** Understand the logic behind JOINs and subqueries so you can solve SQL interview questions independently.
