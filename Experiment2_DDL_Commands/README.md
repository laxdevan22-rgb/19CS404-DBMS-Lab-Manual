# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
<img width="1270" height="304" alt="438735601-942d6a0b-7606-402b-8f11-44f10198b37d" src="https://github.com/user-attachments/assets/cc6542e4-a9f7-4370-aaf1-2c413d7f7ac2" />


```sql
CREATE TABLE Bonuses(
BonusID INT PRIMARY KEY,
EmployeeID INT,
BonusAmount REAL CHECK(BonusAmount>0),
BonusDate DATE,
Reason TEXT NOT NULL
);

```

**Output:**
<img width="1289" height="292" alt="438557648-ea63e41a-09d4-4288-b139-43ea519825ed" src="https://github.com/user-attachments/assets/5a6207ba-1a83-49ea-b730-af4aa97e021a" />


**Question 2**
<img width="920" height="199" alt="438734499-560ebfe7-6a54-41b1-a177-84d9a5353047" src="https://github.com/user-attachments/assets/86f34c31-8d43-420c-a7a6-c65a141ebc4b" />


```sql
INSERT INTO Products(ProductID,Name,Category,Price,Stock)
VALUES(101,'Laptop','Electronics',1500,50);
```

**Output:**
<img width="1243" height="174" alt="438562274-c341e460-a000-4de8-8a82-fdd131941394" src="https://github.com/user-attachments/assets/af2dcad1-e0a3-449e-b7ba-ed6e1d39b7b9" />


**Question 3**
<img width="850" height="355" alt="438734798-7078b380-4e06-425d-8f7c-1471402da45d" src="https://github.com/user-attachments/assets/ab7c5a92-bc8e-4919-ad72-6f612e2d1244" />


```sql
CREATE TABLE item(
item_id TEXT PRIMARY KEY,
item_desc TEXT NOT NULL,
rate INT NOT NULL,
icom_id TEXT(4),
FOREIGN KEY (icom_id) REFERENCES company(com_id)
ON UPDATE CASCADE
ON DELETE CASCADE
);

```

**Output:**

<img width="1256" height="260" alt="438560200-d9a11b44-58b4-4218-8148-f08af352f7c4" src="https://github.com/user-attachments/assets/b35c4a2a-103a-4ea4-a097-91c49b890a07" />


**Question 4**
<img width="1152" height="250" alt="438734363-d901433e-5f0c-4ef6-ba8f-37000fd2dde5" src="https://github.com/user-attachments/assets/5a5f278e-ab3a-45a1-8d64-ae005176873b" />


```sql
CREATE TABLE ProjectAssignments(
AssignmentID INT PRIMARY KEY,
EmployeeID INT,
ProjectID INT,
AssignmentDate DATE NOT NULL,
FOREIGN KEY (EmployeeID) REFERENCES Employees(EmployeeID),
FOREIGN KEY (ProjectID) REFERENCES Projects(ProjectID)
);
```

**Output:**

<img width="1246" height="211" alt="438731569-7dc2bdd2-ad69-4dbe-9114-0626ef3c0db1" src="https://github.com/user-attachments/assets/7e7b76c2-f815-4d97-9ba4-ca89ce798eb6" />


**Question 5**
<img width="796" height="266" alt="438732109-52b89195-caf0-4ae9-a86f-68b5c64e1e4c" src="https://github.com/user-attachments/assets/4993b714-e2e4-433e-82ff-13929ae4b2bf" />


```sql
INSERT INTO Books(ISBN,Title,Author,Publisher,YearPublished)
SELECT  ISBN, Title, Author, Publisher, YearPublished
FROM  Out_of_print_books;
```

**Output:**

<img width="1238" height="220" alt="438732313-22d0beef-7ccb-4f8a-8b2c-dc4afea77986" src="https://github.com/user-attachments/assets/1a32ea71-838d-439f-ba8e-32ad1925e8f7" />


**Question 6**
<img width="754" height="313" alt="438732392-52060e56-080f-468c-b8de-a8312006f748" src="https://github.com/user-attachments/assets/61d56abe-9a08-4202-94b9-e24ea30aa89a" />



```sql
CREATE TABLE Events(
EventID INTEGER,
EventName TEXT,
EventDate DATE
);
```

**Output:**
<img width="1245" height="294" alt="438732588-b22c3171-def9-4d72-97fc-140a0daa0dee" src="https://github.com/user-attachments/assets/d0b03328-9207-477d-b14a-c9250433fe97" />


**Question 7**
<img width="1257" height="396" alt="438732783-4ddf8d63-e95b-4542-bead-dee188ba99b1" src="https://github.com/user-attachments/assets/d046361a-9533-4d32-9724-52ef6682e046" />


```sql
INSERT INTO Products(ProductID,Name,Category,Price,Stock)
VALUES(106,'Fitness Tracker','Wearables',NULL,NULL);
INSERT INTO Products(ProductID,Name,Category,Price,Stock)
VALUES(107,'Laptop','Electronics',999.99,50);
INSERT INTO Products(ProductID,Name,Category,Price,Stock)
VALUES(108,'Wireless Earbuds','Accessories',NULL,100);
```

**Output:**

<img width="1244" height="201" alt="438733080-591defed-3658-4976-a479-3704104d7909" src="https://github.com/user-attachments/assets/10fa8da7-8f1b-46ee-aff1-774ee0c10e33" />


**Question 8**

<img width="846" height="467" alt="438733237-db29c91b-9692-462e-ac58-ad7c8a035391" src="https://github.com/user-attachments/assets/07283e29-0758-46fe-b26f-1087e87025db" />

```sql
ALTER TABLE Companies ADD COLUMN designation varchar(50);
ALTER TABLE Companies ADD COLUMN net_salary number;
ALTER TABLE Companies ADD COLUMN dob date;
```

**Output:**

<img width="1247" height="321" alt="438733476-36f6e886-cdbc-40c1-937c-7d2559a0e7b3" src="https://github.com/user-attachments/assets/ab62bd7e-6ad8-442d-a54a-fdff45637836" />

**Question 9**
<img width="1258" height="197" alt="438733604-04c55e88-d808-4cce-9f43-0a4b2daa2943" src="https://github.com/user-attachments/assets/946ce6a8-7e36-4216-a3dd-890fb32dd8fb" />


```sql
CREATE TABLE jobs(
job_id INT,
job_title TEXT DEFAULT '',
min_salary INT DEFAULT 8000,
max_salary INT DEFAULT NULL);
```

**Output:**

<img width="1249" height="252" alt="438733788-4d67b31f-2b95-4c12-add8-b3054eb0448f" src="https://github.com/user-attachments/assets/6402ec43-5c32-4e51-b623-8d59e8cedea1" />


**Question 10**
<img width="1210" height="182" alt="438733891-baedcb9b-7706-43c1-afd3-a0ca26f7c903" src="https://github.com/user-attachments/assets/4768228b-186e-43ec-a80b-f92c4439b75c" />


```sql
ALTER TABLE Student_details ADD COLUMN Email VARCHAR(50);
ALTER TABLE Student_details ADD COLUMN MARKS INT DEFAULT 0;
```

**Output:**

<img width="1246" height="183" alt="438734091-e2dcd365-c733-4639-9d0d-e9db05b3eda1" src="https://github.com/user-attachments/assets/747cec6d-be48-4c28-afc9-eec1c14eee1f" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
