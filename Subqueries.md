# **Subqueries in SQL**

## **1. What is a Subquery?**

A **Subquery** is a query written inside another SQL query.

In simple words, a subquery is a query within a query.

- **Inner Query:** The query written inside another query.
- **Outer Query:** The main query that uses the result of the inner query.

A subquery is always enclosed within parentheses `()`.

**Syntax:**

```
SELECT column_name
FROM table_name
WHERE column_name = (
    SELECT column_name
    FROM table_name
    WHERE condition
);
```

## **2. Let's create a table**

We will use the same Students table for all examples.

**Step 1: Create Table**

```
CREATE TABLE Students (
    ID INTEGER,
    Name TEXT,
    Age INTEGER,
    Department TEXT,
    Marks INTEGER
);
```

**Step 2: Insert Values**

```
INSERT INTO Students VALUES
(101, 'Ravi', 20, 'IT', 85),
(102, 'Priya', 21, 'HR', 90),
(103, 'Arun', 19, 'IT', 75),
(104, 'Sneha', 22, 'HR', 95),
(105, 'Kiran', 20, 'IT', 80),
(106, 'Divya', 21, 'Sales', 88);
```

**Step 3: Display Table**

```
SELECT * FROM Students;
```

**Output:**

| ID  | Name  | Age | Department | Marks |
| --- | ----- | --- | ---------- | ----- |
| 101 | Ravi  | 20  | IT         | 85    |
| 102 | Priya | 21  | HR         | 90    |
| 103 | Arun  | 19  | IT         | 75    |
| 104 | Sneha | 22  | HR         | 95    |
| 105 | Kiran | 20  | IT         | 80    |
| 106 | Divya | 21  | Sales      | 88    |

## **3. Types of Subqueries**

Let's understand different types with examples.

### **1. Single Row Subquery**

A single-row subquery returns only one row as the result.

**Example 1: Find students who scored more than the average marks.**

```
SELECT Name, Marks
FROM Students
WHERE Marks > (
    SELECT AVG(Marks)
    FROM Students
);
```

**Explanation:**

Inner query:

```
SELECT AVG(Marks)
FROM Students;
```

Calculation:

\\[ \frac{85+90+75+95+80+88}{6}=85.5 \\]

The inner query returns 85.5.

Outer query:

```
SELECT Name, Marks
FROM Students
WHERE Marks > 85.5;
```

**Output:**

| Name  | Marks |
| ----- | ----- |
| Priya | 90    |
| Sneha | 95    |
| Divya | 88    |

**Example 2: Find students who scored the maximum marks.**

```
SELECT Name, Marks
FROM Students
WHERE Marks = (
    SELECT MAX(Marks)
    FROM Students
);
```

Output:

| Name  | Marks |
| ----- | ----- |
| Sneha | 95    |

### **2. Multiple Row Subquery**

A multiple-row subquery returns more than one row.

We generally use operators such as `IN`, `ANY`, and `ALL` depending on the SQL database.

**Example 3: Find students who belong to departments where students are older than 21.**

```
SELECT Name, Department
FROM Students
WHERE Department IN (
    SELECT Department
    FROM Students
    WHERE Age > 21
);
```

Inner query:

```
SELECT Department
FROM Students
WHERE Age > 21;
```

Result: HR

Outer query finds all students belonging to HR.

**Output:**

| Name  | Department |
| ----- | ---------- |
| Priya | HR         |
| Sneha | HR         |

**Example 4: Find students who scored more than all students in the Sales department.**

```
SELECT Name, Marks
FROM Students
WHERE Marks > ALL (
    SELECT Marks
    FROM Students
    WHERE Department = 'Sales'
);
```

Output:

| Name  | Marks |
| ----- | ----- |
| Ravi  | 85    |
| Priya | 90    |
| Sneha | 95    |
| Kiran | 80    |

Here, the Sales department has Divya with 88 marks, so the correct output should actually be:

| Name  | Marks |
| ----- | ----- |
| Priya | 90    |
| Sneha | 95    |

### **3. Multiple Column Subquery**

A multiple-column subquery returns more than one column.

**Example 5: Find students who have the same department and age as Ravi.**

