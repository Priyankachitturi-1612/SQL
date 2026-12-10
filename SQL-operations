## **Step 1: Create a table**

```
CREATE TABLE Students (
    ID INTEGER,
    Name TEXT,
    Age INTEGER,
    City TEXT,
    Marks INTEGER
);
```

**Explanation:**

- `CREATE TABLE` – Creates a new table.
- `Students` – Table name.
- `ID`, `Name`, `Age`, `City`, `Marks` – Column names.
- `INTEGER` – Stores whole numbers.
- `TEXT` – Stores text.

## **Step 2: Insert values into the table**

```
INSERT INTO Students VALUES
(1, 'Ravi', 20, 'Chennai', 85),
(2, 'Priya', 21, 'Hyderabad', 90),
(3, 'Arun', 19, 'Bangalore', 75),
(4, 'Divya', 22, 'Chennai', 95),
(5, 'Kiran', 20, 'Vijayawada', 80),
(6, 'Sneha', 21, 'Hyderabad', 90),
(7, 'Rahul', 23, 'Bangalore', 70),
(8, 'Anu', 20, 'Chennai', 88);
```

## **Step 3: Display all records**

```
SELECT * FROM Students;
```

Output – Students table

| ID | Name  | Age | City       | Marks |
| -- | ----- | --- | ---------- | ----- |
| 1  | Ravi  | 20  | Chennai    | 85    |
| 2  | Priya | 21  | Hyderabad  | 90    |
| 3  | Arun  | 19  | Bangalore  | 75    |
| 4  | Divya | 22  | Chennai    | 95    |
| 5  | Kiran | 20  | Vijayawada | 80    |
| 6  | Sneha | 21  | Hyderabad  | 90    |
| 7  | Rahul | 23  | Bangalore  | 70    |
| 8  | Anu   | 20  | Chennai    | 88    |

## **Step 4: SELECT – 6 Examples**

Used to retrieve data from a table.

**Example 1: Display all columns**

```
SELECT * FROM Students;
```

**Example 2: Display only student names**

```
SELECT Name FROM Students;
```

**Example 3: Display names and marks**

```
SELECT Name, Marks FROM Students;
```

**Example 4: Display ID and age**

```
SELECT ID, Age FROM Students;
```

**Example 5: Display names and cities**

```
SELECT Name, City FROM Students;
```

**Example 6: Display names, ages and marks**

```
SELECT Name, Age, Marks FROM Students;
```

## **Step 5: WHERE – 6 Examples**

Used to retrieve records based on a condition.

**Example 1: Students whose age is greater than 20**

```
SELECT * FROM Students
WHERE Age > 20;
```

Output:

| ID | Name  | Age | City      | Marks |
| -- | ----- | --- | --------- | ----- |
| 2  | Priya | 21  | Hyderabad | 90    |
| 4  | Divya | 22  | Chennai   | 95    |
| 6  | Sneha | 21  | Hyderabad | 90    |
| 7  | Rahul | 23  | Bangalore | 70    |

**Example 2: Students from Chennai**

```
SELECT * FROM Students
WHERE City = 'Chennai';
```

**Example 3: Students who scored more than 85**

```
SELECT * FROM Students
WHERE Marks > 85;
```

**Example 4: Students whose age is 20**

```
SELECT * FROM Students
WHERE Age = 20;
```

**Example 5: Students whose marks are less than 80**

```
SELECT * FROM Students
WHERE Marks < 80;
```

**Example 6: Students whose marks are greater than or equal to 90**

```
SELECT * FROM Students
WHERE Marks >= 90;
```

## **Step 6: DISTINCT – 6 Examples**

Used to display unique values without repetition.

**Example 1: Display unique cities**

```
SELECT DISTINCT City FROM Students;
```

Output:

| City       |
| ---------- |
| Chennai    |
| Hyderabad  |
| Bangalore  |
| Vijayawada |

**Example 2: Display unique ages**

```
SELECT DISTINCT Age FROM Students;
```

