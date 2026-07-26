The `FILTER` clause is used with **aggregate functions** to apply a condition **only to that aggregate**, instead of filtering the entire result set with a `WHERE` clause.

**General syntax:**

```sql
aggregate_function(expression) FILTER (WHERE condition)
```

For example:

```sql
COUNT(*) FILTER (WHERE device_type = 'laptop')
```

means:

> Count only the rows where `device_type = 'laptop'`.

---

# 1. COUNT

Count rows matching different conditions.

```sql
SELECT
    COUNT(*) FILTER (WHERE device_type = 'laptop') AS laptop_views,
    COUNT(*) FILTER (WHERE device_type = 'phone') AS phone_views,
    COUNT(*) FILTER (WHERE device_type = 'tablet') AS tablet_views
FROM viewership;
```

---

# 2. SUM

Calculate separate totals based on conditions.

Suppose you have:

|product|sales|region|
|---|--:|---|
|A|100|East|
|B|200|West|
|C|150|East|

```sql
SELECT
    SUM(sales) FILTER (WHERE region = 'East') AS east_sales,
    SUM(sales) FILTER (WHERE region = 'West') AS west_sales
FROM sales;
```

Output:

|east_sales|west_sales|
|---|--:|
|250|200|

---

# 3. AVG

Average values for different groups.

```sql
SELECT
    AVG(salary) FILTER (WHERE department = 'HR') AS hr_avg,
    AVG(salary) FILTER (WHERE department = 'IT') AS it_avg
FROM employees;
```

---

# 4. MAX

Maximum value under a condition.

```sql
SELECT
    MAX(salary) FILTER (WHERE department = 'HR') AS hr_max,
    MAX(salary) FILTER (WHERE department = 'IT') AS it_max
FROM employees;
```

---

# 5. MIN

```sql
SELECT
    MIN(price) FILTER (WHERE category = 'Electronics') AS cheapest_electronics,
    MIN(price) FILTER (WHERE category = 'Books') AS cheapest_book
FROM products;
```

---

# 6. COUNT(DISTINCT)

Count unique values satisfying a condition.

```sql
SELECT
    COUNT(DISTINCT user_id)
        FILTER (WHERE device_type = 'laptop') AS laptop_users,

    COUNT(DISTINCT user_id)
        FILTER (WHERE device_type IN ('phone', 'tablet')) AS mobile_users
FROM viewership;
```

---

# 7. Multiple conditions

```sql
SELECT
    COUNT(*) FILTER (
        WHERE device_type = 'phone'
          AND view_time >= '2025-01-01'
    ) AS phone_views_2025
FROM viewership;
```

---

# 8. Percentage calculation

```sql
SELECT
    COUNT(*) FILTER (WHERE status = 'completed') * 100.0
        / COUNT(*) AS completion_rate
FROM orders;
```

---

# 9. Group By + FILTER

`FILTER` works well with `GROUP BY`.

```sql
SELECT
    country,
    COUNT(*) FILTER (WHERE gender = 'Male') AS male_count,
    COUNT(*) FILTER (WHERE gender = 'Female') AS female_count
FROM employees
GROUP BY country;
```

Output:

|country|male_count|female_count|
|---|--:|--:|
|India|50|40|
|USA|35|45|

---

# FILTER vs WHERE

### Using `WHERE`

```sql
SELECT COUNT(*)
FROM viewership
WHERE device_type = 'laptop';
```

The `WHERE` clause filters the rows **before** aggregation. You only get one aggregate result.

---

### Using `FILTER`

```sql
SELECT
    COUNT(*) FILTER (WHERE device_type = 'laptop') AS laptop_views,
    COUNT(*) FILTER (WHERE device_type = 'phone') AS phone_views,
    COUNT(*) FILTER (WHERE device_type = 'tablet') AS tablet_views
FROM viewership;
```

The `FILTER` clause lets you compute **multiple conditional aggregates in a single query** without scanning the table separately for each condition.

---

# When can you use `FILTER`?

You can use `FILTER` with aggregate functions such as:

- `COUNT()`
    
- `SUM()`
    
- `AVG()`
    
- `MIN()`
    
- `MAX()`
    