```
SELECT Name, Age, Department
FROM Students
WHERE (Age, Department) = (
    SELECT Age, Department
    FROM Students
    WHERE Name = 'Ravi'
);
```

Output:

| Name  | Age | Department |
| ----- | --- | ---------- |
| Ravi  | 20  | IT         |
| Kiran | 20  | IT         |

Note: SQLite supports row-value comparisons like this.

### **4. Correlated Subquery**

A correlated subquery depends on the outer query.

Unlike a normal subquery, it uses a value from the outer query.

**Example 6: Find students who scored more than the average marks of their own department.**

```
SELECT Name, Department, Marks
FROM Students S1
WHERE Marks > (
    SELECT AVG(Marks)
    FROM Students S2
    WHERE S1.Department = S2.Department
);
```

**Explanation:**

1. Outer query takes a student.
2. Inner query calculates the average marks of that student's department.
3. It compares the student's marks with that average.
4. If marks are greater, the student is displayed.

**Output:**

| Name  | Department | Marks |
| ----- | ---------- | ----- |
| Priya | HR         | 90    |
| Sneha | HR         | 95    |
| Ravi  | IT         | 85    |

## **4. Subquery using different SQL clauses**

Subqueries can be used in different places.

**Example 7: Subquery in SELECT**

```
SELECT Name, Marks,
       (SELECT AVG(Marks) FROM Students) AS Average_Marks
FROM Students;
```

This displays every student's marks along with the overall average.

**Example 8: Subquery in FROM**

```
SELECT *
FROM (
    SELECT Name, Marks
    FROM Students
    WHERE Marks > 80
) AS Result;
```

Output:

| Name  | Marks |
| ----- | ----- |
| Ravi  | 85    |
| Priya | 90    |
| Sneha | 95    |
| Divya | 88    |

**Example 9: Subquery using EXISTS**

```
SELECT Name
FROM Students S1
WHERE EXISTS (
    SELECT 1
    FROM Students S2
    WHERE S1.Department = S2.Department
    AND S2.Marks > 90
);
```

This checks whether at least one student in the same department scored above 90.

Output:

| Name  |
| ----- |
| Priya |
| Sneha |

# **Multiple-Level Nested Queries in SQL**

## **1. What is a Multiple-Level Nested Query?**

A **Multiple-Level Nested Query** is a SQL query in which one subquery is written inside another subquery, creating two or more levels of nesting.

In simple words, a query contains another query, and that inner query contains one more query.

For example:

- Level 1: Innermost query executes first.
- Level 2: Middle query uses the Level 1 result.
- Level 3: Outer query uses the Level 2 result.

**General syntax:**

```
SELECT column_name
FROM table_name
WHERE column_name = (
    SELECT column_name
    FROM table_name
    WHERE column_name = (
        SELECT column_name
        FROM table_name
        WHERE condition
    )
);
```

Let's understand with practical examples.

## **2. Create tables**

We will use the same Students table for all examples.

**Step 1: Create table**

```
CREATE TABLE Students (
    ID INTEGER,
    Name TEXT,
    Age INTEGER,
    Department TEXT,
    Marks INTEGER
);
```

**Step 2: Insert values**

```
INSERT INTO Students VALUES
(101, 'Ravi', 20, 'IT', 85),
(102, 'Priya', 21, 'HR', 90),
(103, 'Arun', 19, 'IT', 75),
(104, 'Sneha', 22, 'HR', 95),
(105, 'Kiran', 20, 'IT', 80),
(106, 'Divya', 21, 'Sales', 88),
(107, 'Manoj', 23, 'Sales', 70),
(108, 'Anu', 20, 'HR', 92),
(109, 'Rahul', 22, 'IT', 96),
(110, 'Pooja', 21, 'Sales', 78);
```

**Step 3: Display table**

```
SELECT * FROM Students;
```

