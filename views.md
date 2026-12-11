# **VIEWS in SQL**

## **1. What is a VIEW in SQL?**

A **VIEW** in SQL is a virtual table created using the result of a SQL query.

A VIEW does not normally store the actual data separately. It stores the SQL query, and whenever we access the VIEW, it displays data from the original table(s).

In simple words, a VIEW allows us to save a SQL query and use it like a table.

### **Real-time example**

Suppose a college has a Students table containing:

- Student ID
- Student Name
- Age
- Department
- Marks
- City

But the college receptionist only needs Student ID, Name and Department.

Instead of displaying all columns every time, we can create a VIEW containing only those three columns.

## **2. Syntax of VIEW**

```
CREATE VIEW view_name AS
SELECT column1, column2
FROM table_name
WHERE condition;
```

To display a VIEW:

```
SELECT * FROM view_name;
```

To delete a VIEW:

```
DROP VIEW view_name;
```

# **3. Create a table**

We will use the same Students table for all examples.

### **Step 1: Create table**

```
CREATE TABLE Students (
    ID INTEGER,
    Name TEXT,
    Age INTEGER,
    Department TEXT,
    Marks INTEGER,
    City TEXT
);
```

### **Step 2: Insert records**

```
INSERT INTO Students VALUES
(101, 'Ravi', 20, 'IT', 85, 'Chennai'),
(102, 'Priya', 21, 'HR', 90, 'Hyderabad'),
(103, 'Arun', 19, 'IT', 75, 'Bangalore'),
(104, 'Sneha', 22, 'HR', 95, 'Chennai'),
(105, 'Kiran', 20, 'IT', 80, 'Hyderabad'),
(106, 'Divya', 21, 'Sales', 88, 'Bangalore'),
(107, 'Manoj', 23, 'Sales', 70, 'Chennai'),
(108, 'Anu', 20, 'HR', 92, 'Bangalore');
```

### **Step 3: Display table**

```
SELECT * FROM Students;
```

**Output:**

| ID  | Name  | Age | Department | Marks | City      |
| --- | ----- | --- | ---------- | ----- | --------- |
| 101 | Ravi  | 20  | IT         | 85    | Chennai   |
| 102 | Priya | 21  | HR         | 90    | Hyderabad |
| 103 | Arun  | 19  | IT         | 75    | Bangalore |
| 104 | Sneha | 22  | HR         | 95    | Chennai   |
| 105 | Kiran | 20  | IT         | 80    | Hyderabad |
| 106 | Divya | 21  | Sales      | 88    | Bangalore |
| 107 | Manoj | 23  | Sales      | 70    | Chennai   |
| 108 | Anu   | 20  | HR         | 92    | Bangalore |

# **4. VIEW – 10 Examples with Code and Output**

## **Example 1: Create a simple VIEW displaying student names and marks.**

```
CREATE VIEW Student_View AS
SELECT Name, Marks
FROM Students;
```

Display the VIEW:

```
SELECT * FROM Student_View;
```

**Output:**

| Name  | Marks |
| ----- | ----- |
| Ravi  | 85    |
| Priya | 90    |
| Arun  | 75    |
| Sneha | 95    |
| Kiran | 80    |
| Divya | 88    |
| Manoj | 70    |
| Anu   | 92    |

Here, `Student_View` displays only Name and Marks, even though the original table contains six columns.

## **Example 2: Create a VIEW displaying only IT department students.**

```
CREATE VIEW IT_Students AS
SELECT ID, Name, Marks
FROM Students
WHERE Department = 'IT';
```

Display:

```
SELECT * FROM IT_Students;
```

**Output:**

| ID  | Name  | Marks |
| --- | ----- | ----- |
| 101 | Ravi  | 85    |
| 103 | Arun  | 75    |
| 105 | Kiran | 80    |

## **Example 3: Create a VIEW for students scoring above 85.**

```
CREATE VIEW High_Scorers AS
SELECT Name, Marks
FROM Students
WHERE Marks > 85;
```

Display:

```
SELECT * FROM High_Scorers;
```

**Output:**

| Name  | Marks |
| ----- | ----- |
| Priya | 90    |
| Sneha | 95    |
| Divya | 88    |
| Anu   | 92    |