**Example 3: Display unique marks**

```
SELECT DISTINCT Marks FROM Students;
```

**Example 4: Display unique names**

```
SELECT DISTINCT Name FROM Students;
```

**Example 5: Display unique combinations of age and city**

```
SELECT DISTINCT Age, City FROM Students;
```

**Example 6: Display unique combinations of age and marks**

```
SELECT DISTINCT Age, Marks FROM Students;
```

## **Step 7: ORDER BY – 6 Examples**

Used to sort records in ascending or descending order.

**Example 1: Sort marks in ascending order**

```
SELECT Name, Marks FROM Students
ORDER BY Marks ASC;
```

Output:

| Name  | Marks |
| ----- | ----- |
| Rahul | 70    |
| Arun  | 75    |
| Kiran | 80    |
| Ravi  | 85    |
| Anu   | 88    |
| Priya | 90    |
| Sneha | 90    |
| Divya | 95    |

**Example 2: Sort marks in descending order**

```
SELECT Name, Marks FROM Students
ORDER BY Marks DESC;
```

**Example 3: Sort names alphabetically**

```
SELECT * FROM Students
ORDER BY Name ASC;
```

**Example 4: Sort ages from highest to lowest**

```
SELECT * FROM Students
ORDER BY Age DESC;
```

**Example 5: Sort cities alphabetically**

```
SELECT * FROM Students
ORDER BY City ASC;
```

**Example 6: Sort by age ascending and marks descending**

```
SELECT * FROM Students
ORDER BY Age ASC, Marks DESC;
```

## **Step 8: LIMIT – 6 Examples**

Used to restrict the number of records displayed.

**Example 1: Display first 2 students**

```
SELECT * FROM Students
LIMIT 2;
```

**Example 2: Display first 3 students**

```
SELECT * FROM Students
LIMIT 3;
```

**Example 3: Display first 5 students**

```
SELECT * FROM Students
LIMIT 5;
```

**Example 4: Display top 3 scorers**

```
SELECT Name, Marks FROM Students
ORDER BY Marks DESC
LIMIT 3;
```

Output:

| Name  | Marks |
| ----- | ----- |
| Divya | 95    |
| Priya | 90    |
| Sneha | 90    |

**Example 5: Display bottom 2 scorers**

```
SELECT Name, Marks FROM Students
ORDER BY Marks ASC
LIMIT 2;
```

**Example 6: Skip first 2 records and display next 3**

```
SELECT * FROM Students
LIMIT 3 OFFSET 2;
```

## **Step 9: ALIASES – 6 Examples**

Aliases are temporary alternative names given to columns or tables.

**Example 1: Rename Name column**

```
SELECT Name AS Student_Name
FROM Students;
```

**Example 2: Rename Marks column**

```
SELECT Marks AS Total_Marks
FROM Students;
```

**Example 3: Rename Age column**

```
SELECT Age AS Student_Age
FROM Students;
```

**Example 4: Rename multiple columns**

```
SELECT
Name AS Student_Name,
City AS Location
FROM Students;
```

**Example 5: Give an alias to the table**

```
SELECT S.Name, S.Marks
FROM Students AS S;
```

**Example 6: Alias with an arithmetic operation**

```
SELECT Name, Marks + 5 AS Updated_Marks
FROM Students;
```

## **Step 10: Arithmetic Operators – 6 Examples**

Used to perform calculations on numerical values.

| Operator | Meaning        |
| -------- | -------------- |
| +        | Addition       |
| -        | Subtraction    |
| \*       | Multiplication |
| /        | Division       |
| %        | Remainder      |

**Example 1: Add 5 marks**

```
SELECT Name, Marks + 5 AS New_Marks
FROM Students;
```

**Example 2: Subtract 5 marks**

```
SELECT Name, Marks - 5 AS Reduced_Marks
FROM Students;
```

**Example 3: Multiply marks by 2**

```
SELECT Name, Marks * 2 AS Double_Marks
FROM Students;
```

**Example 4: Divide marks by 2**

