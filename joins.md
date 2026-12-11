# **SQL JOINS – Explanation, Types, 10 Examples for Each Join with Code and Output**

## **1. What is a JOIN in SQL?**

A **JOIN** is used to combine records from two or more tables based on a related column between them.

In simple words, when data is stored in different tables, JOIN helps us retrieve related information from those tables together.

### **Real-time example**

Consider a college database.

We have two tables:

**Students table**

| Student_ID | Name  | Department_ID |
| ---------- | ----- | ------------- |
| 101        | Ravi  | 1             |
| 102        | Priya | 2             |
| 103        | Arun  | 1             |
| 104        | Sneha | 3             |
| 105        | Kiran | 4             |

**Departments table**

| Department_ID | Department_Name |
| ------------- | --------------- |
| 1             | IT              |
| 2             | HR              |
| 3             | Sales           |
| 5             | Finance         |

Here:

- `Department_ID` in Students is a Foreign Key.
- `Department_ID` in Departments is a Primary Key.
- Both tables are connected through `Department_ID`.

**Relationship between tables**

**Students**

Department_ID

Foreign Key

Connect

**Departments**

Department_ID

Primary Key

## **2. Types of JOINs in SQL**

The commonly taught JOIN types are:

1. INNER JOIN
2. LEFT JOIN (LEFT OUTER JOIN)
3. RIGHT JOIN (RIGHT OUTER JOIN)
4. FULL OUTER JOIN
5. CROSS JOIN
6. SELF JOIN

We will create the same two tables and use them throughout the examples.

## **3. Create tables and insert values**

**Table 1: Students**

```
CREATE TABLE Students (
    Student_ID INTEGER,
    Name TEXT,
    Age INTEGER,
    Department_ID INTEGER,
    Marks INTEGER
);

INSERT INTO Students VALUES
(101, 'Ravi', 20, 1, 85),
(102, 'Priya', 21, 2, 90),
(103, 'Arun', 19, 1, 75),
(104, 'Sneha', 22, 3, 95),
(105, 'Kiran', 20, 4, 80);
```

**Table 2: Departments**

```
CREATE TABLE Departments (
    Department_ID INTEGER,
    Department_Name TEXT,
    Location TEXT
);

INSERT INTO Departments VALUES
(1, 'IT', 'Chennai'),
(2, 'HR', 'Hyderabad'),
(3, 'Sales', 'Bangalore'),
(5, 'Finance', 'Mumbai');
```

**Display both tables:**

```
SELECT * FROM Students;
SELECT * FROM Departments;
```

**Students**

| Student_ID | Name  | Age | Department_ID | Marks |
| ---------- | ----- | --- | ------------- | ----- |
| 101        | Ravi  | 20  | 1             | 85    |
| 102        | Priya | 21  | 2             | 90    |
| 103        | Arun  | 19  | 1             | 75    |
| 104        | Sneha | 22  | 3             | 95    |
| 105        | Kiran | 20  | 4             | 80    |

**Departments**

| Department_ID | Department_Name | Location  |
| ------------- | --------------- | --------- |
| 1             | IT              | Chennai   |
| 2             | HR              | Hyderabad |
| 3             | Sales           | Bangalore |
| 5             | Finance         | Mumbai    |

# **4. INNER JOIN**

## **What is INNER JOIN?**

INNER JOIN returns only the matching records from both tables.

If a student has a matching Department_ID in the Departments table, that student's details will be displayed.

**Syntax:**

```
SELECT columns
FROM table1
INNER JOIN table2
ON table1.common_column = table2.common_column;
```

