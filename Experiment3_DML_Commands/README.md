# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
How many prescriptions were written for each medication?

Sample tablePrescriptions Table



For example:

Result
Medication     TotalPrescriptions
-------------  ------------------
Ciprofloxacin  1
Doxorubicin    1
Ibuprofen      1
Levothyroxine  1
Lisinopril     1
MMR            1
Pending        1
Prenatal vita  1
Sertraline     1
Topiramate     1

```sql
SELECT Medication, COUNT(*) AS TotalPrescriptions
FROM Prescriptions
GROUP BY Medication;
```

**Output:**

<img width="1920" height="1080" alt="723112688-95e562bd-e487-4849-b356-71a046ffa391" src="https://github.com/user-attachments/assets/93bc165c-ddb8-4373-bcab-1ef3f082645a" />


**Question 2**
What is the most common time slot for appointments for each doctor?

Sample table:Appointments Table



For example:

Result
DoctorID    TimeSlot    TotalAppointments
----------  ----------  -----------------
3           11:00       3
1           09:00       2
9           11:30       2
6           16:00       1
7           09:30       1
8           10:00       1

```sql
-select DoctorID ,substr( AppointmentDateTime ,12,5) as TimeSlot ,count(AppointmentDateTime) as  TotalAppointments from Appointments
group by DoctorID
order by TotalAppointments desc,DoctorID;
```

**Output:**

<img width="1920" height="1080" alt="723115143-8ec6796e-7bb6-42c4-bcf4-d9b9d8d53c23" src="https://github.com/user-attachments/assets/bcae5e01-8eb6-4bfc-9437-8528d61b9fe3" />


**Question 3**
What is the average dosage prescribed for each medication?

Sample tablePrescriptions Table



For example:

Result
Medication     AvgDosage
-------------  ----------
Ciprofloxacin  500.0
Doxorubicin    60.0
Ibuprofen      400.0
Levothyroxine  50.0
Lisinopril     10.0
MMR            0.5
Pending        0.0
Prenatal vita  1.0
Sertraline     50.0
Topiramate     25.0


```sql
select Medication,avg(Dosage) as AvgDosage from prescriptions group by Medication;
```

**Output:**

<img width="1920" height="1080" alt="723116399-4f36bb6c-5fc7-40a8-9926-5a75174e6298" src="https://github.com/user-attachments/assets/4a4b907e-3e44-439d-bb4e-ca5b66f043b4" />


**Question 4**
Write a SQL query to calculate the total number of working hours of all employees

Sample table: employee1


 

For example:

Result
Total working hours
-------------------
111

```sql
SELECT SUM(workhour) AS "Total working hours"
FROM employee1;
```

**Output:**

<img width="1242" height="390" alt="723117090-49ef99e1-4217-4432-8f5c-f229216852d0" src="https://github.com/user-attachments/assets/729646f4-7885-4565-a686-976332f3f7de" />


**Question 5**
Write a SQL query to find the maximum purchase amount.

Sample table: orders

ord_no      purch_amt   ord_date    customer_id  salesman_id

----------  ----------  ----------  -----------  -----------

70001       150.5       2012-10-05  3005         5002

70009       270.65      2012-09-10  3001         5005

70002       65.26       2012-10-05  3002         5001

 

For example:

Result
MAXIMUM
----------
5760.0

```sql
SELECT MAX(purch_amt) AS MAXIMUM
FROM orders;
```

**Output:**

<img width="627" height="317" alt="723119732-84ff9c43-128c-413c-a66a-d20105044216" src="https://github.com/user-attachments/assets/c3ff1381-05e2-4dd6-ba9c-8a6c011a2d87" />


**Question 6**
Write a SQL query to find Who has the highest income among employee living in California?

Table: employee

name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER
For example:

Result
name        max(income)
----------  -----------
Adam        5000000

```sql

SELECT name, max(income)
FROM employee
WHERE city = 'California';
```

**Output:**
<img width="827" height="322" alt="image" src="https://github.com/user-attachments/assets/ac1de7ca-f9fb-4587-9b79-3dab30ca2409" />


**Question 7**

Write a SQL query to calculate total purchase amount of all orders. Return total purchase amount.

Sample table: orders

ord_no      purch_amt   ord_date    customer_id  salesman_id

----------  ----------  ----------  -----------  -----------

70001       150.5       2012-10-05  3005         5002

70009       270.65      2012-09-10  3001         5005

70002       65.26       2012-10-05  3002         5001

For example:

Result
TOTAL
----------
17541.18




```sql
SELECT SUM(purch_amt) AS TOTAL
FROM orders;

```

**Output:**

<img width="740" height="326" alt="723121680-30dec2fb-d63d-426e-b926-60edc7442612" src="https://github.com/user-attachments/assets/b84d454d-a6be-422f-914b-b446a09e6ff7" />

**Question 8**

Write a SQL query to identify the cities (addresses) where the average salary is greater than Rs. 5000, as per the "customer1" table.

Sample table: customer1



For example:

Result
address     AVG(salary)
----------  -----------
Bhopal      8500.0
Indore      10000.0
Mumbai      6500.0
```sql
SELECT address,AVG(salary)
FROM customer1
GROUP BY address
HAVING AVG(salary)>5000;
```

**Output:**

<img width="1217" height="492" alt="723123677-e371d3f0-1f67-4eff-a371-e97774049ac5" src="https://github.com/user-attachments/assets/3a7f79bd-3ab1-4921-9bcb-9975dd8ba172" />


**Question 9**
Write the SQL query that accomplishes the grouping of data by age, calculates the maximum income for each age group, and includes only those age groups where the maximum income is greater than 2,000,000.

Sample table: employee



For example:

Result
age         MAX(income)
----------  -----------
35          5000000


```sql
SELECT age,MAX(income)
FROM employee
GROUP BY age
HAVING MAX(income)>2000000;
```

**Output:**

<img width="1317" height="436" alt="723124334-b8e6f0b1-8b40-44da-818c-73bffc2e38fd" src="https://github.com/user-attachments/assets/fe840709-e28d-4c4a-84ec-5b0f97fcbab1" />

**Question 10**

Write the SQL query that accomplishes the grouping of data by addresses, calculates the sum of salaries for each address, and excludes addresses where the total salary sum is not greater than 2000.

Sample table: customer1



For example:

Result
address     SUM(salary)
----------  -----------
Bhopal      8500
Hyderabad   4500
Indore      10000
Mumbai      6500
```sql
select address,SUM(salary)
from customer1
group by address
having SUM(salary)>2000;
```

**Output:**
<img width="895" height="565" alt="723125212-b3adce71-0b86-4b77-b84f-0418a1da95d4" src="https://github.com/user-attachments/assets/6b735acd-644d-4769-979e-a285d0c4e002" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