## **Example 4: Create a VIEW displaying students from Chennai.**

```
CREATE VIEW Chennai_Students AS
SELECT ID, Name, City
FROM Students
WHERE City = 'Chennai';
```

Display:

```
SELECT * FROM Chennai_Students;
```

**Output:**

| ID  | Name  | City    |
| --- | ----- | ------- |
| 101 | Ravi  | Chennai |
| 104 | Sneha | Chennai |
| 107 | Manoj | Chennai |

## **Example 5: Create a VIEW using ORDER BY.**

```
CREATE VIEW Marks_View AS
SELECT Name, Marks
FROM Students
ORDER BY Marks DESC;
```

Display:

```
SELECT * FROM Marks_View;
```

**Output:**

| Name  | Marks |
| ----- | ----- |
| Sneha | 95    |
| Anu   | 92    |
| Priya | 90    |
| Divya | 88    |
| Ravi  | 85    |
| Kiran | 80    |
| Arun  | 75    |
| Manoj | 70    |

Note: For guaranteed ordering, use `ORDER BY` in the SELECT that reads the VIEW.

## **Example 6: Create a VIEW using aggregate functions.**

```
CREATE VIEW Department_Average AS
SELECT Department,
       AVG(Marks) AS Average_Marks
FROM Students
GROUP BY Department;
```

Display:

```
SELECT * FROM Department_Average;
```

**Output:**

| Department | Average_Marks |
| ---------- | ------------- |
| HR         | 92.33         |
| IT         | 80.0          |
| Sales      | 79.0          |

## **Example 7: Create a VIEW using GROUP BY and HAVING.**

```
CREATE VIEW Department_Count AS
SELECT Department,
       COUNT(*) AS Total_Students
FROM Students
GROUP BY Department
HAVING COUNT(*) > 2;
```

Display:

```
SELECT * FROM Department_Count;
```

**Output:**

| Department | Total_Students |
| ---------- | -------------- |
| HR         | 3              |
| IT         | 3              |

## **Example 8: Create a VIEW using JOIN.**

First, create a Departments table:

```
CREATE TABLE Departments (
    Department_ID INTEGER,
    Department_Name TEXT
);

INSERT INTO Departments VALUES
(1, 'IT'),
(2, 'HR'),
(3, 'Sales');
```

Now create the VIEW:

```
CREATE VIEW Student_Department_View AS
SELECT S.ID, S.Name,
       D.Department_Name,
       S.Marks
FROM Students S
INNER JOIN Departments D
ON S.Department = D.Department_Name;
```

Display:

```
SELECT * FROM Student_Department_View;
```

**Output:**

| ID  | Name  | Department_Name | Marks |
| --- | ----- | --------------- | ----- |
| 101 | Ravi  | IT              | 85    |
| 102 | Priya | HR              | 90    |
| 103 | Arun  | IT              | 75    |
| 104 | Sneha | HR              | 95    |
| 105 | Kiran | IT              | 80    |
| 106 | Divya | Sales           | 88    |
| 107 | Manoj | Sales           | 70    |
| 108 | Anu   | HR              | 92    |

## **Example 9: Create a VIEW with calculated columns.**

```
CREATE VIEW Student_Result AS
SELECT Name, Marks,
       CASE
           WHEN Marks >= 90 THEN 'Excellent'
           WHEN Marks >= 80 THEN 'Good'
           WHEN Marks >= 70 THEN 'Average'
           ELSE 'Needs Improvement'
       END AS Result
FROM Students;
```

Display:

```
SELECT * FROM Student_Result;
```

**Output:**

| Name  | Marks | Result    |
| ----- | ----- | --------- |
| Ravi  | 85    | Good      |
| Priya | 90    | Excellent |
| Arun  | 75    | Average   |
| Sneha | 95    | Excellent |
| Kiran | 80    | Good      |
| Divya | 88    | Good      |
| Manoj | 70    | Average   |
| Anu   | 92    | Excellent |

## **Example 10: Create a VIEW using a subquery.**

```
CREATE VIEW Above_Average AS
SELECT Name, Marks
FROM Students
WHERE Marks > (
    SELECT AVG(Marks)
    FROM Students
);
```

Display:

```
SELECT * FROM Above_Average;
```