| ID  | Name  | Age | Department | Marks |
| --- | ----- | --- | ---------- | ----- |
| 101 | Ravi  | 20  | IT         | 85    |
| 102 | Priya | 21  | HR         | 90    |
| 103 | Arun  | 19  | IT         | 75    |
| 104 | Sneha | 22  | HR         | 95    |
| 105 | Kiran | 20  | IT         | 80    |
| 106 | Divya | 21  | Sales      | 88    |
| 107 | Manoj | 23  | Sales      | 70    |
| 108 | Anu   | 20  | HR         | 92    |
| 109 | Rahul | 22  | IT         | 96    |
| 110 | Pooja | 21  | Sales      | 78    |

# **3. Multiple-Level Nested Query Examples**

## **Example 1: Find students who scored more than the average marks of the department having the highest average marks.**

3 levels

**SQL Code:**

```
SELECT Name, Marks
FROM Students
WHERE Marks > (
    SELECT AVG(Marks)
    FROM Students
    WHERE Department = (
        SELECT Department
        FROM Students
        GROUP BY Department
        ORDER BY AVG(Marks) DESC
        LIMIT 1
    )
);
```

**Execution step by step:**

**Level 1 – Find the department with the highest average marks.**

```
SELECT Department
FROM Students
GROUP BY Department
ORDER BY AVG(Marks) DESC
LIMIT 1;
```

Output:

| Department |
| ---------- |
| HR         |

**Level 2 – Find the average marks of HR.**

```
SELECT AVG(Marks)
FROM Students
WHERE Department = 'HR';
```

Calculation:

\\[ (90+95+92)/3=92.33 \\]

Output:

| AVG(Marks) |
| ---------- |
| 92.33      |

**Level 3 – Find students who scored above 92.33.**

```
SELECT Name, Marks
FROM Students
WHERE Marks > 92.33;
```

Output:

| Name  | Marks |
| ----- | ----- |
| Sneha | 95    |
| Rahul | 96    |

## **Example 2: Find students who belong to the department of the student who scored the second-highest marks.**

3 levels

**SQL Code:**

```
SELECT Name, Department, Marks
FROM Students
WHERE Department = (
    SELECT Department
    FROM Students
    WHERE Marks = (
        SELECT MAX(Marks)
        FROM Students
        WHERE Marks < (
            SELECT MAX(Marks)
            FROM Students
        )
    )
);
```

**Execution:**

Level 1: Find the highest marks.

```
SELECT MAX(Marks) FROM Students;
```

Output: 96

Level 2: Find the second-highest marks.

```
SELECT MAX(Marks)
FROM Students
WHERE Marks < 96;
```

Output: 95

Level 3: Find the department of the student who scored 95.

```
SELECT Department
FROM Students
WHERE Marks = 95;
```

Output: HR

**Final Output:**

| Name  | Department | Marks |
| ----- | ---------- | ----- |
| Priya | HR         | 90    |
| Sneha | HR         | 95    |
| Anu   | HR         | 92    |

## **Example 3: Find students who scored more than the average marks of the oldest student's department.**

3 levels

**SQL Code:**

```
SELECT Name, Marks, Department
FROM Students
WHERE Marks > (
    SELECT AVG(Marks)
    FROM Students
    WHERE Department = (
        SELECT Department
        FROM Students
        WHERE Age = (
            SELECT MAX(Age)
            FROM Students
        )
    )
);
```

**Execution:**

Level 1: Find the maximum age.

```
SELECT MAX(Age) FROM Students;
```

Output: 23

Level 2: Find the department of the oldest student.

```
SELECT Department
FROM Students
WHERE Age = 23;
```

Output: Sales

Level 3: Find average marks of Sales.

```
SELECT AVG(Marks)
FROM Students
WHERE Department = 'Sales';
```

Calculation:

\\[ (88+70+78)/3=78.67 \\]

Final query finds students scoring above 78.67.

**Output:**

| Name  | Marks | Department |
| ----- | ----- | ---------- |
| Ravi  | 85    | IT         |
| Priya | 90    | HR         |
| Sneha | 95    | HR         |
| Kiran | 80    | IT         |
| Divya | 88    | Sales      |
| Anu   | 92    | HR         |
| Rahul | 96    | IT         |

## **Example 4: Find students who scored more than the minimum marks of the department having the highest average marks.**

3 levels

**SQL Code:**

