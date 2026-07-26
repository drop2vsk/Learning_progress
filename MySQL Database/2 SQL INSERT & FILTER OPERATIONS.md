 

# 2. SQL INSERT & FILTER OPERATIONS

This section covers:

- Viewing all records

- Inserting employee data (full and partial inserts)

- Selecting specific columns

- Using column aliases

- Filtering records using `WHERE` clause

- Comparison operators (`=`, `!=`, `>`, `<`, `>=`)

- Range filtering using `BETWEEN`

- Date-based filtering

- Handling `NULL` values

---

# 1. View All Records

```sql
SELECT * FROM store_employees;
```

### Explanation

- Displays all rows and columns from the `store_employees` table.

- means "select everything".

---

# 2. Insert Multiple Employee Records

```sql
INSERT INTO store_employees
VALUES
(101, 'Arun Kumar', '2023-01-15', '9876543210', 'arun@gmail.com', 35000.00),
(102, 'Priya Sharma', '2022-11-20', '9123456780', 'priya@gmail.com', 42000.50),
(103, 'Rahul Verma', '2024-03-10', '9988776655', 'rahul@gmail.com', 38000.75),
(104, 'Sneha Reddy', '2021-07-05', '9090909090', 'sneha@gmail.com', 50000.00),
(105, 'Karthik M', '2023-09-18', '9871234567', 'karthik@gmail.com', 45000.25);
```

### Explanation

- Inserts multiple rows in a single query.

- Values must match the table column order exactly.

- Efficient way to add bulk data.

---

# 3. Insert Partial Record (Selected Columns)

```sql
INSERT INTO store_employees
(emp_id, emp_name, DOJ, salary)
VALUES
(106, 'Siva', '2022-05-05', 35000.00);
```

### Explanation

- Only selected columns are provided.

- Missing columns automatically become `NULL`.

---

# 4. Insert Partial Records with More Columns

```sql
INSERT INTO store_employees
(emp_id, emp_name, DOJ, ph_number, emp_email)
VALUES
(107, 'Ram', '2025-11-22', 7541246928, "ram@gmail"),
(108, 'Krishna', '2023-10-03', 7565792928, "Krishna@gmail");
```

### Explanation

- Inserts selected fields only.

- Salary is not provided → becomes `NULL`.

- Multiple rows inserted at once.

### Observation

- Email format should ideally be corrected (validation issue).

---

# 5. Select Specific Columns

```sql
SELECT emp_id, emp_name, salary
FROM store_employees;
```

### Explanation

- Displays only selected columns.

- Reduces unnecessary data output.

---

# 6. Column Alias Usage

```sql
SELECT emp_id, emp_name AS Name, salary
FROM store_employees;
```

### Explanation

- `AS` renames column in output temporarily.

- `emp_name` will appear as `Name`.

---

# 7. Find Employee by ID

```sql
SELECT *
FROM store_employees
WHERE emp_id = 104;
```

### Explanation

- Filters record with exact employee ID.

---

# 8. Exclude Specific Employee

```sql
SELECT *
FROM store_employees
WHERE emp_id != 104;
```

### Explanation

- `!=` means "not equal to".

- Excludes employee with ID 104.

---

# 9. Find Employee by Name

```sql
SELECT *
FROM store_employees
WHERE emp_name = "Siva";
```

### Explanation

- Fetches records matching employee name exactly.

---

# 10. Salary Greater Than Condition

```sql
SELECT *
FROM store_employees
WHERE salary > 35000;
```

### Explanation

- Returns employees earning more than 35000.

---

# 11. Salary Greater Than or Equal

```sql
SELECT *
FROM store_employees
WHERE salary >= 35000;
```

### Explanation

- Includes employees earning 35000 or more.

---

# 12. Salary Range Using BETWEEN

```sql
SELECT *
FROM store_employees
WHERE salary BETWEEN 36000 AND 43000;
```

### Explanation

- Filters salaries within a range.

- Equivalent to:

```sql
salary >= 36000 AND salary <= 43000
```

---

# 13. Employees Joined After a Date

```sql
SELECT *
FROM store_employees
WHERE DOJ >= "2022-01-01";
```

### Explanation

- Retrieves employees who joined on or after 2022-01-01.

---

# 14. Employees Joined Before a Date

```sql
SELECT *
FROM store_employees
WHERE DOJ < "2022-01-01";
```

### Explanation

- Fetches employees who joined before 2022.

---

# 15. Future Joining Dates

```sql
SELECT *
FROM store_employees
WHERE DOJ > current_date;
```

### Explanation

- Finds employees with future joining dates.

- `CURRENT_DATE` returns today's system date.

---

# 16. Find NULL Values (Phone Number Missing)

```sql
SELECT *
FROM store_employees
WHERE ph_number IS NULL;
```

### Explanation

- Finds records where phone number is not provided.

- `NULL` cannot be checked using `=`.

---

# 17. Find Non-NULL Salaries

```sql
SELECT *
FROM store_employees
WHERE salary IS NOT NULL;
```

### Explanation

- Returns employees who have salary assigned.

---

# Common SQL Operators Used

|Operator|Meaning|
|---|---|
|`=`|Equal to|
|`!=`|Not equal to|
|`>`|Greater than|
|`<`|Less than|
|`>=`|Greater than or equal|
|`<=`|Less than or equal|
|`BETWEEN`|Range condition|
|`IS NULL`|Missing value|
|`IS NOT NULL`|Existing value|

---

# INSERT vs SELECT vs WHERE

|Command|Purpose|
|---|---|
|`INSERT`|Add new records|
|`SELECT`|Retrieve data|
|`WHERE`|Filter records|

---

# Quick Revision Summary

```
SELECT → Fetch data
INSERT → Add new rows
WHERE → Filter conditions
AS → Rename column
BETWEEN → Range filter
IS NULL → Missing value check
CURRENT_DATE → Today's date
```