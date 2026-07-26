 # SQL Database & Table Management Notes

## 1. Create a Database

Creates a new database named `store`.

```sql
CREATE DATABASE store;
```

### Explanation

- `CREATE DATABASE` → SQL command used to create a new database.

- `store` → Name of the database.

---

## 2. Use the Database

Selects the `store` database so all upcoming commands work inside it.

```sql
USE store;
```

### Explanation

- `USE` → Switches to the specified database.

- After this command, tables will be created inside `store`.

---

## 3. Show All Databases

Displays all databases available in the SQL server.

```sql
SHOW DATABASES;
```

### Explanation

- `SHOW DATABASES` → Lists every database present in the system.

---

# Table Creation

## 4. Create Table `store_employees`

Creates a table to store employee details.

```sql
CREATE TABLE store_employees (
    emp_id INT,
    emp_name VARCHAR(50),
    salary DECIMAL(7,2),
    DOJ DATE
);
```

### Explanation

|Column Name|Data Type|Description|
|---|---|---|
|`emp_id`|`INT`|Stores employee ID numbers|
|`emp_name`|`VARCHAR(50)`|Stores employee names (max 50 characters)|
|`salary`|`DECIMAL(7,2)`|Stores salary values with 2 decimal places|
|`DOJ`|`DATE`|Stores Date of Joining|

### Understanding Data Types

- `INT` → Integer numbers.

- `VARCHAR(50)` → Variable-length text up to 50 characters.

- `DECIMAL(7,2)` → Total 7 digits with 2 digits after decimal.

- `DATE` → Stores date values in `YYYY-MM-DD` format.

---

# Viewing Table Data

## 5. Display All Records from Table

```sql
SELECT * FROM store_employees;
```

### Explanation

- `SELECT` → Retrieves data from a table.

- → Means “all columns”.

- `FROM store_employees` → Specifies the table name.

---

# Alter Table Operations

## 6. Add Phone Number Column

Adds a new column called `ph_number`.

```sql
ALTER TABLE store_employees
ADD ph_number VARCHAR(10);
```

### Explanation

- `ALTER TABLE` → Used to modify an existing table.

- `ADD` → Adds a new column.

- `VARCHAR(10)` → Allows phone numbers up to 10 characters.

---

## 7. Add Employee Email Column

```sql
ALTER TABLE store_employees
ADD emp_email VARCHAR(50);
```

### Explanation
Adds a column to store employee email addresses.
## 8. Modify Email Column Size

Increases the email column size from 50 to 60 characters.

```sql
ALTER TABLE store_employees
MODIFY COLUMN emp_email VARCHAR(60);
```

### Explanation

- `MODIFY COLUMN` → Changes an existing column definition.

- `VARCHAR(60)` → New maximum size is 60 characters.

---

## 9. Change Column Position

Moves the `salary` column after `emp_email`.

```sql
ALTER TABLE store_employees
MODIFY COLUMN salary DECIMAL(7,2) AFTER emp_email;
```

### Explanation

- `AFTER emp_email` → Places the `salary` column immediately after `emp_email`.

---

# Database Modification

## 10. Set Database to Read/Write Mode

```sql
ALTER DATABASE store READ ONLY = 0;
```

### Explanation

- `READ ONLY = 0` → Makes the database writable.

- `0` means **False** (not read-only).

---

# Delete Database

## 11. Drop Database

Deletes the `store` database permanently.

```sql
DROP DATABASE store;
```

### ⚠ Warning

This command permanently removes:

- Database

- Tables

- Records

- All stored data

Use carefully.

---

# Quick Flow Summary

```
CREATE DATABASE → USE DATABASE → CREATE TABLE
→ VIEW TABLE → ALTER TABLE → MODIFY DATABASE → DROP DATABASE
```

---

# Important Notes

### Difference Between `DELETE`, `DROP`, and `TRUNCATE`

|Command|Purpose|
|---|---|
|`DELETE`|Removes specific rows|
|`TRUNCATE`|Removes all rows but keeps table|
|`DROP`|Removes entire table/database|

---

# Final Structure of `store_employees`

|Column Name|Data Type|
|---|---|
|emp_id|INT|
|emp_name|VARCHAR(50)|
|DOJ|DATE|
|ph_number|VARCHAR(10)|
|emp_email|VARCHAR(60)|
|salary|DECIMAL(7,2)|