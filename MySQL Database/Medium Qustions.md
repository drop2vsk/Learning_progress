# SQL Interview Notes - Second Highest Salary Questions

## Table Used

```sql
Employee

+--------+---------+------------+--------+
| emp_id | name    | department | salary |
+--------+---------+------------+--------+
| 1      | Alice   | HR         | 70000  |
| 2      | Bob     | IT         | 90000  |
| 3      | Charlie | IT         | 85000  |
| 4      | David   | Sales      | 90000  |
| 5      | Eve     | HR         | 75000  |
| 6      | Frank   | Sales      | 85000  |
| 7      | Grace   | IT         | 90000  |
| 8      | Henry   | HR         | 80000  |
+--------+---------+------------+--------+
```

---

# Question 1

## Find the Second Highest Distinct Salary

### Expected Output

```text
85000
```

---

## Approach 1 - DENSE_RANK() (Recommended)

```sql
SELECT DISTINCT salary
FROM (
    SELECT salary,
           DENSE_RANK() OVER (ORDER BY salary DESC) rnk
    FROM employee
) t
WHERE rnk = 2;
```

### Why DENSE_RANK?

Suppose salaries are

```
90000
90000
85000
85000
75000
```

Ranking becomes

```
Salary  Rank
90000     1
90000     1
85000     2
85000     2
75000     3
```

Exactly what we want.

---

## Approach 2 - MAX()

```sql
SELECT MAX(salary)
FROM employee
WHERE salary < (
    SELECT MAX(salary)
    FROM employee
);
```

Simple, readable, interview favorite.

---

## Approach 3 - LIMIT / OFFSET (MySQL/PostgreSQL)

```sql
SELECT DISTINCT salary
FROM employee
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

### Understanding OFFSET

```
Rows after sorting

1 -> 90000
2 -> 85000
3 -> 75000
4 -> 70000
```

```
OFFSET 0 -> starts at row 1
OFFSET 1 -> starts at row 2
OFFSET 2 -> starts at row 3
```

```
LIMIT 1 OFFSET 1
```

means

```
Skip first row
Return next one
```

Result

```
85000
```

---

# Question 2

## Find the Second Highest Salary in Every Department

Expected Output

```
Department   Name      Salary

HR           Eve       75000
IT           Charlie   85000
Sales        Frank     85000
```

---

# Approach 1 - DENSE_RANK() (Best Solution)

```sql
SELECT department,
       name,
       salary
FROM (
    SELECT department,
           name,
           salary,
           DENSE_RANK() OVER(
               PARTITION BY department
               ORDER BY salary DESC
           ) rnk
    FROM employee
) t
WHERE rnk = 2;
```

---

## Why PARTITION BY?

Without PARTITION

```
All employees are ranked together.
```

With PARTITION

```
HR ranked separately
IT ranked separately
Sales ranked separately
```

Example

```
HR

80000 -> Rank 1
75000 -> Rank 2
70000 -> Rank 3
```

```
IT

90000 -> Rank 1
90000 -> Rank 1
85000 -> Rank 2
```

---

# Without Window Functions

## Approach 1 - MAX()

```sql
SELECT e1.department,
       e1.name,
       e1.salary
FROM employee e1
WHERE e1.salary = (
    SELECT MAX(e2.salary)
    FROM employee e2
    WHERE e2.department = e1.department
      AND e2.salary < (
          SELECT MAX(e3.salary)
          FROM employee e3
          WHERE e3.department = e1.department
      )
);
```

---

## Approach 2 - COUNT(DISTINCT)

```sql
SELECT e1.department,
       e1.name,
       e1.salary
FROM employee e1
WHERE 1 = (
    SELECT COUNT(DISTINCT e2.salary)
    FROM employee e2
    WHERE e2.department = e1.department
      AND e2.salary > e1.salary
);
```

### Logic

Bob

```
Higher salaries = 0
```

Charlie

```
Higher distinct salaries

90000

Count = 1
```

Therefore

```
Charlie is second highest
```

---

## Approach 3 - Self Join

```sql
SELECT e1.department,
       e1.name,
       e1.salary
FROM employee e1
JOIN employee e2
ON e1.department = e2.department
AND e2.salary > e1.salary
GROUP BY
    e1.department,
    e1.name,
    e1.salary