```
SELECT Name, Marks / 2.0 AS Half_Marks
FROM Students;
```

**Example 5: Find the remainder when marks are divided by 2**

```
SELECT Name, Marks % 2 AS Remainder
FROM Students;
```

**Example 6: Add 10 bonus marks and display**

```
SELECT Name, Marks, Marks + 10 AS Final_Marks
FROM Students;
```

## **Step 11: Comparison Operators – 6 Examples**

Used to compare values in SQL conditions.

| Operator | Meaning      |
| -------- | ------------ |
| =        | Equal to     |
| !=       | Not equal to |

\|&#x20;

\| Not equal to |\
\| > | Greater than |\
\| < | Less than |\
\| >= | Greater than or equal to |\
\|  80;

````

**Example 4: Less than**

```sql
SELECT * FROM Students
WHERE Marks < 80;
````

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

## **Step 12: UPDATE – 6 Examples**

Used to modify existing records.

**Example 1: Update Ravi's marks**

```
UPDATE Students
SET Marks = 95
WHERE ID = 1;
```

**Example 2: Update Priya's city**

```
UPDATE Students
SET City = 'Delhi'
WHERE ID = 2;
```

**Example 3: Update Arun's age**

```
UPDATE Students
SET Age = 20
WHERE ID = 3;
```

**Example 4: Add 5 marks to all students**

```
UPDATE Students
SET Marks = Marks + 5;
```

**Example 5: Update marks of Chennai students**

```
UPDATE Students
SET Marks = 100
WHERE City = 'Chennai';
```

**Example 6: Update age and city together**

```
UPDATE Students
SET Age = 22, City = 'Mumbai'
WHERE ID = 5;
```

To verify changes:

```
SELECT * FROM Students;
```

*Note: Run UPDATE examples one at a time and reset the table before testing the next example if you want to retain the original values.*

## **Step 13: DELETE – 6 Examples**

Used to remove records from a table.

**Example 1: Delete student with ID 1**

```
DELETE FROM Students
WHERE ID = 1;
```

**Example 2: Delete students from Chennai**

```
DELETE FROM Students
WHERE City = 'Chennai';
```

**Example 3: Delete students with marks below 40**

```
DELETE FROM Students
WHERE Marks < 40;
```

**Example 4: Delete students aged 19**

```
DELETE FROM Students
WHERE Age = 19;
```

**Example 5: Delete students with marks equal to zero**

```
DELETE FROM Students
WHERE Marks = 0;
```

**Example 6: Delete all records**

````
DELETE FROM Students;
```DIL0 `DELETE FROM Students;` removes every record but keeps the table structure.

*Note: Run these examples separately, restoring the original data before testing each one.*

## Step 14: ALTER TABLE – 6 Examples

Used to modify the structure of an existing table.

**Example 1: Add Phone column**

