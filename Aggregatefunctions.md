# **SQL Aggregate Functions**

**Aggregate functions** are used to perform calculations on multiple rows and return a single result.


## **Students Table**

**Table Name: Students**

| ID | Name  | Age | City       | Marks | Height |
| -- | ----- | --- | ---------- | ----- | ------ |
| 1  | Ravi  | 20  | Chennai    | 85    | 12.5   |
| 2  | Priya | 21  | Hyderabad  | 90    | NULL   |
| 3  | Arun  | 19  | Bangalore  | 75    | 22.5   |
| 4  | Divya | 22  | Chennai    | 95    | 12.7   |
| 5  | Kiran | 20  | Vijayawada | 80    | 12.8   |
| 6  | Sneha | 21  | Hyderabad  | 90    | 12.57  |
| 7  | Rahul | 23  | Bangalore  | 70    | 32.5   |

## **SQL code to create and insert this table**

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


## **1. Types of Aggregate Functions**

SQL has five commonly used aggregate functions:

| Function  | Purpose                                          |
| --------- | ------------------------------------------------ |
| `COUNT()` | Counts the number of records or non-NULL values. |
| `SUM()`   | Calculates the total of numeric values.          |
| `AVG()`   | Calculates the average of numeric values.        |
| `MAX()`   | Finds the maximum value.                         |
| `MIN()`   | Finds the minimum value.                         |

## **2. Examples using Students table**

### **1. COUNT()**

Counts the number of records.

**Example 1: Count total students**

```
SELECT COUNT(*) AS Total_Students
FROM Students;
```

Output: `7`

**Example 2: Count student names**

```
SELECT COUNT(Name) AS Total_Names
FROM Students;
```

Output: `7`

**Example 3: Count students from Chennai**

```
SELECT COUNT(*) AS Chennai_Students
FROM Students
WHERE City = 'Chennai';
```

Output: `2`

**Example 4: Count students scoring above 80**

```
SELECT COUNT(*) AS Total
FROM Students
WHERE Marks > 80;
```

Output: `4`

**Example 5: Count available height values**

```
SELECT COUNT(Height) AS Available_Heights
FROM Students;
```

Output: `6`

Remember:

- `COUNT(*)` counts all rows.
- `COUNT(column)` counts only non-NULL values in that column.

### **2. SUM()**

Calculates the total of numeric values.

**Example 1: Calculate total marks**

```
SELECT SUM(Marks) AS Total_Marks
FROM Students;
```

Output: `585`

**Example 2: Calculate total marks of students above age 20**

```
SELECT SUM(Marks) AS Total_Marks
FROM Students
WHERE Age > 20;
```

Output: `345`

**Example 3: Calculate total marks of Chennai students**

```
SELECT SUM(Marks) AS Chennai_Total
FROM Students
WHERE City = 'Chennai';
```

Output: `180`

**Example 4: Calculate total age of all students**

```
SELECT SUM(Age) AS Total_Age
FROM Students;
```

Output: `146`

**Example 5: Calculate total height**

```
SELECT SUM(Height) AS Total_Height
FROM Students;
```

Output: `105.57`

### **3. AVG()**

Calculates the average of numeric values.

Formula:

\\[ \text{Average} = \frac{\text{Sum of values}}{\text{Number of values}} \\]

**Example 1: Calculate average marks**

```
SELECT AVG(Marks) AS Average_Marks
FROM Students;
```

Output: `83.57` (approximately)

**Example 2: Calculate average age**

```
SELECT AVG(Age) AS Average_Age
FROM Students;
```

Output: `20.86` (approximately)

**Example 3: Calculate average marks of Chennai students**

```
SELECT AVG(Marks) AS Average_Marks
FROM Students
WHERE City = 'Chennai';
```

Output: `90`

**Example 4: Calculate average marks above 80**

```
SELECT AVG(Marks) AS Average_Marks
FROM Students
WHERE Marks > 80;
```

Output: `90`

**Example 5: Calculate average height**

