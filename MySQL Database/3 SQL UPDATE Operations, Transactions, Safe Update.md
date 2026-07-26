 

# 3.SQL UPDATE Operations, Transactions, Safe Updates & Date-Time Functions

This section covers:

- Updating existing records

- Handling `NULL` values in updates

- Understanding `sql_safe_updates`

- Using `AUTOCOMMIT`

- Using `COMMIT` for permanent save

- Preventing accidental updates

- Working with Date & Time functions

- Creating tables with date/time datatypes

---

# 1. View All Records

```sql
SELECT * FROM store_employees;
```

### Explanation

Displays all rows and columns from the `store_employees` table.

---

# 2. Disable Safe Update Mode

```sql
SET sql_safe_updates = 0;
```

### Explanation

- Turns OFF MySQL safe update mode.

- Required because the table currently does not have a primary key.

### Why?

MySQL safe update mode prevents:

- Updating all rows accidentally

- Deleting records without conditions

---

# 3. Check Safe Update Status

```sql
SHOW VARIABLES LIKE 'sql_safe_updates';
```

### Explanation

Displays whether `sql_safe_updates` is:

- `1` → ON

- `0` → OFF

---

# 4. Update Existing Employee Record

```sql
UPDATE store_employees
SET ph_number = 9647257321,
    emp_email = 'siva@gmail.com'
WHERE emp_id = 106;
```

### Explanation

Updates employee `106` by:

- Adding phone number

- Adding email address

### Important

`UPDATE` modifies existing records.

---

# 5. Update Record with NULL Value

```sql
UPDATE store_employees
SET ph_number = NULL,
    salary = 34587.21
WHERE emp_id = 107;
```

### Explanation

- Sets phone number to `NULL`

- Updates salary value

### Important

`NULL` means:

- No value

- Missing/unknown data

---

# 6. Enable Safe Update Mode Again

```sql
SET sql_safe_updates = 1;
```

### Explanation

Turns safe update mode back ON.

### Benefit

Helps prevent:

- Accidental `UPDATE`

- Accidental `DELETE`

without proper conditions.

---

# 7. Verify Safe Update Status Again

```sql
SHOW VARIABLES LIKE 'sql_safe_updates';
```

### Explanation

Checks whether safe update mode is enabled successfully.

---

# 8. Disable AUTOCOMMIT

```sql
SET autocommit = 0;
```

### Explanation

Turns OFF automatic saving of changes.

### Why?

Allows use of:

- `ROLLBACK`

- `COMMIT`

for better transaction control.

---

# 9. Update Salary Record

```sql
UPDATE store_employees
SET salary = 52000.54
WHERE emp_id = 108;
```

### Explanation

Updates salary for employee `108`.

### Since AUTOCOMMIT is OFF

Changes are temporary until committed.

---

# 10. Save Changes Permanently

```sql
COMMIT;
```

### Explanation

Permanently saves all changes made after transaction started.

### Important

After `COMMIT`:

- Changes cannot be rolled back.

---

# 11. Create Table with Date & Time Datatypes

```sql
CREATE TABLE timestamp (
    doj DATE,
    last_login DATETIME,
    last_view TIME
);
```

### Explanation

Creates a table with different date/time datatypes.

|Datatype|Purpose|
|---|---|
|`DATE`|Stores date only|
|`DATETIME`|Stores date and time|
|`TIME`|Stores time only|

---

# 12. View Timestamp Table

```sql
SELECT * FROM timestamp;
```

### Explanation

Displays all records from the `timestamp` table.

---

# 13. Insert Current Date & Time Values

```sql
INSERT INTO timestamp
VALUES
(CURRENT_DATE(), NOW(), CURRENT_TIME());
```

### Explanation

Inserts current system date and time values automatically.

---

# Date & Time Functions Used

|Function|Purpose|
|---|---|
|`CURRENT_DATE()`|Returns today's date|
|`NOW()`|Returns current date and time|
|`CURRENT_TIME()`|Returns current time|

---

# Safe Update vs AUTOCOMMIT

|Feature|Purpose|
|---|---|
|`sql_safe_updates`|Prevent accidental updates/deletes|
|`autocommit`|Automatically save changes|
|`COMMIT`|Permanently save transaction|
|`ROLLBACK`|Undo uncommitted changes|

---

# Quick Learning Summary

```sql
UPDATE → Modify existing records
SET → Assign new values
NULL → Missing value
sql_safe_updates → Prevent unsafe updates
AUTOCOMMIT → Auto save changes
COMMIT → Permanently save transaction
CURRENT_DATE() → Today's date
NOW() → Current date & time
CURRENT_TIME() → Current time
```