# **Introduction to DBMS and RDBMS**

## **1. What is Data?**

**Data** is a collection of raw facts and information that can be processed to get meaningful results.

Examples:

- Student name: Ravi
- Age: 20
- Marks: 85
- City: Chennai

These individual details are called data.

## **2. What is a Database?**

A **database** is an organized collection of data that is stored electronically so that we can easily access, manage, update, and retrieve it.

**Example:** A college database stores information about students, teachers, courses, marks, and attendance.

[SQL Fundamentals. In today’s data-driven world, almost… | by Tilak Mudgal | Medium](https://images.openai.com/static-rsc-4/XSnqVmm0D4DRe1qIB0Ti67ubbQGAyqikq-1lMFUvuBPkVoAW-exiFq0l6yXV8neV746sEroypXvyIR_JfV3A-HB_L7uQyshRvYmxw6gnD6dYibp5ElnbqRMGY4cmcNPM6SXdcOeeoThDMqBqpUF9LIclHEwX0-7HDuS8iMfwiJU?purpose=inline)

[medium.com](https://medium.com/%40tilak559/mastering-the-fundamentals-of-sql-4833947fa09d?utm_source=chatgpt.com)

## **3. What is DBMS?**

**DBMS stands for Database Management System.**

A DBMS is software that helps users create, store, manage, update, and retrieve data from a database.

In simple words, DBMS acts as an interface between the user and the database.

**Examples of DBMS:**

- MySQL
- Oracle
- Microsoft Access
- SQLite
- Microsoft SQL Server

### **Why do we use DBMS?**

1. To store large amounts of data.
2. To retrieve data easily.
3. To update and delete data.
4. To avoid unnecessary data duplication.
5. To provide data security.
6. To maintain data consistency.
7. To take backups and recover data.

### **Real-time examples of DBMS**

| Application         | Data stored                   |
| ------------------- | ----------------------------- |
| College Management  | Students, marks, attendance   |
| Banking System      | Account details, transactions |
| Railway Reservation | Passenger and ticket details  |
| Hospital Management | Patient and doctor details    |
| Online Shopping     | Products, customers, orders   |

## **4. What is RDBMS?**

**RDBMS stands for Relational Database Management System.**

RDBMS is a type of DBMS that stores data in the form of tables consisting of rows and columns.

In RDBMS, tables can be connected to each other using relationships.

**Examples of RDBMS:**

- MySQL
- Oracle Database
- PostgreSQL
- SQLite
- Microsoft SQL Server

### **Example of an RDBMS**

Suppose we have a college database with two tables.

**Students Table**

| Student_ID | Name  | Age |
| ---------- | ----- | --- |
| 1          | Ravi  | 20  |
| 2          | Priya | 21  |
| 3          | Arun  | 19  |

**Courses Table**

| Course_ID | Student_ID | Course_Name |
| --------- | ---------- | ----------- |
| 101       | 1          | Java        |
| 102       | 2          | Python      |
| 103       | 3          | SQL         |

Here, `Student_ID` connects the two tables.

This connection is called a **relationship**.

[What is the proper data model for Power BI? | by Yannawut Kimnaruk | Medium](https://images.openai.com/static-rsc-4/XGUlp0uuSOauek38yXy-2H0dnRm-U7DeqL3tcsDAZ4kZ6Y-loZE-EfJtrW9SPNq1lxcZ6zRiWzNFfx_RUXiUNTHW4olXemwhb-XqjO4HLng8HwTUlXZrz_fUP2tz34tJZoM-F7kG85dGMUO6fWZcUk9pcLZH1uSSRl2tNt63vT8?purpose=inline)

[yannawut.medium.com](https://yannawut.medium.com/what-is-the-proper-data-model-for-power-bi-79641b328941?utm_source=chatgpt.com)

## **5. Basic Database Terminology**

Let's understand some important terms using a Students table.

| ID | Name  | Age | City      |
| -- | ----- | --- | --------- |
| 1  | Ravi  | 20  | Chennai   |
| 2  | Priya | 21  | Hyderabad |
| 3  | Arun  | 19  | Bangalore |

**1. Table**

A table is a collection of related data arranged in rows and columns.

Example: `Students`

**2. Row (Record)**

A row represents one complete record in a table.

Example: `1, Ravi, 20, Chennai`

**3. Column (Field)**

A column represents a particular type of information.

Example: `Name`, `Age`, `City`

**4. Primary Key**

A primary key is a column that uniquely identifies each row in a table.

Example: `ID`

- Each student must have a unique ID.
- A primary key cannot contain duplicate values.
- A primary key cannot contain NULL values.

**5. Foreign Key**

A foreign key is a column in one table that refers to the primary key of another table.

It is used to establish relationships between tables.

**6. NULL**

NULL represents a missing or unknown value. It is different from zero or an empty string.

## **6. Difference Between DBMS and RDBMS**

| DBMS                                       | RDBMS                                 |
| ------------------------------------------ | ------------------------------------- |
| Database Management System                 | Relational Database Management System |
| Stores and manages data                    | Stores data in related tables         |
| May use different storage structures       | Uses tables with rows and columns     |
| Relationships are not essential            | Supports relationships between tables |
| May have less structured data organization | Uses structured relational data       |
| Example: Microsoft Access                  | Example: MySQL, Oracle, SQLite        |

**Important:** RDBMS is a type of DBMS. Every RDBMS is a DBMS, but not every DBMS is an RDBMS.
# **Database Concepts with Examples**

A database is an organized collection of data. To work with databases effectively, we need to understand some basic concepts such as tables, rows, columns, keys, constraints, and relationships.

Let's understand everything using a simple **College Database** example.

## **1. Database**

A database is a collection of related tables that store information in an organized way.

**Example:** A college database may contain:

- Students
- Teachers
- Courses
- Marks
- Attendance

## **2. Table**

A table is a collection of related data arranged in rows and columns.

Example: `Students` table.

| Student_ID | Name  | Age | City      |
| ---------- | ----- | --- | --------- |
| 101        | Ravi  | 20  | Chennai   |
| 102        | Priya | 21  | Hyderabad |
| 103        | Arun  | 19  | Bangalore |

Here, `Students` is the table name.

## **3. Row (Record)**

A row represents one complete record in a table.

Example:

| Student_ID | Name | Age | City    |
| ---------- | ---- | --- | ------- |
| 101        | Ravi | 20  | Chennai |

This entire row represents one student's information.

## **4. Column (Field)**

A column represents a particular type of information stored in a table.

In our Students table, the columns are:

- Student_ID
- Name
- Age
- City

For example, the `Name` column stores student names.

["Understanding Databases: A Beginner's Guide" | Anshul E. posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/Q27GR15o_f4edvbDB36ZRD4-cIUa5AZvhizQ3jt3F86FK3_5LxxGas-4jq5o_p7VVMt8LmYUjRP9m2iiUXPtUkL6ZFF_n1neZO-xyRyDOGfMR_m0DpQd8Q3zibfSAacK1c6lpzWeZoRKegFmrgntcXI5RkhJbHN7o4RcZiR0hYA?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/anshul-egbert-dass_2-understanding-databases-tables-rows-activity-7365331811691847681-jSqQ?utm_source=chatgpt.com)

## **5. Primary Key**

A Primary Key is a column (or combination of columns) that uniquely identifies each record in a table.

Example:

| Student_ID (PK) | Name  | Age |
| --------------- | ----- | --- |
| 101             | Ravi  | 20  |
| 102             | Priya | 21  |
| 103             | Arun  | 19  |

Here, `Student_ID` is the Primary Key.

**Rules:**

- It must contain unique values.
- It cannot contain NULL values.
- A table has only one Primary Key constraint, but it can consist of multiple columns (composite primary key).

## **6. Foreign Key**

A Foreign Key is a column in one table that refers to a Primary Key or suitable UNIQUE key in another table.

Example:

**Students Table**

| Student_ID (PK) | Name  |
| --------------- | ----- |
| 101             | Ravi  |
| 102             | Priya |
| 103             | Arun  |

**Marks Table**

| Mark_ID (PK) | Student_ID (FK) | Subject | Marks |
| ------------ | --------------- | ------- | ----- |
| 1            | 101             | Java    | 85    |
| 2            | 101             | Python  | 90    |
| 3            | 102             | Java    | 80    |
| 4            | 103             | SQL     | 95    |

Here:

- `Student_ID` is the Primary Key in Students.
- `Student_ID` is the Foreign Key in Marks.
- The Foreign Key connects the two tables.

[Database Management Week 2. Entity-Relationship (ER) Modeling | by Ayoade Akintayo (PhD) | Medium](https://images.openai.com/static-rsc-4/Czh8fE_E1PX0kgUqIIP8N1G8yHXffTn0v4XN4GGIv1Q-PagLAg9pYlbpKo9ztruakFK0txTzxFksd0hVJlnwTaUe3ljGvmNXaCLD_AcptsATTfiY7UBvW0iz2LkxBjJthZaIgYsT421QBcwrazzx0gSpdx9Te82H0FpAqErH2Wk?purpose=inline)

[medium.com](https://medium.com/%40ayoadeakin234/database-management-week-2-6119e11ed904?utm_source=chatgpt.com)

## **7. Relationships**

A relationship describes how two tables are connected.

There are three main types of relationships.

### **A. One-to-One (1:1)**

One record in the first table is connected to one record in the second table.

Example: Person and Passport.

| Person_ID | Person_Name |
| --------- | ----------- |
| 1         | Ravi        |
| 2         | Priya       |

| Passport_ID | Person_ID (FK) |
| ----------- | -------------- |
| 501         | 1              |
| 502         | 2              |

One person has one passport in this example.

### **B. One-to-Many (1:N)**

One record in the first table can be connected to multiple records in the second table.

Example: Students and Marks.

| Student_ID | Name  |
| ---------- | ----- |
| 101        | Ravi  |
| 102        | Priya |

| Mark_ID | Student_ID (FK) | Subject |
| ------- | --------------- | ------- |
| 1       | 101             | Java    |
| 2       | 101             | Python  |
| 3       | 101             | SQL     |
| 4       | 102             | Java    |

One student can have multiple marks records.

### **C. Many-to-Many (M:N)**

Many records in one table can be connected to many records in another table.

Example: Students and Courses.

- One student can enroll in multiple courses.
- One course can have multiple students.

We use an intermediate table called `Student_Courses` to establish this relationship.

[Relações muitos-para-muitos: Um guia para o design de bancos de dados | DataCamp](https://images.openai.com/static-rsc-4/8nuUDM_2M9HeSxsswKo0NparKIZLtbDlmGSq7mMzQsDrEjL1cL5eIx7mc6UWYee0rxQv4qCcgl1XNuT8UPDYor6WQxmWhRdNiw0gIyzdU4pSYHm43BqvJFzYk3ZAvCuxxBElyUHm7MVQW3HRKR7x7wlfnOefCsFOAvmBtGUQdHs?purpose=inline)

[datacamp.com](https://www.datacamp.com/pt/blog/many-to-many-relationship?utm_source=chatgpt.com)

## **8. Constraints**

Constraints are rules applied to table columns to maintain the accuracy and reliability of data.

Important SQL constraints:

| Constraint  | Purpose                         |
| ----------- | ------------------------------- |
| PRIMARY KEY | Uniquely identifies each record |
| FOREIGN KEY | Connects related tables         |
| NOT NULL    | Does not allow NULL values      |
| UNIQUE      | Does not allow duplicate values |
| CHECK       | Checks a specified condition    |
| DEFAULT     | Assigns a default value         |

### **Example using SQLite**

```
CREATE TABLE Students (
    Student_ID INTEGER PRIMARY KEY,
    Name TEXT NOT NULL,
    Age INTEGER CHECK(Age >= 18),
    Email TEXT UNIQUE,
    City TEXT DEFAULT 'Chennai'
);
```

Explanation:

- `Student_ID INTEGER PRIMARY KEY`: Every student gets a unique ID.
- `Name TEXT NOT NULL`: Name cannot be NULL.
- `Age CHECK(Age >= 18)`: Age must be at least 18.
- `Email UNIQUE`: Duplicate email addresses are not allowed.
- `City DEFAULT 'Chennai'`: If city is not provided, Chennai is assigned.

## **9. NULL Values**

NULL represents a missing or unknown value.

Example:

| Student_ID | Name  | Phone      |
| ---------- | ----- | ---------- |
| 101        | Ravi  | 9876543210 |
| 102        | Priya | NULL       |
| 103        | Arun  | 9123456780 |

Priya's phone number is not available.

**Important:** NULL is not the same as zero or an empty string.

To check NULL values in SQL:

```
SELECT *
FROM Students
WHERE Phone IS NULL;
```

## **10. Schema**

A schema is the structure or design of a database.

It defines:

- Table names
- Column names
- Data types
- Primary keys
- Foreign keys
- Constraints

For example, the structure of the Students table is its table schema.

## **11. SQL Commands**

SQL commands are used to communicate with and manage relational databases.

There are five commonly taught categories:

| Category | Full Form                    | Purpose                     | Examples               |
| -------- | ---------------------------- | --------------------------- | ---------------------- |
| DDL      | Data Definition Language     | Defines database structures | CREATE, ALTER, DROP    |
| DML      | Data Manipulation Language   | Modifies table data         | INSERT, UPDATE, DELETE |
| DQL      | Data Query Language          | Retrieves data              | SELECT                 |
| DCL      | Data Control Language        | Controls permissions        | GRANT, REVOKE          |
| TCL      | Transaction Control Language | Manages transactions        | COMMIT, ROLLBACK       |

*Note: SQLite supports many common SQL commands, but commands such as GRANT and REVOKE are not supported in the same way as server-based databases.*

## **12. Practical Example – SQLite Online Compiler**

Let's create a simple Students table and execute SQL commands.

**Step 1: Create a table**

```
CREATE TABLE Students (
    Student_ID INTEGER PRIMARY KEY,
    Name TEXT NOT NULL,
    Age INTEGER,
    City TEXT
);
```

**Step 2: Insert records**

```
INSERT INTO Students VALUES
(101, 'Ravi', 20, 'Chennai'),
(102, 'Priya', 21, 'Hyderabad'),
(103, 'Arun', 19, 'Bangalore');
```

**Step 3: Display records**

```
SELECT * FROM Students;
```

**Output:**

| Student_ID | Name  | Age | City      |
| ---------- | ----- | --- | --------- |
| 101        | Ravi  | 20  | Chennai   |
| 102        | Priya | 21  | Hyderabad |
| 103        | Arun  | 19  | Bangalore |

