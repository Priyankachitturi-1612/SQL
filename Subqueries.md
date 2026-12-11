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

## **5. Important operators used with subqueries**

| Operator     | Purpose                          |
| ------------ | -------------------------------- |
| `=`          | Matches a single value           |
| `>`          | Greater than                     |
| `<`          | Less than                        |
| `IN`         | Matches any value in a list      |
| `NOT IN`     | Excludes matching values         |
| `ANY`        | Compares with at least one value |
| `ALL`        | Compares with every value        |
| `EXISTS`     | Checks whether rows exist        |
| `NOT EXISTS` | Checks whether rows do not exist |

Note: `ANY` and `ALL` are not supported in SQLite, so avoid those examples in your SQLite Online Compiler.

## **6. Difference between JOIN and Subquery**

| JOIN                                       | Subquery                                      |
| ------------------------------------------ | --------------------------------------------- |
| Combines data from multiple tables.        | Uses one query inside another.                |
| Uses JOIN conditions.                      | Uses parentheses.                             |
| Can retrieve columns from multiple tables. | Can return values used by the outer query.    |
| Often useful for combining related data.   | Often useful for filtering or comparing data. |

## **7. Practice Questions**

Try these 10 questions using the Students table above.

1. Find students who scored more than 80 marks using a subquery.
2. Find the student who scored the minimum marks.
3. Find students whose marks are greater than the average marks.
4. Find students who belong to the IT department using a subquery.
5. Find students whose age is equal to the maximum age.
6. Find students who scored less than the maximum marks.
7. Find students who belong to departments having more than one student.
8. Find students whose marks are greater than their department's average marks.
9. Find students who have the same age as Priya.
10. Find students who do not belong to the HR department using a subquery.

**Important teaching point:** Always explain the inner query first, calculate or display its result, and then execute the outer query. This makes subqueries much easier for beginners to understand.