```
SELECT Name, Marks
FROM Students
WHERE Marks > (
    SELECT MIN(Marks)
    FROM Students
    WHERE Department = (
        SELECT Department
        FROM Students
        GROUP BY Department
        ORDER BY AVG(Marks) DESC
        LIMIT 1
    )
);
```

**Execution:**

Level 1: Find the department with the highest average marks.

Output: HR

Level 2: Find minimum marks in HR.

```
SELECT MIN(Marks)
FROM Students
WHERE Department = 'HR';
```

Output: 90

Level 3: Find students who scored more than 90.

**Final Output:**

| Name  | Marks |
| ----- | ----- |
| Sneha | 95    |
| Anu   | 92    |
| Rahul | 96    |

## **Example 5: Find students who belong to the department having the lowest average marks.**

2 levels

**SQL Code:**

```
SELECT Name, Department, Marks
FROM Students
WHERE Department = (
    SELECT Department
    FROM Students
    GROUP BY Department
    ORDER BY AVG(Marks) ASC
    LIMIT 1
);
```

**Inner Query:**

```
SELECT Department
FROM Students
GROUP BY Department
ORDER BY AVG(Marks) ASC
LIMIT 1;
```

Department averages:

| Department | Average Marks |
| ---------- | ------------- |
| IT         | 84            |
| HR         | 92.33         |
| Sales      | 78.67         |

Output: Sales

**Outer Query Output:**

| Name  | Department | Marks |
| ----- | ---------- | ----- |
| Divya | Sales      | 88    |
| Manoj | Sales      | 70    |
| Pooja | Sales      | 78    |

## **Example 6: Find the department whose highest-scoring student is also the oldest student in the entire college.**

3 levels

**SQL Code:**

```
SELECT Department
FROM Students
WHERE Marks = (
    SELECT MAX(Marks)
    FROM Students
    WHERE Age = (
        SELECT MAX(Age)
        FROM Students
    )
);
```

Execution:

Level 1: Find the maximum age.

```
SELECT MAX(Age) FROM Students;
```

Output: 23

Level 2: Find the highest marks among students aged 23.

```
SELECT MAX(Marks)
FROM Students
WHERE Age = 23;
```

Output: 70

Level 3: Find the department of the student who scored 70.

```
SELECT Department
FROM Students
WHERE Marks = 70;
```

Output: Sales

**Final Output:**

| Department |
| ---------- |
| Sales      |

## **Example 7: Find students who scored more than the average marks of the department having the youngest student.**

3 levels

**SQL Code:**

```
SELECT Name, Marks
FROM Students
WHERE Marks > (
    SELECT AVG(Marks)
    FROM Students
    WHERE Department = (
        SELECT Department
        FROM Students
        WHERE Age = (
            SELECT MIN(Age)
            FROM Students
        )
    )
);
```

Execution:

1. Minimum age = 19.
2. Department of the youngest student = IT.
3. Average IT marks = (85 + 75 + 80 + 96) / 4 = 84.

**Final Output:**

| Name  | Marks |
| ----- | ----- |
| Ravi  | 85    |
| Priya | 90    |
| Sneha | 95    |
| Divya | 88    |
| Anu   | 92    |
| Rahul | 96    |

## **Example 8: Find students who scored the third-highest distinct marks.**

3 levels

**SQL Code:**

```
SELECT Name, Marks
FROM Students
WHERE Marks = (
    SELECT MAX(Marks)
    FROM Students
    WHERE Marks < (
        SELECT MAX(Marks)
        FROM Students
        WHERE Marks < (
            SELECT MAX(Marks)
            FROM Students
        )
    )
);
```

Execution:

| Level   | Query result |
| ------- | ------------ |
| Level 1 | 96           |
| Level 2 | 95           |
| Level 3 | 92           |

**Final Output:**

| Name | Marks |
| ---- | ----- |
| Anu  | 92    |

# **4. Understanding the execution flow**

This is how multiple-level nested queries work:

## **Three-level nested query**

**Level 1 – Innermost query**

Find the required value from the table.

Executes first

**Level 2 – Middle query**

Uses the result from Level 1 to calculate another result.

Executes second

**Level 3 – Outer query**

Uses the result from Level 2 to retrieve final records.