```sql
ALTER TABLE Students
ADD COLUMN Phone TEXT;
````

**Example 2: Add Email column**

```
ALTER TABLE Students
ADD COLUMN Email TEXT;
```

**Example 3: Add Gender column**

```
ALTER TABLE Students
ADD COLUMN Gender TEXT;
```

**Example 4: Rename the table**

```
ALTER TABLE Students
RENAME TO Student_Details;
```

**Example 5: Rename the Name column**

```
ALTER TABLE Students
RENAME COLUMN Name TO Student_Name;
```

**Example 6: Delete the City column**

```
ALTER TABLE Students
DROP COLUMN City;
```

*Note: These are alternative examples. Run each on a fresh copy of the original table because some commands change its name or structure.*

## **Step 15: DROP TABLE**

Used to delete the entire table, including its data and structure.

**Example 1:**

```
DROP TABLE Students;
```

**Example 2:**

```
DROP TABLE IF EXISTS Students;
```

For the remaining examples, you can use other tables if they exist:

```
DROP TABLE Employees;
```

```
DROP TABLE Courses;
```

```
DROP TABLE Books;
```

```
DROP TABLE Products;
```

```
DROP TABLE Departments;
```

Good question! **TRUNCATE** is also a SQL command used to remove all records from a table while keeping the table structure.

## **TRUNCATE TABLE**

**Syntax:**

```
TRUNCATE TABLE table_name;
```

**Example:**

```
TRUNCATE TABLE Students;
```

### **What happens?**

Suppose the Students table contains:

| ID | Name  | Age | City      | Marks |
| -- | ----- | --- | --------- | ----- |
| 1  | Ravi  | 20  | Chennai   | 85    |
| 2  | Priya | 21  | Hyderabad | 90    |
| 3  | Arun  | 19  | Bangalore | 75    |

After executing TRUNCATE, all records are removed.

The table structure remains:

| ID | Name | Age | City | Marks |
| -- | ---- | --- | ---- | ----- |
|    |      |     |      |       |

## **DELETE vs TRUNCATE vs DROP**

| DELETE                          | TRUNCATE                   | DROP                       |
| ------------------------------- | -------------------------- | -------------------------- |
| Deletes selected or all records | Deletes all records        | Deletes entire table       |
| Supports WHERE                  | Does not support WHERE     | Does not support WHERE     |
| Table structure remains         | Table structure remains    | Table structure is removed |
| SQL command: DML                | Commonly classified as DDL | DDL                        |

## **Important: SQLite Online Compiler**

SQLite limitation

SQLite does **not support the&#x20;**`TRUNCATE TABLE`**&#x20;command**.

To achieve the same result in SQLite, use:

```
DELETE FROM Students;
```

This removes all records but keeps the table structure.

## **Difference between DDL and DML**

**DDL (Data Definition Language)** and **DML (Data Manipulation Language)** are categories of SQL commands.

DDLschema

CREATEALTERDROP

DMLrows

INSERTUPDATEDELETE

`ALTER TABLE scores ADD COLUMN passed BOOLEAN;`

Beforescores

id

INT

name

TEXT

score

INT

1Ava64

2Leo83

3Noor58

Afterscores

id

INT

name

TEXT

score

INT

passed

BOOLEAN

1Ava64NULL

2Leo83NULL

3Noor58NULL

DDL: Adds a column to the schema; every existing row gains that field

CREATE TABLEALTER TABLE ADD COLUMNDROP TABLEINSERTUPDATEDELETE

Give feedback

| DDL                                              | DML                                              |
| ------------------------------------------------ | ------------------------------------------------ |
| Data Definition Language                         | Data Manipulation Language                       |
| Used to create or modify the database structure. | Used to insert, modify, or delete table records. |
| Works mainly with tables and their structure.    | Works mainly with the data inside tables.        |
| Changes the table structure.                     | Changes the records stored in a table.           |
| Examples: `CREATE`, `ALTER`, `DROP`, `TRUNCATE`  | Examples: `INSERT`, `UPDATE`, `DELETE`           |

### **1. DDL Examples**

**CREATE** – Creates a new table.

```
CREATE TABLE Students (
    ID INTEGER,
    Name TEXT,
    Marks INTEGER
);
```

**ALTER** – Adds a new column.

```
ALTER TABLE Students ADD COLUMN Age INTEGER;
```

**DROP** – Deletes the entire table, including its structure.

```
DROP TABLE Students;
```

### **2. DML Examples**

**INSERT** – Adds records into a table.

```
INSERT INTO Students VALUES (1, 'Ravi', 85, 20);
```

**UPDATE** – Modifies existing records.

```
UPDATE Students
SET Marks = 90
WHERE ID = 1;
```

**DELETE** – Deletes records from a table.

```
DELETE FROM Students
WHERE ID = 1;
```

### **Important note for SQLite Online Compiler**

SQLite supports `CREATE`, `ALTER`, and `DROP`, but it does **not** support the `TRUNCATE` command. To remove all records while keeping the table structure, use:

```
DELETE FROM Students;
```



- **DDL = Structure of the table**
- **DML = Data inside the table**