```
SELECT AVG(Height) AS Average_Height
FROM Students;
```

Output: `17.595` (approximately)

### **4. MAX()**

Returns the highest value.

**Example 1: Find the highest marks**

```
SELECT MAX(Marks) AS Highest_Marks
FROM Students;
```

Output: `95`

**Example 2: Find the maximum age**

```
SELECT MAX(Age) AS Maximum_Age
FROM Students;
```

Output: `23`

**Example 3: Find the maximum height**

```
SELECT MAX(Height) AS Maximum_Height
FROM Students;
```

Output: `32.5`

**Example 4: Find the highest marks among Chennai students**

```
SELECT MAX(Marks) AS Highest_Marks
FROM Students
WHERE City = 'Chennai';
```

Output: `95`

**Example 5: Find the highest marks among students aged below 21**

```
SELECT MAX(Marks) AS Highest_Marks
FROM Students
WHERE Age < 21;
```

Output: `85`

### **5. MIN()**

Returns the lowest value.

**Example 1: Find the lowest marks**

```
SELECT MIN(Marks) AS Lowest_Marks
FROM Students;
```

Output: `70`

**Example 2: Find the minimum age**

```
SELECT MIN(Age) AS Minimum_Age
FROM Students;
```

Output: `19`

**Example 3: Find the minimum height**

```
SELECT MIN(Height) AS Minimum_Height
FROM Students;
```

Output: `12.5`

**Example 4: Find the lowest marks among Hyderabad students**

```
SELECT MIN(Marks) AS Lowest_Marks
FROM Students
WHERE City = 'Hyderabad';
```

Output: `90`

**Example 5: Find the lowest marks among students aged above 20**

```
SELECT MIN(Marks) AS Lowest_Marks
FROM Students
WHERE Age > 20;
```

Output: `70`

## **3. Using multiple aggregate functions in one query**

You can use multiple aggregate functions in a single SELECT statement.

```
SELECT
    COUNT(*) AS Total_Students,
    SUM(Marks) AS Total_Marks,
    AVG(Marks) AS Average_Marks,
    MAX(Marks) AS Highest_Marks,
    MIN(Marks) AS Lowest_Marks
FROM Students;
```

Expected output

| Total_Students | Total_Marks | Average_Marks | Highest_Marks | Lowest_Marks |
| -------------- | ----------- | ------------- | ------------- | ------------ |
| 7              | 585         | 83.57         | 95            | 70           |

## **4. Important points to remember**

1. Aggregate functions generally ignore NULL values.
2. `COUNT(*)` counts all rows, including rows containing NULL.
3. `COUNT(Height)` ignores NULL height values.
4. Aggregate functions are commonly used with `WHERE` and `GROUP BY`.
5. `SUM()`, `AVG()`, `MAX()` and `MIN()` are generally used with numeric columns.

# **SQL GROUP BY and HAVING Clauses**

These two clauses are commonly used with aggregate functions such as `COUNT()`, `SUM()`, `AVG()`, `MAX()` and `MIN()`.

We will continue using your existing `Students` table.

## **1. GROUP BY Clause**

**GROUP BY** is used to group rows that have the same values in a particular column.

For example, we have students from Chennai, Hyderabad and Bangalore. We can group students based on their city.

**Syntax:**

```
SELECT column_name, aggregate_function(column_name)
FROM table_name
GROUP BY column_name;
```

### **Example 1: Count students in each city**

```
SELECT City, COUNT(*) AS Total_Students
FROM Students
GROUP BY City;
```

Output:

| City       | Total_Students |
| ---------- | -------------- |
| Bangalore  | 1              |
| Chennai    | 2              |
| Hyderabad  | 2              |
| Vijayawada | 1              |

### **Example 2: Find average marks in each city**

```
SELECT City, AVG(Marks) AS Average_Marks
FROM Students
GROUP BY City;
```

Output:

| City       | Average_Marks |
| ---------- | ------------- |
| Bangalore  | 72.5          |
| Chennai    | 90            |
| Hyderabad  | 90            |
| Vijayawada | 80            |