- `COUNT(DISTINCT ...)`
    
- `STRING_AGG()` (PostgreSQL)
    
- `ARRAY_AGG()` (PostgreSQL)
    
- `JSON_AGG()` (PostgreSQL)
    

For example:

```sql
SELECT
    STRING_AGG(product_name, ', ')
        FILTER (WHERE category = 'Books') AS books
FROM products;
```

---

## Important note

The `FILTER` clause is part of the SQL standard, but **not every database supports it**.

|Database|`FILTER` Support|
|---|---|
|PostgreSQL|✅ Yes|
|SQLite (recent versions)|✅ Yes|
|DuckDB|✅ Yes|
|Amazon Redshift|✅ Yes|
|MySQL|❌ No|
|SQL Server|❌ No|
|Oracle|❌ No|

If you're using a database that doesn't support `FILTER`, you can achieve the same result with `CASE` expressions inside aggregate functions.

---

# SQL Interview Question: Laptop & Mobile Viewership

## Question

Write a query that calculates the **total viewership** for laptops and mobile devices, where **mobile** is defined as the sum of **tablet** and **phone** viewership. Output the total viewership for laptops as `laptop_views` and the total viewership for mobile devices as `mobile_views`.

---

## Solution 1: Using `FILTER` *(PostgreSQL)*

```sql
SELECT
    COUNT(*) FILTER (WHERE device_type = 'laptop') AS laptop_views,
    COUNT(*) FILTER (WHERE device_type IN ('phone', 'tablet')) AS mobile_views
FROM viewership;
```

### Explanation
- `COUNT(*)` counts all rows.
- `FILTER (WHERE ...)` applies the condition only to that aggregate.
- Table is scanned **once**.
- Simple and highly readable.

---

## Solution 2: Using `CASE` *(Works in most SQL databases)*

```sql
SELECT
    COUNT(CASE WHEN device_type = 'laptop' THEN 1 END) AS laptop_views,
    COUNT(CASE WHEN device_type IN ('phone', 'tablet') THEN 1 END) AS mobile_views
FROM viewership;
```

### How it works
- `CASE` returns `1` when the condition is true.
- Otherwise it returns `NULL`.
- `COUNT()` ignores `NULL` values, so only matching rows are counted.

Equivalent logic:

```text
Laptop row  → 1  → Counted
Phone row   → 1  → Counted
Tablet row  → 1  → Counted
Other row   → NULL → Ignored
```

---

## Solution 3: Using `SUM(CASE...)`

```sql
SELECT
    SUM(CASE WHEN device_type = 'laptop' THEN 1 ELSE 0 END) AS laptop_views,
    SUM(CASE WHEN device_type IN ('phone', 'tablet') THEN 1 ELSE 0 END) AS mobile_views
FROM viewership;
```

### How it works
- Matching rows contribute `1`.
- Non-matching rows contribute `0`.
- `SUM()` adds the values.

---

## Example

### Input

| user_id | device_type |
|---------|-------------|
| 1 | laptop |
| 2 | phone |
| 3 | tablet |
| 4 | laptop |
| 5 | phone |
### Output
| laptop_views | mobile_views |
|--------------|--------------|
| 2 | 3 |

---

## Which Solution Should You Use?

| Method | PostgreSQL | MySQL | SQL Server | Oracle | Readability |
|---------|:----------:|:-----:|:----------:|:-------:|:-----------:|
| `COUNT(*) FILTER` | ✅ | ❌ | ❌ | ❌ | ⭐⭐⭐⭐⭐ |
| `COUNT(CASE...)` | ✅ | ✅ | ✅ | ✅ | ⭐⭐⭐⭐ |
| `SUM(CASE...)` | ✅ | ✅ | ✅ | ✅ | ⭐⭐⭐⭐ |

---

## Time Complexity

All three solutions:

- Scan the table **once**
- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(1)`

---

## Interview Tip

- **PostgreSQL:** Prefer `FILTER` because it's concise and expressive.
- **Generic SQL interviews:** Prefer `COUNT(CASE...)` since it's supported by nearly every SQL database.
- Avoid using a **self-join** for this problem—it performs unnecessary work and is less efficient.