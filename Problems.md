# **SQL Operators – 20 Practical Problems with Code and Output**

These 20 problems use **one common Students table**. They cover arithmetic, comparison, logical, special operators and wildcard characters.

You can directly execute these programs in **SQLite Online Compiler**.

## **Part 1: Create the table and insert records**

Run this code only once before attempting the 20 problems.

```
CREATE TABLE Students (
    ID INTEGER,
    Name TEXT,
    Age INTEGER,
    City TEXT,
    Marks INTEGER,
    Height REAL
);

INSERT INTO Students VALUES
(1, 'Ravi', 20, 'Chennai', 85, 12.5),
(2, 'Priya', 21, 'Hyderabad', 90, NULL),
(3, 'Arun', 19, 'Bangalore', 75, 22.5),
(4, 'Divya', 22, 'Chennai', 95, 12.7),
(5, 'Kiran', 20, 'Vijayawada', 80, 12.8),
(6, 'Sneha', 21, 'Hyderabad', 90, 12.57),
(7, 'Rahul', 23, 'Bangalore', 70, 32.5);

SELECT * FROM Students;
```

**Original table output**

| ID | Name  | Age | City       | Marks | Height |
| -- | ----- | --- | ---------- | ----- | ------ |
| 1  | Ravi  | 20  | Chennai    | 85    | 12.5   |
| 2  | Priya | 21  | Hyderabad  | 90    | NULL   |
| 3  | Arun  | 19  | Bangalore  | 75    | 22.5   |
| 4  | Divya | 22  | Chennai    | 95    | 12.7   |
| 5  | Kiran | 20  | Vijayawada | 80    | 12.8   |
| 6  | Sneha | 21  | Hyderabad  | 90    | 12.57  |
| 7  | Rahul | 23  | Bangalore  | 70    | 32.5   |

## **Part 2: Arithmetic operators (Problems 1–5)**

### **Problem 1. Display each student's name and marks after adding 5 bonus marks.**

**Operator:** `+`

```
SELECT Name, Marks, Marks + 5 AS Updated_Marks
FROM Students;
```

Output:

| Name  | Marks | Updated_Marks |
| ----- | ----- | ------------- |
| Ravi  | 85    | 90            |
| Priya | 90    | 95            |
| Arun  | 75    | 80            |
| Divya | 95    | 100           |
| Kiran | 80    | 85            |
| Sneha | 90    | 95            |
| Rahul | 70    | 75            |

### **Problem 2. Display each student's marks after deducting 10 marks.**

**Operator:** `-`

```
SELECT Name, Marks, Marks - 10 AS Reduced_Marks
FROM Students;
```

Output:

| Name  | Marks | Reduced_Marks |
| ----- | ----- | ------------- |
| Ravi  | 85    | 75            |
| Priya | 90    | 80            |
| Arun  | 75    | 65            |
| Divya | 95    | 85            |
| Kiran | 80    | 70            |
| Sneha | 90    | 80            |
| Rahul | 70    | 60            |

### **Problem 3. Display each student's marks multiplied by 2.**

**Operator:** `*`

```
SELECT Name, Marks, Marks * 2 AS Double_Marks
FROM Students;
```

Output:

| Name  | Marks | Double_Marks |
| ----- | ----- | ------------ |
| Ravi  | 85    | 170          |
| Priya | 90    | 180          |
| Arun  | 75    | 150          |
| Divya | 95    | 190          |
| Kiran | 80    | 160          |
| Sneha | 90    | 180          |
| Rahul | 70    | 140          |

### **Problem 4. Display half of each student's marks.**

**Operator:** `/`

```
SELECT Name, Marks, Marks / 2.0 AS Half_Marks
FROM Students;
```

Output:

| Name  | Half_Marks |
| ----- | ---------- |
| Ravi  | 42.5       |
| Priya | 45.0       |
| Arun  | 37.5       |
| Divya | 47.5       |
| Kiran | 40.0       |
| Sneha | 45.0       |
| Rahul | 35.0       |

### **Problem 5. Display the remainder when each student's marks are divided by 2.**

**Operator:** `%`

```
SELECT Name, Marks, Marks % 2 AS Remainder
FROM Students;
```

Output:

| Name  | Marks | Remainder |
| ----- | ----- | --------- |
| Ravi  | 85    | 1         |
| Priya | 90    | 0         |
| Arun  | 75    | 1         |
| Divya | 95    | 1         |
| Kiran | 80    | 0         |
| Sneha | 90    | 0         |
| Rahul | 70    | 0         |

## **Part 3: Comparison operators (Problems 6–10)**

### **Problem 6. Display students who belong to Chennai.**

**Operator:** `=`

```
SELECT * FROM Students
WHERE City = 'Chennai';
```

Output:

| ID | Name  | Age | City    | Marks | Height |
| -- | ----- | --- | ------- | ----- | ------ |
| 1  | Ravi  | 20  | Chennai | 85    | 12.5   |
| 4  | Divya | 22  | Chennai | 95    | 12.7   |

### **Problem 7. Display students whose marks are not equal to 90.**

**Operator:** `!=`

```
SELECT Name, Marks FROM Students
WHERE Marks != 90;
```

Output:

| Name  | Marks |
| ----- | ----- |
| Ravi  | 85    |
| Arun  | 75    |
| Divya | 95    |
| Kiran | 80    |
| Rahul | 70    |

### **Problem 8. Display students whose age is greater than 20.**

**Operator:** `>`

```
SELECT Name, Age FROM Students
WHERE Age > 20;
```

Output:

| Name  | Age |
| ----- | --- |
| Priya | 21  |
| Divya | 22  |
| Sneha | 21  |
| Rahul | 23  |

### **Problem 9. Display students whose marks are less than 80.**

**Operator:** `<`

```
SELECT Name, Marks FROM Students
WHERE Marks < 80;
```

Output:

| Name  | Marks |
| ----- | ----- |
| Arun  | 75    |
| Rahul | 70    |

### **Problem 10. Display students whose marks are greater than or equal to 90.**

**Operator:** `>=`

```
SELECT Name, Marks FROM Students
WHERE Marks >= 90;
```

Output:

| Name  | Marks |
| ----- | ----- |
| Priya | 90    |
| Divya | 95    |
| Sneha | 90    |

## **Part 4: Logical operators (Problems 11–13)**

### **Problem 11. Display students whose age is greater than 20 AND marks are greater than 80.**

**Operator:** `AND`

```
SELECT Name, Age, Marks
FROM Students
WHERE Age > 20 AND Marks > 80;
```

Output:

| Name  | Age | Marks |
| ----- | --- | ----- |
| Priya | 21  | 90    |
| Divya | 22  | 95    |
| Sneha | 21  | 90    |

### **Problem 12. Display students who belong to Chennai OR Hyderabad.**

**Operator:** `OR`

```
SELECT Name, City
FROM Students
WHERE City = 'Chennai' OR City = 'Hyderabad';
```

Output:

| Name  | City      |
| ----- | --------- |
| Ravi  | Chennai   |
| Priya | Hyderabad |
| Divya | Chennai   |
| Sneha | Hyderabad |

### **Problem 13. Display students who do NOT belong to Chennai.**

**Operator:** `NOT`

```
SELECT Name, City
FROM Students
WHERE NOT City = 'Chennai';
```

Output:

| Name  | City       |
| ----- | ---------- |
| Priya | Hyderabad  |
| Arun  | Bangalore  |
| Kiran | Vijayawada |
| Sneha | Hyderabad  |
| Rahul | Bangalore  |

## **Part 5: Special operators (Problems 14–17)**

### **Problem 14. Display students whose marks are between 75 and 90.**

**Operator:** `BETWEEN`

```
SELECT Name, Marks
FROM Students
WHERE Marks BETWEEN 75 AND 90;
```

Output:

| Name  | Marks |
| ----- | ----- |
| Ravi  | 85    |
| Priya | 90    |
| Arun  | 75    |
| Kiran | 80    |
| Sneha | 90    |

Remember: `BETWEEN` includes both boundary values (75 and 90).

### **Problem 15. Display students who belong to Chennai, Bangalore or Hyderabad.**

**Operator:** `IN`

```
SELECT Name, City
FROM Students
WHERE City IN ('Chennai', 'Bangalore', 'Hyderabad');
```

Output:

| Name  | City      |
| ----- | --------- |
| Ravi  | Chennai   |
| Priya | Hyderabad |
| Arun  | Bangalore |
| Divya | Chennai   |
| Sneha | Hyderabad |
| Rahul | Bangalore |

### **Problem 16. Display students who do not belong to Chennai or Hyderabad.**

**Operator:** `NOT IN`

```
SELECT Name, City
FROM Students
WHERE City NOT IN ('Chennai', 'Hyderabad');
```

Output:

| Name  | City       |
| ----- | ---------- |
| Arun  | Bangalore  |
| Kiran | Vijayawada |
| Rahul | Bangalore  |

### **Problem 17. Display students whose height is NULL.**

**Operator:** `IS NULL`

```
SELECT Name, Height
FROM Students
WHERE Height IS NULL;
```

Output:

| Name  | Height |
| ----- | ------ |
| Priya | NULL   |

To display students whose height is available, use:

```
SELECT Name, Height
FROM Students
WHERE Height IS NOT NULL;
```

Output:

| Name  | Height |
| ----- | ------ |
| Ravi  | 12.5   |
| Arun  | 22.5   |
| Divya | 12.7   |
| Kiran | 12.8   |
| Sneha | 12.57  |
| Rahul | 32.5   |

## **Part 6: LIKE operator and wildcard characters (Problems 18–20)**

There are two important wildcard characters:

| Wildcard | Meaning                 |
| -------- | ----------------------- |
| `%`      | Zero or more characters |
| `_`      | Exactly one character   |

### **Problem 18. Display students whose names start with R.**

**Pattern:** `R%`

```
SELECT Name
FROM Students
WHERE Name LIKE 'R%';
```

Output:

| Name  |
| ----- |
| Ravi  |
| Rahul |

### **Problem 19. Display students whose names end with a.**

**Pattern:** `%a`

```
SELECT Name
FROM Students
WHERE Name LIKE '%a';
```

Output:

| Name  |
| ----- |
| Priya |
| Divya |
| Sneha |

### **Problem 20. Display students whose names contain exactly four characters.**

**Pattern:** `____`

```
SELECT Name
FROM Students
WHERE Name LIKE '____';
```

Output:

| Name |
| ---- |
| Ravi |
| Arun |

## **Quick revision for students**

| No.   | Operator                  | Purpose                   |
| ----- | ------------------------- | ------------------------- |
| 1     | `+`                       | Addition                  |
| 2     | `-`                       | Subtraction               |
| 3     | `*`                       | Multiplication            |
| 4     | `/`                       | Division                  |
| 5     | `%`                       | Remainder                 |
| 6     | `=`                       | Equal to                  |
| 7     | `!=`                      | Not equal to              |
| 8     | `>`                       | Greater than              |
| 9     | `<`                       | Less than                 |
| 10    | `>=`                      | Greater than or equal to  |
| 11    | `AND`                     | Both conditions true      |
| 12    | `OR`                      | Either condition true     |
| 13    | `NOT`                     | Reverses a condition      |
| 14    | `BETWEEN`                 | Checks a range            |
| 15    | `IN`                      | Matches values in a list  |
| 16    | `NOT IN`                  | Excludes values in a list |
| 17    | `IS NULL` / `IS NOT NULL` | Checks NULL values        |
| 18–20 | `LIKE` with `%` and `_`   | Pattern matching          |

# **SQL – 20 Practical Problems on Aggregate Functions, GROUP BY, HAVING and NULL Handling**

These are 20 additional SQL practice problems using your **same Students table**. They are different from the earlier operator problems.

Topics covered:

1. Aggregate Functions – `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`
2. `GROUP BY`
3. `HAVING`
4. NULL Handling – `IS NULL`, `IS NOT NULL`, `COALESCE()`, `IFNULL()`

## **1. Table creation and insertion**

Run this code only once in SQLite Online Compiler.

```
CREATE TABLE Students (
    ID INTEGER,
    Name TEXT,
    Age INTEGER,
    City TEXT,
    Marks INTEGER,
    Height REAL
);

INSERT INTO Students VALUES
(1, 'Ravi', 20, 'Chennai', 85, 12.5),
(2, 'Priya', 21, 'Hyderabad', 90, NULL),
(3, 'Arun', 19, 'Bangalore', 75, 22.5),
(4, 'Divya', 22, 'Chennai', 95, 12.7),
(5, 'Kiran', 20, 'Vijayawada', 80, 12.8),
(6, 'Sneha', 21, 'Hyderabad', 90, 12.57),
(7, 'Rahul', 23, 'Bangalore', 70, 32.5);

SELECT * FROM Students;
```

