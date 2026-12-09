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