[INNER JOIN : le type de JOIN le plus important - IONOS](https://images.openai.com/static-rsc-4/30cfv-NXUWQq4nGLcm2-1lO-MFwoseTRGLtSo6Ps0lsu4rjNmykL6oI7sPDRMe9bQkWCkfEsoiIUC6L3XBar9ZZ3zd8kHcdBp6_teqSeDkDc2I4sR7nrUoSH9sl5a8vReNxnNUSh2DMqN7XOGMe4rw6oeMM2uj8fr7N-u_-uVqA?purpose=inline)

[ionos.fr](https://www.ionos.fr/digitalguide/hebergement/aspects-techniques/sql-inner-join/?utm_source=chatgpt.com)

### **Example 1: Display student names with their department names.**

```
SELECT Students.Name,
       Departments.Department_Name
FROM Students
INNER JOIN Departments
ON Students.Department_ID =
   Departments.Department_ID;
```

**Output:**

| Name  | Department_Name |
| ----- | --------------- |
| Ravi  | IT              |
| Priya | HR              |
| Arun  | IT              |
| Sneha | Sales           |

Kiran is not displayed because Department_ID 4 does not exist in Departments.

### **Example 2: Display student name and department location.**

```
SELECT S.Name, D.Location
FROM Students S
INNER JOIN Departments D
ON S.Department_ID = D.Department_ID;
```

**Output:**

| Name  | Location  |
| ----- | --------- |
| Ravi  | Chennai   |
| Priya | Hyderabad |
| Arun  | Chennai   |
| Sneha | Bangalore |

### **Example 3: Find students belonging to IT department.**

```
SELECT S.Name, D.Department_Name
FROM Students S
INNER JOIN Departments D
ON S.Department_ID = D.Department_ID
WHERE D.Department_Name = 'IT';
```

**Output:**

| Name | Department_Name |
| ---- | --------------- |
| Ravi | IT              |
| Arun | IT              |

### **Example 4: Display students who scored more than 80 along with their department names.**

```
SELECT S.Name, S.Marks,
       D.Department_Name
FROM Students S
INNER JOIN Departments D
ON S.Department_ID = D.Department_ID
WHERE S.Marks > 80;
```

**Output:**

| Name  | Marks | Department_Name |
| ----- | ----- | --------------- |
| Ravi  | 85    | IT              |
| Priya | 90    | HR              |
| Sneha | 95    | Sales           |

### **Example 5: Display student details ordered by marks in descending order.**

```
SELECT S.Name, S.Marks,
       D.Department_Name
FROM Students S
INNER JOIN Departments D
ON S.Department_ID = D.Department_ID
ORDER BY S.Marks DESC;
```

**Output:**

| Name  | Marks | Department_Name |
| ----- | ----- | --------------- |
| Sneha | 95    | Sales           |
| Priya | 90    | HR              |
| Ravi  | 85    | IT              |
| Arun  | 75    | IT              |

### **Example 6: Count students in each matching department.**

```
SELECT D.Department_Name,
       COUNT(S.Student_ID) AS Total_Students
FROM Students S
INNER JOIN Departments D
ON S.Department_ID = D.Department_ID
GROUP BY D.Department_Name;
```

**Output:**

| Department_Name | Total_Students |
| --------------- | -------------- |
| HR              | 1              |
| IT              | 2              |
| Sales           | 1              |

### **Example 7: Find the average marks of each department.**

```
SELECT D.Department_Name,
       AVG(S.Marks) AS Average_Marks
FROM Students S
INNER JOIN Departments D
ON S.Department_ID = D.Department_ID
GROUP BY D.Department_Name;
```

**Output:**

| Department_Name | Average_Marks |
| --------------- | ------------- |
| HR              | 90.0          |
| IT              | 80.0          |
| Sales           | 95.0          |

### **Example 8: Find students who belong to departments located in Chennai.**

```
SELECT S.Name, D.Department_Name,
       D.Location
FROM Students S
INNER JOIN Departments D
ON S.Department_ID = D.Department_ID
WHERE D.Location = 'Chennai';
```

**Output:**

| Name | Department_Name | Location |
| ---- | --------------- | -------- |
| Ravi | IT              | Chennai  |
| Arun | IT              | Chennai  |

### **Example 9: Find the highest-scoring student in each matching department.**

```
SELECT D.Department_Name,
       MAX(S.Marks) AS Highest_Marks
FROM Students S
INNER JOIN Departments D
ON S.Department_ID = D.Department_ID
GROUP BY D.Department_Name;
```

**Output:**

| Department_Name | Highest_Marks |
| --------------- | ------------- |
| HR              | 90            |
| IT              | 85            |
| Sales           | 95            |

### **Example 10: Find departments having more than one student.**

```
SELECT D.Department_Name,
       COUNT(S.Student_ID) AS Total_Students
FROM Students S
INNER JOIN Departments D
ON S.Department_ID = D.Department_ID
GROUP BY D.Department_Name
HAVING COUNT(S.Student_ID) > 1;
```

**Output:**

| Department_Name | Total_Students |
| --------------- | -------------- |
| IT              | 2              |

# **5. LEFT JOIN (LEFT OUTER JOIN)**

## **What is LEFT JOIN?**

LEFT JOIN returns:

- All records from the left table.
- Matching records from the right table.
- If no match exists, the right-table columns display `NULL`.

[Illustrated Guide About Self Join in SQL - StrataScratch](https://images.openai.com/static-rsc-4/0sOk0xeEWYQb5L63aAoHwB78o9jvDAbthOgVPxdCd0EtWXnFNQarV5GhhF3uLKzjNzZqDYfVqfWATr_FAAs8Jf2Z0pke3cfjymUUMBZARqS1i_XqzHlGySVIUpqZdTknBiukBs2EwGJ8qm_8FU6_HJLcyOeVTxDaHSz0WYt8wVw?purpose=inline)

[stratascratch.com](https://www.stratascratch.com/blog/illustrated-guide-about-self-join-in-sql/?utm_source=chatgpt.com)

**Syntax:**

```
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.common_column = table2.common_column;
```

### **Example 1: Display all students with their department names.**

```
SELECT S.Name, D.Department_Name
FROM Students S
LEFT JOIN Departments D
ON S.Department_ID = D.Department_ID;
```

**Output:**

| Name  | Department_Name |
| ----- | --------------- |
| Ravi  | IT              |
| Priya | HR              |
| Arun  | IT              |
| Sneha | Sales           |
| Kiran | NULL            |

### **Example 2: Display all students with their department locations.**

```
SELECT S.Name, D.Location
FROM Students S
LEFT JOIN Departments D
ON S.Department_ID = D.Department_ID;
```

**Output:**

| Name  | Location  |
| ----- | --------- |
| Ravi  | Chennai   |
| Priya | Hyderabad |
| Arun  | Chennai   |
| Sneha | Bangalore |
| Kiran | NULL      |

### **Example 3: Find students who do not belong to any existing department.**

```
SELECT S.Name, S.Department_ID
FROM Students S
LEFT JOIN Departments D
ON S.Department_ID = D.Department_ID
WHERE D.Department_ID IS NULL;
```

**Output:**

| Name  | Department_ID |
| ----- | ------------- |
| Kiran | 4             |

### **Example 4: Display all students who scored above 80, including students without a matching department.**

```
SELECT S.Name, S.Marks,
       D.Department_Name
FROM Students S
LEFT JOIN Departments D
ON S.Department_ID = D.Department_ID
WHERE S.Marks > 80;
```

**Output:**

| Name  | Marks | Department_Name |
| ----- | ----- | --------------- |
| Ravi  | 85    | IT              |
| Priya | 90    | HR              |
| Sneha | 95    | Sales           |

### **Example 5: Count students in each department, including students without a matching department.**

```
SELECT S.Department_ID,
       COUNT(S.Student_ID) AS Total_Students
FROM Students S
LEFT JOIN Departments D
ON S.Department_ID = D.Department_ID
GROUP BY S.Department_ID;
```

**Output:**

| Department_ID | Total_Students |
| ------------- | -------------- |
| 1             | 2              |
| 2             | 1              |
| 3             | 1              |
| 4             | 1              |

### **Example 6: Display students and department names in alphabetical order.**

```
SELECT S.Name, D.Department_Name
FROM Students S
LEFT JOIN Departments D
ON S.Department_ID = D.Department_ID
ORDER BY S.Name ASC;
```

**Output:**

| Name  | Department_Name |
| ----- | --------------- |
| Arun  | IT              |
| Kiran | NULL            |
| Priya | HR              |
| Ravi  | IT              |
| Sneha | Sales           |

### **Example 7: Find the average marks of students in each department ID, including unmatched students.**

```
SELECT S.Department_ID,
       AVG(S.Marks) AS Average_Marks
FROM Students S
LEFT JOIN Departments D
ON S.Department_ID = D.Department_ID
GROUP BY S.Department_ID;
```

**Output:**

| Department_ID | Average_Marks |
| ------------- | ------------- |
| 1             | 80.0          |
| 2             | 90.0          |
| 3             | 95.0          |
| 4             | 80.0          |

### **Example 8: Display all students and their department locations, but only for departments in Chennai.**

```
SELECT S.Name, D.Location
FROM Students S
LEFT JOIN Departments D
ON S.Department_ID = D.Department_ID
AND D.Location = 'Chennai';
```

**Output:**

| Name  | Location |
| ----- | -------- |
| Ravi  | Chennai  |
| Priya | NULL     |
| Arun  | Chennai  |
| Sneha | NULL     |
| Kiran | NULL     |

Notice that putting the location condition inside `ON` preserves all left-table records.

### **Example 9: Find departments that have no students.**

```
SELECT S.Name, D.Department_Name
FROM Students S
LEFT JOIN Departments D
ON S.Department_ID = D.Department_ID
WHERE D.Department_ID IS NULL;
```

This query actually finds unmatched students, not departments without students. For departments without students, reverse the table order:

```
SELECT D.Department_Name
FROM Departments D
LEFT JOIN Students S
ON D.Department_ID = S.Department_ID
WHERE S.Student_ID IS NULL;
```

**Output:**

| Department_Name |
| --------------- |
| Finance         |

### **Example 10: Display all students and classify them based on their department availability.**

```
SELECT S.Name,
       CASE
           WHEN D.Department_ID IS NULL
           THEN 'No Department'
           ELSE D.Department_Name
       END AS Department_Status
FROM Students S
LEFT JOIN Departments D
ON S.Department_ID = D.Department_ID;
```

**Output:**

| Name  | Department_Status |
| ----- | ----------------- |
| Ravi  | IT                |
| Priya | HR                |
| Arun  | IT                |
| Sneha | Sales             |
| Kiran | No Department     |

# **6. RIGHT JOIN (RIGHT OUTER JOIN)**

## **What is RIGHT JOIN?**

RIGHT JOIN returns:

- All records from the right table.
- Matching records from the left table.
- If there is no match, left-table columns display `NULL`.

[Illustrated Guide About Self Join in SQL - StrataScratch](https://images.openai.com/static-rsc-4/onzUe-JTbeD3oqFS6D_PDExn3jGlm-9eNUhMelMMG4u0oB7Z36r3etJ2sjqZx1avInTj9Dj7bxY98XoBpcd2QRSvrBvplZj7jzFEoLpiNYhOKgXkVFf_lx1DL5jpKXQQV86cJgeUyJ-7OQIOKvDdPDH3QY8LVTh3m2smZD3larM?purpose=inline)

[stratascratch.com](https://www.stratascratch.com/blog/illustrated-guide-about-self-join-in-sql/?utm_source=chatgpt.com)

**Syntax:**

```
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.common_column = table2.common_column;
```

### **Example 1: Display all departments and their students.**

```
SELECT S.Name, D.Department_Name
FROM Students S
RIGHT JOIN Departments D
ON S.Department_ID = D.Department_ID;
```

**Output:**

| Name  | Department_Name |
| ----- | --------------- |
| Ravi  | IT              |
| Arun  | IT              |
| Priya | HR              |
| Sneha | Sales           |
| NULL  | Finance         |

### **Example 2: Display all departments and their locations with student names.**

```
SELECT S.Name, D.Department_Name,
       D.Location
FROM Students S
RIGHT JOIN Departments D
ON S.Department_ID = D.Department_ID;
```

**Output:**

| Name  | Department_Name | Location  |
| ----- | --------------- | --------- |
| Ravi  | IT              | Chennai   |
| Arun  | IT              | Chennai   |
| Priya | HR              | Hyderabad |
| Sneha | Sales           | Bangalore |
| NULL  | Finance         | Mumbai    |

### **Example 3: Find departments without students.**

```
SELECT D.Department_Name
FROM Students S
RIGHT JOIN Departments D
ON S.Department_ID = D.Department_ID
WHERE S.Student_ID IS NULL;
```

**Output:**

| Department_Name |
| --------------- |
| Finance         |

### **Example 4: Display all departments and students scoring above 80.**

```
SELECT S.Name, S.Marks,
       D.Department_Name
FROM Students S
RIGHT JOIN Departments D
ON S.Department_ID = D.Department_ID
AND S.Marks > 80;
```

**Output:**

| Name  | Marks | Department_Name |
| ----- | ----- | --------------- |
| Ravi  | 85    | IT              |
| Priya | 90    | HR              |
| NULL  | NULL  | Sales           |
| NULL  | NULL  | Finance         |

### **Example 5: Count students in every department.**

```
SELECT D.Department_Name,
       COUNT(S.Student_ID) AS Total_Students
FROM Students S
RIGHT JOIN Departments D
ON S.Department_ID = D.Department_ID
GROUP BY D.Department_ID, D.Department_Name;
```

**Output:**

| Department_Name | Total_Students |
| --------------- | -------------- |
| IT              | 2              |
| HR              | 1              |
| Sales           | 1              |
| Finance         | 0              |

### **Example 6: Display all departments in alphabetical order with their students.**

```
SELECT D.Department_Name, S.Name
FROM Students S
RIGHT JOIN Departments D
ON S.Department_ID = D.Department_ID
ORDER BY D.Department_Name;
```

**Output:**

| Department_Name | Name  |
| --------------- | ----- |
| Finance         | NULL  |
| HR              | Priya |
| IT              | Ravi  |
| IT              | Arun  |
| Sales           | Sneha |

### **Example 7: Find the average marks of each department, including departments without students.**

```
SELECT D.Department_Name,
       AVG(S.Marks) AS Average_Marks
FROM Students S
RIGHT JOIN Departments D
ON S.Department_ID = D.Department_ID
GROUP BY D.Department_ID, D.Department_Name;
```

**Output:**

| Department_Name | Average_Marks |
| --------------- | ------------- |
| IT              | 80.0          |
| HR              | 90.0          |
| Sales           | 95.0          |
| Finance         | NULL          |

### **Example 8: Display all departments and students belonging to Chennai.**

```
SELECT S.Name, D.Department_Name,
       D.Location
FROM Students S
RIGHT JOIN Departments D
ON S.Department_ID = D.Department_ID
AND D.Location = 'Chennai';
```

**Output:**

| Name | Department_Name | Location |
| ---- | --------------- | -------- |
| Ravi | IT              | Chennai  |
| Arun | IT              | Chennai  |
| NULL | HR              | NULL     |
| NULL | Sales           | NULL     |
| NULL | Finance         | NULL     |

### **Example 9: Find departments having more than one student.**

```
SELECT D.Department_Name,
       COUNT(S.Student_ID) AS Total_Students
FROM Students S
RIGHT JOIN Departments D
ON S.Department_ID = D.Department_ID
GROUP BY D.Department_ID, D.Department_Name
HAVING COUNT(S.Student_ID) > 1;
```

**Output:**

| Department_Name | Total_Students |
| --------------- | -------------- |
| IT              | 2              |

### **Example 10: Display all departments and classify their student availability.**

```
SELECT D.Department_Name,
       CASE
           WHEN S.Student_ID IS NULL
           THEN 'No Students'
           ELSE S.Name
       END AS Student_Status
FROM Students S
RIGHT JOIN Departments D
ON S.Department_ID = D.Department_ID;
```

**Output:**

| Department_Name | Student_Status |
| --------------- | -------------- |
| IT              | Ravi           |
| IT              | Arun           |
| HR              | Priya          |
| Sales           | Sneha          |
| Finance         | No Students    |

SQLite note: RIGHT JOIN is supported from SQLite 3.39.0 onwards. For older SQLite versions, reverse the table order and use LEFT JOIN.

# **7. FULL OUTER JOIN**

## **What is FULL OUTER JOIN?**

FULL OUTER JOIN returns:

- All matching records from both tables.
- All unmatched records from the left table.
- All unmatched records from the right table.
- Missing values are displayed as `NULL`.

[JOINS And UNION in Ms SQL. UNION and UNION ALL are SQL operators… | by Vaideek Bhanushali | Medium](https://images.openai.com/static-rsc-4/9_-ULYTi1ykIngfPzwJD5bvP6l4G32I9ZVFe7DlRFPz1PgNIkDUHT2ewk64-4aJyx43Htyhbc6pddw1ohRiFuK9kWY6FLmw46d54d6acFZFVq2bbPbzGfhP2RyUHEU1nKMwdGhfvBW9CYlk4amsRw0UTY_FzrkaSF0nA7p-dxxk?purpose=inline)

[medium.com](https://medium.com/%40vaideekbhanushali/joins-and-union-in-ms-sql-6a3f5f1dab6f?utm_source=chatgpt.com)

**Syntax:**

```
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.common_column = table2.common_column;
```

### **Example 1: Display all students and all departments.**

```
SELECT S.Name, D.Department_Name
FROM Students S
FULL OUTER JOIN Departments D
ON S.Department_ID = D.Department_ID;
```

**Output:**

| Name  | Department_Name |
| ----- | --------------- |
| Ravi  | IT              |
| Priya | HR              |
| Arun  | IT              |
| Sneha | Sales           |
| Kiran | NULL            |
| NULL  | Finance         |

### **Example 2: Display all students and department locations.**

```
SELECT S.Name, D.Location
FROM Students S
FULL OUTER JOIN Departments D
ON S.Department_ID = D.Department_ID;
```

**Output:**

| Name  | Location  |
| ----- | --------- |
| Ravi  | Chennai   |
| Priya | Hyderabad |
| Arun  | Chennai   |
| Sneha | Bangalore |
| Kiran | NULL      |
| NULL  | Mumbai    |

### **Example 3: Find all unmatched records from both tables.**

```
SELECT S.Name, D.Department_Name
FROM Students S
FULL OUTER JOIN Departments D
ON S.Department_ID = D.Department_ID
WHERE S.Student_ID IS NULL
   OR D.Department_ID IS NULL;
```

**Output:**

| Name  | Department_Name |
| ----- | --------------- |
| Kiran | NULL            |
| NULL  | Finance         |

### **Example 4: Display all students, departments and student marks.**

```
SELECT S.Name, S.Marks,
       D.Department_Name
FROM Students S
FULL OUTER JOIN Departments D
ON S.Department_ID = D.Department_ID;
```

**Output:**

| Name  | Marks | Department_Name |
| ----- | ----- | --------------- |
| Ravi  | 85    | IT              |
| Priya | 90    | HR              |
| Arun  | 75    | IT              |
| Sneha | 95    | Sales           |
| Kiran | 80    | NULL            |
| NULL  | NULL  | Finance         |

### **Example 5: Count matching students for every department, including unmatched students.**

```
SELECT D.Department_Name,
       COUNT(S.Student_ID) AS Total_Students
FROM Students S
FULL OUTER JOIN Departments D
ON S.Department_ID = D.Department_ID
GROUP BY D.Department_ID, D.Department_Name;
```

**Output:**

| Department_Name | Total_Students |
| --------------- | -------------- |
| IT              | 2              |
| HR              | 1              |
| Sales           | 1              |
| Finance         | 0              |
| NULL            | 1              |

The last row represents Kiran, whose department does not exist.

### **Example 6: Find departments with no matching students.**

```
SELECT D.Department_Name
FROM Students S
FULL OUTER JOIN Departments D
ON S.Department_ID = D.Department_ID
WHERE S.Student_ID IS NULL;
```

**Output:**

| Department_Name |
| --------------- |
| Finance         |

### **Example 7: Find students without matching departments.**

```
SELECT S.Name, S.Department_ID
FROM Students S
FULL OUTER JOIN Departments D
ON S.Department_ID = D.Department_ID
WHERE D.Department_ID IS NULL;
```

**Output:**

| Name  | Department_ID |
| ----- | ------------- |
| Kiran | 4             |

### **Example 8: Display all records with student names in alphabetical order.**

```
SELECT S.Name, D.Department_Name
FROM Students S
FULL OUTER JOIN Departments D
ON S.Department_ID = D.Department_ID
ORDER BY S.Name;
```

**Output:**

| Name  | Department_Name |
| ----- | --------------- |
| NULL  | Finance         |
| Arun  | IT              |
| Kiran | NULL            |
| Priya | HR              |
| Ravi  | IT              |
| Sneha | Sales           |

### **Example 9: Display all departments and calculate average student marks.**

```
SELECT D.Department_Name,
       AVG(S.Marks) AS Average_Marks
FROM Students S
FULL OUTER JOIN Departments D
ON S.Department_ID = D.Department_ID
GROUP BY D.Department_ID, D.Department_Name;
```

**Output:**

| Department_Name | Average_Marks |
| --------------- | ------------- |
| IT              | 80.0          |
| HR              | 90.0          |
| Sales           | 95.0          |
| Finance         | NULL          |
| NULL            | 80.0          |

### **Example 10: Display all records and identify whether they are matched or unmatched.**

```
SELECT S.Name, D.Department_Name,
       CASE
           WHEN S.Student_ID IS NULL
               THEN 'Department Only'
           WHEN D.Department_ID IS NULL
               THEN 'Student Only'
           ELSE 'Matched'
       END AS Join_Status
FROM Students S
FULL OUTER JOIN Departments D
ON S.Department_ID = D.Department_ID;
```

**Output:**

| Name  | Department_Name | Join_Status     |
| ----- | --------------- | --------------- |
| Ravi  | IT              | Matched         |
| Priya | HR              | Matched         |
| Arun  | IT              | Matched         |
| Sneha | Sales           | Matched         |
| Kiran | NULL            | Student Only    |
| NULL  | Finance         | Department Only |

SQLite supports FULL OUTER JOIN from version 3.39.0. Older versions require a combination of LEFT JOIN, UNION and a reverse LEFT JOIN.

# **8. CROSS JOIN**

## **What is CROSS JOIN?**

CROSS JOIN combines every row of the first table with every row of the second table.

It is also called the **Cartesian Product**.

For example:

- Students table has 5 records.
- Departments table has 4 records.
- Total output = 5 × 4 = 20 records.

**Syntax:**

```
SELECT columns
FROM table1
CROSS JOIN table2;
```

[New to Google SecOps: Don't You (Forget To Join Me) - Using Cross Joins in Multi-Stage Search | Community](https://images.openai.com/static-rsc-4/nIhQ9i1x-hpTYo1PUj0s1J9hIPsKjih-SyiILcXa0TkRCjbqEAtQxL43pPquxtyj5YeZvISHeuKfb32CjGC7Ew5aeOO39UAxseReO8oLghLtxYGu9L0LnxFWiUPabvNm9cjXLMCqJ6ewctsyZEHEl_w5iSxqwpmbntueZMdJSlM?purpose=inline)

[security.googlecloudcommunity.com](https://security.googlecloudcommunity.com/community-blog-42/new-to-google-secops-don-t-you-forget-to-join-me-using-cross-joins-in-multi-stage-search-7238?utm_source=chatgpt.com)

### **Example 1: Display all possible combinations of students and departments.**

```
SELECT S.Name, D.Department_Name
FROM Students S
CROSS JOIN Departments D;
```

**Output:**

20 rows – all combinations are displayed.

| Name  | Department_Name |
| ----- | --------------- |
| Ravi  | IT              |
| Ravi  | HR              |
| Ravi  | Sales           |
| Ravi  | Finance         |
| Priya | IT              |
| Priya | HR              |
| Priya | Sales           |
| Priya | Finance         |
| Arun  | IT              |
| Arun  | HR              |
| Arun  | Sales           |
| Arun  | Finance         |
| Sneha | IT              |
| Sneha | HR              |
| Sneha | Sales           |
| Sneha | Finance         |
| Kiran | IT              |
| Kiran | HR              |
| Kiran | Sales           |
| Kiran | Finance         |

### **Example 2: Display all student names with all department IDs.**

```
SELECT S.Name, D.Department_ID
FROM Students S
CROSS JOIN Departments D;
```

**Output (first 5 rows):**

| Name  | Department_ID |
| ----- | ------------- |
| Ravi  | 1             |
| Ravi  | 2             |
| Ravi  | 3             |
| Ravi  | 5             |
| Priya | 1             |

Total rows: 20.

### **Example 3: Display all possible student and department combinations where the department is IT.**

```
SELECT S.Name, D.Department_Name
FROM Students S
CROSS JOIN Departments D
WHERE D.Department_Name = 'IT';
```

**Output:**

| Name  | Department_Name |
| ----- | --------------- |
| Ravi  | IT              |
| Priya | IT              |
| Arun  | IT              |
| Sneha | IT              |
| Kiran | IT              |

### **Example 4: Display student and department combinations for students scoring above 80.**

```
SELECT S.Name, D.Department_Name
FROM Students S
CROSS JOIN Departments D
WHERE S.Marks > 80;
```

**Output (first 8 rows):**

| Name  | Department_Name |
| ----- | --------------- |
| Ravi  | IT              |
| Ravi  | HR              |
| Ravi  | Sales           |
| Ravi  | Finance         |
| Priya | IT              |
| Priya | HR              |
| Priya | Sales           |
| Priya | Finance         |

Total rows: 12.

### **Example 5: Count the total number of combinations.**

```
SELECT COUNT(*) AS Total_Combinations
FROM Students
CROSS JOIN Departments;
```

**Output:**

| Total_Combinations |
| ------------------ |
| 20                 |

### **Example 6: Display each student with every department location.**

```
SELECT S.Name, D.Location
FROM Students S
CROSS JOIN Departments D;
```

**Output (first 5 rows):**

| Name  | Location  |
| ----- | --------- |
| Ravi  | Chennai   |
| Ravi  | Hyderabad |
| Ravi  | Bangalore |
| Ravi  | Mumbai    |
| Priya | Chennai   |

Total rows: 20.

### **Example 7: Find combinations where student age is greater than 20.**

```
SELECT S.Name, S.Age,
       D.Department_Name
FROM Students S
CROSS JOIN Departments D
WHERE S.Age > 20;
```

**Output (first 8 rows):**

| Name  | Age | Department_Name |
| ----- | --- | --------------- |
| Priya | 21  | IT              |
| Priya | 21  | HR              |
| Priya | 21  | Sales           |
| Priya | 21  | Finance         |
| Sneha | 22  | IT              |
| Sneha | 22  | HR              |
| Sneha | 22  | Sales           |
| Sneha | 22  | Finance         |

Total rows: 12.

### **Example 8: Display student and department combinations ordered by student marks.**

```
SELECT S.Name, S.Marks,
       D.Department_Name
FROM Students S
CROSS JOIN Departments D
ORDER BY S.Marks DESC
LIMIT 5;
```

**Output:**

| Name  | Marks | Department_Name |
| ----- | ----- | --------------- |
| Sneha | 95    | IT              |
| Sneha | 95    | HR              |
| Sneha | 95    | Sales           |
| Sneha | 95    | Finance         |
| Priya | 90    | IT              |

### **Example 9: Find the number of combinations for each student.**

```
SELECT S.Name,
       COUNT(D.Department_ID) AS Total_Combinations
FROM Students S
CROSS JOIN Departments D
GROUP BY S.Student_ID, S.Name;
```

**Output:**

| Name  | Total_Combinations |
| ----- | ------------------ |
| Ravi  | 4                  |
| Priya | 4                  |
| Arun  | 4                  |
| Sneha | 4                  |
| Kiran | 4                  |

### **Example 10: Display all possible combinations of students and departments whose IDs are greater than 2.**

```
SELECT S.Name, D.Department_Name,
       D.Department_ID
FROM Students S
CROSS JOIN Departments D
WHERE D.Department_ID > 2;
```

**Output:**

| Name  | Department_Name | Department_ID |
| ----- | --------------- | ------------- |
| Ravi  | Sales           | 3             |
| Ravi  | Finance         | 5             |
| Priya | Sales           | 3             |
| Priya | Finance         | 5             |
| Arun  | Sales           | 3             |
| Arun  | Finance         | 5             |
| Sneha | Sales           | 3             |
| Sneha | Finance         | 5             |
| Kiran | Sales           | 3             |
| Kiran | Finance         | 5             |

Total rows: 10.

# **9. SELF JOIN**

## **What is SELF JOIN?**

SELF JOIN means joining a table with itself.

We use SELF JOIN when we want to compare records within the same table or establish relationships between records in the same table.

For example:

- Employees and their managers.
- Students belonging to the same department.
- Employees working in the same city.
- Comparing salaries of employees.

**Syntax:**

```
SELECT A.column_name, B.column_name
FROM table_name A
JOIN table_name B
ON A.common_column = B.common_column;
```

Here, `A` and `B` are aliases for the same table.

### **Create an additional table for SELF JOIN**

```
CREATE TABLE Employees (
    Emp_ID INTEGER,
    Emp_Name TEXT,
    Manager_ID INTEGER,
    Salary INTEGER,
    Department TEXT,
    City TEXT
);

INSERT INTO Employees VALUES
(1, 'Ravi', NULL, 60000, 'IT', 'Chennai'),
(2, 'Priya', 1, 45000, 'IT', 'Chennai'),
(3, 'Arun', 1, 40000, 'IT', 'Hyderabad'),
(4, 'Sneha', 2, 50000, 'HR', 'Chennai'),
(5, 'Kiran', 2, 35000, 'HR', 'Bangalore'),
(6, 'Divya', 1, 55000, 'Sales', 'Hyderabad');
```

**Employee table:**

| Emp_ID | Emp_Name | Manager_ID | Salary | Department | City      |
| ------ | -------- | ---------- | ------ | ---------- | --------- |
| 1      | Ravi     | NULL       | 60000  | IT         | Chennai   |
| 2      | Priya    | 1          | 45000  | IT         | Chennai   |
| 3      | Arun     | 1          | 40000  | IT         | Hyderabad |
| 4      | Sneha    | 2          | 50000  | HR         | Chennai   |
| 5      | Kiran    | 2          | 35000  | HR         | Bangalore |
| 6      | Divya    | 1          | 55000  | Sales      | Hyderabad |

### **Example 1: Display employee names and their manager names.**

```
SELECT E.Emp_Name AS Employee,
       M.Emp_Name AS Manager
FROM Employees E
INNER JOIN Employees M
ON E.Manager_ID = M.Emp_ID;
```

**Output:**

| Employee | Manager |
| -------- | ------- |
| Priya    | Ravi    |
| Arun     | Ravi    |
| Sneha    | Priya   |
| Kiran    | Priya   |
| Divya    | Ravi    |

### **Example 2: Find employees who work in the same department.**

```
SELECT A.Emp_Name AS Employee1,
       B.Emp_Name AS Employee2,
       A.Department
FROM Employees A
JOIN Employees B
ON A.Department = B.Department
AND A.Emp_ID < B.Emp_ID;
```

**Output:**

| Employee1 | Employee2 | Department |
| --------- | --------- | ---------- |
| Ravi      | Priya     | IT         |
| Ravi      | Arun      | IT         |
| Priya     | Arun      | IT         |
| Sneha     | Kiran     | HR         |

### **Example 3: Find employees who have the same city.**

```
SELECT A.Emp_Name AS Employee1,
       B.Emp_Name AS Employee2,
       A.City
FROM Employees A
JOIN Employees B
ON A.City = B.City
AND A.Emp_ID < B.Emp_ID;
```

**Output:**

| Employee1 | Employee2 | City      |
| --------- | --------- | --------- |
| Ravi      | Priya     | Chennai   |
| Ravi      | Sneha     | Chennai   |
| Priya     | Sneha     | Chennai   |
| Arun      | Divya     | Hyderabad |

### **Example 4: Find employees who earn more than their managers.**

```
SELECT E.Emp_Name AS Employee,
       E.Salary AS Employee_Salary,
       M.Emp_Name AS Manager,
       M.Salary AS Manager_Salary
FROM Employees E
JOIN Employees M
ON E.Manager_ID = M.Emp_ID
WHERE E.Salary > M.Salary;
```

**Output:**

| Employee | Employee_Salary | Manager | Manager_Salary |
| -------- | --------------- | ------- | -------------- |
| Sneha    | 50000           | Priya   | 45000          |

### **Example 5: Find employees who earn less than their managers.**

```
SELECT E.Emp_Name AS Employee,
       M.Emp_Name AS Manager
FROM Employees E
JOIN Employees M
ON E.Manager_ID = M.Emp_ID
WHERE E.Salary < M.Salary;
```

**Output:**

| Employee | Manager |
| -------- | ------- |
| Priya    | Ravi    |
| Arun     | Ravi    |
| Kiran    | Priya   |
| Divya    | Ravi    |

### **Example 6: Find pairs of employees earning the same salary.**

```
SELECT A.Emp_Name AS Employee1,
       B.Emp_Name AS Employee2,
       A.Salary
FROM Employees A
JOIN Employees B
ON A.Salary = B.Salary
AND A.Emp_ID < B.Emp_ID;
```

**Output:**

| Employee1 | Employee2 | Salary |
| --------- | --------- | ------ |
| No rows   |           |        |

### **Example 7: Display all employees and their managers, including employees who do not have a manager.**

```
SELECT E.Emp_Name AS Employee,
       M.Emp_Name AS Manager
FROM Employees E
LEFT JOIN Employees M
ON E.Manager_ID = M.Emp_ID;
```

**Output:**

| Employee | Manager |
| -------- | ------- |
| Ravi     | NULL    |
| Priya    | Ravi    |
| Arun     | Ravi    |
| Sneha    | Priya   |
| Kiran    | Priya   |
| Divya    | Ravi    |

### **Example 8: Find employees who work in a different department from their managers.**

```
SELECT E.Emp_Name AS Employee,
       E.Department AS Employee_Department,
       M.Emp_Name AS Manager,
       M.Department AS Manager_Department
FROM Employees E
JOIN Employees M
ON E.Manager_ID = M.Emp_ID
WHERE E.Department <> M.Department;
```

**Output:**

| Employee | Employee_Department | Manager | Manager_Department |
| -------- | ------------------- | ------- | ------------------ |
| Sneha    | HR                  | Priya   | IT                 |
| Kiran    | HR                  | Priya   | IT                 |
| Divya    | Sales               | Ravi    | IT                 |

### **Example 9: Find employees who have at least one employee reporting to them.**

```
SELECT DISTINCT M.Emp_ID,
       M.Emp_Name
FROM Employees M
JOIN Employees E
ON M.Emp_ID = E.Manager_ID;
```

**Output:**

| Emp_ID | Emp_Name |
| ------ | -------- |
| 1      | Ravi     |
| 2      | Priya    |

### **Example 10: Find employees who have the highest salary in their department.**

```
SELECT E1.Emp_Name,
       E1.Department,
       E1.Salary
FROM Employees E1
WHERE E1.Salary = (
    SELECT MAX(E2.Salary)
    FROM Employees E2
    WHERE E1.Department = E2.Department
);
```

**Output:**

| Emp_Name | Department | Salary |
| -------- | ---------- | ------ |
| Ravi     | IT         | 60000  |
| Sneha    | HR         | 50000  |
| Divya    | Sales      | 55000  |

# **10. Difference between all JOIN types**

This is an important comparison for interviews and classroom explanation.

| JOIN type       | What does it return?                                     |
| --------------- | -------------------------------------------------------- |
| INNER JOIN      | Only matching records from both tables.                  |
| LEFT JOIN       | All left-table records and matching right-table records. |
| RIGHT JOIN      | All right-table records and matching left-table records. |
| FULL OUTER JOIN | All records from both tables, matching and non-matching. |
| CROSS JOIN      | Every possible combination of records.                   |
| SELF JOIN       | Joins a table with itself.                               |

## **11. Quick visual comparison**

[Mastering SQL Joins : Asked in every Interview | by Heera Jat | Medium](https://images.openai.com/static-rsc-4/wdGp7yGZBN2Uth0-x69h_ckvn8PQog39cUdl1GKI3obEmgjnWPBC2VD7ofV6FLBxpd1Mnt43kZ2kfQJ4mSuxBvP-FTkpFZIJeH4IjiS7Xpsfxo4k3-7hQTZ6xyzcHJAZz_qeEETtu07UXbk4kMAiD9Sy_IvebIak-ZVjvPwJZ0o?purpose=inline)

**INNER JOIN**

Only matching records.

[Understanding Joins in PostgreSQL | by Megha Muraleedharan | Medium](https://images.openai.com/static-rsc-4/i_xK0zznOGDsw7dQvtQRuXxh4PXBIJCvOoJDxHHzTsvK-wmf-DTUm4J1zBi9KEwZQW59Dt9LhlgTpIegsx_Z1i8KW7EinVFaM85nMKBVbJexET3uiIVBBNtRlE8a3A8Wt4KK3DhKT-UF5IHeX7Obz-78CRSFn1JJLHDPsyqIhSQ?purpose=inline)

**LEFT JOIN**

All left records.

[Mastering SQL Joins : Asked in every Interview | by Heera Jat | Medium](https://images.openai.com/static-rsc-4/6i0yRZz2al8Sbws-3eDM5FmvVhf1rwGP4BkmSzdfepS50xoXhrP7bui71xxqhlq5ghnU2BN3LLkoajuiXQXAosyLAyu9DBakoj3HdtVAhtNhfgR8vCdrwTrfB50a5SmcCOKRWLGBOecSG44nOIae8Xccpe9UcFuSkS_KtCGNyaE?purpose=inline)

**RIGHT JOIN**

All right records.

[SQL JOIN - Logicmojo](https://images.openai.com/static-rsc-4/dzakXTsjk-pLT-VExZmT9ZVGmzm4QcjNZjo_ECgDocx3BNgHp3Fe8KQwt_GBjWSimSiF4ttrbvHDWBTu3RQuHjRBEnkmqoFfWaBKj0JaPBsQdBYJeqy6mru4M2NChmkNr0zowQOMIanCI3VfsVHLxlR7WWUaN2RcBvxYnn-y2GU?purpose=inline)

**FULL OUTER JOIN**

All records from both tables.

## **12. Important points for students**

1. `ON` specifies the condition used to match records.
2. Table aliases such as `S`, `D`, `E` make queries easier to write.
3. `NULL` represents missing matching data.
4. `WHERE` filters the result after the join.
5. `GROUP BY` and aggregate functions can be used with JOINs.
6. SELF JOIN requires aliases to distinguish the two instances of the same table.
7. CROSS JOIN does not require an `ON` condition.

**SQLite compatibility:** INNER, LEFT, CROSS and SELF JOIN are supported. RIGHT and FULL OUTER JOIN require SQLite 3.39.0 or later.

**Two small corrections to the examples above:**

- RIGHT JOIN Example 4 should show Sneha–95–Sales and NULL–NULL–Finance.
- RIGHT JOIN Example 8 should retain the actual locations Hyderabad, Bangalore and Mumbai for the unmatched department rows. CROSS JOIN Example 7 produces 8 rows, not 12.

## **13. Practice questions**

Here are 10 questions to test students after teaching JOINs:

1. Display student names along with department names using INNER JOIN.
2. Display all students, including students without departments, using LEFT JOIN.
3. Display all departments, including departments without students, using RIGHT JOIN.
4. Display all students and departments using FULL OUTER JOIN.
5. Display every possible combination of students and departments using CROSS JOIN.
6. Find departments having more than two students.
7. Find students who do not belong to any department.
8. Find the department with the highest average marks using JOIN.
9. Display employees with their manager names using SELF JOIN.
10. Find employees earning more than their managers using SELF JOIN.

**My recommendation for teaching:** Teach INNER JOIN first, followed by LEFT JOIN and RIGHT JOIN. Then explain FULL OUTER JOIN, CROSS JOIN and finally SELF JOIN. This order helps students understand how records are matched and why NULL values appear.