## **Part 1: Aggregate Functions (Problems 1–8)**

### **Problem 1. Find the total number of students in the table.**

```
SELECT COUNT(*) AS Total_Students
FROM Students;
```

Output:

| Total_Students |
| -------------- |
| 7              |

### **Problem 2. Find the total marks scored by all students.**

```
SELECT SUM(Marks) AS Total_Marks
FROM Students;
```

Output:

| Total_Marks |
| ----------- |
| 585         |

### **Problem 3. Calculate the average marks of all students.**

```
SELECT ROUND(AVG(Marks), 2) AS Average_Marks
FROM Students;
```

Output:

| Average_Marks |
| ------------- |
| 83.57         |

### **Problem 4. Find the highest marks scored by a student.**

```
SELECT MAX(Marks) AS Highest_Marks
FROM Students;
```

Output:

| Highest_Marks |
| ------------- |
| 95            |

### **Problem 5. Find the lowest marks scored by a student.**

```
SELECT MIN(Marks) AS Lowest_Marks
FROM Students;
```

Output:

| Lowest_Marks |
| ------------ |
| 70           |

### **Problem 6. Count the number of students who scored 90 marks.**

```
SELECT COUNT(*) AS Students_Count
FROM Students
WHERE Marks = 90;
```

Output:

| Students_Count |
| -------------- |
| 2              |

### **Problem 7. Calculate the average height of students.**

```
SELECT ROUND(AVG(Height), 2) AS Average_Height
FROM Students;
```

Output:

| Average_Height |
| -------------- |
| 17.60          |

### **Problem 8. Find the difference between the highest and lowest marks.**

```
SELECT
    MAX(Marks) - MIN(Marks) AS Marks_Difference
FROM Students;
```

Output:

| Marks_Difference |
| ---------------- |
| 25               |

## **Part 2: GROUP BY Clause (Problems 9–13)**

### **Problem 9. Count the number of students in each city.**

```
SELECT City, COUNT(*) AS Total_Students
FROM Students
GROUP BY City;
```

Output:

| City       | Total_Students |
| ---------- | -------------- |
| Bangalore  | 2              |
| Chennai    | 2              |
| Hyderabad  | 2              |
| Vijayawada | 1              |

### **Problem 10. Calculate the total marks scored by students in each city.**

```
SELECT City, SUM(Marks) AS Total_Marks
FROM Students
GROUP BY City;
```

Output:

| City       | Total_Marks |
| ---------- | ----------- |
| Bangalore  | 145         |
| Chennai    | 180         |
| Hyderabad  | 180         |
| Vijayawada | 80          |

### **Problem 11. Calculate the average marks in each city.**

```
SELECT City, ROUND(AVG(Marks), 2) AS Average_Marks
FROM Students
GROUP BY City;
```

Output:

| City       | Average_Marks |
| ---------- | ------------- |
| Bangalore  | 72.50         |
| Chennai    | 90.00         |
| Hyderabad  | 90.00         |
| Vijayawada | 80.00         |

### **Problem 12. Find the highest marks in each city.**

```
SELECT City, MAX(Marks) AS Highest_Marks
FROM Students
GROUP BY City;
```

Output:

| City       | Highest_Marks |
| ---------- | ------------- |
| Bangalore  | 75            |
| Chennai    | 95            |
| Hyderabad  | 90            |
| Vijayawada | 80            |

### **Problem 13. Find the minimum marks in each city.**

```
SELECT City, MIN(Marks) AS Lowest_Marks
FROM Students
GROUP BY City;
```

Output:

| City       | Lowest_Marks |
| ---------- | ------------ |
| Bangalore  | 70           |
| Chennai    | 85           |
| Hyderabad  | 90           |
| Vijayawada | 80           |

## **Part 3: HAVING Clause (Problems 14–17)**

### **Problem 14. Display cities having more than one student.**