HAVING COUNT(DISTINCT e2.salary) = 1;
```

---

# Common Interview Confusions

## 1. RANK() vs DENSE_RANK()

Example

```
90000
90000
85000
75000
```

### RANK()

```
90000 -> 1
90000 -> 1
85000 -> 3
75000 -> 4
```

Ranks skip numbers.

---

### DENSE_RANK()

```
90000 -> 1
90000 -> 1
85000 -> 2
75000 -> 3
```

No gaps.

Use DENSE_RANK() for "Nth Highest Salary".

---

## 2. ROW_NUMBER()

```
90000 -> 1
90000 -> 2
85000 -> 3
```

Every row gets a unique number.

Not suitable when duplicates should share the same rank.

---

## 3. PARTITION BY vs GROUP BY

### GROUP BY

Reduces rows.

Example

```sql
SELECT department,
       COUNT(*)
FROM employee
GROUP BY department;
```

Output

```
HR     3
IT     3
Sales  2
```

Individual employee rows are gone.

---

### PARTITION BY

Does NOT reduce rows.

```
Every employee remains.

Window functions work inside each partition.
```

---

## 4. ORDER BY inside OVER()

Wrong

```sql
DENSE_RANK() OVER()
```

Correct

```sql
DENSE_RANK() OVER(
ORDER BY salary DESC
)
```

---

## 5. Common Mistake

Wrong

```sql
PARTITION BY salary
```

Every salary becomes its own partition.

All rows get Rank = 1.

Correct

```sql
PARTITION BY department
```

---

## 6. GROUP BY After Window Function?

Wrong

```sql
...
WHERE rnk = 2
GROUP BY department;
```

Unless using aggregates, GROUP BY is unnecessary.

---

## 7. LIMIT vs OFFSET

```
LIMIT n
```

Return n rows.

```
OFFSET m
```

Skip m rows.

Example

```
LIMIT 3 OFFSET 5
```

Means

```
Skip first 5 rows.

Return rows 6,7,8.
```

---

# Which Solution Should You Use?

|Situation|Recommended|
|---|---|
|Modern SQL|DENSE_RANK()|
|Older Databases|MAX()|
|MySQL/PostgreSQL|LIMIT + OFFSET|
|No Window Functions Allowed|COUNT(DISTINCT) or MAX()|
|Need All Employees Sharing Rank|DENSE_RANK()|

---

# Interview Tips

- Read the question carefully. Look for words like **distinct**, **top N**, or **all employees**.
    
- Use `DENSE_RANK()` when duplicates should share the same rank.
    
- Use `ROW_NUMBER()` only when every row must have a unique sequence.
    
- Remember that `GROUP BY` reduces rows, while `PARTITION BY` keeps all rows and works with window functions.
    
- Explain your reasoning before writing the SQL. Interviewers often value the thought process as much as the final query.



### **LeetCode Style SQL Question**

#### **185. Second Highest Order Amount Per Customer (Without Window Functions)**

**Table: Orders**

|Column Name|Type|
|---|---|
|order_id|int|
|customer_id|int|
|order_date|date|
|amount|int|

`order_id` is the primary key for this table.

Each row represents an order placed by a customer.

---

### **Write a query to find the second highest distinct order amount for each customer.**

Return the result table in any order.

Customers with fewer than **two distinct order amounts** should not appear in the result.

---

### **Example 1**

#### **Input**

**Orders**

|order_id|customer_id|order_date|amount|
|---|---|---|---|
|1|101|2025-01-10|500|
|2|102|2025-01-15|300|
|3|101|2025-02-01|700|
|4|103|2025-02-10|200|
|5|102|2025-02-15|450|
|6|101|2025-03-05|600|

#### **Output**

|customer_id|second_highest_amount|
|---|---|
|101|600|
|102|300|

---

### **Example 2**

#### **Input**

**Orders**

|order_id|customer_id|order_date|amount|
|---|---|---|---|
|1|101|2025-01-10|700|
|2|101|2025-01-15|700|
|3|101|2025-02-01|600|
|4|102|2025-02-10|500|

#### **Output**

|customer_id|second_highest_amount|
|---|---|
|101|600|

#### **Explanation**

- Customer **101** has distinct order amounts `{700, 600}`. The second highest distinct amount is **600**.
- Customer **102** has only one distinct order amount, so they are excluded.

---

**Follow-up:** Can you solve this problem:

1. Without using window functions?
2. Using `DENSE_RANK()`?