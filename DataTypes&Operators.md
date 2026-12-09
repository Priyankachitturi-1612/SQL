# **SQL Data Types**

**Data types** specify what kind of values can be stored in a table column.

For example:

- Name → Text
- Age → Integer
- Salary → Decimal
- Date of Birth → Date

## **1. Different types of SQL data types**

Since you are using **SQLite Online Compiler**, let's learn the data types commonly used in SQLite.

| Data type | Description                           | Example            |
| --------- | ------------------------------------- | ------------------ |
| INTEGER   | Stores whole numbers                  | 10, 25, 100        |
| REAL      | Stores decimal numbers                | 85.5, 99.75        |
| TEXT      | Stores characters and strings         | 'Priya', 'Chennai' |
| BLOB      | Stores binary data                    | Images, files      |
| NULL      | Represents a missing or unknown value | NULL               |

### **Examples**

**INTEGER**

```
Age INTEGER
```

Values: 18, 20, 25

**REAL**

```
Salary REAL
```

Values: 25000.50, 35000.75

**TEXT**

```
Name TEXT
```

Values: 'Ravi', 'Priya'

**NULL**

```
INSERT INTO Students VALUES (1, 'Ravi', NULL);
```

Here, the student's age is unknown.

Note: SQLite also accepts familiar type names such as `VARCHAR(50)`, `DATE`, and `BOOLEAN`, but it uses type affinity internally.

## **2. Practical example – Create a table using different data types**

```
CREATE TABLE Employee (
    Emp_ID INTEGER,
    Emp_Name TEXT,
    Age INTEGER,
    Salary REAL,
    Department TEXT,
    Bonus REAL
);
```

Insert records:

```
INSERT INTO Employee VALUES
(101, 'Ravi', 25, 25000.50, 'IT', 2000.50),
(102, 'Priya', 24, 30000.75, 'HR', 2500.00),
(103, 'Arun', 26, 35000.00, 'IT', 3000.00),
(104, 'Divya', 23, 28000.50, 'Sales', 1500.00),
(105, 'Kiran', 27, 40000.00, 'HR', 3500.00);
```

Display records:

```
SELECT * FROM Employee;
```

Output

| Emp_ID | Emp_Name | Age | Salary   | Department | Bonus   |
| ------ | -------- | --- | -------- | ---------- | ------- |
| 101    | Ravi     | 25  | 25000.50 | IT         | 2000.50 |
| 102    | Priya    | 24  | 30000.75 | HR         | 2500.00 |
| 103    | Arun     | 26  | 35000.00 | IT         | 3000.00 |
| 104    | Divya    | 23  | 28000.50 | Sales      | 1500.00 |
| 105    | Kiran    | 27  | 40000.00 | HR         | 3500.00 |

## **3. Practice problems for students**

Use the same `Employee` table created above.

**Problem 1: Display all employee details.**

```
SELECT * FROM Employee;
```

**Problem 2: Display only employee names and salaries.**

```
SELECT Emp_Name, Salary FROM Employee;
```

**Problem 3: Display employees whose age is greater than 24.**

```
SELECT * FROM Employee
WHERE Age > 24;
```

**Problem 4: Display employees whose salary is greater than 30000.**

```
SELECT * FROM Employee
WHERE Salary > 30000;
```

**Problem 5: Display employees working in the IT department.**

```
SELECT * FROM Employee
WHERE Department = 'IT';
```

**Problem 6: Display employee names in alphabetical order.**

```
SELECT Emp_Name FROM Employee
ORDER BY Emp_Name ASC;
```

**Problem 7: Display the highest salary first.**

```
SELECT * FROM Employee
ORDER BY Salary DESC;
```

**Problem 8: Display the first three employees.**

```
SELECT * FROM Employee
LIMIT 3;
```

**Problem 9: Display unique department names.**

```
SELECT DISTINCT Department FROM Employee;
```

**Problem 10: Display employee name and total salary including bonus.**

```
SELECT Emp_Name, Salary + Bonus AS Total_Salary
FROM Employee;
```
# **SQL Operators**

**Operators** are special symbols or keywords used to perform operations on data in SQL.

We will use your existing `Students` table for all examples.

## **1. Arithmetic Operators**

Arithmetic operators are used to perform mathematical calculations.

| Operator | Meaning             | Example    |
| -------- | ------------------- | ---------- |
| `+`      | Addition            | Marks + 5  |
| `-`      | Subtraction         | Marks - 5  |
| `*`      | Multiplication      | Marks \* 2 |
| `/`      | Division            | Marks / 2  |
| `%`      | Modulus (remainder) | Marks % 2  |

**Example 1: Addition**

```
SELECT Name, Marks, Marks + 5 AS New_Marks
FROM Students;
```

**Example 2: Subtraction**

```
SELECT Name, Marks, Marks - 5 AS Reduced_Marks
FROM Students;
```

**Example 3: Multiplication**

```
SELECT Name, Marks, Marks * 2 AS Double_Marks
FROM Students;
```