```
SELECT City, COUNT(*) AS Total_Students
FROM Students
GROUP BY City
HAVING COUNT(*) > 1;
```

Output:

| City      | Total_Students |
| --------- | -------------- |
| Bangalore | 2              |
| Chennai   | 2              |
| Hyderabad | 2              |

### **Problem 15. Display cities whose average marks are greater than 80.**

```
SELECT City, AVG(Marks) AS Average_Marks
FROM Students
GROUP BY City
HAVING AVG(Marks) > 80;
```

Output:

| City      | Average_Marks |
| --------- | ------------- |
| Chennai   | 90            |
| Hyderabad | 90            |

### **Problem 16. Display cities whose total marks are greater than 150.**

```
SELECT City, SUM(Marks) AS Total_Marks
FROM Students
GROUP BY City
HAVING SUM(Marks) > 150;
```

Output:

| City      | Total_Marks |
| --------- | ----------- |
| Chennai   | 180         |
| Hyderabad | 180         |

### **Problem 17. Display cities whose lowest marks are greater than or equal to 80.**

```
SELECT City, MIN(Marks) AS Lowest_Marks
FROM Students
GROUP BY City
HAVING MIN(Marks) >= 80;
```

Output:

| City       | Lowest_Marks |
| ---------- | ------------ |
| Chennai    | 85           |
| Hyderabad  | 90           |
| Vijayawada | 80           |

## **Part 4: NULL Handling (Problems 18–20)**

### **Problem 18. Display students whose height is missing.**

```
SELECT ID, Name, Height
FROM Students
WHERE Height IS NULL;
```

Output:

| ID | Name  | Height |
| -- | ----- | ------ |
| 2  | Priya | NULL   |

### **Problem 19. Display students whose height is available.**

```
SELECT ID, Name, Height
FROM Students
WHERE Height IS NOT NULL;
```

Output:

| ID | Name  | Height |
| -- | ----- | ------ |
| 1  | Ravi  | 12.5   |
| 3  | Arun  | 22.5   |
| 4  | Divya | 12.7   |
| 5  | Kiran | 12.8   |
| 6  | Sneha | 12.57  |
| 7  | Rahul | 32.5   |

### **Problem 20. Display all student names and replace missing heights with 0.**

**Function:** `COALESCE()`

```
SELECT
    Name,
    COALESCE(Height, 0) AS Height
FROM Students;
```

Output:

| Name  | Height |
| ----- | ------ |
| Ravi  | 12.5   |
| Priya | 0      |
| Arun  | 22.5   |
| Divya | 12.7   |
| Kiran | 12.8   |
| Sneha | 12.57  |
| Rahul | 32.5   |

`COALESCE(Height, 0)` returns the height if available; otherwise, it returns 0.

SQLite also supports `IFNULL()` for replacing a single NULL value:

```
SELECT Name, IFNULL(Height, 0) AS Height
FROM Students;
```

## **2. Quick revision table**

| Topic               | Functions / Clauses            | Problems |
| ------------------- | ------------------------------ | -------- |
| Aggregate functions | COUNT, SUM, AVG, MAX, MIN      | 1–8      |
| GROUP BY            | Group records by city          | 9–13     |
| HAVING              | Filter grouped records         | 14–17    |
| NULL handling       | IS NULL, IS NOT NULL, COALESCE | 18–20    |

## **3. Important concepts to teach students**

| Concept         | Explanation                                    |
| --------------- | ---------------------------------------------- |
| `COUNT(*)`      | Counts all rows.                               |
| `COUNT(Height)` | Counts only non-NULL height values.            |
| `SUM()`         | Ignores NULL values.                           |
| `AVG()`         | Ignores NULL values while calculating average. |
| `MAX()`         | Finds the maximum non-NULL value.              |
| `MIN()`         | Finds the minimum non-NULL value.              |
| `GROUP BY`      | Groups records with the same value.            |
| `HAVING`        | Filters groups based on a condition.           |
| `IS NULL`       | Checks missing values.                         |
| `IS NOT NULL`   | Checks available values.                       |
| `COALESCE()`    | Returns the first non-NULL value.              |

**Note:** All 20 problems use the same table. Run the CREATE and INSERT statements once, then execute each problem separately. No need to recreate the table between queries.