### **Example 3: Find total marks in each city**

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

### **Example 4: Find highest marks in each city**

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

### **Example 5: Find lowest marks in each city**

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

## **2. HAVING Clause**

**HAVING** is used to filter groups after applying `GROUP BY`.

In simple words:

- `WHERE` filters individual rows.
- `HAVING` filters groups.

**Syntax:**

```
SELECT column_name, aggregate_function(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

### **Example 1: Display cities having more than one student**

```
SELECT City, COUNT(*) AS Total_Students
FROM Students
GROUP BY City
HAVING COUNT(*) > 1;
```

Output:

| City      | Total_Students |
| --------- | -------------- |
| Chennai   | 2              |
| Hyderabad | 2              |

### **Example 2: Display cities whose average marks are greater than 80**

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

### **Example 3: Display cities whose total marks are greater than 150**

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

### **Example 4: Display cities having maximum marks greater than 85**

```
SELECT City, MAX(Marks) AS Highest_Marks
FROM Students
GROUP BY City
HAVING MAX(Marks) > 85;
```

Output:

| City      | Highest_Marks |
| --------- | ------------- |
| Chennai   | 95            |
| Hyderabad | 90            |

### **Example 5: Display cities having fewer than two students**

```
SELECT City, COUNT(*) AS Total_Students
FROM Students
GROUP BY City
HAVING COUNT(*) < 2;
```

Output:

| City       | Total_Students |
| ---------- | -------------- |
| Bangalore  | 1              |
| Vijayawada | 1              |

## **3. Difference between WHERE and HAVING**

| WHERE                                               | HAVING                                   |
| --------------------------------------------------- | ---------------------------------------- |
| Filters individual rows.                            | Filters groups.                          |
| Used before GROUP BY.                               | Used after GROUP BY.                     |
| Generally used with normal column conditions.       | Commonly used with aggregate conditions. |
| Does not directly filter using aggregate functions. | Can filter using aggregate functions.    |

**Example using WHERE:**

Find students whose marks are greater than 80 and group them by city.

```
SELECT City, COUNT(*) AS Total
FROM Students
WHERE Marks > 80
GROUP BY City;
```

Output:

| City      | Total |
| --------- | ----- |
| Chennai   | 2     |
| Hyderabad | 2     |

**Example using HAVING:**

Find cities having more than one student.

```
SELECT City, COUNT(*) AS Total
FROM Students
GROUP BY City
HAVING COUNT(*) > 1;
```

Output:

| City      | Total |
| --------- | ----- |
| Chennai   | 2     |
| Hyderabad | 2     |

## **4. Using WHERE and HAVING together**

You can use both clauses in a single query.

**Problem:** Display cities having more than one student whose marks are greater than 80.

```
SELECT City, COUNT(*) AS Total_Students
FROM Students
WHERE Marks > 80
GROUP BY City
HAVING COUNT(*) > 1;
```

Output:

| City      | Total_Students |
| --------- | -------------- |
| Chennai   | 2              |
| Hyderabad | 2              |

Understand the execution:

1. `WHERE Marks > 80` – Selects students scoring above 80.
2. `GROUP BY City` – Groups the selected students by city.
3. `COUNT(*)` – Counts students in each city.
4. `HAVING COUNT(*) > 1` – Displays only cities with more than one student.

## **City-wise grouping reference**

| City       | Student Names  | Count | Total Marks | Average Marks |
| ---------- | -------------- | ----- | ----------- | ------------- |
| Bangalore  | Arun, Rahul    | 2     | 145         | 72.5          |
| Chennai    | Ravi, Divya    | 2     | 180         | 90            |
| Hyderabad  | Priya, Sneha   | 2     | 180         | 90            |
| Vijayawada | Kiran          | 1     | 80          | 80            |
| **Total**  | **7 students** | **7** | **585**     | **83.57**     |

You can use this reference table to explain `GROUP BY` and `HAVING` to students.