Average calculation:

\\[ \frac{85+90+75+95+80+88+70+92}{8}=84.375 \\]

**Output:**

| Name  | Marks |
| ----- | ----- |
| Ravi  | 85    |
| Priya | 90    |
| Sneha | 95    |
| Divya | 88    |
| Anu   | 92    |

# **5. Updating a VIEW**

Can we update data through a VIEW?

Yes, some simple views are updatable, depending on the database and the query structure.

For example:

```
CREATE VIEW IT_View AS
SELECT ID, Name, Marks
FROM Students
WHERE Department = 'IT';
```

Now update a record:

```
UPDATE IT_View
SET Marks = 90
WHERE ID = 101;
```

Check the original table:

```
SELECT * FROM Students
WHERE ID = 101;
```

**Output:**

| ID  | Name | Department | Marks |
| --- | ---- | ---------- | ----- |
| 101 | Ravi | IT         | 90    |

The original table is updated because the VIEW refers to the original data.

SQLite limitation

SQLite does not directly support updating a VIEW like this by default. It requires an `INSTEAD OF` trigger. The above update example is suitable for explaining the general concept, but do not execute it as-is in SQLite.

# **6. Modifying and Deleting a VIEW**

### **DROP VIEW**

Used to delete a VIEW.

```
DROP VIEW Student_View;
```

This deletes only the VIEW, not the original Students table.

### **Recreate a VIEW**

SQLite does not support `CREATE OR REPLACE VIEW`.

Instead, use:

```
DROP VIEW IF EXISTS Student_View;

CREATE VIEW Student_View AS
SELECT Name, Marks
FROM Students;
```

### **Check whether the VIEW exists**

```
SELECT name
FROM sqlite_master
WHERE type = 'view';
```

# **7. Difference between TABLE and VIEW**

| TABLE                          | VIEW                                                    |
| ------------------------------ | ------------------------------------------------------- |
| Stores actual data.            | Stores a query definition.                              |
| Occupies storage for its data. | Normally does not store a separate copy of the data.    |
| Can contain rows and columns.  | Displays rows and columns from its underlying query.    |
| Created using `CREATE TABLE`.  | Created using `CREATE VIEW`.                            |
| Data can be inserted directly. | Insert/update support depends on the VIEW and database. |
| Deleted using `DROP TABLE`.    | Deleted using `DROP VIEW`.                              |

# **8. Advantages of VIEWS**

1. **Security:** Restrict users to selected columns.
2. **Simplicity:** Avoid writing lengthy queries repeatedly.
3. **Data abstraction:** Hide unnecessary table details.
4. **Reusability:** Reuse saved queries.
5. **Consistency:** Provide a common way to retrieve data.

# **9. Practice Questions – 10 Problems**

Use the same Students table.

1. Create a VIEW displaying student ID, name and age.
2. Create a VIEW displaying students whose marks are greater than 80.
3. Create a VIEW displaying only HR department students.
4. Create a VIEW displaying students from Hyderabad.
5. Create a VIEW displaying the highest marks in each department.
6. Create a VIEW displaying departments having more than two students.
7. Create a VIEW displaying student names and department names using JOIN.
8. Create a VIEW displaying student names and their grades using CASE.
9. Create a VIEW displaying students who scored above the overall average.
10. Create a VIEW displaying the top three students based on marks.

## **10. Quick revision**

| Command               | Purpose                                 |
| --------------------- | --------------------------------------- |
| `CREATE VIEW`         | Creates a VIEW                          |
| `SELECT`              | Displays VIEW records                   |
| `DROP VIEW`           | Deletes a VIEW                          |
| `DROP VIEW IF EXISTS` | Deletes a VIEW if it exists             |
| `sqlite_master`       | Lists database objects, including views |

**Important interview question:** What is the difference between a VIEW and a MATERIALIZED VIEW?

- VIEW: Stores the query definition and retrieves data from underlying tables.
- MATERIALIZED VIEW: Stores the result of a query physically and generally needs refreshing to reflect changes.

SQLite supports regular views but does not provide native materialized views.

**Classroom tip:** Make students create a VIEW first, display it, then insert a new record into the original Students table and display the VIEW again. They will understand how a VIEW reflects changes in the underlying table.
