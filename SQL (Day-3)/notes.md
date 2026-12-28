# Day 3 Night – DBMS Normalization (1NF to BCNF)

**Time:** 9:00 PM  
**Subject:** Database Management Systems (DBMS)  
**Topic:** Functional Dependencies and Normalization  
**Video:** [Gate Smashers – Normalization](https://www.youtube.com/watch?v=EGEwkad_llA)

---

## 1. Learning Objectives

By the end of this session, you should understand:

1. Functional Dependencies (FDs).
2. Super Keys and Candidate Keys.
3. Prime and Non-Prime Attributes.
4. First Normal Form (1NF).
5. Second Normal Form (2NF).
6. Third Normal Form (3NF).
7. Boyce-Codd Normal Form (BCNF).
8. Lossless decomposition and dependency preservation.

---

## 2. Functional Dependency (FD)

A Functional Dependency describes a relationship between attributes in a table.

If attribute A determines attribute B, we write:

```text
A → B
```

This means that for every value of A, there must be exactly one corresponding value of B.

### Example

Consider a STUDENT table:

| Student_ID | Student_Name | Department |
| ---------- | ------------ | ---------- |
| 101        | Rahul        | CSE        |
| 102        | Priya        | ECE        |
| 103        | Arjun        | CSE        |

Here:

```text
Student_ID → Student_Name
Student_ID → Department
```

A Student_ID uniquely determines the student's name and department.

### Types of Functional Dependencies

**1. Trivial Functional Dependency**

A dependency is trivial when the right-hand side is already included in the left-hand side.

```text
AB → A
AB → B
```

**2. Non-Trivial Functional Dependency**

A dependency is non-trivial when the right-hand side is not included in the left-hand side.

```text
A → B
```

**3. Full Functional Dependency**

An attribute depends on the complete candidate key, not just a part of it.

```text
(A, B) → C
```

**4. Partial Dependency**

A non-prime attribute depends on only a part of a composite candidate key.

```text
(A, B) → C
A → C
```

Here, C depends on only A.

**5. Transitive Dependency**

An attribute depends on another attribute through an intermediate attribute.

```text
A → B
B → C

Therefore:
A → C
```

---

## 3. Keys in DBMS

### Super Key

A super key is any set of attributes that uniquely identifies every row in a table.

Example:

```text
Student_ID
Student_ID + Student_Name
Student_ID + Department
```

All can be super keys if Student_ID is unique.

### Candidate Key

A candidate key is a minimal super key.

It must uniquely identify every row, and no attribute can be removed from it without losing uniqueness.

### Primary Key

A primary key is the candidate key selected to identify records in a table.

### Prime Attribute

An attribute that is part of at least one candidate key.

### Non-Prime Attribute

An attribute that is not part of any candidate key.

---

## 4. Normalization

Normalization is the process of organizing database tables to:

- Reduce data redundancy.
- Avoid insertion anomalies.
- Avoid update anomalies.
- Avoid deletion anomalies.
- Improve database consistency.

### Types of Anomalies

**1. Insertion Anomaly**

Difficulty inserting data because some other information is unavailable.

**2. Update Anomaly**

The same information must be updated in multiple rows.

**3. Deletion Anomaly**

Deleting one record accidentally removes other useful information.

---

## 5. First Normal Form (1NF)

A table is in 1NF when:

1. Every cell contains a single atomic value.
2. There are no repeating groups.
3. Each column contains values of a consistent type.

### Example: Not in 1NF

| Student_ID | Student_Name | Phone      |
| ---------- | ------------ | ---------- |
| 101        | Rahul        | 9876, 8765 |
| 102        | Priya        | 7654       |

The Phone column contains multiple values in one cell.

### Convert into 1NF

| Student_ID | Student_Name | Phone |
| ---------- | ------------ | ----- |
| 101        | Rahul        | 9876  |
| 101        | Rahul        | 8765  |
| 102        | Priya        | 7654  |

Now each cell contains one value.

---

## 6. Second Normal Form (2NF)

A table is in 2NF when:

1. It is already in 1NF.
2. It has no partial dependency of a non-prime attribute on any candidate key.

### Example

Consider:

```text
ENROLLMENT(Student_ID, Course_ID, Student_Name, Course_Name, Grade)
```

Candidate key:

```text
(Student_ID, Course_ID)
```

Functional dependencies:

```text
Student_ID → Student_Name
Course_ID → Course_Name
(Student_ID, Course_ID) → Grade
```

Student_Name depends only on Student_ID.

Course_Name depends only on Course_ID.

These are partial dependencies.

### Decomposition

**STUDENT**

| Student_ID | Student_Name |
| ---------- | ------------ |
| 101        | Rahul        |
| 102        | Priya        |

**COURSE**

| Course_ID | Course_Name |
| --------- | ----------- |
| C01       | DBMS        |
| C02       | Java        |

**ENROLLMENT**

| Student_ID | Course_ID | Grade |
| ---------- | --------- | ----- |
| 101        | C01       | A     |
| 102        | C02       | B     |

The partial dependencies have been removed.

---

## 7. Third Normal Form (3NF)

A table is in 3NF when:

1. It is already in 2NF.
2. It has no transitive dependency of non-prime attributes on candidate keys.

Formal condition:

For every non-trivial FD X → A, at least one must be true:

- X is a super key.
- A is a prime attribute.

### Example

Consider:

```text
STUDENT(Student_ID, Student_Name, Department_ID, Department_Name)
```

Functional dependencies:

```text
Student_ID → Student_Name
Student_ID → Department_ID
Department_ID → Department_Name
```

Here:

```text
Student_ID → Department_ID → Department_Name
```

Department_Name depends transitively on Student_ID.

### Decomposition

**STUDENT**

```text
STUDENT(Student_ID, Student_Name, Department_ID)
```

**DEPARTMENT**

```text
DEPARTMENT(Department_ID, Department_Name)
```

The transitive dependency has been removed.

---

## 8. Boyce-Codd Normal Form (BCNF)

BCNF is a stronger version of 3NF.

A relation is in BCNF if, for every non-trivial functional dependency:

```text
X → Y
```

X must be a super key.

### Example

Consider:

```text
R(Student, Course, Instructor)
```

Functional dependencies:

```text
(Student, Course) → Instructor
Instructor → Course
```

Candidate keys:

```text
(Student, Course)
(Student, Instructor)
```

Instructor is not a super key, so:

```text
Instructor → Course
```

violates BCNF.

However, Course is a prime attribute because it belongs to a candidate key. Therefore, the relation satisfies 3NF.

### Decomposition

```text
R1(Instructor, Course)
R2(Student, Instructor)
```

Both resulting relations satisfy BCNF under the given dependencies.

---

## 9. Comparison of Normal Forms

| Normal Form | Main Condition                                      |
| ----------- | --------------------------------------------------- |
| 1NF         | Atomic values; no repeating groups                  |
| 2NF         | 1NF + no partial dependency of non-prime attributes |
| 3NF         | 2NF + formal 3NF FD condition                       |
| BCNF        | Every non-trivial FD determinant is a super key     |

### Important Exam Points

- Every BCNF relation is in 3NF.
- Every 3NF relation is in 2NF.
- Every 2NF relation is in 1NF.
- BCNF is stricter than 3NF.
- A 3NF relation may not be in BCNF.
- A candidate key is a minimal super key.

---

## 10. Practice Questions – Highest Normal Form

For each question, identify candidate keys, prime attributes and the highest normal form.

### Q1

```text
R(A, B, C)

FDs:
AB → C
```

### Q2

```text
R(A, B, C)

FDs:
A → C
AB → C
```

### Q3

```text
R(A, B, C)

FDs:
A → B
B → C
```

### Q4

```text
R(A, B, C)

FDs:
AB → C
C → A
```

### Q5

```text
R(A, B, C)

FDs:
A → B
A → C
```

---

## 11. Decomposition Practice

### Exercise 1: Student-Course Database

Original relation:

```text
STUDENT_COURSE(
    Student_ID,
    Student_Name,
    Course_ID,
    Course_Name,
    Instructor_ID,
    Instructor_Name,
    Grade
)
```

Functional dependencies:

```text
Student_ID → Student_Name

Course_ID → Course_Name

Instructor_ID → Instructor_Name

Course_ID → Instructor_ID

(Student_ID, Course_ID) → Grade
```

Tasks:

1. Identify the candidate key.
2. Identify partial dependencies.
3. Identify transitive dependencies.
4. Decompose the relation into suitable tables.
5. Check whether the decomposition is lossless.
6. Check the normal form of each resulting relation.

Suggested decomposition:

```text
STUDENT(Student_ID, Student_Name)

COURSE(Course_ID, Course_Name, Instructor_ID)

INSTRUCTOR(Instructor_ID, Instructor_Name)

ENROLLMENT(Student_ID, Course_ID, Grade)
```

### Exercise 2: Order and Product Database

Original relation:

```text
ORDER_DETAILS(
    Order_ID,
    Product_ID,
    Product_Name,
    Supplier_ID,
    Supplier_Name,
    Quantity
)
```

Functional dependencies:

```text
Product_ID → Product_Name

Product_ID → Supplier_ID

Supplier_ID → Supplier_Name

(Order_ID, Product_ID) → Quantity
```

Tasks:

1. Identify the candidate key.
2. Identify partial dependencies.
3. Identify transitive dependencies.
4. Decompose the relation.
5. Check lossless decomposition.
6. Identify the highest normal form of each resulting table.

Suggested decomposition:

```text
PRODUCT(Product_ID, Product_Name, Supplier_ID)

SUPPLIER(Supplier_ID, Supplier_Name)

ORDER_ITEM(Order_ID, Product_ID, Quantity)
```

---

## 12. Quick Revision

```text
1NF  → Atomic values
2NF  → No partial dependency of non-prime attributes
3NF  → For every non-trivial X → A:
       X is a super key OR A is prime
BCNF → Every determinant must be a super key
```

### Remember

```text
1NF < 2NF < 3NF < BCNF
```

The higher the normal form, the stronger the restrictions on redundancy-causing dependencies.

---

## 13. Day 3 Completion Checklist

- [ ] Watched the Gate Smashers normalization lecture.
- [ ] Understood functional dependencies.
- [ ] Understood super keys and candidate keys.
- [ ] Practised attribute identification.
- [ ] Understood 1NF.
- [ ] Understood 2NF.
- [ ] Understood 3NF.
- [ ] Understood BCNF.
- [ ] Solved all 5 highest-normal-form questions.
- [ ] Attempted both decomposition exercises.

**Day 3 Status:** Not completed until the learning and practice tasks are done.

**Next Session:** Day 4 – DBMS Transactions and ACID Properties.