**Example 4: Division**

```
SELECT Name, Marks, Marks / 2 AS Half_Marks
FROM Students;
```

**Example 5: Modulus**

```
SELECT Name, Marks, Marks % 2 AS Remainder
FROM Students;
```

## **2. Comparison Operators**

Comparison operators compare two values and return true or false.

| Operator | Meaning                  |
| -------- | ------------------------ |
| `=`      | Equal to                 |
| `!=`     | Not equal to             |
| `<>`     | Not equal to             |
| `>`      | Greater than             |
| `<`      | Less than                |
| `>=`     | Greater than or equal to |
| `<=`     | Less than or equal to    |

**Example 1: Equal to**

```
SELECT * FROM Students
WHERE City = 'Chennai';
```

**Example 2: Not equal to**

```
SELECT * FROM Students
WHERE City != 'Chennai';
```

**Example 3: Greater than**

```
SELECT * FROM Students
WHERE Marks > 80;
```

**Example 4: Less than**

```
SELECT * FROM Students
WHERE Age < 21;
```

**Example 5: Greater than or equal to**

```
SELECT * FROM Students
WHERE Marks >= 90;
```

**Example 6: Less than or equal to**

```
SELECT * FROM Students
WHERE Age <= 20;
```

## **3. Logical Operators**

Logical operators combine multiple conditions.

| Operator | Meaning                             |
| -------- | ----------------------------------- |
| `AND`    | Both conditions must be true        |
| `OR`     | At least one condition must be true |
| `NOT`    | Reverses a condition                |

**Example 1: AND**

Display students whose age is greater than 20 AND marks are greater than 80.

```
SELECT * FROM Students
WHERE Age > 20 AND Marks > 80;
```

Output:

| ID | Name  | Age | City      | Marks |
| -- | ----- | --- | --------- | ----- |
| 2  | Priya | 21  | Hyderabad | 90    |
| 4  | Divya | 22  | Chennai   | 95    |
| 6  | Sneha | 21  | Hyderabad | 90    |

**Example 2: OR**

Display students who belong to Chennai OR Hyderabad.

```
SELECT * FROM Students
WHERE City = 'Chennai' OR City = 'Hyderabad';
```

**Example 3: NOT**

Display students who do NOT belong to Chennai.

```
SELECT * FROM Students
WHERE NOT City = 'Chennai';
```

## **4. Special Operators**

### **A. BETWEEN**

Checks whether a value is within a given range. Both boundary values are included.

```
SELECT * FROM Students
WHERE Marks BETWEEN 80 AND 90;
```

This displays students with marks from 80 to 90, including both 80 and 90.

### **B. IN**

Checks whether a value matches any value in a given list.

```
SELECT * FROM Students
WHERE City IN ('Chennai', 'Hyderabad');
```

### **C. NOT IN**

Excludes the specified values.

```
SELECT * FROM Students
WHERE City NOT IN ('Chennai', 'Hyderabad');
```

### **D. LIKE**

Searches for a particular pattern in text.

| Pattern | Meaning               |
| ------- | --------------------- |
| `'R%'`  | Starts with R         |
| `'%a'`  | Ends with a           |
| `'%a%'` | Contains a            |
| `'_a%'` | Second character is a |

Examples:

**Names starting with R**

```
SELECT * FROM Students
WHERE Name LIKE 'R%';
```

**Names ending with a**

```
SELECT * FROM Students
WHERE Name LIKE '%a';
```

**Names containing the letter a**

```
SELECT * FROM Students
WHERE Name LIKE '%a%';
```

### **E. IS NULL**

Checks whether a column contains NULL.

```
SELECT * FROM Students
WHERE Height IS NULL;
```

### **F. IS NOT NULL**

Checks whether a column does not contain NULL.

```
SELECT * FROM Students
WHERE Height IS NOT NULL;
```

## **5. Practice problems for students**

Use the same `Students` table.

1. Display students whose marks are greater than 75.
2. Display students whose age is between 20 and 22.
3. Display students who belong to Chennai or Bangalore.
4. Display students whose names start with 'S'.
5. Display students whose marks are not equal to 90.
6. Display students whose age is greater than 20 and marks are greater than 85.
7. Display students whose height is not NULL.
8. Display students whose marks are between 70 and 85.
9. Display students who do not belong to Hyderabad.
10. Display students whose names end with 'i'.

## **Quick revision**

| Category   | Operators                                                   |
| ---------- | ----------------------------------------------------------- |
| Arithmetic | `+`, `-`, `*`, `/`, `%`                                     |
| Comparison | `=`, `!=`, `<>`, `>`, `<`, `>=`, `<=`                       |
| Logical    | `AND`, `OR`, `NOT`                                          |
| Special    | `BETWEEN`, `IN`, `NOT IN`, `LIKE`, `IS NULL`, `IS NOT NULL` |

**Teaching tip:** Explain Arithmetic, Comparison and Logical operators first. Then teach Special Operators with practical queries using the Students table.
