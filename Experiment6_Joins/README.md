# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--
<img width="1248" height="803" alt="439084243-4f78d592-4cfe-4f84-be5f-8b406024e4d1" src="https://github.com/user-attachments/assets/7af7731b-89ee-43fe-92cf-6d7287efd8a7" />




sql
```
    SELECT 
    o.ord_no,
    o.purch_amt,
    o.ord_date,
    c.cust_name,
    c.city AS customer_city,
    c.grade,
    s.name AS salesman_name,
    s.city AS salesman_city,
    s.commission
FROM 
    orders o
JOIN 
    customer c ON o.customer_id = c.customer_id
JOIN 
    salesman s ON o.salesman_id = s.salesman_id;
```

**Output:**
<img width="1332" height="603" alt="439084657-75765b55-342f-41d6-9c62-9017959bf514" src="https://github.com/user-attachments/assets/db870e9d-f33e-4756-b670-3b3091d30fc2" />




**Question 2**
<img width="1338" height="769" alt="439084823-d0dfca95-c8e1-4bed-95d9-daab884007ee" src="https://github.com/user-attachments/assets/39249ff0-f8cb-48ac-9abc-4f20cf0572be" />



```sql
   SELECT 
    c.cust_name,
    c.city,
    o.ord_no,
    o.ord_date,
    o.purch_amt AS "Order Amount",
    s.name,
    s.commission
FROM 
    customer c
LEFT JOIN 
    orders o ON c.customer_id = o.customer_id
LEFT JOIN 
    salesman s ON o.salesman_id = s.salesman_id
```

**Output:**
<img width="1352" height="828" alt="439085017-d8e557b2-98bd-42a6-a39e-d8d3ec134bd5" src="https://github.com/user-attachments/assets/08766ccd-f7ff-4091-9c1c-79dcdd101621" />


**Question 3**
<img width="1273" height="594" alt="439085113-bf2bebd0-fe95-40fe-9910-0af7047defed" src="https://github.com/user-attachments/assets/ef1c0db5-5cb6-4341-9285-e2864b0e4591" />



```sql
 SELECT s.*
FROM salesman s
LEFT JOIN customer c ON s.salesman_id = c.salesman_id
WHERE c.cust_name = 'Fabian Johns';
```

**Output:**
<img width="1262" height="367" alt="439085217-dc736dbe-f86b-4b04-a526-6dd88c4a6297" src="https://github.com/user-attachments/assets/45d2ccd0-6148-4f15-a7c1-603168d7b58a" />



**Question 4**


<img width="1127" height="802" alt="439085380-3c0bb25f-28d4-4068-8307-e687eebf5050" src="https://github.com/user-attachments/assets/319ec8b3-c55c-4a3a-b60f-a3f8d29a8f15" />


```sql
 SELECT s.name AS Salesman, c.cust_name, s.city
FROM salesman s
JOIN customer c ON s.city = c.city;

```

**Output:**

<img width="1244" height="626" alt="439085417-3be03473-dcff-45cc-b6d7-3eae42afa542" src="https://github.com/user-attachments/assets/ad1074cd-03fb-4d56-a385-c5f1f10a7f6a" />


**Question 5**

<img width="1301" height="621" alt="439085531-dcc296ab-657f-463d-b122-1d305c1292de" src="https://github.com/user-attachments/assets/af3b50c3-2d36-4673-b13c-2c041f99349b" />


```sql
 SELECT s.name
FROM salesman s
LEFT JOIN customer c ON s.salesman_id = c.salesman_id
WHERE c.city = 'London';


```

**Output:**

<img width="545" height="406" alt="439085580-6d624480-77a9-44c6-aa5b-f285c19f8ed9" src="https://github.com/user-attachments/assets/e2641403-749d-402b-8ba1-ad2cd0df9007" />


**Question 6**
<img width="1300" height="843" alt="439085723-8a43eb8c-2b97-410f-a678-3a69a2cc57d6" src="https://github.com/user-attachments/assets/f992554e-5a0c-4c0e-b4ae-c6262f82c4ad" />

``` sql
SELECT c.cust_name as 'Customer Name', c.city, s.name AS Salesman, s.commission
FROM customer c
JOIN salesman s ON c.salesman_id = s.salesman_id
WHERE s.commission > 0.12;
```

**Output:**

<img width="1226" height="667" alt="439085761-37a567ec-241d-47d3-ac0f-eae2d17f0872" src="https://github.com/user-attachments/assets/439b1de7-78bd-417c-8839-ec84b1b69a4b" />


**Question 7**
<img width="1303" height="847" alt="439086147-6f7ca644-5836-4ac1-b585-c1e16760134d" src="https://github.com/user-attachments/assets/a60c72d2-f900-4e02-b1e0-bcd5a4b00bc9" />


```sql
    SELECT 
    customer.cust_name, 
    customer.city , 
    customer.grade, 
    salesman.name AS Salesman , 
    salesman.city
FROM 
    customer
JOIN 
    salesman ON customer.salesman_id = salesman.salesman_id
WHERE 
    customer.grade < 300
ORDER BY 
    customer.customer_id ASC;

```

**Output:**
<img width="1251" height="596" alt="439086182-a428646b-c0ae-44fa-829a-4bc81998caf9" src="https://github.com/user-attachments/assets/224e8272-3018-4652-829b-b0f03c428c23" />


**Question 8**

<img width="1269" height="693" alt="439086335-e7fb6204-dfb5-4cfa-9ff0-e77543a8ec75" src="https://github.com/user-attachments/assets/5a6a3e23-6163-4e43-95d0-b3dad864b240" />


```sql
    SELECT 
    patients.first_name, 
    patients.last_name
FROM 
    patients
INNER JOIN 
    surgeries ON patients.patient_id = surgeries.patient_id
WHERE 
    surgeries.surgery_date BETWEEN '2024-01-01' AND '2024-01-31';

```

**Output:**
<img width="711" height="338" alt="439086378-feba59f5-d275-4be3-832f-ff3a1ef41d54" src="https://github.com/user-attachments/assets/be345d71-4c26-4ca3-867b-8572f74ff635" />


**Question 9**
<img width="1300" height="762" alt="439086601-5be58ba6-a89a-4bc1-bdb3-1bf7baf10025" src="https://github.com/user-attachments/assets/cc7e267c-3d79-4d0a-9e56-3e6426c2c58a" />


```sql
    SELECT 
    patients.admission_date, 
    surgeries.surgery_date
FROM 
    patients
INNER JOIN 
    surgeries ON patients.patient_id = surgeries.patient_id;


```

**Output:**

<img width="729" height="470" alt="439086652-3e8304fb-3c7c-4eb9-b7c7-59066c54ed7d" src="https://github.com/user-attachments/assets/99171931-006e-47a7-a0b3-0e65d7201fad" />


**Question 10**

<img width="1268" height="664" alt="439087617-6bb57c0d-a0a5-40ac-941d-ceae6c6d01ea" src="https://github.com/user-attachments/assets/61b75841-2c50-46a4-9daf-794d6d5e9389" />


```sql
    SELECT 
    n.*, 
    d.department_name
FROM 
    nurses AS n
INNER JOIN 
    departments AS d ON n.department_id = d.department_id;

```

**Output:**

<img width="1236" height="389" alt="439087663-6148cc1c-8d66-4a17-bc10-6170f6dbf94f" src="https://github.com/user-attachments/assets/987fe9fb-a16c-4896-9b7c-63365cad8e98" />



## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
